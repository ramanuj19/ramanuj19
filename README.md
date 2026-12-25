# Hi, I'm Ramanuj Singh 👋

### Azure DevOps & Cloud Infrastructure Engineer

I build modular **Terraform** infrastructure on **Microsoft Azure**, reusable
**Azure DevOps / GitHub Actions** CI/CD pipelines, and secure cloud-native
deployments focused on repeatability, clarity, and automation.

---

## Core Architecture Pattern

All infrastructure projects follow a clean **hub-and-consumer** model — common
Terraform modules and pipeline templates live in central repositories and are
referenced across environments with pinned versions:

```mermaid
flowchart LR
    Modules["azure-tf-module-hub<br/>(Versioned Child Modules v1.0.0)"]
    Templates["ado-infra-pipeline-kit<br/>(Reusable ADO YAML Templates)"]

    Modules -->|"?ref=v1.0.0"| NextOps["nextops-dashboard-infra<br/>dev / qa / prod"]
    Templates -->|"extends"| NextOps

    Bootstrap["azure-tfstate-bootstrap<br/>(Hardened Remote State)"] -.->|"tfstate"| NextOps
    KV["azure-keyvault-secrets-blueprint<br/>(RBAC + Audit Logs)"] -.->|"secrets"| NextOps
    AKS["azure-aks-gitops-platform<br/>(AKS + ACR + Monitor)"]
```

---

## Featured Infrastructure & DevOps Repositories

| Repository | Focus | Highlights |
| --- | --- | --- |
| [**`azure-tf-module-hub`**](https://github.com/ramanuj19/azure-tf-module-hub) | Central Terraform Modules | Reusable `for_each` child modules (RG, VNet, Subnet, Public IP, Linux VM + NIC + NSG), tagged **`v1.0.0`** |
| [**`ado-infra-pipeline-kit`**](https://github.com/ramanuj19/ado-infra-pipeline-kit) | CI/CD Pipeline Templates | Reusable Azure DevOps YAML stages: `init`, `validate`, `fmt`, `plan`, 24h manual approval gate, `apply` |
| [**`nextops-dashboard-infra`**](https://github.com/ramanuj19/nextops-dashboard-infra) | Multi-Env Azure Infra | `dev`, `qa`, and `prod` 2-tier VM topology (frontend `22/80`, backend `22/8000`) consuming central hub modules with zero committed secrets |
| [**`azure-tfstate-bootstrap`**](https://github.com/ramanuj19/azure-tfstate-bootstrap) | Remote State Foundation | Hardened Azure Storage backend (`TLS 1.2`, versioning, 14-day soft delete, private container, `CanNotDelete` lock) |
| [**`azure-aks-gitops-platform`**](https://github.com/ramanuj19/azure-aks-gitops-platform) | Kubernetes Platform | AKS (Azure CNI, managed identity) + ACR (`AcrPull` RBAC) + Log Analytics + sample K8s deployment |
| [**`azure-keyvault-secrets-blueprint`**](https://github.com/ramanuj19/azure-keyvault-secrets-blueprint) | Secrets Management | RBAC-enabled Azure Key Vault with purge protection, soft delete, and `AuditEvent` Log Analytics diagnostics |

### Other Repositories

- [**`azure-hr-portal`**](https://github.com/ramanuj19/azure-hr-portal) — Azure HR Portal project
- [**`Kuberneties_rama`**](https://github.com/ramanuj19/Kuberneties_rama) — Kubernetes guides and execution labs
- [**`ramanuj-terraform-ALZ`**](https://github.com/ramanuj19/ramanuj-terraform-ALZ) — Azure Landing Zone Terraform experiments
- [**`docker-codespace`**](https://github.com/ramanuj19/docker-codespace) — Containerization and Docker practice

---

## Tech Stack

**Cloud:**
![Azure](https://img.shields.io/badge/Microsoft_Azure-0078D4?style=for-the-badge&logo=microsoft-azure&logoColor=white)

**IaC & Config:**
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=for-the-badge&logo=terraform&logoColor=white)
![YAML](https://img.shields.io/badge/YAML-CB171E?style=for-the-badge&logo=yaml&logoColor=white)

**CI/CD & Containers:**
![Azure DevOps](https://img.shields.io/badge/Azure_DevOps-0078D7?style=for-the-badge&logo=azure-devops&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=github-actions&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)

**Monitoring & Security:**
![Azure Monitor](https://img.shields.io/badge/Azure_Monitor-0089D6?style=for-the-badge&logo=microsoft-azure&logoColor=white)
![Azure Key Vault](https://img.shields.io/badge/Key_Vault-FFB900?style=for-the-badge&logo=microsoft-azure&logoColor=black)

---

## GitHub Activity

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=ramanuj19&show_icons=true&theme=tokyonight&hide_border=true" alt="Ramanuj GitHub Stats" />
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=ramanuj19&layout=compact&theme=tokyonight&hide_border=true" alt="Top Languages" />
</p>

<!-- Add your LinkedIn / email badge here when ready -->
