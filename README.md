# Kubernetes GitOps Portfolio (Minikube + GitHub Actions + GHCR + ArgoCD)

An end-to-end GitOps CI/CD pipeline built for local Kubernetes (Minikube) to demonstrate automated container builds, immutable image tagging, manifest write-backs, and declarative continuous delivery.

## Architecture & Flow

```text
Developer (git push to main)
        │
        ▼  (path filter: app/**)
GitHub Actions (.github/workflows/ci-cd.yaml)
        │
        ├─► Build Docker image & push to GHCR (ghcr.io/mathavan369/k8s-gitops-portfolio:<short-sha>)
        └─► Update image tag in k8s/deployment.yaml & commit with [skip ci]
                │
                ▼
        GitHub Repository (main)
                │
                ▼  (automated sync, prune, selfHeal)
        ArgoCD (argocd-app/argocd-app.yaml)
                │
                ▼
        Minikube Cluster (Deployment + Service + readinessProbe + resource limits)
