# Data Model: Local Kubernetes Deployment for Todo AI Chatbot

## Kubernetes Resources

### Namespace
- **Name**: `todo-chatbot`
- **Purpose**: Isolate the application resources in the cluster
- **Configuration**: Resource quotas, network policies

### Frontend Deployment
- **Name**: `frontend`
- **Replicas**: Configurable via Helm values (default: 1)
- **Container**: `todo-frontend` (Docker image)
- **Ports**: 3000 (internal)
- **Environment Variables**:
  - `REACT_APP_API_URL`: Backend service URL
- **Resource Limits**: Configurable via Helm values
- **Liveness Probe**: HTTP GET on `/health`
- **Readiness Probe**: HTTP GET on `/ready`

### Frontend Service
- **Name**: `frontend-service`
- **Type**: ClusterIP
- **Port**: 80
- **Target Port**: 3000
- **Selector**: Matches frontend deployment

### Backend Deployment
- **Name**: `backend`
- **Replicas**: Configurable via Helm values (default: 1)
- **Container**: `todo-backend` (Docker image)
- **Ports**: 8000 (internal)
- **Environment Variables**:
  - `DATABASE_URL`: Connection string for Neon Postgres
  - `OPENAI_API_KEY`: API key for OpenAI integration
  - `MCP_SERVER_URL`: URL for MCP server
- **Resource Limits**: Configurable via Helm values
- **Liveness Probe**: HTTP GET on `/health`
- **Readiness Probe**: HTTP GET on `/ready`

### Backend Service
- **Name**: `backend-service`
- **Type**: ClusterIP
- **Port**: 80
- **Target Port**: 8000
- **Selector**: Matches backend deployment

### Secret
- **Name**: `todo-app-secrets`
- **Data**:
  - `database-url`: Base64 encoded database connection string
  - `openai-api-key`: Base64 encoded OpenAI API key
  - `mcp-server-token`: Base64 encoded MCP server token

### ConfigMap
- **Name**: `todo-app-config`
- **Data**:
  - `app-config.json`: Application configuration
  - `cors-origins`: Allowed origins for CORS

### Ingress (Optional)
- **Name**: `todo-chatbot-ingress`
- **Rules**: Route traffic to frontend service
- **TLS**: Optional SSL termination

## Helm Values Structure

### Global Configuration
- `global.image.registry`: Image registry URL
- `global.image.tag`: Default image tag
- `global.storageClass`: Storage class for PVs

### Frontend Configuration
- `frontend.replicaCount`: Number of frontend replicas
- `frontend.image.repository`: Frontend image repository
- `frontend.image.tag`: Frontend image tag
- `frontend.service.port`: Frontend service port
- `frontend.resources`: Resource requests and limits
- `frontend.nodeSelector`: Node selection constraints

### Backend Configuration
- `backend.replicaCount`: Number of backend replicas
- `backend.image.repository`: Backend image repository
- `backend.image.tag`: Backend image tag
- `backend.service.port`: Backend service port
- `backend.resources`: Resource requests and limits
- `backend.nodeSelector`: Node selection constraints

### Database Configuration
- `database.host`: Database host (external)
- `database.port`: Database port
- `database.name`: Database name
- `database.sslRequired`: Whether SSL is required