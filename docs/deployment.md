# Kubernetes Deployment Guide for Todo AI Chatbot

## Prerequisites

- Docker Desktop with Kubernetes enabled
- Helm 3.x
- kubectl
- Minikube (for local deployment)

## Setup Instructions

### 1. Start Minikube

```bash
minikube start
```

### 2. Build Docker Images

First, ensure Docker is configured to use the Minikube daemon:

```bash
eval $(minikube docker-env)
```

Then build the frontend and backend images:

```bash
# Build frontend image
docker build -f docker/frontend/Dockerfile -t todo-frontend:latest .

# Build backend image
docker build -f docker/backend/Dockerfile -t todo-backend:latest .
```

### 3. Create Kubernetes Secrets

Before deploying, you need to create secrets for your database and API keys:

```bash
kubectl create secret generic todo-app-secrets \
  --from-literal=database-url=<your-neon-db-url> \
  --from-literal=openai-api-key=<your-openai-api-key> \
  --namespace=todo-chatbot
```

### 4. Deploy with Helm

```bash
# Navigate to the helm directory
cd helm

# Install the chart
helm install todo-chatbot todo-chatbot/ \
  --set backend.env.MCP_SERVER_URL=<your-mcp-server-url>
```

### 5. Access the Application

Once deployed, you can access the frontend service:

```bash
minikube service frontend-service --namespace todo-chatbot
```

Or get the URL without opening a browser:

```bash
minikube service frontend-service --namespace todo-chatbot --url
```

## Configuration Options

You can customize the deployment using the values in `values.yaml` or by overriding them during installation:

```bash
helm install todo-chatbot todo-chatbot/ \
  --set frontend.replicaCount=2 \
  --set backend.replicaCount=2 \
  --set frontend.resources.requests.memory=256Mi \
  --set backend.resources.requests.memory=512Mi
```

## Scaling the Application

To scale the application after deployment:

```bash
# Scale frontend
kubectl scale deployment frontend-deployment --replicas=3 --namespace todo-chatbot

# Scale backend
kubectl scale deployment backend-deployment --replicas=2 --namespace todo-chatbot
```

## Troubleshooting

### Common Issues

1. **Images not found**: Make sure to run `eval $(minikube docker-env)` before building images so they're available in the Minikube cluster.

2. **Database connection errors**: Verify that the database URL in the secrets is properly formatted and accessible.

3. **Service not accessible**: Check that the namespace is correctly specified and that the services are running:

```bash
kubectl get pods,services --namespace todo-chatbot
```

### Useful Commands

```bash
# Check pod status
kubectl get pods --namespace todo-chatbot

# View logs
kubectl logs deployment/backend-deployment --namespace todo-chatbot
kubectl logs deployment/frontend-deployment --namespace todo-chatbot

# Check service endpoints
kubectl get svc --namespace todo-chatbot

# Uninstall the release
helm uninstall todo-chatbot --namespace todo-chatbot
```