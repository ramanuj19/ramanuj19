# Hi, I'm Ramanuj Singh 👋

### Azure DevOps, Platform & DevSecOps Engineer

I build modular **Terraform** infrastructure on **Microsoft Azure**, reusable
**Azure DevOps / GitHub Actions** pipelines, **DevSecOps security gates**
(`Gitleaks`, `TFLint`, `Checkov`, `Trivy`), and both **monolithic &
microservices** cloud-native deployments.

---

## Platform & DevSecOps Architecture

```mermaid
flowchart LR
    Modules["azure-tf-module-hub<br/>(Modules v1.0.0)"]
    Templates["ado-infra-pipeline-kit<br/>(ADO YAML Templates)"]
    Security["azure-devsecops-security-baseline<br/>(Gitleaks · TFLint · Checkov · Trivy)"]

    Modules -->|"?ref=v1.0.0"| NextOps["nextops-dashboard-infra<br/>dev / qa / prod"]
    Templates -->|"extends"| NextOps
    Security -.->|"workflow_call / policy"| NextOps

    Bootstrap["azure-tfstate-bootstrap"] -.->|"tfstate"| NextOps
    KV["azure-keyvault-secrets-blueprint"] -.->|"secrets"| NextOps

    Mono["azure-monolith-webapp-devsecops<br/>(Node.js + App Service + PostgreSQL)"]
    Micro["azure-microservices-devsecops-lab<br/>(3 FastAPI Services + K8s)"]
    AKS["azure-aks-gitops-platform<br/>(AKS + ACR + Monitor)"]

    Micro --> AKS
    Security -.->|"scans"| Mono
    Security -.->|"scans"| Micro
```

---

## Featured Repositories

### Core Platform & Reusable Building Blocks

| Repository | Focus | Highlights |
| --- | --- | --- |
| [**`azure-tf-module-hub`**](https://github.com/ramanuj19/azure-tf-module-hub) | Central Terraform Modules | Reusable `for_each` child modules (RG, VNet, Subnet, Public IP, Linux VM + NIC + NSG), tagged **`v1.0.0`**, DevSecOps CI |
| [**`ado-infra-pipeline-kit`**](https://github.com/ramanuj19/ado-infra-pipeline-kit) | ADO Pipeline Templates | Reusable YAML stages + **TFLint / Gitleaks / Checkov / Trivy** security scan template |
| [**`azure-devsecops-security-baseline`**](https://github.com/ramanuj19/azure-devsecops-security-baseline) | Infra & Pipeline Security | Reusable `workflow_call` security scans, `.pre-commit-config.yaml`, `.gitleaks.toml`, Azure Policy governance |
| [**`azure-tfstate-bootstrap`**](https://github.com/ramanuj19/azure-tfstate-bootstrap) | Remote State Foundation | Hardened Storage backend (`TLS 1.2`, versioning, 14d soft delete, `CanNotDelete` lock) |
| [**`azure-keyvault-secrets-blueprint`**](https://github.com/ramanuj19/azure-keyvault-secrets-blueprint) | Secrets Management | RBAC-enabled Azure Key Vault with purge protection & `AuditEvent` Log Analytics diagnostics |

### End-to-End Application & Platform Projects

| Repository | Architecture | Stack & Security |
| --- | --- | --- |
| [**`nextops-dashboard-infra`**](https://github.com/ramanuj19/nextops-dashboard-infra) | Multi-Env 2-Tier VMs | `dev`/`qa`/`prod` (frontend `22/80`, backend `22/8000`), zero committed secrets, DevSecOps scans |
| [**`azure-monolith-webapp-devsecops`**](https://github.com/ramanuj19/azure-monolith-webapp-devsecops) | **Monolithic** | Node.js Express monolith + non-root Dockerfile + Azure App Service & PostgreSQL + Gitleaks/Trivy/Checkov CI |
| [**`azure-microservices-devsecops-lab`**](https://github.com/ramanuj19/azure-microservices-devsecops-lab) | **Microservices** | 3 FastAPI services (`api-gateway`, `catalog`, `orders`) + Compose + hardened K8s manifests + matrix Trivy/Checkov CI |
| [**`azure-aks-gitops-platform`**](https://github.com/ramanuj19/azure-aks-gitops-platform) | **Kubernetes / AKS** | AKS (Azure CNI, managed identity) + ACR (`AcrPull` RBAC) + Log Analytics + sample K8s deployment |

### Earlier Practice & Experiments

- [**`azure-hr-portal`**](https://github.com/ramanuj19/azure-hr-portal) — Azure HR Portal project
- [**`Kuberneties_rama`**](https://github.com/ramanuj19/Kuberneties_rama) — Kubernetes guides and execution labs
- [**`ramanuj-terraform-ALZ`**](https://github.com/ramanuj19/ramanuj-terraform-ALZ) — Azure Landing Zone Terraform experiments
- [**`docker-codespace`**](https://github.com/ramanuj19/docker-codespace) — Containerization and Docker practice

---

## Tech Stack & Security Tooling

**Cloud & IaC:**
![Azure](https://img.shields.io/badge/Microsoft_Azure-0078D4?style=for-the-badge&logo=microsoft-azure&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=for-the-badge&logo=terraform&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)

**CI/CD:**
![Azure DevOps](https://img.shields.io/badge/Azure_DevOps-0078D7?style=for-the-badge&logo=azure-devops&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=github-actions&logoColor=white)

**DevSecOps & Security:**
![Gitleaks](https://img.shields.io/badge/Gitleaks-Secret_Scanning-1E293B?style=for-the-badge)
![TFLint](https://img.shields.io/badge/TFLint-IaC_Linting-7B42BC?style=for-the-badge)
![Checkov](https://img.shields.io/badge/Checkov-Compliance-0EA5E9?style=for-the-badge)
![Trivy](https://img.shields.io/badge/Trivy-Container_%26_IaC_Scan-1904DA?style=for-the-badge)
![Key Vault](https://img.shields.io/badge/Azure_Key_Vault-FFB900?style=for-the-badge&logo=microsoft-azure&logoColor=black)

---

## GitHub Activity

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=ramanuj19&show_icons=true&theme=tokyonight&hide_border=true" alt="Ramanuj GitHub Stats" />
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=ramanuj19&layout=compact&theme=tokyonight&hide_border=true" alt="Top Languages" />
</p>

<!-- Add your LinkedIn / email badge here when ready -->
