# Cloud-Native Web Application on AWS

## Overview

This repository serves as a **central overview** of a cloud-native web application deployed on AWS.  
The project demonstrates how **infrastructure**, **backend services**, and **serverless components** can be designed and deployed together using modern cloud and DevOps practices.

Each major component of the system is implemented in a **separate repository**, allowing clear separation of responsibilities and independent development.

---

## System Design

The application follows a **modular cloud-native architecture** consisting of:

- Infrastructure provisioning using **Infrastructure as Code (Terraform)**
- Backend REST API built with **Python** and backed by **MySQL**
- Serverless workflows for **asynchronous processing**
- **CI/CD automation** for consistent deployments

This design enables scalability, maintainability, and production-style cloud deployments.

---

## High-Level Architecture

At a high level, the system works as follows:

- Client requests are routed through a **load-balanced endpoint**
- Backend services run on **EC2 instances** inside a **VPC**
- Application data is stored in **Amazon RDS (MySQL)**
- Asynchronous events are handled using **AWS Lambda** and **Amazon SNS**
- Logs and metrics are collected using **Amazon CloudWatch**

---

## Repositories Overview

### 1. Infrastructure – Terraform (IaC)

**Repository:** `tf-aws-infra`

This repository provisions and manages all AWS resources required for the application.

**Key responsibilities:**
- VPC with public and private subnets  
- EC2 instances behind an Application Load Balancer  
- Auto Scaling Groups for availability  
- Amazon RDS (MySQL) for persistent storage  
- Amazon S3 for object storage  
- Routing, security groups, and networking  
- CloudWatch logs and metrics  

🔗 **Repo link:** [tf-aws-infra](https://github.com/Sushma-Kunjangada-Arun-Iac/tf-aws-infra.git)

---

### 2. Backend Application – Python REST API

**Repository:** `webapp`

This repository contains the backend application logic.

**Key responsibilities:**
- Stateless REST APIs built using Python  
- MySQL database integration via Amazon RDS  
- Health check endpoint for service monitoring  
- Environment-based configuration  
- Designed to run on EC2 instances provisioned by Terraform  

🔗 **Repo link:** [webapp](https://github.com/Sushma-Kunjangada-Arun-Iac/webapp.git)

---

### 3. Serverless Automation – Email Verification

**Repository:** `serverless`

This repository implements asynchronous processing using AWS serverless services.

**Key responsibilities:**
- AWS Lambda function triggered via Amazon SNS  
- Processing user registration events  
- Sending verification emails  
- Decoupled event-driven workflow  

🔗 **Repo link:** [serverless](https://github.com/Sushma-Kunjangada-Arun-Iac/serverless.git)

---

## CI/CD and Automation

- **GitHub Actions** used for continuous integration  
- Automated validation and deployment workflows  
- Infrastructure and application deployments follow **IaC principles**  
- Enables repeatable and consistent cloud deployments  

---

## Technology Stack

- **Cloud:** AWS (EC2, RDS, S3, ALB, Auto Scaling, Route 53, Lambda, SNS, CloudWatch)  
- **Backend:** Python, REST APIs  
- **Database:** MySQL  
- **Infrastructure:** Terraform  
- **CI/CD:** GitHub Actions  
- **Architecture:** Cloud-Native, Event-Driven, Modular  

---

## Project Goal

The goal of this project is to demonstrate:

- Real-world AWS infrastructure provisioning  
- Backend API deployment in a cloud environment  
- Event-driven serverless workflows  
- CI/CD-driven cloud automation  
- Production-style cloud architecture fundamentals  
