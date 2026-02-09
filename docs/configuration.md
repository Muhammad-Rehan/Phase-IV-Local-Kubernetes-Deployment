# Configuration Guide for Todo AI Chatbot

## Helm Chart Configuration

The Todo AI Chatbot Helm chart is highly configurable through the `values.yaml` file or by providing overrides during installation.

### Main Configuration Parameters

#### Frontend Configuration

- `frontend.replicaCount`: Number of frontend pods to run (default: 1)
- `frontend.image.repository`: Docker image repository for frontend (default: todo-frontend)
- `frontend.image.tag`: Docker image tag (default: latest)
- `frontend.image.pullPolicy`: Image pull policy (default: IfNotPresent)
- `frontend.service.type`: Service type (default: ClusterIP)
- `frontend.service.port`: Service port (default: 80)
- `frontend.resources.requests.cpu`: CPU request (default: 100m)
- `frontend.resources.requests.memory`: Memory request (default: 128Mi)
- `frontend.resources.limits.cpu`: CPU limit (default: 500m)
- `frontend.resources.limits.memory`: Memory limit (default: 512Mi)
- `frontend.env.REACT_APP_API_URL`: Backend API URL (default: "http://backend-service:8000")
- `frontend.autoscaling.enabled`: Enable HPA for frontend (default: false)
- `frontend.autoscaling.minReplicas`: Minimum frontend replicas (default: 1)
- `frontend.autoscaling.maxReplicas`: Maximum frontend replicas (default: 5)
- `frontend.nodeSelector`: Node selection constraints for frontend pods
- `frontend.affinity`: Affinity rules for frontend pods
- `frontend.tolerations`: Tolerations for frontend pods

#### Backend Configuration

- `backend.replicaCount`: Number of backend pods to run (default: 1)
- `backend.image.repository`: Docker image repository for backend (default: todo-backend)
- `backend.image.tag`: Docker image tag (default: latest)
- `backend.image.pullPolicy`: Image pull policy (default: IfNotPresent)
- `backend.service.type`: Service type (default: ClusterIP)
- `backend.service.port`: Service port (default: 80)
- `backend.service.targetPort`: Target port (default: 8000)
- `backend.resources.requests.cpu`: CPU request (default: 200m)
- `backend.resources.requests.memory`: Memory request (default: 256Mi)
- `backend.resources.limits.cpu`: CPU limit (default: 1000m)
- `backend.resources.limits.memory`: Memory limit (default: 1Gi)
- `backend.env.DATABASE_URL`: Database connection string
- `backend.env.OPENAI_API_KEY`: OpenAI API key
- `backend.env.MCP_SERVER_URL`: MCP server URL
- `backend.autoscaling.enabled`: Enable HPA for backend (default: false)
- `backend.autoscaling.minReplicas`: Minimum backend replicas (default: 1)
- `backend.autoscaling.maxReplicas`: Maximum backend replicas (default: 3)
- `backend.nodeSelector`: Node selection constraints for backend pods
- `backend.affinity`: Affinity rules for backend pods
- `backend.tolerations`: Tolerations for backend pods

#### Database Configuration

- `database.host`: Database host address
- `database.port`: Database port (default: 5432)
- `database.name`: Database name
- `database.sslRequired`: Require SSL connection (default: true)

### Customizing Configuration

#### Method 1: Override Values During Installation

```bash
helm install todo-chatbot helm/todo-chatbot/ \
  --set frontend.replicaCount=2 \
  --set backend.replicaCount=2 \
  --set frontend.resources.requests.memory=256Mi \
  --set backend.resources.requests.memory=512Mi
```

#### Method 2: Create Custom Values File

Create a file called `my-values.yaml`:

```yaml
frontend:
  replicaCount: 2
  resources:
    requests:
      memory: "256Mi"
      cpu: "200m"
    limits:
      memory: "512Mi"
      cpu: "500m"

backend:
  replicaCount: 2
  resources:
    requests:
      memory: "512Mi"
      cpu: "300m"
    limits:
      memory: "1Gi"
      cpu: "1000m"
  env:
    MCP_SERVER_URL: "https://your-mcp-server.com"
```

Then install using the custom values:

```bash
helm install todo-chatbot helm/todo-chatbot/ -f my-values.yaml
```

#### Method 3: Update Existing Release

```bash
helm upgrade todo-chatbot helm/todo-chatbot/ -f my-values.yaml
```

### Advanced Configuration

#### Node Selection

To schedule pods on specific nodes, use node selectors:

```yaml
frontend:
  nodeSelector:
    kubernetes.io/os: linux
    node-type: general-purpose

backend:
  nodeSelector:
    kubernetes.io/os: linux
    node-type: compute-optimized
```

#### Affinity and Anti-Affinity

To control pod placement relative to other pods:

```yaml
backend:
  affinity:
    podAntiAffinity:
      preferredDuringSchedulingIgnoredDuringExecution:
      - weight: 100
        podAffinityTerm:
          labelSelector:
            matchExpressions:
            - key: app
              operator: In
              values:
              - backend
          topologyKey: kubernetes.io/hostname
```

#### Tolerations

To allow pods to be scheduled on tainted nodes:

```yaml
frontend:
  tolerations:
  - key: "dedicated"
    operator: "Equal"
    value: "frontend"
    effect: "NoSchedule"
```

### Environment-Specific Configurations

#### Development

```yaml
frontend:
  replicaCount: 1
  image:
    tag: dev-latest

backend:
  replicaCount: 1
  image:
    tag: dev-latest
  resources:
    requests:
      memory: "128Mi"
      cpu: "100m"
    limits:
      memory: "256Mi"
      cpu: "200m"
```

#### Production

```yaml
frontend:
  replicaCount: 3
  resources:
    requests:
      memory: "256Mi"
      cpu: "200m"
    limits:
      memory: "512Mi"
      cpu: "500m"
  autoscaling:
    enabled: true
    minReplicas: 3
    maxReplicas: 10

backend:
  replicaCount: 3
  resources:
    requests:
      memory: "512Mi"
      cpu: "300m"
    limits:
      memory: "1Gi"
      cpu: "1000m"
  autoscaling:
    enabled: true
    minReplicas: 2
    maxReplicas: 5
```

### Validating Configuration

Before applying configuration changes, validate the Helm template:

```bash
# Dry-run to see what would be deployed
helm install todo-chatbot helm/todo-chatbot/ --dry-run --debug

# Or for an upgrade
helm upgrade todo-chatbot helm/todo-chatbot/ --dry-run --debug
```

### Troubleshooting Configuration Issues

1. **Check current values**:
   ```bash
   helm get values todo-chatbot
   ```

2. **Rollback to previous configuration**:
   ```bash
   helm rollback todo-chatbot
   ```

3. **View configuration in deployed resources**:
   ```bash
   kubectl describe deployment backend-deployment --namespace todo-chatbot
   kubectl describe deployment frontend-deployment --namespace todo-chatbot
   ```