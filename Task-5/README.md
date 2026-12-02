# Implementing a Production-Style Multi-Tier Deployment

[![AWS](https://img.shields.io/badge/AWS-ap--south--1-orange?logo=amazon-aws)](https://aws.amazon.com/)
[![EC2](https://img.shields.io/badge/Amazon%20EC2-AMI%20and%20capacity-orange?logo=amazon-aws)](https://aws.amazon.com/ec2/)
[![ECS](https://img.shields.io/badge/Amazon%20ECS-2%20running%20tasks-orange?logo=amazon-aws)](https://aws.amazon.com/ecs/)
[![RDS](https://img.shields.io/badge/Amazon%20RDS-PostgreSQL%20Multi--AZ-527FFF?logo=amazon-aws)](https://aws.amazon.com/rds/)
[![ECR](https://img.shields.io/badge/Amazon%20ECR-Private%20image-FF9900?logo=amazon-aws)](https://aws.amazon.com/ecr/)

## Objective

I built and validated a production-style deployment of the e-commerce application in the Mumbai Region (`ap-south-1`). I used a segmented VPC, private application and database tiers, an internet-facing Application Load Balancer, Amazon RDS PostgreSQL, private ECR, and ECS running on EC2 capacity.

## What I did

I progressed the application through two deployment stages:

1. Prepared and validated the application on EC2.
2. Created an AMI from the working host.
3. Registered EC2 application targets behind an ALB.
4. Configured a private Multi-AZ PostgreSQL database on RDS.
5. Published the container image to a private ECR repository.
6. Added ECS EC2 capacity and deployed the containerized service.
7. Reused the target group for both the EC2 and ECS stages.
8. Enabled ECS service target tracking between two and four tasks.
9. Validated the final ALB health endpoint with database connectivity.

## Environment recorded in the screenshots

| Component | Evidence |
|---|---|
| Region | `ap-south-1` — Asia Pacific (Mumbai) |
| VPC | `ecom-vpc-vpc`, available |
| Availability Zones | `ap-south-1a` and `ap-south-1b` |
| Public subnets | `ecom-vpc-subnet-public1-ap-south-1a`, `ecom-vpc-subnet-public2-ap-south-1b` |
| Application subnets | `app-subnet-1`, `app-subnet-2` |
| Database subnets | `db-subnet-1`, `db-subnet-2` |
| NAT | `ecom-vpc-regional-nat` |
| AMI | `app-ami`, private, status `Available` |
| Target group | `ecom-tg` |
| Target health | Four registered targets shown as `Healthy` |
| RDS instance | `shopdb`, PostgreSQL `15.19`, `db.t4g.micro` |
| RDS availability | Multi-AZ enabled; public access disabled |
| ECR repository | `ecom-app` |
| ECR image | Mutable `latest` tag shown as active, `77.78 MB` |
| ECS cluster | `ecom-ec2-cluster` |
| ECS capacity | Two EC2 container instances |
| ECS service | `ecom-service`, deployment `Success` |
| ECS tasks | `2 desired`, `2 running`, `0 pending` |
| Auto scaling | Minimum `2`, maximum `4`, CPU target `50%` |

## Architecture I built

```text
Internet
   |
   v
Application Load Balancer :80
   |
   v
Target group: ecom-tg
   |
   +------------------------ VPC: ecom-vpc-vpc ------------------------+
   |                                                                    |
   |  Availability Zone ap-south-1a       Availability Zone ap-south-1b |
   |  +-------------------------------+    +-----------------------------+ |
   |  | app-server-1                  |    | app-server-2                | |
   |  | ECS container instance       |    | ECS container instance     | |
   |  | ECS task                     |    | ECS task                   | |
   |  +---------------+---------------+    +---------------+-------------+ |
   |                  |                                    |               |
   |                  +----------------+-------------------+               |
   |                                   v                                   |
   |                         Private RDS PostgreSQL                        |
   |                              Database: shopdb                         |
   |                                                                    |
   |  Public subnets -> ALB / Internet Gateway                           |
   |  Private app subnets -> NAT gateway                                 |
   |  Private DB subnets -> RDS subnet group                             |
   +--------------------------------------------------------------------+
```

The deployment path was prepared on EC2 first and then served through ECS on EC2 capacity. The target group screenshots show two EC2 application targets and two ECS container-instance targets healthy during the captured transition. The documented ALB request returned a connected database status at capture time; the screenshots do not prove the resources are still running.

## VPC and network design I implemented

The VPC resource map shows:

- Two Availability Zones.
- Two public subnets for the internet-facing ALB.
- Two application subnets for the EC2 and ECS application tier.
- Two database subnets for RDS.
- Public and private route tables.
- An Internet Gateway.
- A regional NAT gateway for private outbound access.

This layout keeps the database tier away from direct internet exposure while allowing the private application tier to reach required AWS and package endpoints through controlled routing.

## EC2 preparation and AMI

I first validated the application on an EC2 instance named `app-server-1` through Systems Manager Session Manager. The captured health response was:

```json
{
  "status": "ok",
  "database": "connected"
}
```

After the host was working, I created the private AMI `app-ami`. The AMI screenshot confirms that it reached the `Available` state and could be used as the basis for repeatable application instances.

## Load balancer and target health

The target group `ecom-tg` was configured for the application port and health endpoint. The captured target table shows four healthy targets across both Availability Zones:

- `app-server-1` on port `3000`
- `app-server-2` on port `3000`
- Two ECS container instances on dynamic ports `32773` and `32771`

This demonstrates that the same ALB path was used first for the EC2 application and then for the ECS service.

## RDS PostgreSQL

The RDS screenshot verifies the `shopdb` PostgreSQL instance:

- Engine version: `15.19`
- Instance class: `db.t4g.micro`
- Multi-AZ: enabled
- Storage: `200 GiB` General Purpose SSD (`gp3`)
- Provisioned IOPS: `3000`
- Storage autoscaling: enabled
- Encryption: enabled with the AWS-managed `aws/rds` key
- Enhanced monitoring: enabled
- Backup retention: `465 days`
- Master username: `appuser`

The connectivity screenshot confirms:

- Endpoint type: instance endpoint
- Port: `5432`
- VPC: `ecom-vpc-vpc`
- Subnet group: `shop-db-subnet-group`
- Security group: `db-sg`
- Publicly accessible: `No`

The database was therefore kept private and reachable through the application network path rather than exposed directly to the internet.

## ECR Image

The private ECR repository `ecom-app` showed an active `latest` image in the captured exercise:

- Registry URI: omitted from public text as account-specific
- Tag: `latest` (mutable; not a reproducible release identifier)
- Status: `Active`
- Size: `77.78 MB`
- Repository: `ecom-app`

The image was available for the ECS task definition used by the captured service deployment. For future releases, use a unique commit-SHA tag, enable ECR tag immutability, and record the image digest with deployment evidence.

## ECS deployment I completed

The ECS console confirms:

- Cluster: `ecom-ec2-cluster`
- Capacity: `2 EC2` container instances
- Service: `ecom-service`
- Task definition: `ecom-task-ec2:2`
- Desired tasks: `2`
- Running tasks: `2`
- Pending tasks: `0`
- Deployment status: `Success`

The service ran as a replica deployment on EC2 capacity, with the ALB target group forwarding traffic to the container tasks.

## Auto scaling I configured

The service auto scaling configuration shows:

- Desired tasks: `2`
- Minimum tasks: `2`
- Maximum tasks: `4`
- Policy: target tracking
- Metric: `ECSServiceAverageCPUUtilization`
- CPU target: `50`
- Scale-in: enabled

This keeps a baseline of two tasks for availability while allowing the service to add capacity as average CPU utilization increases.

## Final validation I performed

The final browser check used the ALB endpoint; the account-specific hostname is omitted here:

```text
http://<CURRENT-ALB-DNS-NAME>/health
```

The response confirmed both application and database health:

```json
{
  "status": "ok",
  "database": "connected",
  "timestamp": "2026-11-15T15:12:50.871Z",
  "uptime": 385.723200487
}
```

This is the end-to-end result recorded at capture time: internet traffic reached the ALB, the ALB reached the ECS-backed application, and the application reached private PostgreSQL. It does not establish current service health or production readiness.

## Security decisions I made

- Database public access was disabled.
- RDS was placed in a dedicated database subnet group.
- The database used its own security group, `db-sg`.
- The application and database tiers were separated into different subnets.
- EC2 administration used Systems Manager Session Manager rather than a key-pair SSH workflow.
- The container image was stored in a private ECR repository.
- Credentials and secrets are excluded from this repository.
- These screenshots and notes are point-in-time learning evidence, not proof of current resource state.

## Troubleshooting and engineering decisions

- Validated the application locally on EC2 before creating the AMI.
- Used AMI creation to avoid rebuilding the host configuration manually.
- Checked target health before moving traffic to the ECS service.
- Kept both EC2 and ECS target states visible during the migration.
- Confirmed the ECS deployment reached `Success` before relying on the service.
- Used the ALB health endpoint as the final cross-layer test instead of treating task status alone as proof.

## What I learned

- I learned how to design a multi-tier VPC across two Availability Zones instead of placing every resource in one network segment.
- I learned how private subnets, NAT, security groups, and a private RDS endpoint work together to reduce direct exposure.
- I learned how Systems Manager can provide administration access without depending on an SSH key-pair workflow.
- I learned how an AMI turns a validated EC2 host into repeatable application capacity.
- I learned how to move from EC2 application targets to ECS container targets while continuing to validate target health through the ALB.
- I learned how to deploy encrypted Multi-AZ PostgreSQL and verify that it is not publicly accessible.
- I learned how private ECR, ECS task definitions, EC2 capacity, and dynamic container ports connect in an ECS deployment.
- I learned how CPU target tracking maintains two tasks and can scale the service up to four.
- I learned to treat the final ALB health response as the proof of the complete application-to-database path.

## Screenshots

![VPC resource map](screenshots/vpc-resource-map.png)

![EC2 application health check](screenshots/ec2-healthcheck.png)

![AMI available](screenshots/ami-available.png)

![Healthy EC2 targets](screenshots/target-group-healthy-ec2.png)

![RDS configuration](screenshots/rds-configuration.png)

![RDS connectivity test](screenshots/rds-connectivity-test.png)

![ECR image](screenshots/ecr-image.png)

![ECS cluster](screenshots/ecs-cluster.png)

![ECS service with two running tasks](screenshots/ecs-service-2-running.png)

![Healthy ECS targets](screenshots/target-group-healthy-ecs.png)

![ECS auto scaling policy](screenshots/autoscaling-policy.png)

![Final ALB health check](screenshots/alb-healthcheck-final.png)

## Suggested Commit Messages

```text
feat(task-5): build multi-tier Mumbai VPC
feat(task-5): prepare EC2 application AMI
feat(task-5): configure ALB target health checks
feat(task-5): deploy encrypted Multi-AZ RDS PostgreSQL
feat(task-5): publish e-commerce image to private ECR
feat(task-5): deploy ECS service on EC2 capacity
feat(task-5): configure ECS CPU target tracking
test(task-5): validate ALB and database health
docs(task-5): document production deployment evidence
```
