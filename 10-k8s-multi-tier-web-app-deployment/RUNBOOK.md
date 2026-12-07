# Runbook — Multi-Tier Web Application Deployment on Kubernetes (vProfile)

This runbook is a step-by-step roadmap for recreating the **10-k8s-multi-tier-web-app-deployment** project from scratch, explaining how all 11 Kubernetes manifests work together, how traffic flows from the outside world into the cluster, and how to initialize and tear down the environment cleanly.

---

## 1. Cluster Setup & Repository Preparation

Before deploying the application, you need a running Kubernetes cluster with a default `StorageClass` (for dynamic EBS volume provisioning) and a management machine (such as an AWS EC2 instance) with `kubectl`, `kops` (or `aws` CLI), and `git` installed.

1. **Provision the Kubernetes Cluster:**
   Create your cluster using placeholders for your environment-specific values:
   ```bash
   kops create cluster \
     --name=<CLUSTER_NAME> \
     --state=s3://<STATE_BUCKET> \
     --zones=<AWS_ZONES> \
     --node-count=<NODE_COUNT> \
     --node-size=<WORKER_INSTANCE_TYPE> \
     --master-size=<MASTER_INSTANCE_TYPE> \
     --dns-zone=<DNS_ZONE> \
     --ssh-public-key=<PATH_TO_PUBLIC_KEY>

   kops update cluster --name=<CLUSTER_NAME> --state=s3://<STATE_BUCKET> --yes
   kops validate cluster --wait 10m
   ```
   *(If using EKS instead of kOps, provision the cluster via Terraform/AWS CLI and sync your kubeconfig with `aws eks update-kubeconfig --region <AWS_REGION> --name <CLUSTER_NAME>`.)*

2. **Install the NGINX Ingress Controller:**
   Deploy the AWS NGINX Ingress Controller so the cluster can provision an external AWS Load Balancer and process Ingress routing rules:
   ```bash
   kubectl apply -f [https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.12.0/deploy/static/provider/aws/deploy.yaml](https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.12.0/deploy/static/provider/aws/deploy.yaml)
   kubectl get pods -n ingress-nginx -w
   ```

3. **Clone the Repository onto Your Management Instance:**
   Once your local manifests are pushed to GitHub, clone the repository onto your EC2 management machine and navigate into `kubedefs/`:
   ```bash
   git clone <GITHUB_REPO_URL>
   cd DevOps-Projects/10-k8s-multi-tier-web-app-deployment/kubedefs
   ```

---

## 2. Understanding the 11 Manifests (How the Stack Fits Together)

Rather than writing every manifest blindly from scratch, we use standard Kubernetes documentation templates and wire them together across **11 manifest files** inside `kubedefs/` plus **1 database seed file** (`db/db_backup.sql`).

### Secrets & Storage
* **`app-secret.yaml` (`Secret` — `app-secret`):** Stores Base64-encoded sensitive credentials (`db-pass` and `rmq-pass`) as an `Opaque` Secret so passwords are never hardcoded in Deployment files.
* **`dbpvc.yaml` (`PersistentVolumeClaim` — `db-pv-claim`):** Requests `3Gi` of `ReadWriteOnce` persistent block storage from the cluster's `default` `StorageClass` (AWS EBS) so MySQL data survives Pod restarts.

### Backend Data Tiers (Database, Cache, Message Broker)
* **`dbdeploy.yaml` (`Deployment` — `vprodb`):** Runs our pre-built MySQL container (`moaz007/vprofiledb:latest` on port `3306`), injects `MYSQL_ROOT_PASSWORD` from `app-secret`, and mounts `db-pv-claim` at `/var/lib/mysql`. Includes a `busybox` `initContainer` that deletes `/var/lib/mysql/lost+found` before MySQL boots, preventing initialization failures on fresh EBS volumes.
* **`dbservice.yaml` (`Service` — `vprodb`):** Exposes the MySQL Pod internally on port `3306` using `ClusterIP`.
* **`mcdep.yaml` (`Deployment` — `vpromc`):** Runs a stateless Memcached container (`memcached:latest` on port `11211`) for session and object caching.
* **`mcservice.yaml` (`Service` — `vprocache01`):** Exposes Memcached internally on port `11211` using `ClusterIP`. Note that the Service name (`vprocache01`) matches the hostname configured inside the Java application's properties.
* **`rmqdeploy.yaml` (`Deployment` — `vprormq`):** Runs a RabbitMQ container (`rabbitmq:latest` on port `5672`), setting `RABBITMQ_DEFAULT_USER` to `guest` and pulling `RABBITMQ_DEFAULT_PASS` from `app-secret`.
* **`rmqservice.yaml` (`Service` — `vpromq01`):** Exposes RabbitMQ internally on port `5672` using `ClusterIP`.

### Application Tier & External Ingress Routing
* **`appdeploy.yaml` (`Deployment` — `vproapp`):** Runs our pre-built Tomcat/Spring web application image (`moaz007/vprofileapp:latest` on port `8080`). Before Tomcat starts, **three sequential `busybox` `initContainers`** (`init-myservice`, `init-mycache`, `init-mymq`) run `nslookup` loops against `vprodb`, `vprocache01`, and `vpromq01` inside the Pod's namespace. This guarantees all backend Services are resolvable in cluster DNS before the application attempts to connect.
* **`appservice.yaml` (`Service` — `vproapp-service`):** Exposes the `vproapp` Pod internally on port `8080` (`targetPort: vproapp-port`) using `ClusterIP`.
* **`appingress.yaml` (`Ingress` — `vpro-ingress`):** Acts as the bridge between external traffic and the internal cluster. Using `ingressClassName: nginx`, it listens for HTTP requests on **port `80`** matching the host `<APP_HOSTNAME>` (e.g., `vprofile.moazkube.site`) at path `/` and forwards them directly to **`vproapp-service` on port `8080`**.

### Why `ClusterIP` Is Used Everywhere Behind Ingress
All four Services (`vprodb`, `vprocache01`, `vpromq01`, and `vproapp-service`) use **`ClusterIP`** because none of them should be directly reachable from the public internet. Database, cache, and queue traffic stays strictly private inside the cluster, while `vproapp-service` only accepts traffic forwarded internally by the NGINX Ingress Controller (`vpro-ingress`).

---

## 3. Deploying the Stack & Configuring DNS

1. **Apply all 11 manifests at once:**
   ```bash
   kubectl apply -f .
   ```
2. **Verify Pods, Services, PVC, and Ingress:**
   ```bash
   kubectl get deploy,pods,svc,pvc,ingress
   ```
   Wait until `db-pv-claim` is `Bound`, all backend Pods (`vprodb`, `vpromc`, `vprormq`) are `1/1 Running`, and `vproapp` finishes `Init:3/3` and reaches `1/1 Running`. Confirm `kubectl describe svc vproapp-service` lists a live Pod IP under `Endpoints:`.
3. **Point Your Domain to the Ingress Load Balancer:**
   * Copy the external AWS ELB address from `kubectl get ingress vpro-ingress`.
   * In your DNS provider, create a **CNAME** record pointing your subdomain (`<APP_SUBDOMAIN>`) to that ELB address.
   * Confirm external DNS resolution with `nslookup <APP_HOSTNAME> 8.8.8.8` (if your local OS/router caches an old negative lookup, flush your local DNS cache or use `8.8.8.8`).

---

## 4. Database Initialization (Connecting the Pre-Built Containers)

Because our container images (`moaz007/vprofileapp:latest` and `moaz007/vprofiledb:latest`) are already built, the application image already contains its compiled `application.properties` configuration pointing to `vprodb:3306/accounts`, `vprocache01:11211`, and `vpromq01:5672` with database credentials `root` / `vprodbpass`.

However, because `db-pv-claim` attaches a brand-new empty EBS volume on first boot, MySQL starts without the `accounts` database or user records. Initialize it from the running `vprodb` Pod using `db/db_backup.sql`:

1. **Create the `accounts` database and set the `root` password to match the app's compiled config (`vprodbpass`):**
   ```bash
   DB_POD=$(kubectl get pod -l app=vprodb -o jsonpath='{.items[0].metadata.name}')

   kubectl exec -it "$DB_POD" -- sh -c 'mysql -u root -p"$MYSQL_ROOT_PASSWORD" -e "
   CREATE DATABASE IF NOT EXISTS accounts;
   ALTER USER '\''root'\''@'\''%'\'' IDENTIFIED BY '\''vprodbpass'\'';
   FLUSH PRIVILEGES;
   "'
   ```
2. **Import the schema and seed user data (`admin_vp`):**
   ```bash
   kubectl exec -i "$DB_POD" -- sh -c 'mysql -u root -pvprodbpass accounts' < ../db/db_backup.sql
   ```
3. **Verify tables and log in:**
   Confirm `role`, `user`, and `user_role` exist inside `accounts` (`SHOW TABLES;`), then open `http://<APP_HOSTNAME>` in your browser and sign in with **`admin_vp`** / **`admin_vp`**.

---

## 5. Teardown & Cleanup

Always delete the application manifests and NGINX Ingress Controller **before** deleting the cluster so AWS cleanly releases the Load Balancer and EBS volume:

```bash
kubectl delete -f .
kubectl delete -f [https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.12.0/deploy/static/provider/aws/deploy.yaml](https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.12.0/deploy/static/provider/aws/deploy.yaml)

kops delete cluster --name=<CLUSTER_NAME> --state=s3://<STATE_BUCKET> --yes
```
*(Also stop or terminate your management EC2 instance and remove the temporary CNAME record if you are finished with the lab.)*