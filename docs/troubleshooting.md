# Troubleshooting Guide for Todo AI Chatbot

## Common Issues and Solutions

### 1. Pods Failing to Start

#### Issue: Pod stuck in `Pending` state
**Symptoms:** Pod shows status `Pending` for extended periods
**Possible Causes:**
- Insufficient cluster resources
- Node selector/toleration mismatch
- Persistent volume binding issues

**Solutions:**
```bash
# Check pod status and events
kubectl describe pod <pod-name> --namespace todo-chatbot

# Check available resources
kubectl top nodes
kubectl get nodes --show-labels

# Verify node selectors and tolerations
kubectl get nodes -l <label-key>=<label-value>
```

#### Issue: Pod in `CrashLoopBackOff` state
**Symptoms:** Pod repeatedly crashes and restarts
**Possible Causes:**
- Application startup errors
- Missing environment variables
- Database connection failures
- Incorrect configuration

**Solutions:**
```bash
# Check pod logs
kubectl logs <pod-name> --namespace todo-chatbot
kubectl logs <pod-name> --namespace todo-chatbot --previous  # Previous instance logs

# Check container events
kubectl describe pod <pod-name> --namespace todo-chatbot

# Verify environment variables
kubectl exec <pod-name> --namespace todo-chatbot -- env
```

### 2. Service Connectivity Issues

#### Issue: Cannot access frontend via Minikube
**Symptoms:** Frontend service not accessible via Minikube URL
**Possible Causes:**
- Service not properly exposed
- Ingress configuration issues
- Port conflicts

**Solutions:**
```bash
# Check service status
kubectl get svc --namespace todo-chatbot

# Get service URL
minikube service frontend-service --namespace todo-chatbot --url

# Check service endpoints
kubectl get endpoints frontend-service --namespace todo-chatbot

# Verify ingress if enabled
kubectl get ingress --namespace todo-chatbot
```

#### Issue: Backend not connecting to database
**Symptoms:** Database connection errors in backend logs
**Possible Causes:**
- Incorrect database URL
- Network connectivity issues
- Firewall restrictions

**Solutions:**
```bash
# Check backend logs
kubectl logs deployment/backend-deployment --namespace todo-chatbot

# Verify secret content
kubectl get secret todo-app-secrets --namespace todo-chatbot -o yaml

# Test database connectivity from a pod
kubectl run debug --image=curlimages/curl -it --rm --restart=Never --namespace todo-chatbot -- \
  sh -c "curl -v telnet://<db-host>:<db-port>"
```

### 3. Scaling Issues

#### Issue: Horizontal Pod Autoscaler not working
**Symptoms:** HPA doesn't scale pods despite high utilization
**Possible Causes:**
- Metrics server not running
- Resource requests not set on pods
- HPA configuration issues

**Solutions:**
```bash
# Check if metrics server is running
kubectl top nodes

# Verify resource requests are set
kubectl describe deployment backend-deployment --namespace todo-chatbot

# Check HPA status
kubectl get hpa --namespace todo-chatbot
kubectl describe hpa backend-hpa --namespace todo-chatbot

# Enable metrics server if not running
minikube addons enable metrics-server
```

### 4. Configuration Issues

#### Issue: Configuration not taking effect
**Symptoms:** Changed values in values.yaml not reflected in deployment
**Possible Causes:**
- Helm release not upgraded
- Immutable fields in deployments
- Incorrect value paths

**Solutions:**
```bash
# Verify current values
helm get values todo-chatbot

# Check if deployment needs recreation
kubectl rollout status deployment/backend-deployment --namespace todo-chatbot

# Upgrade Helm release
helm upgrade todo-chatbot helm/todo-chatbot/ -f my-values.yaml

# Force recreate deployment if needed
kubectl rollout restart deployment/backend-deployment --namespace todo-chatbot
```

## Diagnostic Commands

### Basic Health Checks

```bash
# Check all resources in namespace
kubectl get all --namespace todo-chatbot

# Check pod status with reasons
kubectl get pods --namespace todo-chatbot -o wide

# Check events in namespace
kubectl get events --namespace todo-chatbot --sort-by='.lastTimestamp'
```

### Detailed Inspection

```bash
# Describe all deployments
kubectl describe deployments --namespace todo-chatbot

# Check service configurations
kubectl describe svc --namespace todo-chatbot

# View all configurations and secrets
kubectl get configmaps,secrets --namespace todo-chatbot

# Check resource utilization
kubectl top pods --namespace todo-chatbot
```

### Networking Diagnostics

```bash
# Test service connectivity from within cluster
kubectl run test --image=nicolaka/netshoot -it --rm --restart=Never --namespace todo-chatbot -- \
  curl -v backend-service:8000/health

# Check network policies (if any)
kubectl get networkpolicy --namespace todo-chatbot

# Verify DNS resolution
kubectl run test --image=busybox -it --rm --restart=Never --namespace todo-chatbot -- \
  nslookup backend-service.todo-chatbot.svc.cluster.local
```

## Performance Issues

### High Resource Usage

```bash
# Check resource usage
kubectl top pods --namespace todo-chatbot
kubectl top nodes

# Get resource quotas (if any)
kubectl get quota --namespace todo-chatbot

# Check deployment resource configurations
kubectl describe deployment backend-deployment --namespace todo-chatbot
kubectl describe deployment frontend-deployment --namespace todo-chatbot
```

### Slow Response Times

```bash
# Check application logs for slow queries
kubectl logs deployment/backend-deployment --namespace todo-chatbot | grep -i "slow\|error\|warn"

# Check for GC pressure
kubectl top pods --containers --namespace todo-chatbot

# Monitor application metrics (if available)
kubectl port-forward deployment/backend-deployment 8000:8000 --namespace todo-chatbot &
curl localhost:8000/metrics
```

## Database Connection Issues

### Common Database Problems

```bash
# Check database connectivity from backend
kubectl exec deployment/backend-deployment --namespace todo-chatbot -- \
  python -c "import psycopg2; conn = psycopg2.connect('YOUR_DB_URL'); print('Connected successfully')"

# Test external connectivity
kubectl run pg-test --image=postgres:13 -it --rm --restart=Never --namespace todo-chatbot -- \
  psql -h <db-host> -U <db-user> -d <db-name> -c "SELECT 1;"

# Verify environment variables in backend
kubectl exec deployment/backend-deployment --namespace todo-chatbot -- env | grep DATABASE
```

## Secrets and Security Issues

### Secret Problems

```bash
# Verify secret existence and content
kubectl get secrets --namespace todo-chatbot
kubectl describe secret todo-app-secrets --namespace todo-chatbot

# Check if pods can access secrets
kubectl exec deployment/backend-deployment --namespace todo-chatbot -- ls /var/run/secrets/kubernetes.io/serviceaccount/

# Verify mounted secrets (if mounted as volumes)
kubectl exec deployment/backend-deployment --namespace todo-chatbot -- ls /etc/secrets/
```

## Cleanup and Reset Procedures

### Rolling Back Changes

```bash
# Check Helm release history
helm history todo-chatbot

# Rollback to previous version
helm rollback todo-chatbot

# Check rollout status
kubectl rollout status deployment/backend-deployment --namespace todo-chatbot
kubectl rollout status deployment/frontend-deployment --namespace todo-chatbot
```

### Complete Reset

```bash
# Uninstall Helm release
helm uninstall todo-chatbot

# Clean up namespace (if created by Helm)
kubectl delete namespace todo-chatbot

# Remove any orphaned resources
kubectl delete pvc --namespace todo-chatbot --all
kubectl delete secrets --namespace todo-chatbot --selector app=todo-chatbot
```

## Debugging Tips

### 1. Use Labels for Filtering
```bash
# Find resources by app label
kubectl get all --selector app=backend --namespace todo-chatbot
```

### 2. Check Resource Age
```bash
# See when resources were created
kubectl get pods --namespace todo-chatbot --sort-by=.metadata.creationTimestamp
```

### 3. Monitor Continuously
```bash
# Watch pod changes
kubectl get pods --watch --namespace todo-chatbot

# Monitor logs continuously
kubectl logs deployment/backend-deployment --namespace todo-chatbot --follow
```

### 4. Enable Verbose Logging
If your application supports it, temporarily increase log verbosity for debugging:

```bash
# Update environment variable for debug logging
kubectl patch deployment backend-deployment --namespace todo-chatbot -p '{"spec":{"template":{"spec":{"containers":[{"name":"backend","env":[{"name":"LOG_LEVEL","value":"DEBUG"}]}]}}}}'
```

## When to Seek Help

Contact your DevOps team or AI assistant when encountering:
- Persistent issues after trying troubleshooting steps
- Infrastructure-related problems outside application scope
- Security-related concerns
- Performance issues requiring infrastructure changes