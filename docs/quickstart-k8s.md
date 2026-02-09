# Kubernetes Quickstart Guide for Todo AI Chatbot

## Overview

This guide provides step-by-step instructions to quickly deploy the Todo AI Chatbot on a local Kubernetes cluster using Minikube and Helm.

## Prerequisites

- Docker Desktop with Kubernetes enabled OR Minikube
- Helm 3.x
- kubectl
- Git

## Step-by-Step Deployment

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/your-repo-name.git
cd your-repo-name
```

### 2. Start Minikube (if not using Docker Desktop Kubernetes)

```bash
minikube start
```

### 3. Enable Metrics Server (for HPA functionality)

```bash
minikube addons enable metrics-server
```

### 4. Build Docker Images

Configure Docker to use Minikube's container registry:
```bash
eval $(minikube docker-env)
```

Build the frontend and backend images:
```bash
# Build frontend image
docker build -f docker/frontend/Dockerfile -t todo-frontend:latest .

# Build backend image
docker build -f docker/backend/Dockerfile -t todo-backend:latest .
```

### 5. Create Kubernetes Secrets

Create the namespace and secrets for sensitive data:
```bash
kubectl create namespace todo-chatbot

kubectl create secret generic todo-app-secrets \
  --from-literal=database-url="postgresql://username:password@your-postgres-host:5432/database-name" \
  --from-literal=openai-api-key="your-openai-api-key" \
  --namespace todo-chatbot
```

### 6. Deploy with Helm

```bash
# Navigate to the helm directory
cd helm

# Install the chart
helm install todo-chatbot todo-chatbot/ \
  --set backend.env.MCP_SERVER_URL="https://your-mcp-server.com" \
  --set secrets.create=false \
  --namespace todo-chatbot
```

### 7. Verify the Deployment

Check if all pods are running:
```bash
kubectl get pods --namespace todo-chatbot
```

Check services:
```bash
kubectl get svc --namespace todo-chatbot
```

Check deployments:
```bash
kubectl get deployments --namespace todo-chatbot
```

### 8. Access the Application

Get the Minikube service URL:
```bash
minikube service frontend-service --namespace todo-chatbot --url
```

Or open it directly in a browser:
```bash
minikube service frontend-service --namespace todo-chatbot
```

### 9. Test the Application

1. Access the application via the URL provided by Minikube
2. Register a new user or sign in if you have an account
3. Try the AI chatbot functionality by typing commands like:
   - "Add a task: Buy groceries"
   - "List my tasks"
   - "Complete task 1"
   - "Update task 1 to 'Buy organic groceries'"

## Validation Steps

### Check Health Endpoints

Verify backend health:
```bash
# Get the backend service IP
BACKEND_IP=$(kubectl get svc backend-service --namespace todo-chatbot -o jsonpath='{.spec.clusterIP}')

# Test health endpoint (from within the cluster)
kubectl run test-health --image=curlimages/curl -it --rm --restart=Never --namespace todo-chatbot -- \
  curl -v http://backend-service:8000/health
```

### Verify Database Connection

Check backend logs for database connection success:
```bash
kubectl logs deployment/backend-deployment --namespace todo-chatbot | grep -i "database\|connection\|success"
```

### Test Scaling

Scale the frontend and backend to verify HPA readiness:
```bash
# Scale frontend to 2 replicas
kubectl scale deployment frontend-deployment --replicas=2 --namespace todo-chatbot

# Scale backend to 2 replicas
kubectl scale deployment backend-deployment --replicas=2 --namespace todo-chatbot

# Verify new pods are running
kubectl get pods --namespace todo-chatbot
```

## Configuration Options

### Enable Horizontal Pod Autoscaling

```bash
helm upgrade todo-chatbot todo-chatbot/ \
  --set frontend.autoscaling.enabled=true \
  --set frontend.autoscaling.minReplicas=2 \
  --set frontend.autoscaling.maxReplicas=5 \
  --set backend.autoscaling.enabled=true \
  --set backend.autoscaling.minReplicas=1 \
  --set backend.autoscaling.maxReplicas=3 \
  --namespace todo-chatbot
```

### Custom Resource Requirements

```bash
helm upgrade todo-chatbot todo-chatbot/ \
  --set backend.resources.requests.cpu=300m \
  --set backend.resources.requests.memory=512Mi \
  --set backend.resources.limits.cpu=1000m \
  --set backend.resources.limits.memory=1Gi \
  --namespace todo-chatbot
```

## Troubleshooting Quick Fixes

### Pods Not Starting

If pods are stuck in `Pending` state:
```bash
kubectl describe pods --namespace todo-chatbot
```

If pods are in `CrashLoopBackOff` state:
```bash
kubectl logs deployment/backend-deployment --namespace todo-chatbot
```

### Service Not Accessible

Check if services are properly created:
```bash
kubectl describe svc frontend-service --namespace todo-chatbot
kubectl describe svc backend-service --namespace todo-chatbot
```

### Database Connection Issues

Verify secrets are correctly set:
```bash
kubectl describe secret todo-app-secrets --namespace todo-chatbot
```

## Next Steps

After successful deployment, consider:

1. **Production Setup**: Configure external secret management
2. **Monitoring**: Set up Prometheus and Grafana for monitoring
3. **Logging**: Implement centralized logging solution
4. **Ingress**: Configure ingress controller for external access
5. **Backup**: Set up database backup procedures

## Clean Up

To remove the deployment:
```bash
# Uninstall Helm release
helm uninstall todo-chatbot --namespace todo-chatbot

# Delete namespace (optional)
kubectl delete namespace todo-chatbot

# Stop Minikube (if used)
minikube stop
```

## Summary

You have successfully deployed the Todo AI Chatbot on Kubernetes! The application is now running in a containerized, scalable, and resilient environment with:
- Separate frontend and backend services
- Proper health checks and readiness probes
- Configurable resource requirements
- Horizontal pod autoscaling capability
- Secure secret management
- AI-assisted operations readiness