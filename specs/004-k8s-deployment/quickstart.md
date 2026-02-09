# Quickstart: Local Kubernetes Deployment for Todo AI Chatbot

## Prerequisites

- Docker Desktop installed and running
- Minikube installed and started (`minikube start`)
- Helm installed
- kubectl installed
- Access to Neon Postgres database
- OpenAI API key

## Setup Steps

### 1. Clone the Repository
```bash
git clone <repository-url>
cd <repository-directory>
```

### 2. Start Minikube
```bash
minikube start
```

### 3. Build Docker Images
Using Gordon (Docker AI Agent) or manually:

**With Gordon:**
```bash
gordon build -f docker/frontend/Dockerfile -t todo-frontend:latest .
gordon build -f docker/backend/Dockerfile -t todo-backend:latest .
```

**Manually:**
```bash
docker build -f docker/frontend/Dockerfile -t todo-frontend:latest .
docker build -f docker/backend/Dockerfile -t todo-backend:latest .
```

### 4. Load Images into Minikube
```bash
minikube image load todo-frontend:latest
minikube image load todo-backend:latest
```

### 5. Create Kubernetes Secrets
```bash
kubectl create secret generic todo-app-secrets \
  --from-literal=database-url=<your-neon-db-url> \
  --from-literal=openai-api-key=<your-openai-api-key>
```

### 6. Install Helm Chart
```bash
helm install todo-chatbot helm/todo-chatbot/ \
  --set frontend.image.tag=latest \
  --set backend.image.tag=latest
```

### 7. Verify Deployment
```bash
kubectl get pods
kubectl get services
```

### 8. Access the Application
```bash
minikube service frontend-service --url
```

## Configuration Options

### Customize Replica Counts
```bash
helm upgrade todo-chatbot helm/todo-chatbot/ \
  --set frontend.replicaCount=2 \
  --set backend.replicaCount=2
```

### Scale Manually
```bash
kubectl scale deployment frontend --replicas=3
kubectl scale deployment backend --replicas=2
```

## Troubleshooting

### Check Pod Status
```bash
kubectl get pods
kubectl describe pod <pod-name>
```

### View Logs
```bash
kubectl logs deployment/frontend
kubectl logs deployment/backend
```

### Using kubectl-ai
```bash
kubectl-ai "show me the status of all pods in the todo-chatbot namespace"
kubectl-ai "restart the backend deployment"
```

## Clean Up
```bash
helm uninstall todo-chatbot
kubectl delete secret todo-app-secrets
minikube stop
```

## AI-Assisted Operations

### With kagent
```bash
kagent diagnose
kagent optimize
```

### With kubectl-ai
```bash
kubectl-ai "create a horizontal pod autoscaler for the frontend deployment"
kubectl-ai "show me resource usage by pod"
```