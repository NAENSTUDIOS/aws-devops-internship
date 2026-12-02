# Production-Style E-Commerce Platform on AWS

### DevOps internship portfolio | Cloud engineering learning log

[![AWS](https://img.shields.io/badge/AWS-Cloud%20Platform-orange?logo=amazon-aws)](https://aws.amazon.com/)
[![Containers](https://img.shields.io/badge/Containers-Docker%20%7C%20ECS-2496ED?logo=docker&logoColor=white)](https://aws.amazon.com/ecs/)
[![Data](https://img.shields.io/badge/Data-RDS%20PostgreSQL%20%7C%20S3-527FFF)](https://aws.amazon.com/rds/)
[![Delivery](https://img.shields.io/badge/Delivery-CI%2FCD%20%7C%20Blue%2FGreen-1f6feb)](https://aws.amazon.com/codepipeline/)

This portfolio documents a production-style e-commerce workload built and operated on AWS as part of my DevOps internship. It shows the engineering progression from Linux and network fundamentals to container hosting, managed PostgreSQL, deployment automation, security controls, and observability.

> **Scope and evidence:** This repository is a learning log containing documentation, command examples, architecture views, and captured evidence. It does **not** contain the deployed application source, deployable infrastructure-as-code, or the live AWS environment. The application and deployment files are referenced in a separate repository in the Task 6 assignment. Screenshots are point-in-time evidence, not proof that resources are still running or that the system meets production-readiness requirements.

## What the project demonstrates

- **AWS networking:** VPC segmentation, public/private subnets, routing, security groups, and load balancing.
- **Container delivery:** Docker images in private ECR, ECS services, health checks, and task scaling.
- **Application data:** PostgreSQL on RDS, private application-to-database connectivity, Multi-AZ configuration, and S3 cross-region replication.
- **Deployment operations:** CodeBuild, CodePipeline, CodeDeploy, and a documented ECS blue/green deployment flow.
- **Security and observability:** IAM boundaries, AWS Config, VPC Flow Logs, CloudWatch alarms and dashboards, EventBridge, and SNS.
- **Operational practice:** CLI-based validation, troubleshooting notes, and explicit evidence gaps rather than unsupported completion claims.

## Architecture at a glance

This is a **documentation-level reference view** of the services covered across the exercises. It is not deployable architecture code; the tasks describe different stages and not every service is part of one simultaneously verified environment.

```mermaid
flowchart LR
    User[Customer] --> ALB[Application Load Balancer]
    ALB --> ECS[ECS service and tasks]
    ECS --> RDS[(RDS PostgreSQL)]
    Build[Docker build] --> ECR[Private Amazon ECR]
    ECR --> ECS
    Git[Application repository] --> Pipeline[CodePipeline and CodeBuild]
    Pipeline --> Deploy[CodeDeploy blue/green]
    Deploy --> ECS
    ECS --> CW[CloudWatch logs, alarms, dashboard]
    VPC[VPC Flow Logs] --> CW
    Config[AWS Config] --> EventBridge[EventBridge]
    EventBridge --> SNS[SNS notifications]
    S3A[S3 Mumbai] -->|Cross-region replication| S3B[S3 Singapore]
```

## Progress and evidence

“Documented” means the task has a written account; “screenshots included” means artifacts are present, not that the live AWS resources have been independently rechecked. Dates are stated only where the task evidence records them.

| Exercise | Focus | Evidence status |
|---|---|---|
| [Task 1 — AWS and Linux foundation](Task-1/) | Linux operations, AWS fundamentals, and basic network checks | Documented; retained evidence files, no console screenshots |
| [Task 2 — Infrastructure foundation](Task-2/) | VPC, routing, IAM, security groups, EC2, and ALB | Documented; no console screenshots included |
| [Task 3 — Containerized application](Task-3/) | Docker, ECR, ECS, RDS PostgreSQL, health checks, and scaling | Documented with selected screenshots; image evidence uses the mutable `latest` tag |
| [Task 4 — E-commerce environment](Task-4/) | ECS redundancy, Multi-AZ RDS, ALB, and S3 replication | Documented with selected screenshots |
| [Task 5 — Multi-tier deployment](Task-5/) | VPC segmentation, EC2/AMI, ECS on EC2, ALB, RDS, and scaling | Documented with selected screenshots; image evidence uses the mutable `latest` tag |
| [Task 6 — Blue/green delivery](Task-6/) | CodeBuild, ECR, ECS, CodeDeploy, CodePipeline, and ALB | Partial: successful pipeline/deployment and application screenshots are included; commit-tagged ECR verification, full traffic-shift/rollback evidence, old-task termination, and submission details remain to be confirmed |
| [Task 7 — Security and observability](Task-7/) | Build scans, AWS Config, Flow Logs, CloudWatch, SNS, and EventBridge | Partial: screenshots show several resources/events, but scan logs, recorder and retention settings, SNS confirmation, complete dashboard coverage, and handover deliverables remain unverified |

See each task's **Status**, evidence table, and validation section for the precise boundary between observed results and outstanding checks. A green pipeline badge or screenshot should not be read as proof that every assignment acceptance criterion passed.

## Running or reproducing the exercises

This repository alone cannot deploy the platform. The task command files are reference procedures, not an end-to-end bootstrap or teardown workflow. To reproduce an exercise, you need the companion application source, the required AWS account permissions, region/resource configuration, and any assignment-specific infrastructure setup.

For future image builds, prefer a unique commit-SHA tag and enforce ECR tag immutability; record the image digest with deployment evidence. The screenshots and historical task descriptions preserve the original `latest`-tagged exercises and do not claim those artifacts can be reproduced exactly.

Before creating or retaining AWS resources, review the account, region, expected costs, and cleanup plan. Do not run destructive cleanup against shared or production resources. Never store credentials, passwords, private keys, or unredacted secret values in this public repository.

## Security and retained evidence

Uploaded screenshots, PDFs, and other evidence are retained as requested. Some captures may contain AWS resource names or identifiers from the original exercises; treat them as historical snapshots and verify/redact any sensitive account-specific detail before reusing them elsewhere. [`Task-1/evidence/ips.txt`](Task-1/evidence/ips.txt) is retained from the original upload and contains historical public IP addresses; do not assume they are current or active.

## Portfolio positioning

The strongest story here is hands-on AWS platform engineering: networking, container operations, database connectivity, delivery automation, and operational controls. The material is intended to support discussion in junior cloud, DevOps, platform, and cloud operations interviews. It documents production-style exercises; it is not a claim that this repository contains a production-ready, continuously operated service.

## GitHub About

DevOps internship portfolio documenting a production-style AWS e-commerce deployment: ECS, Docker/ECR, RDS PostgreSQL, ALB, blue/green CI/CD, security, and observability. Documentation and evidence only; app source and IaC are separate.

## Topics

`aws` `devops` `cloud-engineering` `ecommerce` `docker` `ecs` `ecr` `rds` `postgresql` `alb` `vpc` `iam` `cloud-security` `ci-cd` `observability`
