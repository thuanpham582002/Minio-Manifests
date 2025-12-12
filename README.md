# MinIO Kubernetes Manifests with Kustomize

This directory contains Kubernetes manifests for deploying MinIO using Kustomize.

## Directory Structure

```
minio-manifests/
├── base/
│   ├── kustomization.yaml    # Base configuration
│   └── minio.yaml           # All MinIO resources (Deployment, Service, PVC, Secret)
├── overlays/
│   ├── dev/                 # Development environment overrides
│   │   ├── kustomization.yaml
│   │   ├── storage-patch.yaml      # 5Gi storage
│   │   └── resources-patch.yaml    # Smaller resource limits
│   └── prod/                # Production environment overrides
│       ├── kustomization.yaml
│       ├── storage-patch.yaml      # 100Gi storage
│       ├── resources-patch.yaml    # Larger resource limits
│       └── replica-patch.yaml      # 3 replicas for HA
└── README.md
```

## Deployment Options

### Development Environment

```bash
# Deploy to dev namespace
kubectl apply -k overlays/dev

# Check the deployment
kubectl get pods -n minio-dev
kubectl get svc -n minio-dev
```

### Production Environment

```bash
# Deploy to prod namespace
kubectl apply -k overlays/prod

# Check the deployment
kubectl get pods -n minio-prod
kubectl get svc -n minio-prod
```

### Base Configuration

```bash
# Deploy with base configuration
kubectl apply -k base

# Access MinIO Console using port-forward:
# kubectl port-forward -n minio svc/minio-service 9001:9001
# Then visit: http://localhost:9001
# Default credentials: minioadmin/minioadmin
```

## Accessing MinIO

### API (Port 9000)
- Internal cluster: `minio-service.minio.svc.cluster.local:9000`

### Web Console (Port 9001)
- Internal cluster: `minio-service.minio.svc.cluster.local:9001`

### External Access Options
For external access, consider using:
- **Ingress**: Configure an Ingress controller to route traffic to the ClusterIP service
- **kubectl port-forward**: `kubectl port-forward -n minio svc/minio-service 9000:9000 9001:9001`
- **LoadBalancer**: Change service type to LoadBalancer if your cluster supports it

### Default Credentials
- Username: `minioadmin`
- Password: `minioadmin`

**Important**: Change the default credentials before using in production!

## Customization

### Environment-Specific Variables

Edit the patch files in overlays/dev or overlays/prod to customize:
- Storage size
- Resource limits/requests
- Replica count
- Environment variables

### Adding New Environments

1. Create a new directory under `overlays/`
2. Create a `kustomization.yaml` that references `../../base`
3. Add patch files as needed

## Cleanup

```bash
# Delete dev deployment
kubectl delete -k overlays/dev

# Delete prod deployment
kubectl delete -k overlays/prod

# Delete base deployment
kubectl delete -k base
```