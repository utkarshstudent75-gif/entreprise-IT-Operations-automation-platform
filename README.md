# Enterprise IT Operations Automation Platform

![Platform](https://img.shields.io/badge/Platform-IT%20Operations-4455aa?style=flat-square)
![Frontend](https://img.shields.io/badge/Frontend-React%20%2B%20TypeScript-149eca?style=flat-square&logo=react&logoColor=white)
![API](https://img.shields.io/badge/API-FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Cloud](https://img.shields.io/badge/Cloud-Azure-0078D4?style=flat-square&logo=microsoftazure&logoColor=white)
![Containers](https://img.shields.io/badge/Containers-Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitOps](https://img.shields.io/badge/GitOps-Argo%20CD-EF7B4D?style=flat-square)

A self-service IT operations portal for password resets, support tickets, software requests, notifications, and audit records.

## At a glance

- **Web app:** React, TypeScript, Vite, and Material UI
- **API:** Python 3.12 and FastAPI
- **Data:** PostgreSQL and Redis
- **Local development:** Docker Compose
- **Azure delivery:** Terraform, AKS, Helm, GitHub Actions, and Argo CD
- **Monitoring:** Prometheus, Grafana, and Azure Monitor

![Application and Azure deployment architecture](./docs/architecture/eitoap-architecture.svg)

The frontend sends requests to a modular FastAPI backend. PostgreSQL stores application data and Redis supports caching and rate limiting. In Azure, GitHub Actions builds and publishes images to ACR; Argo CD deploys the versions declared in Git to AKS.

## Features

- Self-service password reset with one-time passcodes
- Help-desk tickets and software requests
- Notifications and audit records
- Optional read-only AI Ops Assistant for Azure inventory, health, metrics, and logs

## Run locally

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
- Set database and Redis URLs to use the Compose service names `postgres` and `redis`.
- Remove example Entra ID and SMS values unless those integrations are configured.

### 2. Start the services

```powershell
docker compose up -d
docker compose ps
docker compose exec api-gateway alembic upgrade head
```

### 3. Open the app

| Service | Address |
| --- | --- |
| Web app | <http://localhost:5173> |
| API documentation | <http://localhost:8000/docs> |
| PgAdmin | <http://localhost:5050> |

View logs with `docker compose logs -f`. Stop the services with `docker compose down`. To also delete local database data, use `docker compose down --volumes`.

## Azure deployment

The development environment uses Terraform for Azure infrastructure, GitHub Actions to publish container images to ACR, and Argo CD to deploy Helm releases to AKS.

1. Review [bootstrap configuration](./bootstrap/.env.example) and run [the bootstrap script](./bootstrap/bootstrap.sh).
2. Configure the GitHub Actions secrets and variables described by the workflow.
3. Let GitHub Actions publish images, then install ingress and Argo CD as described in the deployment configuration.
4. Follow rollout status in Argo CD and Kubernetes.

Azure resources can incur charges. Before provisioning, review the Terraform plan and restrict the validation VM's RDP allowlist in the infrastructure configuration.

For monitoring details, see the [observability guide](./docs/phase-4-observability.md). For the optional assistant, see the [AI Ops Assistant guide](./docs/ops-assistant.md).

## Screenshots

<details>
<summary>View application, deployment, monitoring, and CI screenshots</summary>

### Application

![EITOAP application](./docs/screenshots/app-home.png)

### Argo CD

![Argo CD applications](./docs/screenshots/argocd-applications.png)

### Monitoring

![Grafana dashboards](./docs/screenshots/grafana-dashboards.png)

### GitHub Actions

![GitHub Actions checks](./docs/screenshots/github-actions-checks.png)

</details>

## Repository layout

```text
backend/                  FastAPI app, migrations, and tests
frontend/                 React app
deploy/helm/              Kubernetes Helm charts
deploy/argocd/            Argo CD applications
infrastructure/terraform/ Azure infrastructure
bootstrap/                Provisioning, verification, and cleanup scripts
docs/architecture/        Architecture diagram
docs/screenshots/         Selected project screenshots
```

## License

This project is licensed under the [MIT License](./LICENSE).
