# Multi-Tier Web Application Deployment on Kubernetes (vProfile)

This project deploys the 5-tier Java web application (**vProfile**) onto a Kubernetes cluster on AWS (kOps / EKS) using declarative YAML manifests, persistent EBS storage, internal cluster DNS service discovery, and NGINX Ingress routing.

---

## Architecture Overview

```text
Internet ([http://vprofile.moazkube.site](http://vprofile.moazkube.site))
   |
   v
[ AWS Classic / Network Load Balancer ]
   |
   v
[ NGINX Ingress Controller ] ---> Ingress: vpro-ingress (Host: vprofile.moazkube.site, Path: /)
   |
   v
[ Service: vproapp-service (ClusterIP :8080) ]
   |
   v
[ Deployment: vproapp (Tomcat 10 / Spring) ] ---> InitContainers: wait for vprodb, vprocache01, vpromq01
   |                          |                          |
   v                          v                          v
[ Service: vprodb ]    [ Service: vprocache01 ]   [ Service: vpromq01 ]
 (ClusterIP :3306)        (ClusterIP :11211)         (ClusterIP :5672)
   |                          |                          |
   v                          v                          v
[ Deployment: vprodb ] [ Deployment: vpromc ]     [ Deployment: vprormq ]
  (MySQL 8 + 3Gi PVC)    (Memcached)                (RabbitMQ)
```

---

## What Is Running in This Stack

* **Application Tier (`vproapp`):** Java Spring / Tomcat web app (`moaz007/vprofileapp:latest`) exposed internally via `vproapp-service` on port `8080`. Uses three `busybox` `initContainers` to wait until `vprodb`, `vprocache01`, and `vpromq01` resolve in cluster DNS before starting Tomcat.
* **Database Tier (`vprodb`):** MySQL 8 (`moaz007/vprofiledb:latest`) exposed internally via `vprodb` on port `3306`, backed by a `3Gi` AWS EBS `PersistentVolumeClaim` (`db-pv-claim`). Includes a `busybox` `initContainer` to clean `/var/lib/mysql/lost+found` on fresh EBS volumes, with initial schema/users seeded from `db/db_backup.sql`.
* **Caching Tier (`vpromc`):** Stateless Memcached container (`memcached:latest`) exposed internally via `vprocache01` on port `11211`.
* **Message Broker Tier (`vprormq`):** RabbitMQ container (`rabbitmq:latest`) exposed internally via `vpromq01` on port `5672`, reading credentials from `app-secret`.
* **Ingress & Secrets (`vpro-ingress` & `app-secret`):** NGINX Ingress routes external HTTP traffic for `vprofile.moazkube.site` to `vproapp-service:8080` through an AWS Load Balancer, while database and RabbitMQ passwords are injected via `app-secret`.

---

## Quick Start

1. Provision a Kubernetes cluster (e.g., `kubebymoaz.moazkube.site` via kOps or an EKS cluster) with a default EBS `StorageClass` and install the NGINX Ingress Controller.
2. Apply all manifests inside `kubedefs/` (`kubectl apply -f .`) and point your DNS CNAME (`vprofile.moazkube.site`) to the Ingress Load Balancer address.
3. Initialize the `accounts` database and import `db/db_backup.sql` into the running `vprodb` Pod.

For step-by-step deployment commands, database seeding, troubleshooting, and AWS teardown instructions, see **[RUNBOOK.md](./RUNBOOK.md)**.