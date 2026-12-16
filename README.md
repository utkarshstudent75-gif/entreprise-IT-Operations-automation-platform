# Enterprise IT Operations Automation Platform (EITOAP)

![Platform](https://img.shields.io/badge/Platform-IT%20Operations-4455aa?style=flat-square)
![Frontend](https://img.shields.io/badge/Frontend-React%20%2B%20TypeScript-149eca?style=flat-square&logo=react&logoColor=white)
![API](https://img.shields.io/badge/API-FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Cloud](https://img.shields.io/badge/Cloud-Azure-0078D4?style=flat-square&logo=microsoftazure&logoColor=white)
![Containers](https://img.shields.io/badge/Containers-Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitOps](https://img.shields.io/badge/GitOps-Argo%20CD-EF7B4D?style=flat-square)

A self-service IT operations portal for password resets, support tickets, software requests, notifications, and audit records. It combines a React and TypeScript frontend with a FastAPI backend, and includes local Docker Compose and Azure AKS deployment paths.

## Architecture

![EITOAP Azure and DevOps architecture](https://github.com/user-attachments/assets/87708ba4-8a15-4711-b502-7a298d200f3e)

A scalable vector version is available at [docs/architecture/eitoap-architecture.svg](./docs/architecture/eitoap-architecture.svg).

## How services connect

### Local development

Docker Compose runs the frontend, API gateway, five backend service containers, PostgreSQL, Redis, and PgAdmin.

1. The browser opens the Vite frontend on port `5173`.
2. The frontend proxies API requests to the API gateway on port `8000`.
3. The gateway routes requests to Auth (`8001`), Tickets (`8002`), Workflow (`8003`), Notifications (`8004`), and Audit (`8005`).
4. Backend services use PostgreSQL for application records; the gateway and authentication flow also use Redis for caching and rate limits.
5. PgAdmin on port `5050` connects to the same PostgreSQL container.

### Azure runtime

AKS uses two application workloads: one frontend workload and one modular FastAPI backend workload. The backend modules run in the same container in this deployment.

- **Incoming traffic:** Browser → optional Azure Traffic Manager → NGINX Ingress on AKS. The ingress sends `/api` requests to `backend-service:8000` and other paths to `frontend-service:80`.
- **Application data:** Backend → Azure Database for PostgreSQL.
- **Cache and rate limiting:** Backend → Azure Cache for Redis over TLS.
- **Secrets:** The Helm chart creates the `backend-secrets` Kubernetes Secret from its configured values. Review the security note in the Azure deployment section before deploying.
- **Monitoring:** Prometheus scrapes backend and Kubernetes metrics; Grafana reads those metrics to render dashboards.
- **AI Ops Assistant:** The separate read-only assistant connects to Azure Functions and Microsoft Foundry. See the [assistant guide](./docs/ops-assistant.md).

### Delivery flow

1. A change is pushed to GitHub.
2. GitHub Actions runs backend, frontend, security, Helm, and Terraform checks, then builds both application images.
3. On a push to `master`, Actions authenticates to Azure with OIDC and publishes the images to ACR with `latest` and commit-SHA tags.
4. The workflow writes the new image SHAs to `deploy/helm/values/dev.yaml` and pushes a GitOps commit.
5. Argo CD watches Git and reconciles the Helm releases into AKS. CI updates the desired state in Git; Argo CD applies it to the cluster.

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
- Set the database and Redis URLs to use the Compose service names `postgres` and `redis`.
- Remove example Entra ID and SMS values unless those integrations are configured.

### 2. Start services and migrate the database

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

View logs with `docker compose logs -f`. Stop the services with `docker compose down`. To also delete local database data, use `docker compose down --volumes`.

## Deploy the platform to Azure

This walkthrough covers the development environment from a fresh checkout. It provisions Azure infrastructure, builds and publishes the application images, and deploys them to AKS through Argo CD.

> **Before deploying:** The public repository's `deploy/helm/values/dev.yaml` contains credential-like database and cache values. Treat them as exposed, rotate the corresponding credentials, and replace the values before deployment. The Helm chart renders configured secret values into a Kubernetes Secret; do not apply the committed credentials or reuse them. The development Terraform configuration also currently allows RDP from `*`; restrict it before provisioning.

Azure resources (AKS, databases, Redis, load balancers, and monitoring storage) can incur charges. Check your subscription quota and expected costs before starting.

### 1. Prepare the repository and tools

Install Azure CLI (`az`), Terraform, `kubectl`, Helm, Docker, Git, and `jq`. The bootstrap process supports Bash on Linux, macOS, or WSL; Windows users can run `bootstrap/bootstrap.ps1` from PowerShell. GitHub CLI (`gh`) is optional but lets the bootstrap helper configure GitHub Actions automatically.

For a fork:

- Keep the `master` branch, or update the workflow triggers and OIDC branch settings consistently.
- Set `EITOAP_GITHUB_REPOSITORY` in `bootstrap/.env` to your `owner/repository`.
- Update the source repository URL in `deploy/argocd/root-app.yaml` and the child Argo CD Applications.
- Choose a DNS name you control and update the ingress host in `deploy/helm/values/dev.yaml`.

### 2. Configure bootstrap

From the repository root, copy the example:

```bash
cp bootstrap/.env.example bootstrap/.env
```

Edit `bootstrap/.env` and set the project prefix, environment, Azure region, GitHub repository, and OIDC branch. For example:

```dotenv
EITOAP_PROJECT_NAME="eitoap"
EITOAP_ENVIRONMENT="dev"
EITOAP_LOCATION="eastus"
EITOAP_GITHUB_REPOSITORY="YOUR-OWNER/entreprise-IT-Operations-automation-platform"
EITOAP_GITHUB_BRANCHES="master"
```

Before applying infrastructure, restrict `allowed_inbound_rdp_ips` in `infrastructure/terraform/environments/dev/main.tf` to your trusted public IP range.

### 3. Provision Azure infrastructure

Sign in and check that the intended subscription is active:

```bash
az login
az account show --query "{name:name, subscription:id, tenant:tenantId}" -o table
```

If you have multiple subscriptions, select the correct one with `az account set --subscription <subscription-id>`. Then run bootstrap:

```bash
# Optional: sign in to GitHub CLI so bootstrap can configure repository settings.
gh auth login
bash bootstrap/bootstrap.sh
```

On Windows PowerShell, use:

```powershell
.\bootstrap\bootstrap.ps1
```

The helper checks prerequisites, selects the Azure subscription, creates remote Terraform state storage, configures an Azure identity and GitHub OIDC trust, runs Terraform initialization/validation/plan, and asks before applying the plan. Review the selected subscription and plan before confirming.

After provisioning, keep `bootstrap/.bootstrap-output.json` and any generated `bootstrap/github-secrets.txt` private. Do not commit or share these files.

### 4. Configure GitHub Actions

If you did not let the bootstrap helper configure the repository, open **GitHub → Settings → Secrets and variables → Actions**.

Add these **repository secrets** from the bootstrap output:

| Secret | Used for |
| --- | --- |
| `AZURE_CLIENT_ID` | OIDC identity used by `azure/login` |
| `AZURE_TENANT_ID` | Azure tenant |
| `AZURE_SUBSCRIPTION_ID` | Azure subscription |

Add these **repository variables** for the ACR created in your subscription:

| Variable | Example |
| --- | --- |
| `ACR_NAME` | `myregistry` |
| `ACR_LOGIN_SERVER` | `myregistry.azurecr.io` |

The workflow reads ACR values from **variables**, even if bootstrap exported them as secrets. The workflow has development defaults; set both variables to your own registry when using a fork.

The pipeline's GitOps job writes updated image tags to the repository. Make sure the workflow token is allowed to write repository contents and that branch protection allows the automated commit. Pull requests and feature branches run checks; only a push to `master` publishes images to ACR and updates the dev image tags.

### 5. Run the build and publish workflow

Push a commit to `master` to start `.github/workflows/ci.yml`:

```bash
git commit --allow-empty -m "chore: run Azure deployment pipeline"
git push origin master
```

Use an empty commit when you only need to trigger the workflow. If you changed a specific deployment file, stage only that file; do not add `.env`, bootstrap output, or generated secret files.

In **GitHub → Actions**, wait for the CI workflow to finish. It validates the applications and infrastructure, builds the frontend and backend images, publishes them to ACR, and updates `deploy/helm/values/dev.yaml` with the image SHAs. Argo CD will use those desired image tags.

### 6. Connect kubectl to AKS

Read `RESOURCE_GROUP` and `AKS_CLUSTER_NAME` from `bootstrap/.bootstrap-output.json`, then connect:

```bash
RESOURCE_GROUP=$(jq -r '.RESOURCE_GROUP' bootstrap/.bootstrap-output.json)
AKS_CLUSTER_NAME=$(jq -r '.AKS_CLUSTER_NAME' bootstrap/.bootstrap-output.json)
az aks get-credentials --resource-group "$RESOURCE_GROUP" --name "$AKS_CLUSTER_NAME" --overwrite-existing
kubectl get nodes
```

You should see the AKS nodes in `Ready` state.

### 7. Install NGINX Ingress and configure DNS

Terraform creates the AKS environment but does not install the NGINX Ingress Controller. Install it:

```bash
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
helm repo update
helm upgrade --install ingress-nginx ingress-nginx/ingress-nginx \
  --namespace ingress-nginx --create-namespace --wait
kubectl get svc -n ingress-nginx
```

Copy the external IP from the ingress controller service. Create an **A record** for the hostname configured in `deploy/helm/values/dev.yaml` that points to this IP. If using a fork, set the hostname to a domain you control.

### 8. Install TLS support

The dev ingress requests a certificate from cert-manager using the `letsencrypt-prod` ClusterIssuer. Install cert-manager once in the cluster; see the [cert-manager Helm guide](https://cert-manager.io/docs/installation/helm/).

```bash
helm upgrade --install cert-manager oci://quay.io/jetstack/charts/cert-manager \
  --version v1.21.3 --namespace cert-manager --create-namespace \
  --set crds.enabled=true --wait
```

Create the ClusterIssuer, replacing the email with an address you monitor:

```bash
cat <<'EOF' | kubectl apply -f -
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: letsencrypt-prod
spec:
  acme:
    email: you@example.com
    server: https://acme-v02.api.letsencrypt.org/directory
    privateKeySecretRef:
      name: letsencrypt-prod
    solvers:
      - http01:
          ingress:
            ingressClassName: nginx
EOF
```

### 9. Install Argo CD and deploy the applications

Install Argo CD and apply the repository's root Application:

```bash
kubectl create namespace argocd
kubectl apply -n argocd \
  -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl rollout status deployment/argocd-server -n argocd --timeout=5m
kubectl apply -f deploy/argocd/root-app.yaml -n argocd
```

The root Application discovers the child Applications for the backend, frontend, and shared services. Check their status:

```bash
kubectl get applications -n argocd
kubectl get pods -A
kubectl get ingress -A
```

Wait for the Applications to become `Synced` and `Healthy`. Check that the frontend ingress has an external IP and that cert-manager has created the TLS secret:

```bash
kubectl get svc -n ingress-nginx
kubectl get certificate -A
kubectl get secret eitoap-api-tls -n frontend
```

When those checks pass, open your configured HTTPS hostname.

### 10. Install Prometheus and Grafana

Monitoring is optional. Create a Grafana password Secret without placing the password in shell history, then install the chart:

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

In separate terminals, forward the dashboards to your computer:

```bash
kubectl port-forward -n monitoring svc/grafana 3000:80
kubectl port-forward -n monitoring svc/prometheus 9090:9090
```

Open <http://localhost:3000> for Grafana and <http://localhost:9090> for Prometheus.

### 11. Verify the deployment

Run the project verification script:

```bash
bash bootstrap/verify.sh
kubectl get applications -n argocd
kubectl get pods -A
kubectl get ingress -A
```

The script reports Azure resource, AKS connectivity, namespace, ingress, rollout, and application readiness checks. Resolve any failed check before treating the deployment as ready.

### 12. Clean up Azure resources

When you are finished, run the interactive cleanup helper:

```bash
bash bootstrap/cleanup.sh
```

It offers separate options for the development resources, Terraform state backend, Kubernetes workloads, or a full teardown. **A full teardown deletes the Azure resources and Terraform state.** Choose it only if you intend to remove the entire environment and its state history.

## Screenshots

### AI Ops Assistant

The optional assistant is a read-only diagnostic tool for Azure inventory, health, metrics, and logs. The public demo should not receive secrets or sensitive data.

![AI Ops Assistant public demo](./docs/screenshots/ops-assistant.png)

See the [AI Ops Assistant guide](./docs/ops-assistant.md) for its separate setup.

<details>
<summary>View application, Argo CD, monitoring, and CI screenshots</summary>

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
ops-assistant-ui/         AI Ops Assistant public demo UI
deploy/helm/              Frontend, backend, common, and monitoring charts
deploy/argocd/            Argo CD applications
infrastructure/terraform/ Azure infrastructure
bootstrap/                Provisioning, verification, and cleanup scripts
docs/architecture/        Architecture diagrams
docs/screenshots/         Project screenshots
```

See the [bootstrap guide](./bootstrap/README.md), [observability guide](./docs/phase-4-observability.md), and [MIT License](./LICENSE).
