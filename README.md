# Habit Tracker – Helm Chart

A minimal, production-ready Helm chart for deploying the **Habit Tracker** Spring Boot application on Kubernetes (EKS) manually via Helm or automatically via ArgoCD (GitOps).

## Directory Structure

```text
helm/habit-tracker
        ├── Chart.yaml
        ├── values.yaml
        └── templates/
            ├── _helpers.tpl
            ├── deployment.yaml
            └── service.yaml
```

## Prerequisites

* Kubernetes cluster (e.g., Amazon EKS) with `kubectl` configured
* [Helm v3](https://helm.sh/) installed
* Docker registry secret created in the target namespace (if pulling from a private Nexus/ECR repository)

## Configuration (`values.yaml`)

| Parameter | Description | Default |
| :--- | :--- | :--- |
| `replicaCount` | Number of pod replicas (keep at `1` since the app uses in-memory storage) | `1` |
| `image.repository` | Container image repository URL (Nexus/ECR) | `habit-tracker` |
| `image.tag` | Immutable image tag (updated automatically by Jenkins CI) | `"1.0"` |
| `image.pullPolicy` | Kubernetes image pull policy | `IfNotPresent` |
| `imagePullSecrets` | Registry secret(s) for pulling private images | `[{ name: my-registry-secret }]` |
| `service.type` | Kubernetes Service type | `LoadBalancer` |
| `service.port` | External port exposed by the LoadBalancer | `80` |
| `service.targetPort` | Internal container port Spring Boot listens on | `8080` |
| `env` | Container environment variables (`JAVA_TOOL_OPTIONS`) | `-XX:MaxRAMPercentage=75.0 -XX:+ExitOnOutOfMemoryError` |
| `resources.requests` | Minimum CPU and memory requested | `100m` CPU / `256Mi` Memory |
| `resources.limits` | Maximum CPU and memory allowed | `500m` CPU / `512Mi` Memory |
| `probes.path` | HTTP path for readiness and liveness probes | `/` |

## Setup & Manual Deployment

### 1. Create the Namespace and Registry Secret (Private Repo)

```bash
kubectl create namespace habit-app

kubectl create secret docker-registry my-registry-secret \
  --docker-server=<YOUR_REGISTRY_URL> \
  --docker-username=<YOUR_USERNAME> \
  --docker-password=<YOUR_PASSWORD> \
  -n habit-app
```

### 2. Validate the Chart

```bash
helm lint ./helm
helm template habit-tracker ./helm
```

### 3. Install or Upgrade the Release

```bash
helm upgrade --install habit-tracker ./helm \
  --namespace habit-app \
  --create-namespace
```

### 4. Verify the Deployment

```bash
kubectl get pods,svc -n habit-app
```

Wait for the `EXTERNAL-IP` of the `LoadBalancer` service to be assigned, then test the application:

```bash
curl -i http://<EXTERNAL-IP>/
```

### 5. Uninstall

```bash
helm uninstall habit-tracker -n habit-app
```

## GitOps Deployment (ArgoCD)

This repository is structured to work directly with **ArgoCD**:

1. **Jenkins CI** builds the Docker image, pushes it to Nexus with the build number tag, and commits the updated `image.tag` to `helm/values.yaml`.
2. **ArgoCD** watches the `main` branch (`path: helm`) and automatically syncs the updated Deployment to the `habit-app` namespace on EKS.