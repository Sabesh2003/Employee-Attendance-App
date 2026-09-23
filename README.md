# Employee Attendance App – AWS EKS & DevOps

A containerized Employee Attendance web application built with Flask and enhanced with DevOps and cloud infrastructure practices. The project demonstrates Docker containerization, Kubernetes deployment, Infrastructure as Code using Terraform, Amazon EKS, and AWS CloudWatch monitoring.

## 🚀 Project Overview

The application allows employees to mark attendance and view attendance records through a simple Flask-based web interface.

The application was containerized with Docker and prepared for deployment on Amazon EKS using Kubernetes. AWS infrastructure was provisioned using Terraform with a VPC, private/public subnets, NAT Gateway, IAM roles, security groups, and an EKS managed node group.

## 🛠️ Technologies Used

- Python
- Flask
- Docker
- Kubernetes
- Amazon EKS
- AWS VPC
- AWS IAM
- AWS CloudWatch
- Terraform
- Amazon Linux
- Git & GitHub

## ☁️ AWS Infrastructure

The infrastructure was provisioned using Terraform and includes:

- Amazon VPC
- Public and private subnets across multiple Availability Zones
- NAT Gateway
- Internet Gateway
- Security Groups
- IAM roles and policies
- Amazon EKS cluster
- EKS managed node group
- EKS control-plane logging with CloudWatch

## ☸️ Kubernetes Features

The application Kubernetes configuration includes:

- Deployment
- Service
- ServiceAccount
- RollingUpdate strategy
- Readiness probe
- Liveness probe
- CPU and memory resource requests/limits
- Kubernetes health endpoint

EKS add-ons configured:

- VPC CNI
- CoreDNS
- kube-proxy
- EKS Pod Identity Agent

## 🐳 Docker

The application is containerized using a lightweight Python image.

Docker configuration includes:

- Non-root application user
- Health check
- Optimized image build
- `.dockerignore`
- Python dependency installation
- Port 5000 exposure

## 📊 Monitoring

Amazon CloudWatch is configured for EKS control-plane logging, including:

- API server logs
- Audit logs
- Authenticator logs
- Controller Manager logs
- Scheduler logs

## 🔧 Infrastructure as Code

Terraform is used to provision and manage the AWS infrastructure.

This allows the complete cloud environment to be recreated consistently without manually configuring AWS resources.

## 📁 Project Structure

```text
Employee-Attendance-App/
│
├── app.py
├── Dockerfile
├── .dockerignore
├── requirements.txt
│
├── templates/
│   ├── index.html
│   └── records.html
│
├── k8s/
│   ├── deployment.yaml
│   ├── service.yaml
│   └── serviceaccount.yaml
│
└── terraform/
    ├── main.tf
    ├── variables.tf
    └── outputs.tf
