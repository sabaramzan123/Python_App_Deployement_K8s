# 🐍 Sample Python (Django) App — Dockerized & Deployed on Kubernetes

![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-Framework-092E20?logo=django&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Containerized-2496ED?logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-Deployed-326CE5?logo=kubernetes&logoColor=white)
![Status](https://img.shields.io/badge/Status-Learning%20Project-yellow)

A simple Django web application, containerized with Docker and deployed on Kubernetes — covering core K8s building blocks: **Deployment, Service, Ingress, ConfigMap, and Secret volumes**. Built as a hands-on DevOps learning project to practice the full path from application code to a running, exposed workload on a cluster.

---

## 📌 Overview

This project demonstrates how to take a basic Django app and:

1. Containerize it with Docker
2. Deploy it to Kubernetes with 2 replicas for basic availability
3. Inject configuration via a **ConfigMap**
4. Mount sensitive data via a **Secret volume**
5. Expose it internally via a **NodePort Service**
6. Route external traffic to it via an **Ingress** resource

---

## 🏗️ Architecture

```mermaid
flowchart LR
    User[External Request] --> Ingress[Ingress<br/>host: foo.bar.com/bar]
    Ingress --> Service[Service<br/>NodePort :30007]
    Service --> Pod1[Pod 1<br/>python-app]
    Service --> Pod2[Pod 2<br/>python-app]
    ConfigMap[ConfigMap<br/>db-port] -.-> Pod1
    ConfigMap -.-> Pod2
    Secret[Secret Volume<br/>test-secret1] -.->|/app/secret| Pod1
    Secret -.->|/app/secret| Pod2
```

---

## ⚙️ Tech Stack

| Layer | Technology |
|---|---|
| Web Framework | Django |
| Language | Python 3 |
| Containerization | Docker (Ubuntu base image) |
| Orchestration | Kubernetes |
| Configuration | Kubernetes ConfigMap |
| Secrets | Kubernetes Secret (mounted as volume) |
| Networking | Kubernetes Service (NodePort) + Ingress |

---

## 📂 Project Structure

```
.
├── demo/
│   ├── admin.py
│   ├── apps.py            # DemoConfig — app registration
│   ├── models.py
│   ├── tests.py
│   ├── urls.py             # App-level routing → views.index
│   └── views.py            # index view → renders demo_site.html
├── devops/
│   └── settings.py         # Django settings module
├── manage.py                # Django management CLI entrypoint
├── requirements.txt
├── Dockerfile
└── k8s/
    ├── configmap.yaml       # sample-python-app-config
    ├── deployment.yaml      # sample-python-app Deployment (2 replicas)
    ├── service.yaml          # sample-python-app-service (NodePort)
    └── ingress.yaml          # ingress-example
```

---

## 🐳 Dockerfile Breakdown

- Base image: `ubuntu`
- Installs `python3`, `python3-pip`, `python3-venv`
- Creates and activates a virtual environment (`venv1`)
- Installs dependencies from `requirements.txt`
- Exposes port `8000`
- Runs the Django dev server on container start:
  ```bash
  python3 manage.py runserver 0.0.0.0:8000
  ```

> **Note:** This setup uses Django's built-in development server, which is fine for learning/demo purposes. For production, swap this out for a WSGI server like Gunicorn behind the same Docker/K8s setup.

---

## ☸️ Kubernetes Resources

### ConfigMap — `sample-python-app-config`
Stores non-sensitive configuration, currently a single key:
```yaml
db-port: "5607"
```

### Deployment — `sample-python-app`
- Runs **2 replicas** of the `python-app` container
- Image: `python-sample-app-demo:v1`
- Exposes container port `8000`
- Mounts a **Secret volume** (`test-secret1`) as read-only at `/app/secret`

### Service — `sample-python-app-service`
- Type: **NodePort**
- Maps port `80` → container port `8000`
- Exposed externally on node port `30007`

### Ingress — `ingress-example`
- Routes requests for host `foo.bar.com`, path prefix `/bar`, to `sample-python-app-service` on port `80`

---

## 🚀 Getting Started

### Prerequisites
- Docker
- A running Kubernetes cluster (Minikube, kind, or a cloud-managed cluster)
- `kubectl` configured to point at your cluster
- An Ingress controller installed on the cluster (e.g. NGINX Ingress)

### 1. Build the Docker image
```bash
docker build -t python-sample-app-demo:v1 .
```

### 2. Create the required Secret
The Deployment expects a Secret named `test-secret1` to exist before the pods can mount it:
```bash
kubectl create secret generic test-secret1 --from-literal=example-key=example-value
```

### 3. Apply the ConfigMap
```bash
kubectl apply -f k8s/configmap.yaml
```

### 4. Deploy the application
```bash
kubectl apply -f k8s/deployment.yaml
```

### 5. Expose it with a Service
```bash
kubectl apply -f k8s/service.yaml
```

### 6. Apply the Ingress
```bash
kubectl apply -f k8s/ingress.yaml
```

### 7. Verify everything is running
```bash
kubectl get pods
kubectl get deployment sample-python-app
kubectl get svc sample-python-app-service
kubectl get ingress ingress-example
```

### 8. Access the app
Via NodePort directly:
```
http://<node-ip>:30007
```

Via Ingress (add `foo.bar.com` to your local `/etc/hosts` pointing to the ingress controller's IP):
```
http://foo.bar.com/bar
```

---

## 🎯 Key Learnings

- Structuring a Django project for containerization with a Python virtual environment inside Docker
- Injecting configuration into pods via **ConfigMaps** without rebuilding images
- Mounting **Secrets as volumes** rather than environment variables, for read-only, file-based access
- Exposing workloads two ways — internally via **NodePort Service**, and externally via **Ingress** host/path routing
- Running multiple replicas behind a single Service for basic fault tolerance

---

## 🔮 Possible Improvements

- Replace Django's dev server with **Gunicorn** for a production-ready WSGI setup
- Add **resource requests/limits** to the Deployment for better scheduling
- Add **readiness/liveness probes** so Kubernetes can detect unhealthy pods
- Move the Secret's actual values out of manual `kubectl create` commands and into a secrets manager (e.g. AWS Secrets Manager, Sealed Secrets) for a more DevSecOps-aligned workflow
- Add a **CI/CD pipeline** (GitHub Actions) to automate image build, push, and `kubectl apply` on every commit

---

## 👩‍💻 Author

**Saba Ramzan**
Computer Science Student | DevOps & Cloud Engineer
