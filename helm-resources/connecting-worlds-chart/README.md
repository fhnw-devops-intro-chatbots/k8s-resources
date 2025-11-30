# Connecting Worlds – Helm Chart
FHNW DevOps HS25 — Staging & Deployment Chart

This Helm chart deploys the *Connecting Worlds* application and its two chatbot microservices into Kubernetes.  
It supports multi-stage deployments (development and production) using environment-specific `values.yaml` files.

---

## Components Included

### 1. Chatbot-Christen
- Personal chatbot service
- Exposed via `service-christen`
- Default port: **8081**

### 2. Chatbot-Zimmerli
- Personal chatbot service
- Exposed via `service-zimmerli`
- Default port: **8082**

### 3. Connecting-Worlds
- Main application that orchestrates both chatbots
- Loads bot URLs from a mounted ConfigMap (`application.yaml`)
- Exposed via `connecting-worlds-service`
- Default port: **8080**

---

## Repository Structure
```
connecting-worlds-chart/
│
├── Chart.yaml
├── values.yaml
├── values-dev.yaml
├── values-prod.yaml
│
└── templates/
├── chatbot-christen-deployment.yaml
├── chatbot-christen-service.yaml
├── chatbot-zimmerli-deployment.yaml
├── chatbot-zimmerli-service.yaml
├── connecting-worlds-deployment.yaml
├── connecting-worlds-service.yaml
└── connecting-worlds-configmap.yaml
```

---

## Staging Concept

This chart implements two fully isolated Kubernetes stages.

### Stage 1: Development (`stage-dev`)
- Namespace: `stage-dev`
- Label: `environment=dev`
- Annotation: `devops.fhnw.ch/stage-desc=Development environment`
- Uses moving image tags (if we implement it)
- Purpose:
    - Integration testing
    - Experimentation
    - Frequent redeployments

### Stage 2: Production (`stage-prod`)
- Namespace: `stage-prod`
- Label: `environment=prod`
- Annotation: `devops.fhnw.ch/stage-desc=Production environment`
- Uses fixed, stable releases
- Purpose:
    - Stability
    - Demonstration

---
