# 🚀 Azure Landing Zone using Terraform

A production-style Azure Landing Zone project built using **Terraform** with a **Parent-Child Module Architecture**. This project demonstrates Infrastructure as Code (IaC) principles, reusable modules, and Azure networking components.

---

## 📌 Project Overview

This project automates the deployment of Azure infrastructure using Terraform modules. It follows a modular architecture to improve scalability, maintainability, and code reusability.

---

## ☁️ Azure Services Used

- Resource Group
- Virtual Network (VNet)
- Subnets
- Network Security Groups (NSG)
- Network Interface (NIC)
- NAT Gateway
- Linux Virtual Machine
- Public IP
- Application Gateway 
- Internal Load Balancer 
- Azure Key Vault 
- Azure Bastion 

---

## 🏗️ Project Structure

Azure_landing_zone/
│
├── child_module/
│   ├── azurerm_rg/
│   ├── azurerm_vnet/
│   ├── azurerm_subnet/
│   ├── azurerm_nsg/
│   ├── azurerm_nic/
│   ├── azurerm_nat_gateway/
│   ├── azurerm_virtual_machine/
│   ├── azurerm_public_ip/
│   ├── azurerm_app_gateway/
│   ├── key_vault/
│   └── ...
│
├── parent_module/
│   ├── main.tf
│   ├── provider.tf
│   ├── variable.tf
│   ├── terraform.tfvars
│   └── terraform.lock.hcl
│
├── .gitignore
└── README.md
```

---

## 🛠️ Technologies Used

- Terraform
- Microsoft Azure
- Git & GitHub
- Visual Studio Code
- PowerShell

---

## 🚀 Deployment Steps

### Initialize Terraform

```bash
terraform init
```

### Validate Configuration

```bash
terraform validate
```

### Review Execution Plan

```bash
terraform plan
```

### Deploy Infrastructure

```bash
terraform apply
```

### Destroy Infrastructure

```bash
terraform destroy
```

---

## 📂 Features

- Modular Terraform Architecture
- Reusable Child Modules
- Infrastructure as Code (IaC)
- Azure Networking Components
- Secure Resource Deployment
- Easy to Scale and Maintain

---

## 🔒 Security Best Practices

- `.terraform` folder excluded using `.gitignore`
- Sensitive files excluded from GitHub
- Modular infrastructure design
- Ready for Azure Key Vault integration


Example:

```
Internet
     │
     ▼
Application Gateway
     │
Internal Load Balancer
     │
 ┌────┴────┐
 VM1      VM2
     │
    VNet
     │
Subnets + NSG + NAT Gateway
```


---

For security reasons, the actual VM administrator password is stored in Azure Key Vault and is not committed to GitHub.

## 📈 Future Enhancements

- Azure Key Vault
- Azure Bastion
- Azure Monitor
- Log Analytics Workspace
- Azure Firewall
- CI/CD Pipeline using GitHub Actions or Azure DevOps
- Terraform Remote Backend
- Terraform Workspaces

---








  