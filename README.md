# Kubernetes Stateless Web App

This repo contains Kubernetes manifests for deploying a stateless web app with Nginx or Node.js.

## Components
- **Deployment**: 3 replicas of a web app (`nginx:latest` by default).
- **ConfigMap**: Provides environment variable `APP_ENV=prod`.
- **Service**: ClusterIP exposing port 80.
- **HPA**: Auto-scales between 3–10 pods if CPU usage exceeds 70%.

## Steps to Apply

```sh
# Apply ConfigMap
kubectl apply -f configmap.yaml

# Apply Deployment
kubectl apply -f deployment.yaml

# Apply Service
kubectl apply -f service.yaml

# Apply Horizontal Pod Autoscaler
kubectl apply -f hpa.yaml
```

## Verify Resources
```sh
kubectl get pods
kubectl get svc
kubectl get hpa
```
