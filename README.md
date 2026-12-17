# GitOps CI/CD Platform

Personal delivery automation lab for Java services on AWS EKS. Target: GitHub Actions, container image build, ECR, Helm, Argo CD, health checks and rollback.

Implemented scope: Helm deployments and services, Argo CD application/project and optional External Secrets configuration. [CI build #9](https://github.com/Jreddysdev/gitops-cicd-platform/actions/runs/49994956793) passed default chart validation. Live cluster reconciliation and cloud deployment remain untested. No AWS resources have been provisioned.

## Delivery design

`GitHub Actions → ECR (optional authorized publication) → Helm values → Argo CD manual sync → EKS (planned)`

Companion repositories: [application](https://github.com/Jreddysdev/credit-verification-platform) and [Terraform](https://github.com/Jreddysdev/terraform-cloud-platform).

## Verification Helm chart
Run helm lint charts/verification and helm template verification charts/verification. This renders two deployments and ClusterIP services. The API expects an existing Kubernetes Secret with DB_USER, POSTGRES_PASSWORD and JWT_SECRET; no secrets are committed. The web image expects the API service to be named api in the same namespace. Override both image references with authorized ECR image tags, supply a reachable PostgreSQL JDBC URL, and configure Kafka before enabling events. The default local image references and database hostname are placeholders for a test environment, not a complete runnable cluster. No Helm install or AWS deployment is performed by CI. TLS ingress, network policies, managed identity and Argo CD reconciliation remain future work.

## GitOps and AWS secret synchronization
Argo CD AppProject restricts source repository and destination namespace. Application uses manual sync only; review real image digests, database URL and runtime configuration before syncing. Precreate the verification namespace and install Argo CD and compatible External Secrets CRDs/controller under separately approved deployment procedures. The dedicated controller values in external-secrets/controller-values.yaml are intended for the external-secrets namespace and service account verification-secret-reader, matching the Terraform Pod Identity association. Enable externalSecrets.enabled only after confirming controller scope/class and secret store readiness. The remote JSON secret portfolio/verification/runtime must contain DB_USER, POSTGRES_PASSWORD and JWT_SECRET. Environment-variable consumers require a pod restart after secret rotation. No controller or cluster has been installed. Default image and database values remain local placeholders.
