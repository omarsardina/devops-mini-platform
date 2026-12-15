# DevOps Mini-Platform

[![CI](https://github.com/omarsardina/devops-mini-platform/actions/workflows/ci.yml/badge.svg)](https://github.com/omarsardina/devops-mini-platform/actions/workflows/ci.yml)

A small DevOps learning project that packages a Flask dashboard and PostgreSQL, with separate examples for Docker Compose, Kubernetes, Terraform, and Ansible.

## Architecture

```mermaid
flowchart TB
    Dev[Developer]
    subgraph Compose[Local development: Docker Compose]
      Web[Flask API<br/>port 5000]
      Pg[PostgreSQL 15]
      Vol[(Named volume<br/>pgdata)]
      Web -->|SQL| Pg --> Vol
    end
    subgraph K8s[Kubernetes: staging namespace]
      NodePort[NodePort Service<br/>mini-api-service]
      Api[mini-api Deployment<br/>2 replicas]
      DbSvc[ClusterIP Service<br/>db:5432]
      Postgres[PostgreSQL Deployment<br/>1 replica]
      Pvc[(PersistentVolumeClaim<br/>5 GiB)]
      Secret[Kubernetes Secret<br/>db-secret]
      NodePort --> Api
      Api -->|SQL| DbSvc --> Postgres --> Pvc
      Secret -. environment variables .-> Api
      Secret -. environment variables .-> Postgres
    end
    Tf[Terraform<br/>namespace, ConfigMap, quota]
    Ansible[Ansible<br/>Linux host configuration]
    Dev --> Compose
    Dev --> K8s
    Dev --> Tf
    Dev --> Ansible
```

### What each path does

- **Docker Compose** builds the Flask container, runs PostgreSQL, waits for its health check, and keeps database files in the `pgdata` volume.
- **Kubernetes** runs two API replicas and a single PostgreSQL replica. The API is exposed through a NodePort Service. Database credentials come from a pre-created Secret.
- **Terraform** creates the `staging` namespace, an `app-config` ConfigMap, and a ResourceQuota. It does not install the workloads.
- **Ansible** configures a Linux host by creating a `devops` user and `/opt/devops-mini-platform`, then writes a platform configuration file.

## Continuous Integration (CI)

Every push and pull request targeting `main` triggers the GitHub Actions workflow in `.github/workflows/ci.yml`, which automatically validates:

- **Application & Container:** Python syntax/linting and `app/Dockerfile` build verification.
- **Kubernetes Manifests:** YAML syntax and schema validation across `k8s/`.
- **Infrastructure as Code:** Terraform formatting (`terraform fmt -check`) and configuration validation (`terraform validate`), plus Ansible playbook syntax checks.

## Repository layout

| Path | Purpose |
|---|---|
| `.github/workflows/ci.yml` | GitHub Actions CI pipeline for linting, IaC validation, and Docker build checks |
| `app/app.py` | Flask dashboard, visit counter, and database-backed health endpoint |
| `app/Dockerfile` | Builds the Python 3.11 application image |
| `app/requirements.txt` | Flask and PostgreSQL driver dependencies |
| `docker-compose.yml` | Local Flask and PostgreSQL stack |
| `k8s/app.yaml` | API Deployment and NodePort Service |
| `k8s/postgres.yaml` | PostgreSQL Deployment, Service, and persistent volume claim |
| `terraform/` | Kubernetes namespace, ConfigMap, quota, provider, variables, and outputs |
| `ansible/` | Linux host configuration playbook and inventory |

## Application routes

| Route | Behavior |
|---|---|
| `GET /` | Renders the dashboard, records a visit in PostgreSQL, and displays the serving container or Pod hostname |
| `GET /health` | Queries PostgreSQL and returns JSON status for Kubernetes probes |

## Requirements

- Docker Desktop with Docker Compose
- `kubectl` and a reachable Kubernetes cluster
- `kind` for the local Kubernetes image workflow below
- Terraform and Ansible for those demonstrations
- A Kubernetes Secret named `db-secret` in `staging` with keys `DB_NAME`, `DB_USER`, and `DB_PASS`
- A default Kubernetes StorageClass able to provision a 5 GiB `ReadWriteOnce` claim

## Credentials and local setup

Credentials belong in a local `.env` file, which is ignored by Git. Start from the placeholder file and set a unique password locally:

```powershell
Copy-Item .env.example .env
notepad .env
```

Do not commit `.env` or paste its contents into chat. The `.env.example` file contains placeholders only.

If this project or its previous version has already been pushed, treat the old hard-coded database credential as exposed: rotate it before publishing further changes. For an existing Compose database volume, changing `.env` alone does not change the password stored inside PostgreSQL. Start the database, open a local prompt, and use PostgreSQL's interactive `\password` command to rotate the existing role, which avoids putting the new password in shell history:

```powershell
docker compose exec db sh -c 'psql -U "$POSTGRES_USER" -d "$POSTGRES_DB"'
```

At the `psql` prompt, run `\password` and follow the hidden prompts. Then ensure `.env` has the same new password and restart the API. If this is a fresh volume, the PostgreSQL image initializes the database from the values in `.env`.

## Run with Docker Compose

From the repository root, after setting `.env`:

```powershell
docker compose up --build
```

Open [http://localhost:5000](http://localhost:5000). Stop the services while retaining database data with:

```powershell
docker compose down
```

## Deploy to Kubernetes

Terraform is configured for the `kind-kind` context. Confirm the intended context and node before applying anything:

```powershell
kubectl config current-context
kubectl get nodes
```

Create the namespace and supporting infrastructure with Terraform:

```powershell
terraform -chdir=terraform init
terraform -chdir=terraform plan
terraform -chdir=terraform apply
```

Create or update `db-secret` in `staging` from the ignored local `.env` file:

```powershell
kubectl create secret generic db-secret --from-env-file=.env --namespace=staging --dry-run=client -o yaml | kubectl apply -f -
```

This command reads the local file without printing its values. For production, use a managed secret solution and enable encryption at rest in the cluster.

Build and load the image into the kind cluster. The Deployment uses `imagePullPolicy: Never`, so the nodes need the image locally:

```powershell
docker build -t mini-api:v2 .\app
kind load docker-image mini-api:v2 --name kind
kubectl apply -f .\k8s\postgres.yaml
kubectl apply -f .\k8s\app.yaml
```

Check resources and rollouts:

```powershell
kubectl get pods,services,pvc -n staging
kubectl rollout status deployment/postgres-db -n staging
kubectl rollout status deployment/mini-api -n staging
```

Access the API locally with port forwarding:

```powershell
kubectl port-forward service/mini-api-service 5000:5000 -n staging
```

Then open [http://localhost:5000](http://localhost:5000).

> **Existing data:** The Kubernetes PostgreSQL manifest now uses a PVC. If an older Pod contains data only in its container filesystem, that data will not automatically move to the new PVC. Back up and migrate it before replacing a database that matters.

## Ansible

The inventory currently uses a local connection, so the playbook targets the machine where Ansible runs. Inspect the inventory and preview changes first:

```powershell
ansible-inventory -i .\ansible\inventory.ini --list
ansible -i .\ansible\inventory.ini platform_servers -m ping
ansible-playbook .\ansible\playbook.yml --check
ansible-playbook .\ansible\playbook.yml
```

SSH host key checking is enabled in the included Ansible configuration. Do not commit private SSH keys or credentials.

## Troubleshooting

| Symptom | Check |
|---|---|
| Compose says a variable is unset | Confirm `.env` exists locally and defines `DB_NAME`, `DB_USER`, and `DB_PASS`. |
| API cannot connect to PostgreSQL after password rotation | The credentials in PostgreSQL and `.env` must match; an existing database volume needs an interactive role password update. |
| Kubernetes Pod reports a missing Secret key | Check that `db-secret` exists in `staging` with all three expected keys. |
| Kubernetes cannot pull `mini-api:v2` | Build the image and load it into the selected kind cluster. |
| PVC remains Pending | Check that the cluster has a default StorageClass and inspect `kubectl describe pvc -n staging`. |
| Terraform acts on the wrong cluster | Confirm the `kind-kind` context configured in `terraform/providers.tf` before applying. |

## Next improvements

- Add resource requests/limits and a NetworkPolicy for Kubernetes workloads.
- Use a managed secret system for production deployments.
- Add database backup and restore documentation.

## Author

[omarsardina](https://github.com/omarsardina)