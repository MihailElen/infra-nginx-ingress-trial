# Nginx Ingress Controller Trial

A specialized Helm chart for deploying a trial NGINX Ingress Controller with custom ingress class filtering in Kubernetes clusters.

## Overview

This project provides a custom NGINX Ingress Controller deployment specifically configured for trial environments. It uses a dedicated ingress class `nginx-trial` to isolate trial traffic from production ingress controllers, allowing safe testing and evaluation without impacting existing services.

## Features

- **Custom Ingress Class**: Uses `nginx-trial` ingress class for isolation
- **LoadBalancer Service**: External access via cloud provider load balancer
- **Selective Processing**: Only processes ingresses with `nginx-trial` class
- **Upstream Compatibility**: Based on official ingress-nginx chart v4.13.0

## Prerequisites

- Kubernetes cluster (1.19+)
- Helm 3.x
- Cloud provider supporting LoadBalancer services (AWS, GCP, Azure, etc.)

## Installation

### Quick Install

```bash
# Add the ingress-nginx repository
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
helm repo update

# Install the trial controller
helm install nginx-trial-controller . -n ingress-nginx --create-namespace
```

### Custom Installation

```bash
# Install with custom values
helm install nginx-trial-controller . \
  -n ingress-nginx \
  --create-namespace \
  --set controller.service.loadBalancerIP=YOUR_STATIC_IP
```

## Configuration

### Key Configuration Options

The chart is pre-configured with trial-specific settings:

```yaml
ingress-nginx:
  controller:
    service:
      type: LoadBalancer
    ingressClass: "nginx-trial"
    ingressClassResource:
      enabled: true
      default: false
      name: nginx-trial
    watchIngressWithoutClass: false
```

### Custom Values

Create a `values.yaml` file to override default settings:

```yaml
ingress-nginx:
  controller:
    replicaCount: 2
    resources:
      requests:
        cpu: 200m
        memory: 128Mi
    service:
      annotations:
        service.beta.kubernetes.io/aws-load-balancer-type: "nlb"
```

## Usage

### Creating an Ingress Resource

Use the `nginx-trial` ingress class in your ingress resources:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: my-trial-app
spec:
  ingressClassName: nginx-trial
  rules:
  - host: trial-app.example.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: my-app-service
            port:
              number: 80
```

### Example Application

Deploy a test echo service:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: echo
spec:
  selector:
    app: echo
  ports:
  - port: 80
    targetPort: 8080
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: echo
spec:
  replicas: 1
  selector:
    matchLabels:
      app: echo
  template:
    metadata:
      labels:
        app: echo
    spec:
      containers:
      - name: echo
        image: hashicorp/http-echo:0.2.3
        args:
        - "-text=Hello from trial environment!"
        ports:
        - containerPort: 5678
```

## Verification

### Check Controller Status

```bash
# Verify controller pod is running
kubectl get pods -n ingress-nginx

# Check ingress class
kubectl get ingressclass

# Verify service and external IP
kubectl get svc -n ingress-nginx
```

### Test Ingress

```bash
# Get external IP
EXTERNAL_IP=$(kubectl get svc -n ingress-nginx -o jsonpath='{.items[0].status.loadBalancer.ingress[0].ip}')

# Test with curl (add host header for local testing)
curl -H "Host: test.local" http://$EXTERNAL_IP
```

## Architecture

```
Internet
    |
    v
LoadBalancer Service
    |
    v
NGINX Ingress Controller
(nginx-trial class only)
    |
    v
Backend Services
```

## Monitoring

The controller exposes metrics on port 10254. To enable monitoring:

```yaml
ingress-nginx:
  controller:
    metrics:
      enabled: true
      serviceMonitor:
        enabled: true
```

## Troubleshooting

### Common Issues

1. **Controller not starting**: Check resource limits and node capacity
2. **External IP pending**: Verify cloud provider LoadBalancer support
3. **Ingress not working**: Ensure `ingressClassName: nginx-trial` is set

### Debug Commands

```bash
# Check controller logs
kubectl logs -n ingress-nginx -l app.kubernetes.io/component=controller

# Describe ingress resource
kubectl describe ingress your-ingress-name

# Check events
kubectl get events --sort-by=.metadata.creationTimestamp
```

## Upgrading

```bash
# Update repository
helm repo update

# Upgrade deployment
helm upgrade nginx-trial-controller . -n ingress-nginx
```

## Uninstallation

```bash
# Remove the deployment
helm uninstall nginx-trial-controller -n ingress-nginx

# Remove namespace (optional)
kubectl delete namespace ingress-nginx
```

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make changes and test thoroughly
4. Submit a pull request

## License

This project follows the same license as the upstream ingress-nginx project.

## Support

- [NGINX Ingress Documentation](https://kubernetes.github.io/ingress-nginx/)
- [Helm Chart Issues](https://github.com/kubernetes/ingress-nginx/issues)
- [Kubernetes Ingress Concepts](https://kubernetes.io/docs/concepts/services-networking/ingress/)

## Version Information

- Chart Version: 0.1.0
- Ingress-NGINX Version: 4.13.0
- Kubernetes Compatibility: 1.19+