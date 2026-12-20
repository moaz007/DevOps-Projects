# Step-by-Step Build Guide — End-to-End GitOps on AWS EKS (vProfile)

## The Game Plan (Build Order)
Before running anything, here is the exact order this project is built in and **why** each step comes where it does:
1. **Tools, Domain & GitHub Secrets:** Install the CLI tools and configure GitHub secrets/variables first so both your terminal and GitHub Actions can talk to AWS, SonarQube, and the Helm repo.
2. **EKS Cluster (`Infra-vprofile`):** Provision the VPC, public subnets, IAM roles, and `vprofile-eks-cluster` first so we have a running Kubernetes cluster.
3. **EBS CSI Driver (OIDC & IRSA):** Wire up the cluster's OIDC provider and `AmazonEKS_EBS_CSI_DriverRole` so Pods can dynamically provision persistent AWS EBS volumes without hardcoded keys.
4. **`cert-manager` & AWS Load Balancer Controller:** Install both controllers so Kubernetes Ingress objects can create real AWS Application Load Balancers (ALBs).
5. **ArgoCD & HTTPS Access:** Install ArgoCD via Helm, attach your ACM certificate to an ALB Ingress, and point `argocd.moazkube.site` to it via GoDaddy DNS.
6. **Connect `helm-vprofile` & Node ECR Access:** Register the Helm repo in ArgoCD, give the EKS worker nodes permission to pull images from ECR, and apply the `AppProject` + `Application` manifests.
7. **CI/CD Pipelines (`app-vprofile` & `Infra-vprofile`):** Verify the PR checks, SonarQube gate, ECR push + `yq` Helm update, `prod-eks` manual approval gate, and drift checks.
8. **Safe Teardown:** Delete any leftover ALB and wait for its ENIs to detach *before* running `terraform destroy`, so VPC deletion never hangs.

---

## Step 1: Prerequisites, Tools & GitHub Secrets

* **Local CLI tools:** `aws`, `terraform`, `kubectl`, `helm`, and `eksctl` (Windows via Chocolatey/Scoop, or macOS via Homebrew).
* **AWS & Domain:**
  * IAM user configured locally with `aws configure` (`us-east-1`).
  * Domain on GoDaddy (e.g., `moazkube.site`) and an AWS ACM public wildcard certificate (`*.moazkube.site`) in `us-east-1`.
* **GitHub Secrets & Variables in `app-vprofile`:**
  * **Secrets:** `SONAR_TOKEN`, `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `HELM_REPO_USER`, `GITOPS_PAT`, `SLACK_WEBHOOK`
  * **Variables:** `AWS_REGION`, `ECR_REPOSITORY`, `HELM_REPO_NAME`, `SONAR_HOST_URL`
  * *(Why `GITOPS_PAT` exists: GitHub Actions running in `app-vprofile` doesn't automatically have permission to push commits to a different repo, so `GITOPS_PAT` lets the pipeline update `helm-vprofile`.)*

---

## Step 2: Provision the EKS Cluster (`Infra-vprofile`)

* **Why we keep it minimal:** To keep lab costs low, the VPC (`10.0.0.0/16`) uses **only public subnets across 2 AZs**—no private subnets and no NAT Gateways.
* **What Terraform creates:**
  * `main.tf`, `variables.tf`, `outputs.tf`, and `backend.tf` (S3 backend `gitops-terraform-moaz` without DynamoDB locking).
  * Cluster: `vprofile-eks-cluster` in `us-east-1` with proper EKS subnet tags for Load Balancer discovery.
  * Node group: `1` `t3.large` instance (`min=1, max=2, desired=1`).
* Apply the Terraform configuration, then connect your local `kubectl` to the new cluster:

```bash
aws eks update-kubeconfig --name vprofile-eks-cluster --region us-east-1
kubectl get nodes
```

---

## Step 3: Add the EBS CSI Driver (OIDC & IRSA)

* **Why we do this:** Persistent storage in EKS needs the `aws-ebs-csi-driver` add-on. Using OIDC + IRSA lets the driver assume a scoped IAM role instead of giving broad permissions to the whole worker node.
* **In `Infra-vprofile` Terraform:**
  1. Associate an OIDC provider with `vprofile-eks-cluster`.
  2. Create IAM role `AmazonEKS_EBS_CSI_DriverRole` with an OIDC trust policy.
  3. Attach `arn:aws:iam::aws:policy/service-role/AmazonEBSCSIDriverPolicy`.
  4. Enable the `aws-ebs-csi-driver` add-on with that role ARN (**do not** create a Kubernetes ServiceAccount manually—the AWS add-on creates it).
* If adding this after the initial cluster apply, run `terraform init -upgrade` before applying.

---

## Step 4: Install `cert-manager` & AWS Load Balancer Controller

* **Why we do this:** Unlike NGINX Ingress, this setup uses the **AWS Load Balancer Controller** to spin up native AWS ALBs straight from Kubernetes Ingress rules.

### 1. Create the Controller IAM Policy & ServiceAccount
```bash
curl -O https://raw.githubusercontent.com/kubernetes-sigs/aws-load-balancer-controller/main/docs/install/iam_policy.json

aws iam create-policy \
  --policy-name AWSLoadBalancerControllerIAMPolicy \
  --policy-document file://iam_policy.json

eksctl create iamserviceaccount \
  --cluster vprofile-eks-cluster \
  --namespace kube-system \
  --name aws-load-balancer-controller \
  --attach-policy-arn arn:aws:iam::<YOUR_ACCOUNT_ID>:policy/AWSLoadBalancerControllerIAMPolicy \
  --approve \
  --region us-east-1
```

### 2. Install `cert-manager` (v1.16.1)
```bash
kubectl apply --validate=false \
  -f https://github.com/cert-manager/cert-manager/releases/download/v1.16.1/cert-manager.yaml

kubectl wait --for=condition=available --timeout=180s \
  deployment/cert-manager \
  deployment/cert-manager-cainjector \
  deployment/cert-manager-webhook \
  -n cert-manager
```

### 3. Install AWS Load Balancer Controller via Helm
```bash
helm repo add eks https://aws.github.io/eks-charts
helm repo update

helm upgrade --install aws-load-balancer-controller eks/aws-load-balancer-controller \
  -n kube-system \
  --set clusterName=vprofile-eks-cluster \
  --set region=us-east-1 \
  --set vpcId=<YOUR_VPC_ID> \
  --set serviceAccount.create=false \
  --set serviceAccount.name=aws-load-balancer-controller
```

Verify the controller pod and webhook endpoints are ready:
```bash
kubectl get pods -n kube-system -l app.kubernetes.io/name=aws-load-balancer-controller
kubectl get endpoints aws-load-balancer-webhook-service -n kube-system
```

---

## Step 5: Install ArgoCD & Expose It Over HTTPS

1. **Install ArgoCD via Helm (`v9.5.2`):**
```bash
helm repo add argo https://argoproj.github.io/argo-helm
helm repo update
helm upgrade argocd argo/argo-cd --version 9.5.2 --install --create-namespace -n argocd
kubectl rollout status deployment argocd-server -n argocd
```

2. **Get your ACM certificate ARN:**
```bash
aws acm list-certificates --region us-east-1 \
  --query "CertificateSummaryList[*].{Domain:DomainName, ARN:CertificateArn}" \
  --output table
```

3. **Apply `argocd-ingress.yaml`:**
   Configure it with `kubernetes.io/ingress.class: alb`, `scheme: internet-facing`, `target-type: ip`, `listen-ports: '[{"HTTP":80},{"HTTPS":443}]'`, `ssl-redirect: '443'`, `backend-protocol: HTTPS`, your ACM certificate ARN, and host `argocd.moazkube.site` forwarding to `argocd-server:443`.

4. **Point GoDaddy DNS to the ALB:**
   Run `kubectl get ingress argocd-ingress -n argocd -w`, copy the ALB DNS address, and add a `CNAME` record for `argocd` in GoDaddy.

5. **Grab the initial admin password (then reset it in the UI):**
```bash
kubectl -n argocd get secret argocd-initial-admin-secret \
  -o jsonpath="{.data.password}" | base64 -d
```

---

## Step 6: Connect `helm-vprofile` & Give Worker Nodes ECR Access

1. **Log in to ArgoCD CLI and add the Helm repo over SSH:**
```bash
argocd login argocd.moazkube.site --username admin
argocd repo add git@github.com:moaz007/helm-vprofile.git --ssh-private-key-path ~/.ssh/gitops_final
```

2. **Allow the EKS node group to pull images from ECR (`vprofileappimg`):**
```bash
aws iam attach-role-policy \
  --role-name vprofile-eks-cluster-eks-node-group-role \
  --policy-arn arn:aws:iam::aws:policy/AmazonEC2ContainerRegistryFullAccess
```

3. **Apply the ArgoCD `AppProject` and `Application` manifests:**
   * `argocd/projects/vprofile-project.yaml`: restricts source to `git@github.com:moaz007/helm-vprofile.git` and destination to the `vprofile` namespace.
   * `argocd/apps/vprofile-app.yaml`: watches `main` at `path: helm/vprofile` with `valueFiles: [values.yaml]`, `automated` (`prune: true`, `selfHeal: true`), `CreateNamespace=true`, and `ServerSideApply=true`.
   * *Important check:* Both `app-vprofile/.github/workflows/ci.yml` and ArgoCD must point to the exact same folder (`helm/vprofile`).

---

## Step 7: Day-to-Day CI/CD Flow

* **Application Changes (`app-vprofile/.github/workflows/ci.yml`):**
  * **Feature branch push:** no pipeline runs.
  * **PR to `main`:** `build-and-sonar` sets up JDK 21 (with Maven/Sonar caches), runs `mvn clean verify checkstyle:checkstyle -B`, executes the SonarQube scan against the self-hosted EC2 server, and blocks merge if the Quality Gate fails.
  * **Merge/push to `main`:** `docker-build-push` builds `Docker-files/app/multistage/Dockerfile` and pushes `<7-char-SHA>` + `latest` tags to ECR (`vprofileappimg`). Then `update-helm` clones `helm-vprofile`, uses `yq` to update `app.image` and `app.tag` in `helm/vprofile/values.yaml`, and pushes to `main`. ArgoCD sees the commit and syncs the `vprofile` namespace automatically.
* **Infrastructure Changes (`Infra-vprofile/.github/workflows/`):**
  * **PR to `main`:** `terraform-pr-plan.yml` runs validate & plan.
  * **Merge to `main`:** `terraform-apply.yml` waits at the `prod-eks` GitHub Environment gate until manually approved.
  * **Drift check:** `terraform-drift-check.yml` checks Terraform code vs. live EKS daily and via manual `workflow_dispatch`.

---

## Step 8: Safe Teardown (Avoid Leftover Bills & VPC Locks)

* **Why we delete the ALB first:** If an ALB created by the AWS Load Balancer Controller is still attached to the VPC, `terraform destroy` will hang on `DetachInternetGateway` and `DeleteSubnet` (`DependencyViolation`).

1. **Check for lingering ALBs and ENIs tied to the VPC:**
```bash
export AWS_REGION=us-east-1
VPC_ID=<YOUR_VPC_ID>

aws elbv2 describe-load-balancers --region "$AWS_REGION" \
  --query "LoadBalancers[?VpcId=='$VPC_ID'].[LoadBalancerName,LoadBalancerArn]" \
  --output table

aws ec2 describe-network-interfaces --region "$AWS_REGION" \
  --filters "Name=vpc-id,Values=$VPC_ID" \
  --query "NetworkInterfaces[*].[NetworkInterfaceId,Status,Description]" \
  --output table
```

2. **Delete the ALB and wait ~60–90 seconds for AWS to detach its ENIs:**
```bash
aws elbv2 delete-load-balancer --region "$AWS_REGION" --load-balancer-arn "<ALB_ARN>"
```

3. **Run `terraform destroy`** once those ENIs are gone.
4. **Final AWS billing check (`us-east-1`):** Confirm **0** running EC2 instances, **0** ALBs/ELBs, **0** unattached EBS volumes, and **0** unassociated Elastic IPs.