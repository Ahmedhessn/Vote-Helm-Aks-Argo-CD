# Vote App Helm Chart

A Helm chart for deploying a complete vote application stack on Kubernetes, including PostgreSQL, Redis, Vote service, Result service, and Worker components.

## Overview

This Helm chart deploys a microservices-based voting application with the following components:

- **PostgreSQL**: Database for storing vote data
- **Redis**: Cache and message broker
- **Vote Service**: Frontend voting interface
- **Result Service**: Backend API for displaying results
- **Worker**: Background worker for processing votes
- **Ingress**: NGINX ingress with TLS support

## Prerequisites

- Kubernetes 1.19+
- Helm 3.0+
- ArgoCD (optional, for GitOps deployment)
- NGINX Ingress Controller
- cert-manager (optional, for TLS certificates)

## Installation

### Using Helm CLI

1. **Install the chart:**

```bash
helm install vote-staging ./vote-app \
  --namespace default \
  --create-namespace
```

2. **Install with custom values:**

```bash
helm install vote-staging ./vote-app \
  --namespace default \
  --create-namespace \
  -f values.yaml \
  --set postgres.replicas=2 \
  --set vote.replicas=3
```

### Using ArgoCD

1. **Update the ArgoCD Application manifest:**

Edit `argocd-application.yaml` and update:
- `repoURL`: Your Helm chart repository URL
- `namespace`: Target namespace for deployment

2. **Apply the ArgoCD Application:**

```bash
kubectl apply -f argocd-application.yaml
```

3. **Check application status:**

```bash
kubectl get application vote-app -n argocd
```

## Configuration

The following table lists the configurable parameters and their default values:

### Global Configuration

| Parameter | Description | Default |
|-----------|-------------|---------|
| `global.app` | Application name | `vote-app` |
| `global.release` | Release name | `vote-staging` |

### PostgreSQL Configuration

| Parameter | Description | Default |
|-----------|-------------|---------|
| `postgres.enabled` | Enable PostgreSQL | `true` |
| `postgres.image.repository` | PostgreSQL image repository | `01061875164/postgres15-alpine` |
| `postgres.image.tag` | PostgreSQL image tag | `v3` |
| `postgres.secret.user` | PostgreSQL username | `postgres` |
| `postgres.secret.password` | PostgreSQL password | `postgres` |
| `postgres.database` | PostgreSQL database name | `postgres` |
| `postgres.replicas` | Number of PostgreSQL replicas | `1` |
| `postgres.pvc.enabled` | Enable persistent volume claim | `true` |
| `postgres.pvc.storage` | Storage size | `2Gi` |
| `postgres.pvc.storageClassName` | Storage class name | `default` |
| `postgres.service.port` | PostgreSQL service port | `5432` |

### Redis Configuration

| Parameter | Description | Default |
|-----------|-------------|---------|
| `redis.enabled` | Enable Redis | `true` |
| `redis.image.repository` | Redis image repository | `01061875164/redis` |
| `redis.image.tag` | Redis image tag | `v1` |
| `redis.replicas` | Number of Redis replicas | `1` |
| `redis.service.port` | Redis service port | `6379` |
| `redis.livenessProbe.initialDelaySeconds` | Liveness probe initial delay | `10` |
| `redis.livenessProbe.periodSeconds` | Liveness probe period | `5` |
| `redis.readinessProbe.initialDelaySeconds` | Readiness probe initial delay | `10` |
| `redis.readinessProbe.periodSeconds` | Readiness probe period | `5` |

### Vote Service Configuration

| Parameter | Description | Default |
|-----------|-------------|---------|
| `vote.enabled` | Enable Vote service | `true` |
| `vote.image.repository` | Vote image repository | `01061875164/vote-app` |
| `vote.image.tag` | Vote image tag | `v1` |
| `vote.replicas` | Number of Vote replicas | `2` |
| `vote.service.type` | Vote service type | `NodePort` |
| `vote.service.port` | Vote service port | `80` |
| `vote.service.nodePort` | Vote service node port | `30080` |
| `vote.config.optionA` | Voting option A | `"Cats"` |
| `vote.config.optionB` | Voting option B | `"Dogs"` |

### Result Service Configuration

| Parameter | Description | Default |
|-----------|-------------|---------|
| `result.enabled` | Enable Result service | `true` |
| `result.image.repository` | Result image repository | `01061875164/result` |
| `result.image.tag` | Result image tag | `v3` |
| `result.replicas` | Number of Result replicas | `2` |
| `result.service.type` | Result service type | `NodePort` |
| `result.service.port` | Result service port | `4000` |
| `result.service.nodePort` | Result service node port | `30081` |
| `result.env.port` | Result service port environment variable | `"4000"` |

### Worker Configuration

| Parameter | Description | Default |
|-----------|-------------|---------|
| `worker.enabled` | Enable Worker | `true` |
| `worker.image.repository` | Worker image repository | `01061875164/worker` |
| `worker.image.tag` | Worker image tag | `v2` |
| `worker.replicas` | Number of Worker replicas | `1` |

### Ingress Configuration

| Parameter | Description | Default |
|-----------|-------------|---------|
| `ingress.enabled` | Enable Ingress | `true` |
| `ingress.className` | Ingress class name | `nginx` |
| `ingress.annotations` | Ingress annotations | See values.yaml |
| `ingress.hosts` | Ingress hosts configuration | See values.yaml |
| `ingress.tls` | TLS configuration | See values.yaml |

## Examples

### Example 1: Production Deployment

```yaml
# values-production.yaml
global:
  release: vote-production

postgres:
  replicas: 2
  pvc:
    storage: 10Gi

vote:
  replicas: 3
  config:
    optionA: "Option A"
    optionB: "Option B"

result:
  replicas: 3

ingress:
  hosts:
    - host: vote.example.com
      paths:
        - path: /
          pathType: Prefix
          service:
            name: vote
            port: 80
        - path: /result
          pathType: Prefix
          service:
            name: result
            port: 4000
  tls:
    - secretName: vote-app-production-tls
      hosts:
        - vote.example.com
```

Deploy with:
```bash
helm install vote-production ./vote-app -f values-production.yaml
```

### Example 2: Development Deployment

```yaml
# values-dev.yaml
global:
  release: vote-dev

postgres:
  pvc:
    storage: 1Gi

vote:
  replicas: 1
  service:
    type: ClusterIP

result:
  replicas: 1
  service:
    type: ClusterIP

ingress:
  enabled: false
```

Deploy with:
```bash
helm install vote-dev ./vote-app -f values-dev.yaml
```

## Upgrading

To upgrade the release:

```bash
helm upgrade vote-staging ./vote-app \
  --namespace default \
  -f values.yaml
```

## Uninstallation

To uninstall the release:

```bash
helm uninstall vote-staging --namespace default
```

**Note:** This will delete all resources including PVCs. To preserve data, delete the PVC manually after uninstallation.

## Troubleshooting

### Check Pod Status

```bash
kubectl get pods -l app=vote-app
```

### Check Service Endpoints

```bash
kubectl get svc
```

### View Logs

```bash
# Vote service logs
kubectl logs -l app=vote

# Result service logs
kubectl logs -l app=result

# Worker logs
kubectl logs -l app=worker

# PostgreSQL logs
kubectl logs -l app=db

# Redis logs
kubectl logs -l app=redis
```

### Check Ingress

```bash
kubectl get ingress vote-app-ingress
kubectl describe ingress vote-app-ingress
```

### Database Connection Issues

```bash
# Check PostgreSQL pod
kubectl exec -it $(kubectl get pod -l app=db -o jsonpath='{.items[0].metadata.name}') -- psql -U postgres

# Check PostgreSQL secret
kubectl get secret db-secret -o yaml
```

## Architecture

```
┌─────────────┐
│   Ingress   │
└──────┬──────┘
       │
   ┌───┴───┐
   │       │
┌──▼──┐ ┌──▼────┐
│Vote │ │Result │
└──┬──┘ └───┬───┘
   │        │
   │    ┌───▼───┐
   └────►Worker │
        └───┬───┘
            │
    ┌───────┴───────┐
    │               │
┌───▼───┐     ┌────▼────┐
│Redis  │     │PostgreSQL│
└───────┘     └─────────┘
```

## Security Considerations

1. **Secrets**: Update default PostgreSQL credentials in production
2. **TLS**: Configure proper TLS certificates for ingress
3. **Network Policies**: Consider implementing network policies to restrict traffic
4. **RBAC**: Ensure proper RBAC policies are in place
5. **Image Security**: Use trusted container images and scan for vulnerabilities

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test the changes
5. Submit a pull request

## License

[Add your license here]

## Support

For issues and questions, please open an issue in the repository.

