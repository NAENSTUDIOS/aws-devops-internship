# AWS DevOps Mentorship

[![AWS](https://img.shields.io/badge/AWS-Cloud%20Infrastructure-orange?logo=amazon-aws)](https://aws.amazon.com/)
[![Cloud Security](https://img.shields.io/badge/Focus-Cloud%20Security-1f6feb)](https://aws.amazon.com/security/)
[![Docker](https://img.shields.io/badge/Docker-Containerization-2496ED?logo=docker&logoColor=white)](https://www.docker.com/)
[![Amazon ECS](https://img.shields.io/badge/Amazon%20ECS-Containers-FF9900?logo=amazon-aws)](https://aws.amazon.com/ecs/)
[![Amazon RDS](https://img.shields.io/badge/Amazon%20RDS-PostgreSQL-527FFF?logo=amazon-aws)](https://aws.amazon.com/rds/)
[![Amazon S3](https://img.shields.io/badge/Amazon%20S3-Replication-569A31?logo=amazon-aws)](https://aws.amazon.com/s3/)

## What this repository is

This is my working record from a DevOps Mentorship Program. It follows an application from Linux and AWS fundamentals through network design, container deployment, database integration, availability, and cross-region data protection.

The security objective is consistent throughout the work: understand where traffic is allowed, which identity can perform an action, where data is stored, how failures are handled, and how each decision can be validated.

## Progress

| Task | Subject | Status |
|---|---|---|
| [Building the AWS and Linux foundation](Task-1/) | AWS fundamentals, Linux administration, and network diagnostics | Documented |
| [Designing the AWS infrastructure foundation](Task-2/) | VPC, subnets, routing, IAM, security groups, EC2, and ALB validation | Documented |
| [Deploying the containerized e-commerce application](Task-3/) | Docker, private ECR, ECS, RDS PostgreSQL, health checks, and auto scaling | Documented |
| [Building the production application environment](Task-4/) | ECS redundancy, Multi-AZ RDS, ALB validation, and S3 replication | Documented |
| [Implementing the multi-tier production deployment](Task-5/) | VPC segmentation, EC2/AMI, ALB, private RDS, ECR, ECS, and auto scaling | Documented |
| [Automating blue/green ECS deployments](Task-6/) | CodeBuild, ECR, ECS, CodeDeploy, CodePipeline, and ALB traffic shifting | Pipeline stages verified green; remaining deployment evidence pending |
| [Adding pipeline security and observability](Task-7/) | Build scans, AWS Config, VPC Flow Logs, CloudWatch, SNS, and EventBridge | Partially evidenced; scan details and handover verification pending |

## Repository layout

```text
aws-devops-mentorship/
├── README.md
├── Task-1/
│   ├── README.md
│   └── screenshots/
├── Task-2/
│   ├── README.md
│   └── screenshots/
├── Task-3/
│   ├── README.md
│   ├── Commands.md
│   └── screenshots/
├── Task-4/
│   ├── README.md
│   ├── Commands.md
│   └── screenshots/
├── Task-5/
├── Task-6/
│   ├── README.md
│   └── Commands.md
└── Task-7/
    ├── README.md
    ├── Commands.md
    └── screenshots/
```

## Current technical scope

- Linux command-line administration and service control
- VPC segmentation, subnets, route tables, and internet connectivity
- IAM roles, policies, and least-privilege thinking
- Security-group traffic boundaries
- Docker image creation and private ECR distribution
- ECS service deployment and task redundancy
- PostgreSQL on Amazon RDS with Multi-AZ configuration
- Application Load Balancer validation
- S3 cross-region replication from Mumbai to Singapore
- Blue/green deployment and CI/CD pipeline design for ECS
- Infrastructure compliance, network flow logging, alarms, and dashboards
- Evidence-based troubleshooting with AWS CLI and ECS Exec

## Portfolio note

This repository is intentionally written as an engineering log, not a collection of generic cloud claims. Each task records the configuration, checks, and evidence available so far, and calls out what remains unverified. Screenshots are added as evidence is supplied.

## GitHub About

AWS DevOps mentorship portfolio focused on cloud infrastructure, container platforms, networking, identity, data protection, and practical cloud security.

## Topics

`aws` `devops` `cloud-security` `docker` `ecs` `ecr` `rds` `postgresql` `s3` `vpc` `iam` `linux` `infrastructure`
