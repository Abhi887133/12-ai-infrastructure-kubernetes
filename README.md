# AI Infrastructure on Kubernetes

## Project Overview

This project demonstrates how to deploy, manage, and operate AI workloads on Kubernetes using production-inspired practices.

The platform focuses on running Large Language Models (LLMs) with Kubernetes, providing scalable model serving, persistent storage, ingress, monitoring, and GitOps deployment.

---

## Objectives

- Deploy AI models on Kubernetes
- Run Ollama for model serving
- Deploy Open WebUI
- Configure Persistent Volumes
- Expose applications using Ingress
- Monitor AI workloads
- Implement GitOps using ArgoCD
- Apply Kubernetes best practices

---

## Architecture

```
                Users
                   │
                   ▼
             Ingress Controller
                   │
         ┌─────────┴─────────┐
         ▼                   ▼
     Open WebUI         REST Clients
              │
              ▼
            Ollama
              │
              ▼
        Large Language Model
              │
              ▼
      Persistent Volume
              │
              ▼
      Kubernetes Cluster
```

---

## Technologies

- Kubernetes
- Docker
- Kind
- Helm
- Ollama
- Open WebUI
- Ingress NGINX
- Prometheus
- Grafana
- ArgoCD
- Git

---

## Project Structure

```
12-ai-infrastructure-kubernetes/

├── README.md
├── docs/
├── manifests/
├── helm/
├── scripts/
├── storage/
├── ingress/
├── monitoring/
├── diagrams/
├── screenshots/
└── models/
```

---

## Learning Outcomes

- Kubernetes for AI
- AI Infrastructure
- Model Serving
- Persistent Storage
- Ingress
- Resource Management
- Autoscaling
- Observability
- GitOps
- Production Deployment

---

## Target Audience

- DevOps Engineers
- Platform Engineers
- Cloud Engineers
- SRE Engineers
- MLOps Engineers
