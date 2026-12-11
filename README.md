# Load-Balanced Web Cluster with Automated Provisioning, Configuration and Monitoring on AWS

**Course:** DEVOPS ADVANCE CONFIGURATION MANAGEMENT (INT333)  
**Student Name:** Bhawya Gulati  
**Registration No.:** 12312608  
**Faculty Mentor:** Ms. Puneet  
**Institution:** Lovely Professional University, School of AI and Emerging Technologies  

---

## 1. Project Overview
This project provisions, configures, and monitors a highly available, multi-AZ web cluster on AWS using:
- **Terraform (v1.8.x+)**: Infrastructure as Code (IaC) to provision VPC, Subnets (2 AZs), Internet Gateway, Route Tables, Security Groups, 4 EC2 instances (Ubuntu 22.04), and an Application Load Balancer (ALB).
- **Ansible (v2.16.x+)**: Configuration Management to automatically install and configure Nginx web servers with custom host identification pages, and set up Nagios Core 4 on the monitoring server with automated host/service definitions.
- **Nagios Core 4**: Continuous monitoring of all web server instances (ICMP ping check) and web services (`check_http`).
- **AWS Application Load Balancer**: High availability traffic distribution across multiple availability zones with automated health checking and target failover.

---

## 2. Directory Structure
```text
devops-project/
├── main.tf               # Terraform: full AWS infrastructure specification
├── playbook.yml          # Ansible: web servers + Nagios configuration plays
├── webservers.cfg.j2     # Jinja2 template: dynamic Nagios host & service definitions
├── inventory.ini         # Automatically generated inventory with public/private IPs
├── screenshots/          # Reference screenshots for Figures 2–17
└── README.md             # Project documentation and execution guide
```

---

## 3. Step-by-Step Execution Guide

### Step 1: Prerequisites & Key Pair Generation
Ensure the AWS CLI is configured with appropriate credentials and region (`ap-south-1`):
```bash
aws configure
```
Generate the dedicated RSA SSH key pair:
```bash
ssh-keygen -t rsa -b 4096 -f ~/.ssh/devops-key -N ""
```

### Step 2: Infrastructure Provisioning with Terraform
Initialize Terraform plugins and download the AWS provider:
```bash
cd devops-project
terraform init
```
Preview the planned infrastructure additions (22 resources to create):
```bash
terraform plan
```
Apply the configuration to provision AWS resources and generate `inventory.ini`:
```bash
terraform apply -auto-approve
```
View output endpoints:
```bash
terraform output load_balancer_url
terraform output nagios_url
```

### Step 3: Server Configuration with Ansible
Verify SSH connectivity across all four instances:
```bash
ansible all -i inventory.ini -m ping
```
Execute the configuration playbook to configure Nginx and Nagios Core:
```bash
ansible-playbook -i inventory.ini playbook.yml
```

### Step 4: Verification & High Availability Testing
1. **Load Balancing Verification**:
   Access the `load_balancer_url` in a browser and refresh to observe traffic distribution cycling through `server1`, `server2`, and `server3`.
2. **Monitoring Dashboard**:
   Access `http://<nagios_public_ip>/nagios4` with credentials:
   - **Username:** `nagiosadmin`
   - **Password:** `admin123`
   Verify that all 3 hosts are `UP` and HTTP services are `OK`.
3. **Fault Tolerance / Failure Simulation**:
   Simulate an outage by stopping Nginx on `server2`:
   ```bash
   ansible server2 -i inventory.ini -b -m service -a "name=nginx state=stopped"
   ```
   - Target group health check marks `server2` as unhealthy.
   - ALB routes requests only to `server1` and `server3` (zero downtime).
   - Nagios updates `server2` HTTP service to `CRITICAL` state.

### Step 5: Clean-up
Destroy all provisioned cloud resources to prevent ongoing cloud charges:
```bash
terraform destroy -auto-approve
```
