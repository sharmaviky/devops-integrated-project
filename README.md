# Integrated DevOps Project (CI/CD + Kubernetes + Monitoring)

## 📌 Project Overview

This project demonstrates a **real-world DevOps workflow** where an application is containerized, automated via CI, deployed on Kubernetes, and monitored using Prometheus and Grafana.

The goal of this project is to understand **end-to-end DevOps practices** starting from source code management to production-grade observability.

---

## 🏗 Architecture Overview

```
GitHub Repository
   ↓
GitHub Actions (CI)
   ↓
Docker Image
   ↓
Kubernetes (Minikube)
   ↓
Service Exposure
   ↓
Prometheus → Grafana
```

---

## 🧰 Tech Stack

* **OS**: Linux (WSL)
* **Version Control**: Git, GitHub
* **CI**: GitHub Actions
* **Containerization**: Docker
* **Orchestration**: Kubernetes (Minikube)
* **Configuration Management**: ConfigMaps, Secrets
* **Monitoring**: Prometheus, Grafana

---

## 📂 Project Structure

```
devops-integrated-project/
├── app/
│   ├── app.py
│   ├── requirements.txt
│   └── Dockerfile
├── k8s/
│   ├── deployment.yaml
│   ├── service.yaml
│   ├── configmap.yaml
│   └── secret.yaml
├── monitoring/
│   └── prometheus-config.yaml
├── .github/workflows/
│   └── ci.yml
└── README.md
```

---

## 🚀 Implementation Steps

### 1️⃣ Application & Docker

* Created a Flask-based application
* Containerized the application using Docker
* Verified application locally

---

### 2️⃣ CI Pipeline (GitHub Actions)

* GitHub repository created
* CI pipeline configured to build Docker image on every commit
* Automated validation of Docker build

---

### 3️⃣ Kubernetes Deployment

* Minikube cluster initialized
* Application deployed using Kubernetes Deployment
* Service created to expose application

---

### 4️⃣ Rolling Updates

* Implemented rolling update strategy
* Ensured zero downtime during deployments

---

### 5️⃣ Configuration Management

* Used **ConfigMaps** for non-sensitive configuration
* Used **Secrets** for sensitive data
* Injected configuration into pods via environment variables

---

### 6️⃣ Monitoring Setup

* Prometheus deployed in a dedicated `monitoring` namespace
* Prometheus configuration managed via ConfigMap
* kube-state-metrics used to collect Kubernetes object-level metrics

---

### 7️⃣ Grafana Visualization

* Grafana deployed and connected to Prometheus
* Dashboards imported for Kubernetes monitoring
* Verified metric flow using PromQL queries

---

## 🔍 Key Learnings

* Implemented complete CI/CD workflow
* Understood Kubernetes deployment strategies
* Learned ConfigMap vs Secret usage
* Gained clarity on Kubernetes monitoring concepts
* Debugged real-world issues like missing metrics and rollout failures

---

## 🧠 Interview Highlights

* Zero-downtime deployments using rolling updates
* Externalized configuration using ConfigMaps
* Secure handling of sensitive data using Secrets
* Observability using Prometheus and Grafana

---

## 📈 Future Enhancements

* Deploy the same project on **AWS EKS**
* Use **Amazon ECR** for image storage
* Implement **Amazon Managed Prometheus & Grafana**
* Add alerting and autoscaling (HPA)

---

## 👤 Author

**Vikash Chander**
DevOps / Cloud Engineer

---

> This project follows real-world DevOps best practices and is designed for learning, interviews, and production mapping.
