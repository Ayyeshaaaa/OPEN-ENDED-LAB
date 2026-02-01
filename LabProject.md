# Lab Project – Terraform + Ansible Roles  
## Nginx Frontend with 3 Backend HTTPD Servers (HA + Auto-Config)

---

## 1. Project Overview

This lab project implements **Infrastructure as Code (IaC)** and **Configuration Management**
using **Terraform** and **Ansible**, integrated into a single automated workflow.

### Terraform is responsible for:
- Creating AWS networking components (VPC, subnet, route table, internet gateway)
- Launching EC2 instances using reusable modules

### Ansible is responsible for:
- Installing and configuring Apache (HTTPD) on backend servers
- Installing and configuring Nginx on the frontend server
- Acting as a reverse proxy / load balancer in front of three backend servers

Terraform automatically triggers Ansible after infrastructure creation,
so no manual configuration steps are required.

---

## 2. High-Level Architecture

### Frontend
- 1 EC2 instance
- Nginx configured as a reverse proxy
- Receives client traffic and forwards requests to backend servers

### Backend
- 3 EC2 instances
- Apache (HTTPD) installed
- Each backend serves a dynamic page showing:
  - Backend public IP
  - Backend private IP
- One backend effectively acts as a backup when others are unavailable

### Automation Flow

```text
terraform apply
      ↓
AWS infrastructure created
      ↓
Inventory generated automatically
      ↓
Ansible runs via Terraform (null_resource)

### Project Structure
.
├── README.md
├── Lab-Project-Frontend-Backend-Nginx-HA.md
│
├── ansible/
│   ├── ansible.cfg
│   ├── inventory/
│   │   ├── hosts
│   │   ├── hosts.tpl
│   │   └── generated_hosts.ini
│   ├── playbooks/
│   │   └── site.yaml
│   └── roles/
│       ├── backend/
│       │   ├── tasks/main.yml
│       │   ├── handlers/main.yml
│       │   └── templates/backend_index.html.j2
│       ├── frontend/
│       │   ├── tasks/main.yml
│       │   ├── handlers/main.yml
│       │   └── templates/nginx_frontend.conf.j2
│       └── common/
│           └── tasks/main.yml
│
├── main.tf
├── locals.tf
├── variables.tf
├── outputs.tf
├── terraform.tfvars
│
├── modules/
│   ├── subnet/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   └── outputs.tf
│   └── webserver/
│       ├── main.tf
│       ├── variables.tf
│       └── outputs.tf
│
├── screenshots/

---

## 4. Terraform Module Design

### modules/subnet

This module is responsible for **all AWS networking components**, including:

- VPC  
- Public subnet  
- Internet Gateway  
- Route table and route table associations  
- Security groups  

The subnet module is consumed by the **root Terraform configuration** and provides
networking resources required by all EC2 instances.

---

### modules/webserver

This module is responsible for **creating EC2 instances**.

It is used to launch:

- 1 frontend EC2 instance  
- 3 backend EC2 instances  

Instance roles (frontend / backend) are controlled using **variables and instance counts**
defined in the root Terraform configuration.

---

## 5. Ansible Role Design

### common role

- Shared configuration applied to all servers  
- Contains base tasks required before role-specific setup

---

### backend role

- Installs Apache (HTTPD)  
- Enables and starts the HTTPD service  
- Deploys a backend HTML page using a Jinja2 template  
- Each backend displays its public and private IP address

---

### frontend role

- Installs Nginx  
- Enables and starts the Nginx service  
- Configures Nginx as a reverse proxy  
- Uses a template to load-balance traffic across backend servers

---

## 6. Prerequisites

Ensure the following tools and configurations are available:

- Terraform (v1.x or later)  
- Ansible  
- AWS CLI  
- AWS credentials configured in `~/.aws/credentials`  
- SSH key pair for EC2 access  
- Internet access enabled for EC2 instances  

---

## 7. How to Run the Project

### Step 1: Initialize Terraform
```bash
- terraform init

### Step 2: Review the execution plan
- terraform plan

### Step 3: Apply infrastructure and configuration
- terraform apply -auto-approve

---

### Important:

- Ansible runs automatically during terraform apply

- Do not run ansible-playbook manually

---

### 8. Verification
## Backend Verification

- Access each backend public IP directly

- Confirm the Apache page displays:

- Backend public IP

- Backend private IP

- Frontend Load Balancing Verification

- Access the frontend public IP

- Refresh the browser multiple times

- Different backend IPs should appear, confirming load balancing

- Backup Backend Verification

- If one backend becomes unavailable, traffic continues to be served
by the remaining backend instances

---

### 9. Assumptions and Limitations

- Designed for lab and development purposes only

- Single frontend instance (no high availability on frontend)

- No SSL / HTTPS configuration

- No autoscaling groups or health checks

- Terraform state stored locally

- Security rules are minimal and lab-focused

---

### 10. Cleanup

- To remove all AWS resources created by this project:

- terraform destroy -auto-approve

### 11. Documentation and Evidence

---

- Screenshots are provided in the screenshots/ directory, including:

- Terraform apply output

- Frontend browser output

- Backend browser output

These screenshots serve as verification that the lab objectives were successfully completed.