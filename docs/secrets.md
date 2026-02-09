# Secrets Management for Todo AI Chatbot

## Overview

The Todo AI Chatbot uses Kubernetes secrets to securely manage sensitive information such as database credentials, API keys, and tokens. This document outlines the procedures for managing these secrets.

## Types of Secrets

The application requires the following secrets:

1. **Database URL**: Connection string for the Neon PostgreSQL database
2. **OpenAI API Key**: API key for accessing OpenAI services
3. **MCP Server Token**: Token for MCP server authentication

## Secret Management Approaches

### Approach 1: External Secret Creation (Recommended for Production)

Create secrets outside of the Helm release:

```bash
kubectl create secret generic todo-app-secrets \
  --from-literal=database-url="postgresql://user:password@host:port/dbname" \
  --from-literal=openai-api-key="sk-your-openai-api-key" \
  --from-literal=mcp-server-token="your-mcp-server-token" \
  --namespace todo-chatbot
```

Then deploy with secrets creation disabled:

```bash
helm install todo-chatbot helm/todo-chatbot/ \
  --set secrets.create=false
```

### Approach 2: Helm-Managed Secrets (Development Only)

For development environments, you can include secrets in the Helm values:

```bash
helm install todo-chatbot helm/todo-chatbot/ \
  --set secrets.create=true \
  --set secrets.databaseUrl="postgresql://..." \
  --set secrets.openaiApiKey="sk-..." \
  --set secrets.mcpServerToken="..."
```

**Warning**: This approach should only be used for development as secrets may be visible in Helm release information.

## Best Practices

### 1. Never Hardcode Secrets

Never commit secrets to version control. Use one of the approaches above instead.

### 2. Use Different Secrets for Different Environments

Use different database connections and API keys for development, staging, and production environments.

### 3. Regular Rotation

Rotate secrets regularly, especially in production environments:

```bash
# Update existing secret
kubectl create secret generic todo-app-secrets \
  --from-literal=database-url="new-connection-string" \
  --from-literal=openai-api-key="new-api-key" \
  --from-literal=mcp-server-token="new-token" \
  --namespace todo-chatbot \
  --dry-run=client -o yaml | kubectl apply -f -
```

### 4. Least Privilege Access

Ensure that database credentials and API keys have minimal required permissions.

## Managing Secrets in CI/CD

### Using Environment Variables in Pipeline

```yaml
# Example for GitHub Actions
- name: Create secrets
  run: |
    kubectl create secret generic todo-app-secrets \
      --from-literal=database-url="${{ secrets.DATABASE_URL }}" \
      --from-literal=openai-api-key="${{ secrets.OPENAI_API_KEY }}" \
      --from-literal=mcp-server-token="${{ secrets.MCP_SERVER_TOKEN }}" \
      --namespace todo-chatbot \
      --dry-run=client -o yaml | kubectl apply -f -
```

### Using External Secret Stores

For enhanced security, consider using external secret stores like:

- HashiCorp Vault
- AWS Secrets Manager
- Azure Key Vault
- Google Secret Manager

With tools like External Secrets Operator to sync them to Kubernetes.

## Verifying Secrets

### Check Secret Existence

```bash
# List secrets in the namespace
kubectl get secrets --namespace todo-chatbot

# Describe the specific secret
kubectl describe secret todo-app-secrets --namespace todo-chatbot
```

### Verify Secret Content (Decode)

```bash
# Decode database URL
kubectl get secret todo-app-secrets --namespace todo-chatbot -o jsonpath='{.data.database-url}' | base64 -d

# Decode OpenAI API key
kubectl get secret todo-app-secrets --namespace todo-chatbot -o jsonpath='{.data.openai-api-key}' | base64 -d
```

## Troubleshooting

### Common Issues

1. **Pods failing to start**: Check if secrets exist and have the correct keys:
   ```bash
   kubectl describe pods --namespace todo-chatbot
   ```

2. **Connection errors**: Verify that secret values are correctly formatted and accessible.

3. **Permission errors**: Ensure that the service account has permission to access the secrets.

### Debugging Steps

1. Check if the secret exists:
   ```bash
   kubectl get secret todo-app-secrets --namespace todo-chatbot
   ```

2. Verify the secret contains the expected keys:
   ```bash
   kubectl get secret todo-app-secrets --namespace todo-chatbot -o yaml
   ```

3. Check pod logs for secret-related errors:
   ```bash
   kubectl logs deployment/backend-deployment --namespace todo-chatbot
   ```

## Security Considerations

1. **Network Security**: Ensure database connections use SSL/TLS encryption
2. **RBAC**: Limit which service accounts can access secrets
3. **Audit Logging**: Enable audit logging to track secret access
4. **Image Security**: Scan container images for secrets accidentally baked in
5. **Backup Security**: Ensure backups of secrets are encrypted and properly secured