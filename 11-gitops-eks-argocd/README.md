# Project 11 — End-to-End GitOps on AWS EKS (vProfile)

## What This Project Does
This is a complete end-to-end **CI/CD and GitOps** project that deploys the multi-tier **vProfile** Java web application onto **AWS EKS**. Instead of running manual deployments or keeping everything inside one repository, the project is split across three separate GitHub repositories so infrastructure, application code, and deployment manifests are managed independently:

* **Infrastructure (`Infra-vprofile`):** [https://github.com/moaz007/Infra-vprofile](https://github.com/moaz007/Infra-vprofile) — Terraform code for AWS networking, EKS, S3 remote state, EBS CSI Driver (IRSA/OIDC), plus GitHub Actions workflows for PR plan, gated apply, and drift detection.
* **Application & CI (`app-vprofile`):** [https://github.com/moaz007/app-vprofile](https://github.com/moaz007/app-vprofile) — Java 21 / Spring MVC source code, multistage Dockerfile, and the GitHub Actions CI/CD pipeline (`.github/workflows/ci.yml`).
* **Helm Chart & ArgoCD (`helm-vprofile`):** [https://github.com/moaz007/helm-vprofile](https://github.com/moaz007/helm-vprofile) — Helm chart under `helm/vprofile/` (`values.yaml`) and the ArgoCD `AppProject` and `Application` manifests.

**End-to-End Automation:** As soon as a pull request is merged to `main` in `app-vprofile`, the pipeline automatically builds a new Docker image, pushes it to **Amazon ECR**, and updates the image tag in `helm-vprofile`. **ArgoCD** continuously watches `helm-vprofile` as the single source of truth (**GitOps**), detects the new tag, and automatically deploys the updated application into the EKS cluster—no manual `kubectl apply` or `helm upgrade` needed.

> **Want the full step-by-step build, credentials, commands, and teardown guide?** See (RUNBOOK.md).

---

## How the Whole Project Connects (Architecture Flowchart)

```text
[ 1. app-vprofile (GitHub) ]
  - PR to main    -> Maven build, unit tests, Checkstyle, SonarQube Quality Gate
  - Merge to main -> Multistage Docker build -> Push to Amazon ECR (vprofileappimg)
                  -> yq updates app.image & app.tag in helm-vprofile
                                │
                                ▼
[ 2. helm-vprofile (GitHub) ]
  - Stores Helm chart (helm/vprofile/values.yaml) & ArgoCD manifests
                                │
                                ▼  (ArgoCD watches main & auto-syncs)
┌────────────────────────────────────────────────────────────────┐
│  3. AWS EKS Cluster (vprofile-eks-cluster, us-east-1)          │
│     Managed by Terraform & CI/CD from Infra-vprofile           │
│                                                                │
│  [ ArgoCD ] (https://argocd.moazkube.site, ALB + ACM TLS)      │
│  [ AWS Load Balancer Controller ]  [ cert-manager ]            │
│  [ EBS CSI Driver (OIDC / IRSA) ]                              │
│                                                                │
│  Namespace: vprofile                                           │
│  - vproapp (Tomcat / Java) -> vprodb (MySQL)                   │
│                            -> vprocache01 (Memcached)          │
│                            -> vpromq01 (RabbitMQ)              │
└────────────────────────────────────────────────────────────────┘
```

---

## Applications, Services & Docker Images Used

### vProfile Application Stack (Running in EKS)
* **Application Tier (`vproapp`):** Java 21 / Spring MVC app packaged in Tomcat using a multistage Dockerfile (`Docker-files/app/multistage/Dockerfile`), built and pushed to Amazon ECR (`vprofileappimg` in `us-east-1`) with the 7-character Git commit SHA and `latest` tags.
* **Database Tier (`vprodb`):** MySQL 8 database service (`moaz007/vprofiledb:latest`, port `3306`) backed by persistent AWS EBS storage.
* **Cache Tier (`vprocache01`):** Memcached (`memcached:latest`, port `11211`) for session and object caching.
* **Message Broker Tier (`vpromq01`):** RabbitMQ (`rabbitmq:latest`, port `5672`) for internal message queuing.

### Infrastructure & GitOps Services
* **Terraform (`Infra-vprofile`):** Provisions the VPC (`10.0.0.0/16`, public subnets across 2 AZs), IAM roles, `vprofile-eks-cluster`, `t3.large` node group (`min=1, max=2, desired=1`), S3 remote state (`gitops-terraform-moaz`), and EBS CSI Driver IRSA/OIDC. Also runs GitHub Actions workflows for PR plan (`terraform-pr-plan.yml`), manual-approval apply (`terraform-apply.yml` via `prod-eks`), and drift checks (`terraform-drift-check.yml`).
* **CI & Code Quality (`app-vprofile`):** GitHub Actions runs Maven, Checkstyle, and a self-hosted SonarQube server on PRs to `main`, then builds/pushes to ECR and updates `helm/vprofile/values.yaml` with `yq` on merges to `main`.
* **ArgoCD (`helm-vprofile`):** Installed in the `argocd` namespace (Helm chart `v9.5.2`) and exposed over HTTPS at `argocd.moazkube.site` using an ACM wildcard certificate and GoDaddy `CNAME`. Watches `helm/vprofile` on `main` and reconciles the `vprofile` namespace with `prune: true` and `selfHeal: true`.
* **Cluster Add-Ons:** `cert-manager` (`v1.16.1`), **AWS Load Balancer Controller** (provisions real AWS ALBs from Kubernetes Ingress), and **EBS CSI Driver** (`aws-ebs-csi-driver` with `AmazonEKS_EBS_CSI_DriverRole`).

---

## Biggest Problems I Solved
* **GitHub Actions IAM / S3 `403` errors:** Resolved missing permissions on the `github-actions` principal across S3 remote state, VPC attributes, IAM roles, EKS cluster, and add-on reads.
* **Terraform lockfile mismatch:** Updated `.terraform.lock.hcl` with `linux_amd64` provider hashes so Ubuntu GitHub Actions runners worked with cached plugins.
* **`terraform destroy` stuck (`DependencyViolation`):** Deleted an orphaned ALB (`k8s-vprofile-vproingr-72d2b72209`) and waited for its two `in-use` ENIs to detach before finishing teardown cleanly.
* **Helm path alignment:** Verified both CI (`yq` update in `ci.yml`) and ArgoCD (`spec.source.path` in `vprofile-app.yaml`) pointed to `helm/vprofile`.
