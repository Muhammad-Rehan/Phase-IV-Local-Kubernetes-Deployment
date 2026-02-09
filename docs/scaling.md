# Scaling Guide for Todo AI Chatbot

## Horizontal Scaling

The Todo AI Chatbot is designed to scale horizontally based on demand. You can scale the application using several methods.

### Manual Scaling

To manually scale the number of pods:

```bash
# Scale frontend deployment
kubectl scale deployment frontend-deployment --replicas=3 --namespace todo-chatbot

# Scale backend deployment
kubectl scale deployment backend-deployment --replicas=2 --namespace todo-chatbot

# Check current replica counts
kubectl get deployments --namespace todo-chatbot
```

### Using Helm Values

You can also set the replica count during Helm installation or upgrade:

```bash
# Upgrade with new replica counts
helm upgrade todo-chatbot helm/todo-chatbot/ \
  --set frontend.replicaCount=3 \
  --set backend.replicaCount=2
```

### Automatic Scaling with Horizontal Pod Autoscaler (HPA)

The Helm chart includes support for Horizontal Pod Autoscaler. To enable it:

```bash
# Enable autoscaling via Helm values
helm upgrade todo-chatbot helm/todo-chatbot/ \
  --set frontend.autoscaling.enabled=true \
  --set frontend.autoscaling.minReplicas=2 \
  --set frontend.autoscaling.maxReplicas=5 \
  --set backend.autoscaling.enabled=true \
  --set backend.autoscaling.minReplicas=1 \
  --set backend.autoscaling.maxReplicas=3
```

## Resource Configuration

### CPU and Memory Limits

The application comes with default resource requests and limits:

- **Frontend**:
  - Request: 100m CPU, 128Mi memory
  - Limit: 500m CPU, 512Mi memory

- **Backend**:
  - Request: 200m CPU, 256Mi memory
  - Limit: 1000m CPU, 1Gi memory

You can adjust these in your values file or via Helm parameters:

```bash
helm upgrade todo-chatbot helm/todo-chatbot/ \
  --set backend.resources.requests.cpu=300m \
  --set backend.resources.limits.memory=2Gi
```

## Monitoring Scaling Events

To monitor scaling activities:

```bash
# Watch pods during scaling
kubectl get pods --watch --namespace todo-chatbot

# Get HPA status
kubectl get hpa --namespace todo-chatbot

# Describe HPA for detailed information
kubectl describe hpa frontend-hpa --namespace todo-chatbot
kubectl describe hpa backend-hpa --namespace todo-chatbot

# Monitor resource usage
kubectl top pods --namespace todo-chatbot
```

## Best Practices

1. **Right-sizing**: Start with conservative resource requests and adjust based on actual usage patterns.

2. **Autoscaling**: Use HPA for production deployments to automatically respond to load changes.

3. **Monitoring**: Implement monitoring to understand scaling patterns and optimize resource allocation.

4. **Database Connection Pooling**: Ensure your database connection pool settings accommodate the maximum number of backend instances.

## Troubleshooting

### Scaling Doesn't Occur

- Check if metrics server is running: `kubectl top nodes`
- Verify HPA configuration: `kubectl describe hpa <hpa-name>`
- Check if resource requests are set on your deployments

### Scaling Stuck

- Verify there are enough resources in the cluster
- Check for node taints or node selectors that might prevent scheduling
- Review resource quotas in the namespace