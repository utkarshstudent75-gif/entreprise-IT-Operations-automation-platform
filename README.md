<img width="2752" height="1536" alt="660055260-fd3a98fa-a0e3-4bc5-a468-998e77dc39dc" src="https://github.com/user-attachments/assets/87708ba4-8a15-4711-b502-7a298d200f3e" /># Enterprise IT Operations Automation Platform (EITOAP)

![Platform](https://img.shields.io/badge/Platform-IT%20Operations-4455aa?style=flat-square)
![Frontend](https://img.shields.io/badge/Frontend-React%20%2B%20TypeScript-149eca?style=flat-square&logo=react&logoColor=white)
![API](https://img.shields.io/badge/API-FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Cloud](https://img.shields.io/badge/Cloud-Azure-0078D4?style=flat-square&logo=microsoftazure&logoColor=white)
![Containers](https://img.shields.io/badge/Containers-Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitOps](https://img.shields.io/badge/GitOps-Argo%20CD-EF7B4D?style=flat-square)

A self-service IT operations portal for password resets, support tickets, software requests, notifications, and audit records. It combines a React and TypeScript frontend with a modular FastAPI backend, and includes local Docker Compose and Azure AKS deployment paths.

## Architecture

![EITOAP architecture: application, Azure AKS, CI/CD, GitOps, and monitoring]
[Uploading 660055260-fd3a98fa-a0e3-4bc5-a468-998e77dc39dc.png…]()


## How it works

1. A user submits an IT request through the React web app.
2. The FastAPI backend handles the request. PostgreSQL stores application data; Redis supports caching and rate limiting.
3. GitHub Actions runs checks and builds the frontend and backend container images.
4. On a push to `master`, the workflow publishes the images to Azure Container Registry (ACR) and updates the image tags declared in Git.
5. Argo CD watches Git and reconciles the Helm releases into Azure Kubernetes Service (AKS). CI updates Git; Argo CD deploys to the cluster.
6. Prometheus collects application and Kubernetes metrics, which Grafana displays.

In AKS, the application runs as two workloads: one frontend and one modular backend.

## Features

- Self-service password resets with one-time passcodes
- Support tickets and software requests
- Notifications and audit records
- Optional read-only AI Ops Assistant for Azure inventory, health, metrics, and logs

## Technology

| Area | Technologies |
| --- | --- |
| Frontend | React, TypeScript, Vite, Material UI |
| Backend | Python 3.12, FastAPI, Pydantic, Uvicorn |
| Data | PostgreSQL, SQLAlchemy, Alembic, Redis |
| Containers | Docker, Docker Compose |
| Cloud and infrastructure | Microsoft Azure, Terraform, AKS, Kubernetes, Helm |
| Delivery | GitHub Actions, ACR, Argo CD |
| Monitoring | Prometheus, Grafana, Azure Monitor / Log Analytics |

## Run locally with Docker Compose

### Requirements

- Git
- Docker Desktop with Docker Compose
- At least 4 GB of memory available to Docker

### 1. Clone and configure

```powershell
git clone https://github.com/utkarshstudent75-gif/entreprise-IT-Operations-automation-platform.git
Set-Location entreprise-IT-Operations-automation-platform
Copy-Item backend/.env.example backend/.env
```

Edit `backend/.env` for Compose:

- Set `NOTIFICATION_PROVIDER=console`.
- Configure the database and Redis URLs to use the Compose service names `postgres` and `redis`.
- Remove the example Entra ID and SMS values unless those integrations are configured.

### 2. Start the services and run migrations

```powershell
docker compose up -d
docker compose ps
docker compose exec api-gateway alembic upgrade head
```

### 3. Open the application

| Service | Address |
| --- | --- |
| Web app | <http://localhost:5173> |
| API documentation | <http://localhost:8000/docs> |
| PgAdmin | <http://localhost:5050> |

See service logs with `docker compose logs -f`. Stop the services with `docker compose down`. To also delete local database data, use `docker compose down --volumes`.

## Deploy to Azure

This guide describes the development deployment. Azure resources can incur charges; check quotas and expected costs before provisioning.

### 1. Prepare your fork and tools

Install Azure CLI, Terraform, `kubectl`, Helm, Docker, Git, and `jq`. The bootstrap script is intended to run in Bash on Linux, macOS, or WSL; GitHub CLI (`gh`) is optional.

The workflow, OIDC configuration, and Argo CD manifests use the `master` branch. Keep that branch or update the related configuration consistently. If deploying a fork, update the Git repository URL in the Argo CD applications to point to your fork.

### 2. Review Azure security and cost

The development Terraform configuration creates a Windows validation VM with a public IP. Its RDP allowlist currently permits `*`. Before provisioning, restrict `allowed_inbound_rdp_ips` in `infrastructure/terraform/environments/dev/main.tf` to the IP ranges you trust.

AKS nodes, the VM, databases, Redis, load balancers, and monitoring storage can incur charges. Check your regional quota and expected cost before applying Terraform.

### 3. Configure and run bootstrap

Copy the bootstrap example and edit the project name, region, environment, GitHub repository, and OIDC branch settings:

```bash
cp bootstrap/.env.example bootstrap/.env
```

Sign in to Azure. Sign in to GitHub CLI if you want the helper to configure GitHub Actions settings:

```bash
az login
gh auth login
bash bootstrap/bootstrap.sh
```

Review the selected subscription and Terraform plan before confirming the apply. Bootstrap creates the remote Terraform state, configures an Azure identity for GitHub OIDC, and provisions the development resources.

Keep `bootstrap/.bootstrap-output.json` private until teardown. It contains deployment metadata used by the cleanup helper; do not commit or share it.

### 4. Configure GitHub Actions

In **GitHub → Settings → Secrets and variables → Actions**, add these repository **secrets** using the values from bootstrap:

| Secret | Purpose |
| --- | --- |
| `AZURE_CLIENT_ID` | Azure identity used by GitHub OIDC |
| `AZURE_TENANT_ID` | Azure tenant |
| `AZURE_SUBSCRIPTION_ID` | Azure subscription |

Add these repository **variables** for your registry:

| Variable | Value |
| --- | --- |
| `ACR_NAME` | ACR name without `.azurecr.io` |
| `ACR_LOGIN_SERVER` | ACR login server, such as `myregistry.azurecr.io` |

The workflow reads ACR settings from **variables**. If the bootstrap helper created them as secrets, add the two variables as well. The workflow has development defaults, so override them with your registry values when deploying a fork.

Pull requests and feature branches run checks. A push to `master` runs checks and publishes both images to ACR, tagged with `latest` and the commit SHA.

### 5. Install ingress and Argo CD

Terraform does not install the NGINX ingress controller. Install it after bootstrap:

```bash
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
helm repo update
helm upgrade --install ingress-nginx ingress-nginx/ingress-nginx \
  --namespace ingress-nginx --create-namespace --wait
```

After the first GitHub Actions run publishes the images, install Argo CD and apply the root Application:

```bash
kubectl create namespace argocd
kubectl apply -n argocd \
  -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl rollout status deployment/argocd-server -n argocd --timeout=5m
kubectl apply -f deploy/argocd/root-app.yaml -n argocd
kubectl get applications -n argocd
kubectl get ingress -n frontend
kubectl get svc -n ingress-nginx
```

Wait until the Argo CD Applications show `Synced` and `Healthy`. Use the ingress address shown by Kubernetes to open the frontend. The ingress uses an Azure LoadBalancer, which can incur charges.

### 6. Install monitoring (optional)

Create a Grafana password Secret, then install the observability chart:

```bash
kubectl create namespace monitoring --dry-run=client -o yaml | kubectl apply -f -
read -rsp "Grafana admin password: " GRAFANA_ADMIN_PASSWORD
echo
kubectl create secret generic grafana-admin -n monitoring \
  --from-literal=admin-password="$GRAFANA_ADMIN_PASSWORD" \
  --dry-run=client -o yaml | kubectl apply -f -
unset GRAFANA_ADMIN_PASSWORD

helm upgrade --install observability deploy/helm/observability \
  --namespace monitoring --create-namespace --wait --timeout 10m
kubectl get pods -n monitoring
```

Open Grafana and Prometheus through port-forwarding. Run each command in a separate terminal:

```bash
kubectl port-forward -n monitoring svc/grafana 3000:80
kubectl port-forward -n monitoring svc/prometheus 9090:9090
```

Then open <http://localhost:3000> and <http://localhost:9090>.

### 7. Verify and clean up

Run the verification script to check Azure resources, Kubernetes connectivity, workload rollouts, and application readiness:

```bash
bash bootstrap/verify.sh
kubectl get applications -n argocd
```

When finished, start the cleanup helper:

```bash
bash bootstrap/cleanup.sh
```

The helper presents separate options for the development environment, Terraform state backend, Kubernetes workloads, or a full teardown. **Full teardown deletes Azure resources and Terraform state.** Select it only when you intend to remove the entire environment and its state history.

## Screenshots

### AI Ops Assistant

The optional assistant provides read-only, natural-language access to Azure resource inventory, health, metrics, and logs.

![AI Ops Assistant showing a read-only Azure diagnostics conversation](./docs/screenshots/ops-assistant.png)

See the [AI Ops Assistant guide](./docs/ops-assistant.md) for setup and configuration.

<details>
<summary>View application, deployment, monitoring, and CI screenshots</summary>

### Application

![EITOAP application](./docs/screenshots/app-home.png)

### Argo CD

![Argo CD applications](./docs/screenshots/argocd-applications.png)

![Argo CD sync status](./docs/screenshots/argocd-sync-status.png)

### Monitoring

![Grafana dashboards](./docs/screenshots/grafana-dashboards.png)

![Grafana application metrics](./docs/screenshots/grafana-application-metrics.png)

![Grafana Kubernetes metrics](./docs/screenshots/grafana-kubernetes-metrics.png)

### GitHub Actions

![GitHub Actions checks](./docs/screenshots/github-actions-checks.png)

![GitHub Actions pipeline](./docs/screenshots/github-actions-pipeline.png)

</details>

## Repository layout

```text
backend/                  FastAPI app, migrations, and tests
frontend/                 React app
deploy/helm/              Frontend, backend, common, and monitoring charts
deploy/argocd/            Argo CD applications
infrastructure/terraform/ Azure infrastructure
bootstrap/                Provisioning, verification, and cleanup scripts
docs/architecture/        Architecture diagram
docs/screenshots/         Project screenshots
```

For monitoring details, see the [observability guide](./docs/phase-4-observability.md). This project is licensed under the [MIT License](./LICENSE).
