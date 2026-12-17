# GitOps CI/CD Platform

Personal delivery automation lab for Java services on AWS EKS. Target: GitHub Actions, container image build, ECR, Helm, Argo CD, health checks and rollback.

Initial scope: Kubernetes deployment and service manifests. Local validation and cloud deployment are pending. No AWS resources have been provisioned.

## Verification Helm chart
Run helm lint charts/verification and helm template verification charts/verification. This renders two deployments and ClusterIP services. The API expects an existing Kubernetes Secret with DB_USER, POSTGRES_PASSWORD and JWT_SECRET; no secrets are committed. The web image expects the API service to be named api in the same namespace. Override both image references with authorized ECR image tags, supply a reachable PostgreSQL JDBC URL, and configure Kafka before enabling events. The default local image references and database hostname are placeholders for a test environment, not a complete runnable cluster. No Helm install or AWS deployment is performed by CI. TLS ingress, network policies, managed identity and Argo CD reconciliation remain future work.
