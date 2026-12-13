# 🚀 Job Harvestor: New Mac Deployment Guide

This guide covers setting up and running the Distributed Job Harvestor on a fresh macOS environment.

## 1. Prerequisites (Installation)

Open your terminal and run:

```bash
# Install Homebrew (if not installed)
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Install core tools
brew install minikube kubectl docker docker-compose

# Start Minikube with Docker driver (recommended for Mac)
minikube start --driver=docker --cpus=4 --memory=8192
```

## 2. Environment Setup

Configure your terminal to use the Minikube Docker environment (this allows the cluster to "see" your locally built images):

```bash
eval $(minikube docker-env)
```

## 3. Build Docker Images

Build the core system components from the project root:

```bash
# Build API Dashboard
docker build -t jobharvestor-api:latest -f Dockerfile.producer .

# Build Distributed Consumers (Discovery & Detail)
docker build -t jobharvestor-consumer:latest -f Dockerfile.consumer .
```

## 4. Deploy the Unified Stack

### Create deployment secrets

Before the first rollout of these manifests, create these Secrets in the workloads' namespace. The PostgreSQL server and each client share the PostgreSQL Secret. Grafana has its own credentials.

```bash
(
  set -eu
  umask 077
  secret_dir="$(mktemp -d)"
  trap 'rm -f "$secret_dir/postgres-password" "$secret_dir/grafana-password"; rmdir "$secret_dir"' EXIT

  postgres_password="$(openssl rand -hex 32)"
  grafana_password="$(openssl rand -hex 32)"
  printf '%s' "$postgres_password" > "$secret_dir/postgres-password"
  printf '%s' "$grafana_password" > "$secret_dir/grafana-password"

  kubectl create secret generic jobharvestor-postgres \
    --from-file=password="$secret_dir/postgres-password"
  kubectl create secret generic jobharvestor-grafana \
    --from-literal=username=jobharvestor-admin \
    --from-file=password="$secret_dir/grafana-password"
)
```

For subsequent deployments, reuse the existing Secrets. The split manifests under `k8s/` use the same `jobharvestor-postgres` Secret.

### Upgrade an existing deployment

Back up PostgreSQL and any Grafana state you need to keep before rolling out the changes. The supplied deployments use pod-local storage, so replacing a pod can discard its data. For an existing PostgreSQL instance from these manifests, export the database from the old pod and verify that the backup can be restored before rollout.

If your deployment mounts persistent storage, update the existing PostgreSQL role password to match the Secret, switch TCP client rules in `pg_hba.conf` to `scram-sha-256`, and reload PostgreSQL in the same maintenance window as the client rollout. The image settings configure only new PostgreSQL data directories. Grafana likewise uses its Secret to initialize the account on its first run. Change any existing administrator credentials in Grafana before rolling out against a retained Grafana database. Remove any old remote Grafana port forwards alongside the rollout.

### Apply the manifests

```bash
kubectl apply -f jobharvestor-stack.yaml
```

Wait a minute for all pods to reach `Running` state:
```bash
kubectl get pods --watch
```

## 5. Access the System (Port Forwarding)

Run these in separate terminal windows (or as background processes):

```bash
# API Dashboard
kubectl port-forward service/api-dashboard 8080:8080 --address 0.0.0.0

# Grafana Monitoring
kubectl port-forward --address=127.0.0.1 service/grafana 3000:3000
```

- **Dashboard**: [http://localhost:8080](http://localhost:8080)
- **Grafana**: [http://localhost:3000](http://localhost:3000). Sign in using the username and password in `jobharvestor-grafana`. If you generated the password above, retrieve it in a private terminal with `kubectl get secret jobharvestor-grafana -o jsonpath='{.data.password}' | openssl base64 -d -A`.

---

### 🛠️ Troubleshooting

- **Connection Refused**: Ensure `eval $(minikube docker-env)` was run before building images.
- **PostgreSQL connection errors**: Check the PostgreSQL pod with `kubectl get pods -l app=postgres`. Confirm the Secret exists in the workloads' namespace and that its password matches the active PostgreSQL role.
- **Clean slate**: To wipe everything and start fresh, run `kubectl delete -f jobharvestor-stack.yaml`.
