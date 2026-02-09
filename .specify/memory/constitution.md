<!--
Sync Impact Report:
Version change: 1.1.0 -> 2.0.0
List of modified principles:
- Container-First Design (new principle for containerized deployments)
- Declarative Infrastructure (new principle for Kubernetes manifests)
- AI-Assisted DevOps (new principle for AI tools)
- Reliability (new principle for Kubernetes reliability)
- Scalability (new principle for horizontal scaling)
- Security (new principle for Kubernetes secrets)
- Observability (new principle for logging/accessibility)

Removed sections:
- Spec-Driven Development (Phase III principle)
- Code Quality & Architecture (Phase III principle)
- API Correctness & Consistency (Phase III principle)
- Authentication & Security (Phase III principle)
- Data Integrity & Persistence (Phase III principle)
- User Experience Consistency (Phase III principle)
- AI Decision-Making Principle (Phase III principle)
- MCP Tool Determinism Principle (Phase III principle)
- Conversation State Recovery Principle (Phase III principle)
- Performance & Scalability (Phase III principle)
- Error Handling & Reliability (Phase III principle)

Added sections: All new Phase IV Kubernetes principles
Templates requiring updates:
- .specify/templates/plan-template.md ✅ updated
- .specify/templates/spec-template.md ✅ updated
- .specify/templates/tasks-template.md ✅ updated
Follow-up TODOs: None
-->
# Todo AI Chatbot (Phase IV) Constitution

## Core Principles

### Container-First Design
All services must run in containers. Images must be reproducible and environment-agnostic. No local-only dependencies inside containers. Container images must be built with multi-stage builds to minimize attack surface and ensure consistent environments across development, testing, and production.

### Declarative Infrastructure
Kubernetes and Helm configs are the source of truth. No manual cluster tweaking outside manifests. All infrastructure changes must be tracked through GitOps workflows with proper version control and peer review. Infrastructure as Code must be idempotent and reproducible across different Kubernetes clusters.

### AI-Assisted DevOps
Prefer Gordon, kubectl-ai, and kagent for generation and operations. Human edits refine, not replace, AI-generated configs. AI tools must be used for generating Kubernetes manifests, troubleshooting deployments, and managing cluster resources. Manual interventions should be documented and minimized in favor of automated solutions.

### Reliability
Deployments must include health probes (liveness and readiness). Pods must recover automatically from failures through Kubernetes self-healing mechanisms. Applications must implement graceful shutdown and startup sequences. Service availability must be maintained through rolling updates and proper pod disruption budgets.

### Scalability
Support horizontal scaling via replicas based on CPU/memory metrics or custom metrics. Resource requests/limits must be defined for all containers to ensure proper scheduling and prevent resource contention. Applications must be designed to handle scale-out scenarios without shared mutable state.

### Security
Secrets stored as Kubernetes secrets. No credentials in images or manifests. RBAC policies must be implemented with least-privilege access. Network policies should restrict traffic between pods. Container images must be scanned for vulnerabilities before deployment. Pod security standards must be enforced.

### Observability
Logs must be accessible via kubectl and integrated with centralized logging solutions. Deployment status must be verifiable through Kubernetes native tools. Metrics must be exposed for monitoring and alerting. Applications must emit structured logs with appropriate correlation IDs for tracing requests across microservices.

## Governance
Deployment Consistency: All deployments must follow the same Kubernetes manifest patterns and Helm charts. No ad-hoc configurations are allowed outside the established infrastructure as code pipeline. Reviewability & Auditability: Each deployment change must be traceable through Git commits to Kubernetes manifests. Deployments must be easily reversible through versioned Helm releases and proper rollback procedures.

**Version**: 2.0.0 | **Ratified**: 2026-01-23 | **Last Amended**: 2026-02-04