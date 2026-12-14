# Azure DevOps + Docker + ACR + AKS

A Python app built into a Docker image, stored in Azure Container Registry,
and deployed to Azure Kubernetes Service (AKS).

## Flow
Repo -> Azure Pipeline -> Docker image -> ACR -> AKS -> public IP

## Files
- app.py: the Python app
- Dockerfile: builds the image
- k8s.yaml: Kubernetes Deployment and Service
- azure-pipelines.yml: CI/CD pipeline
