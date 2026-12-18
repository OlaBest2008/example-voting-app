# Example Voting App - AKS Deployment

This repository contains my Capstone 1 deployment of the 5-service voting application (`vote`, `result`, `worker`, `redis`, and `db`) on Azure Kubernetes Service (AKS). I hardened the container images, set up a GitHub Actions pipeline with Trivy scanning, packaged everything into one Helm chart, and provisioned the cluster with Terraform.

## Services

- `vote`: Python/Flask frontend exposed via LoadBalancer (port 80 to 8080)
- `result`: Node.js/Express frontend showing live vote counts via LoadBalancer (port 80 to 8080)
- `worker`: .NET background service that pulls votes from Redis and writes them to Postgres
- `redis`: Redis 7.4 Alpine queue for incoming votes (port 6379)
- `db`: PostgreSQL 15.10 Alpine database for storing vote records (port 5432)

## What I Built

- Container hardening: Pinned base image versions, added `.dockerignore` files, switched containers to run as non-root users, and moved the web apps off privileged ports to 8080.
- CI/CD (`.github/workflows/ci-cd.yml`): Builds the images on push, runs Trivy vulnerability scans, and publishes them to GitHub Container Registry under `ghcr.io/olabest2008/`.
- Helm chart (`helm/voting-app/`): Combined all 5 deployments, services, and `db-secret` into a single chart controlled from `values.yaml`.
- Terraform (`terraform-aks/main.tf`): Provisions a 2-node AKS cluster on the free tier in an allowed Azure for Students region using the `azurerm` provider (`~> 4.0`).

## Notes & Fixes

- The worker binary was compiled for .NET 7 while the runtime image uses .NET 8, so I set `DOTNET_ROLL_FORWARD=Major` on the worker deployment so it runs without crashing.
- Make sure the GHCR packages (`voting-vote`, `voting-result`, `voting-worker`) are set to Public before deploying to AKS, or add an `imagePullSecret`.

## How to Deploy

Provision the cluster with Terraform and pull the credentials:

```bash
cd terraform-aks
terraform init
terraform apply -auto-approve
az aks get-credentials --resource-group voting-app-rg --name voting-app-aks --overwrite-existing
kubectl get nodes