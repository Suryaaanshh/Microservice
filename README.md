# Automated CI/CD Deployment of E-Commerce Microservices on Kubernetes

![Kubernetes](https://shields.io)
![Jenkins](https://shields.io)
![Docker](https://shields.io)
![gRPC](https://shields.io)

An end-to-end DevOps project demonstrating the automated deployment and orchestration of a **12-service cloud-native e-commerce application** on Kubernetes using **Jenkins** and **Docker**.

---

## 📋 Table of Contents
- [Project Overview](#-project-overview)
- [Architecture & Services](#-architecture--services)
- [Repository Structure](#-repository-structure)
- [Tech Stack](#-tech-stack)
- [Getting Started](#-getting-started)
- [Security & Reliability](#-security--reliability)

---

## 🔍 Project Overview

Modern cloud applications rely on decoupled microservices communicating over lightweight protocols. This repository provides the CI/CD pipeline configuration (`Jenkinsfile`) and Kubernetes manifests (`deployment-service.yml`) required to deploy, expose, and monitor a distributed e-commerce platform.

### Key Highlights
* **Automated CI/CD:** Declarative `Jenkinsfile` automating Kubernetes cluster deployments and rollout verification.
* **Microservices Orchestration:** 12 independent workloads managed via Kubernetes `Deployments` and `Services`.
* **Service Discovery & Networking:** Internal gRPC communication routed via `ClusterIP` services and external traffic exposed via `NodePort` and `LoadBalancer`.
* **Production Readiness:** Configured with gRPC/HTTP `livenessProbe` and `readinessProbe`, CPU/memory resource quotas, and hardened container `securityContext` rules.

---

## 🏗️ Architecture & Services

```text
                       [ External User ]
                               │
                               ▼
                 frontend-external (LoadBalancer :80)
                               │
                               ▼
                      frontend (Port 8080)
       ┌───────────────┬───────┴───────┬───────────────┐
       ▼               ▼               ▼               ▼
productcatalog    cartservice   recommendation   checkoutservice
   (:3550)          (:7070)         (:8080)          (:5050)
                       │                        ┌──────┼──────┐
                       ▼                        ▼      ▼      ▼
                  redis-cart                 payment shipping email
                   (:6379)                  (:50051) (:50051) (:5000)

* Background Services: currencyservice (:7000) | adservice (:9555) | loadgenerator (10 users)
```

| Service Name | Role | Container Port | Service Type | Service Port |
| :--- | :--- | :---: | :---: | :---: |
| `frontend` | Web UI serving traffic and routing backend requests | `8080` | `NodePort` & `LoadBalancer` | `80` |
| `productcatalogservice` | Provides product listings and search functionality | `3550` | `ClusterIP` | `3550` |
| `cartservice` | Manages user shopping carts backed by Redis | `7070` | `ClusterIP` | `7070` |
| `redis-cart` | In-memory data store for cart persistence | `6379` | `ClusterIP` | `6379` |
| `checkoutservice` | Orchestrates order placement, payment, and shipping | `5050` | `ClusterIP` | `5050` |
| `paymentservice` | Processes mock credit card transactions | `50051` | `ClusterIP` | `50051` |
| `shippingservice` | Calculates shipping costs and tracking IDs | `50051` | `ClusterIP` | `50051` |
| `currencyservice` | Converts product prices across currencies | `7000` | `ClusterIP` | `7000` |
| `recommendationservice` | Suggests related products based on cart contents | `8080` | `ClusterIP` | `8080` |
| `emailservice` | Sends order confirmation emails | `8080` | `ClusterIP` | `5000` |
| `adservice` | Serves contextual advertisements on the storefront | `9555` | `ClusterIP` | `9555` |
| `loadgenerator` | Simulates concurrent user traffic (`USERS=10`) | — | — | — |

---

## 📂 Repository Structure

```text
Microservice/
├── Jenkinsfile               # Declarative CI/CD pipeline for deployment & verification
├── deployment-service.yml    # Kubernetes Deployments & Services for all 12 workloads
└── README.md                 # Project documentation
```

---

## 🛠️ Tech Stack

* **Containerization:** Docker
* **Orchestration:** Kubernetes (AWS EKS / Minikube / Kubeadm)
* **CI/CD Automation:** Jenkins
* **Inter-Service Communication:** gRPC & HTTP/REST
* **In-Memory Caching:** Redis (`redis:alpine`)

---

## 🚀 Getting Started

### Prerequisites
* A running **Kubernetes cluster** (AWS EKS, GKE, or local Minikube)
* `kubectl` configured to communicate with your cluster
* A **Jenkins server** with Kubernetes cluster credentials configured (for CI/CD runs)

### Option 1: Manual Deployment via `kubectl`

1. **Clone the repository:**
   ```bash
   git clone https://github.com
   cd Microservice
   ```

2. **Create a target namespace (optional):**
   ```bash
   kubectl create namespace webapps
   ```

3. **Deploy all 12 microservices:**
   ```bash
   kubectl apply -f deployment-service.yml -n webapps
   ```

4. **Verify pod and service status:**
   ```bash
   kubectl get pods -n webapps
   kubectl get svc -n webapps
   ```

5. **Access the Frontend:**
   * **Cloud Cluster (AWS EKS / GKE):** Fetch the external load balancer hostname:
     ```bash
     kubectl get svc frontend-external -n webapps
     ```
   * **Local Cluster (Minikube / Kind):** Forward the local port:
     ```bash
     kubectl port-forward svc/frontend 8080:80 -n webapps
     ```
     Then open `http://localhost:8080` in your browser.

### Option 2: Automated Deployment via Jenkins

1. Open Jenkins and create a new **Pipeline** (or **Multibranch Pipeline**) job.
2. Point the pipeline SCM configuration to `https://github.com`.
3. Ensure your Jenkins agent has `kubectl` installed and valid cluster credentials configured.
4. Run **Build Now** to apply `deployment-service.yml` and verify pod rollouts automatically.

---

## 🔒 Security & Reliability

* **Health Probes:** Custom `/bin/grpc_health_probe` checks for gRPC microservices and HTTP `/_healthz` checks for the frontend.
* **Least Privilege Security Context:** Non-root execution (`runAsNonRoot: true`, `runAsUser: 1000`), dropped Linux capabilities (`drop: ["ALL"]`), and `readOnlyRootFilesystem: true` on hardened workloads.
* **Resource Quotas:** Explicit CPU and memory `requests` and `limits` defined on every container to prevent node resource starvation.
