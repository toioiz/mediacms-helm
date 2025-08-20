# MediaCMS Helm Chart

This Helm chart deploys MediaCMS on a Kubernetes cluster using the Helm package manager.

This was written using Claude AI as a simple MediaCMS K8s deployment.

## Prerequisites

- Kubernetes 1.19+
- Helm 3.0+
- PV provisioner support in the underlying infrastructure

## Quick Start

### Basic Installation

Install MediaCMS in the default namespace:
```bash
helm repo add bitnami https://charts.bitnami.com/bitnami
helm dependency update ./mediacms
helm install mediacms ./mediacms
```

### Install in Custom Namespace

#### Option 1: Let the chart create the namespace
```bash
helm install mediacms ./mediacms \
  --set namespace.create=true \
  --set namespace.name=mediacms-prod
```

#### Option 2: Install in existing namespace
```bash
# Create namespace first
kubectl create namespace mediacms-prod

# Install without creating namespace
helm install mediacms ./mediacms \
  --namespace mediacms-prod \
  --set namespace.create=false
```

#### Option 3: Using Helm's --create-namespace flag
```bash
helm install mediacms ./mediacms \
  --namespace mediacms-prod \
  --create-namespace \
  --set namespace.create=false
```

## Namespace Configuration

The chart provides flexible namespace management:

### Values Configuration

```yaml
namespace:
  create: true              # Whether to create the namespace
  name: "mediacms-prod"    # Namespace name (defaults to release name)
  annotations:
    environment: "production"
    team: "media-team"
  labels:
    app.kubernetes.io/part-of: "mediacms-platform"
```

### Installation Process

The chart performs the following setup steps automatically:

1. **Permissions Setup**: Fixes volume permissions for MediaCMS
2. **Source Code Download**: Downloads MediaCMS source from GitHub
3. **Static Files Copy**: Copies pre-built JavaScript/CSS from MediaCMS image
4. **Database Setup**: Waits for PostgreSQL, runs migrations, loads fixtures
5. **Admin User Creation**: Creates admin user (password auto-generated if not set)
6. **Service Startup**: Starts nginx, uwsgi, and supervisor services

### Important Notes

- **Static Files**: The chart automatically copies pre-built frontend assets from the MediaCMS Docker image to ensure the web interface works correctly
- **Database Configuration**: Custom Django settings are created to work with Kubernetes service discovery
- **nginx Configuration**: nginx is automatically configured to listen on all interfaces (0.0.0.0:80)

## Installation Examples

**Development Environment:**
```bash
helm install mediacms-dev ./mediacms \
  --set namespace.create=true \
  --set namespace.name=mediacms-dev \
  --set namespace.labels.environment=development \
  --set replicaCount=1 \
  --set workers.replicaCount=1
```

**Production Environment:**
```bash
helm install mediacms-prod ./mediacms \
  --set namespace.create=true \
  --set namespace.name=mediacms-prod \
  --set namespace.labels.environment=production \
  --set replicaCount=3 \
  --set workers.replicaCount=5 \
  --set persistence.size=100Gi \
  --set persistence.mediaFiles.size=1Ti
```

**Multi-tenant Setup:**
```bash
# Tenant 1
helm install tenant1-mediacms ./mediacms \
  --set namespace.create=true \
  --set namespace.name=tenant1-mediacms \
  --set namespace.labels.tenant=tenant1

# Tenant 2
helm install tenant2-mediacms ./mediacms \
  --set namespace.create=true \
  --set namespace.name=tenant2-mediacms \
  --set namespace.labels.tenant=tenant2
```

## Configuration

### Core Parameters

| Parameter | Description | Default |
|-----------|-------------|---------|
| `namespace.create` | Create namespace | `true` |
| `namespace.name` | Namespace name | `""` (uses release name) |
| `namespace.annotations` | Namespace annotations | `{}` |
| `namespace.labels` | Namespace labels | `{}` |
| `replicaCount` | Number of MediaCMS replicas | `1` |
| `image.repository` | MediaCMS image repository | `mediacms/mediacms` |
| `image.tag` | MediaCMS image tag | `latest` |
| `image.pullPolicy` | Image pull policy | `IfNotPresent` |

### Service & Networking

| Parameter | Description | Default |
|-----------|-------------|---------|
| `service.type` | Kubernetes service type | `ClusterIP` |
| `service.port` | Kubernetes service port | `80` |
| `ingress.enabled` | Enable ingress | `false` |
| `ingress.className` | Ingress class name | `nginx` |

### Storage

| Parameter | Description | Default |
|-----------|-------------|---------|
| `persistence.enabled` | Enable persistence | `true` |
| `persistence.size` | PVC size | `20Gi` |
| `persistence.mediaFiles.size` | Media files PVC size | `100Gi` |
| `persistence.storageClass` | Storage class | `""` |

### Database & Cache

| Parameter | Description | Default |
|-----------|-------------|---------|
| `postgresql.enabled` | Enable PostgreSQL subchart | `true` |
| `postgresql.auth.postgresPassword` | PostgreSQL password | `mediacmspass` |
| `redis.enabled` | Enable Redis subchart | `true` |

### Workers

| Parameter | Description | Default |
|-----------|-------------|---------|
| `workers.enabled` | Enable Celery workers | `true` |
| `workers.replicaCount` | Number of worker replicas | `2` |

## Advanced Configuration

### Custom Values File

Create a `values-production.yaml`:

```yaml
namespace:
  create: true
  name: "mediacms-production"
  labels:
    environment: "production"
    team: "media"
  annotations:
    monitoring: "enabled"

replicaCount: 3

workers:
  replicaCount: 5
  resources:
    requests:
      cpu: 500m
      memory: 1Gi
    limits:
      cpu: 2000m
      memory: 4Gi

persistence:
  size: 100Gi
  mediaFiles:
    size: 1Ti
  storageClass: "fast-ssd"

ingress:
  enabled: true
  className: "nginx"
  annotations:
    cert-manager.io/cluster-issuer: "letsencrypt-prod"
    nginx.ingress.kubernetes.io/proxy-body-size: "0"
  hosts:
    - host: mediacms.yourdomain.com
      paths:
        - path: /
          pathType: Prefix
  tls:
    - secretName: mediacms-tls
      hosts:
        - mediacms.yourdomain.com

postgresql:
  primary:
    persistence:
      size: 50Gi
      storageClass: "fast-ssd"

redis:
  master:
    persistence:
      size: 5Gi
      storageClass: "fast-ssd"
```

Install with:
```bash
helm install mediacms-prod ./mediacms -f values-production.yaml
```

## Upgrading

```bash
# Upgrade with new values
helm upgrade mediacms ./mediacms -f values-production.yaml

# Upgrade to new chart version
helm upgrade mediacms ./mediacms --version 0.2.0
```

## Uninstalling

```bash
# Delete the release
helm delete mediacms

# If you want to delete the namespace too (and it was created by the chart)
kubectl delete namespace mediacms-prod
```

## Troubleshooting

### Check namespace resources
```bash
kubectl get all -n mediacms-prod
```

### Check persistent volumes
```bash
kubectl get pv,pvc -n mediacms-prod
```

### View logs
```bash
# Web application logs
kubectl logs -f deployment/mediacms -n mediacms-prod

# Worker logs
kubectl logs -f deployment/mediacms-workers -n mediacms-prod
```

### Access MediaCMS
```bash
# Port forward (for testing)
kubectl port-forward svc/mediacms 8080:80 -n mediacms-prod

# Then access http://localhost:8080
```

## Security Considerations

When deploying in production:

1. **Use strong passwords**: Set custom values for admin password and database passwords
2. **Enable TLS**: Configure ingress with proper SSL certificates
3. **Network policies**: Consider implementing network policies for namespace isolation
4. **Resource limits**: Set appropriate resource limits and requests
5. **Security contexts**: Use non-root containers and proper security contexts
6. **Secrets management**: Use external secret management systems in production

## Support

- [MediaCMS Documentation](https://mediacms.readthedocs.io/)
- [MediaCMS GitHub](https://github.com/mediacms-io/mediacms)
- [Kubernetes Documentation](https://kubernetes.io/docs/)
- [Helm Documentation](https://helm.sh/docs/)
