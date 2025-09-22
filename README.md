# GitOps Microservices Platform on AWS EKS

A professional project demonstrating a GitOps-based microservices platform on AWS EKS using Terraform, Helm, and ArgoCD.

## Planned features
- Terraform infra (VPC, EKS, ECR, RDS, Secrets Manager)
- Two microservices (user-service, order-service) with Docker
- Helm charts & ArgoCD GitOps for dev/stage/prod
- CI/CD with GitHub Actions
- Observability: Prometheus, Grafana, FluentBit → CloudWatch

## Repo layout
- infra/terraform
- services/
- helm-charts/
- gitops/
- ci/
- docs/

