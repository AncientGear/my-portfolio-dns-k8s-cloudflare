# My Portfolio Kubernetes Deployment

This directory contains Kubernetes manifests to deploy the `ancientgear98/my_portfolio` application with automatic DNS management using External-DNS.

## Architecture

- **Deployment**: Runs 1 replicas of the portfolio container
- **Service**: ClusterIP service exposing port 80
- **Ingress**: Nginx ingress with TLS/SSL configuration
- **External-DNS**: Automatically creates DNS records at `portfolio.saul-tzakum-ochoa.tech`

## Prerequisites

1. **Kubernetes Cluster**: Running cluster with kubectl configured
2. **Nginx Ingress Controller**: Install if not present:

   ```bash
   kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.9.4/deploy/static/provider/cloud/deploy.yaml
   ```

3. **Cert-Manager** (for TLS certificates): Install if not present:

   ```bash
   kubectl apply -f https://github.com/cert-manager/cert-manager/releases/download/v1.13.2/cert-manager.yaml
   ```

4. **DNS Provider Credentials**: Create a secret for your DNS provider

## Setup Instructions

### Step 1: Create DNS Provider Secret

#### For Cloudflare:

```bash
kubectl create secret generic cloudflare-api-token \
  --from-literal=api-token=YOUR_CLOUDFLARE_API_TOKEN \
  --namespace=default
```

#### For AWS Route53:

```bash
kubectl create secret generic aws-credentials \
  --from-literal=access-key-id=YOUR_AWS_ACCESS_KEY \
  --from-literal=secret-access-key=YOUR_AWS_SECRET_KEY \
  --namespace=default
```

**Note**: Update `external-dns-deployment.yaml` if using a different DNS provider.

### Step 2: Create Cert-Manager ClusterIssuer

Create a Let's Encrypt ClusterIssuer for automatic TLS certificates:

```bash
cat <<EOF | kubectl apply -f -
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: letsencrypt-prod
spec:
  acme:
    server: https://acme-v02.api.letsencrypt.org/directory
    email: your-email@example.com  # Replace with your email
    privateKeySecretRef:
      name: letsencrypt-prod
    solvers:
    - http01:
        ingress:
          class: nginx
EOF
```

### Step 3: Deploy the Application

Apply all manifests in order:

```bash
# Deploy External-DNS first
kubectl apply -f external-dns-deployment.yaml

# Deploy the application
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml

# Deploy ingress (this will trigger DNS creation)
kubectl apply -f ingress.yaml
```

Or apply all at once:

```bash
kubectl apply -f .
```

### Step 4: Verify Deployment

Check that all resources are running:

```bash
# Check deployment
kubectl get deployments

# Check pods
kubectl get pods

# Check service
kubectl get svc my-portfolio-service

# Check ingress
kubectl get ingress my-portfolio-ingress

# Check external-dns logs
kubectl logs -l app=external-dns -f

# Check certificate status
kubectl get certificate
kubectl describe certificate my-portfolio-tls-cert
```

### Step 5: Verify DNS

External-DNS will automatically create an A or CNAME record for `portfolio.saul-tzakum-ochoa.tech`.

Check DNS propagation:

```bash
nslookup portfolio.saul-tzakum-ochoa.tech
# or
dig portfolio.saul-tzakum-ochoa.tech
```

## Accessing Your Portfolio

Once DNS propagates and the certificate is issued (usually 2-5 minutes):

```
https://portfolio.saul-tzakum-ochoa.tech
```

## Troubleshooting

### External-DNS not creating records:

- Check external-dns pod logs: `kubectl logs -l app=external-dns`
- Verify DNS provider credentials are correct
- Ensure the domain is managed by your DNS provider

### Certificate not issued:

- Check cert-manager logs: `kubectl logs -n cert-manager -l app=cert-manager`
- Verify ClusterIssuer is created: `kubectl get clusterissuer`
- Check certificate status: `kubectl describe certificate my-portfolio-tls-cert`

### Pod not starting:

- Check pod logs: `kubectl logs -l app=my-portfolio`
- Verify the Docker image is accessible: `docker pull ancientgear98/my_portfolio:latest`

### Ingress not working:

- Check nginx ingress controller: `kubectl get pods -n ingress-nginx`
- Verify ingress status: `kubectl describe ingress my-portfolio-ingress`

## Updating the Deployment

To update to a new version:

```bash
kubectl set image deployment/my-portfolio-deployment \
  my-portfolio=ancientgear98/my_portfolio:new-tag

# Or edit the deployment
kubectl edit deployment my-portfolio-deployment
```

## Cleanup

To remove all resources:

```bash
kubectl delete -f .
kubectl delete secret cloudflare-api-token  # or aws-credentials
kubectl delete clusterissuer letsencrypt-prod
```

## Configuration Options

### DNS Provider

Supported providers include:

- AWS Route53
- Google Cloud DNS
- Azure DNS
- Cloudflare
- DigitalOcean
- And many more...

Update the `--provider` argument in `external-dns-deployment.yaml` accordingly.

### Scaling

Adjust replicas in `deployment.yaml`:

```bash
kubectl scale deployment my-portfolio-deployment --replicas=3
```

### Resource Limits

Modify resource requests/limits in `deployment.yaml` based on your needs.

## Notes

- The ingress is configured with SSL redirect enabled
- External-DNS uses TXT records for ownership tracking
- TTL is set to 300 seconds (5 minutes)
- Health checks are configured with liveness and readiness probes
