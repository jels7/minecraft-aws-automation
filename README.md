# Automated Minecraft Server Deployment on AWS

## Overview

This project automates the deployment and configuration of a Minecraft Java Edition server using Infrastructure as Code (IaC) and configuration management tools. Instead of manually creating cloud resources and configuring the server, the entire process is performed through Terraform and Ansible.

Terraform is responsible for provisioning AWS infrastructure, including the EC2 instance and security group. Ansible then connects to the instance and configures the operating system, installs Java, downloads the Minecraft server, accepts the EULA, creates a systemd service, and starts the server automatically.

The result is a repeatable deployment pipeline that can create a fully functional Minecraft server with minimal manual intervention.

---

# Requirements

Before running the deployment pipeline, the following tools and configurations are required.

## Software Requirements

Install the following software:

* Terraform
* Ansible
* AWS CLI
* Git
* Nmap (for verification)
* WSL Ubuntu or a Linux environment

### Terraform

https://developer.hashicorp.com/terraform/downloads

### AWS CLI

https://aws.amazon.com/cli/

### Ansible

https://docs.ansible.com/

### Nmap

https://nmap.org/download.html

---

## AWS Requirements

An active AWS Academy Learner Lab session is required.

The user must have:

* AWS Access Key ID
* AWS Secret Access Key
* AWS Session Token
* AWS Region (us-east-1)

These credentials can be obtained from the AWS Academy Learner Lab AWS Details page.

---

## Environment Configuration

Configure AWS credentials using the AWS CLI:

```bash
aws configure
```

Provide:

* AWS Access Key ID
* AWS Secret Access Key
* Region: us-east-1
* Output Format: json

Configure the temporary session token:

```bash
export AWS_SESSION_TOKEN="<session-token>"
```

The user must also download the AWS Academy PEM key file and update the Ansible inventory file with the correct path.

---

# Deployment Pipeline

```text
+------------------+
| AWS Credentials  |
+--------+---------+
         |
         v
+------------------+
| Terraform Apply  |
+--------+---------+
         |
         v
+---------------------------+
| Create EC2 Infrastructure |
+--------+------------------+
         |
         v
+------------------+
| Ansible Playbook |
+--------+---------+
         |
         v
+---------------------------+
| Configure Minecraft Host |
| Install Java             |
| Download Server          |
| Accept EULA              |
| Create Service           |
+--------+------------------+
         |
         v
+------------------+
| Minecraft Server |
+--------+---------+
         |
         v
+------------------+
| Nmap Validation  |
+------------------+
```

---

# Deployment Commands

## Initialize Terraform

Downloads the required Terraform providers and prepares the working directory.

```bash
cd terraform
terraform init
```

---

## Review Infrastructure Changes

Displays the resources Terraform will create before deployment.

```bash
terraform plan
```

---

## Deploy Infrastructure

Creates the EC2 instance and security group in AWS.

```bash
terraform apply
```

---

## Retrieve Public IP Address

Displays the public IP address of the deployed instance.

```bash
terraform output
```

---

## Run Ansible Configuration

Connects to the EC2 instance and configures the Minecraft server automatically.

```bash
ansible-playbook -i ansible/inventory.ini ansible/playbook.yml
```

---

## Verify Server Availability

Uses Nmap to verify that the Minecraft server is listening on port 25565.

```bash
nmap -sV -Pn -p T:25565 <public-ip-address>
```

Expected result:

```text
25565/tcp open minecraft
```

---

# Connecting to the Minecraft Server

After deployment completes successfully:

1. Open Minecraft Java Edition.
2. Select Multiplayer.
3. Click Add Server or Direct Connection.
4. Enter the public IP address of the EC2 instance.
5. Connect to the server.

Example:

```text
13.221.91.212:25565
```

If the server is running correctly, Minecraft will display the server information and allow players to join.

---

# Validation

Successful deployment can be verified through:

* Terraform successfully creating AWS resources
* Ansible completing without errors
* Nmap reporting port 25565 as open
* Minecraft clients successfully connecting to the server

These validation steps confirm that both the infrastructure provisioning and server configuration portions of the pipeline executed successfully.
