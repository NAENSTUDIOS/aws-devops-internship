# Automating Blue/Green ECS Deployments

## Status

This page records the Assignment 6 requirements and implementation status. The all-green `nasir-pipeline` execution is captured in the [Task 6 screenshots](#screenshots) and in [Task 7 evidence](../Task-7/README.md#screenshots). A green pipeline alone does not verify the health endpoint, traffic-shift details, or every requested Task 6 deliverable.

## Objective

The assignment is to build an automated deployment path for the e-commerce application in the Mumbai Region (`ap-south-1`). A push to `main` should build a Docker image, publish it to private ECR, and deploy it to an ECS service through CodeDeploy blue/green traffic shifting.

The application source repository named in the assignment is [`meysamraza/E-com-site`](https://github.com/meysamraza/E-com-site). This portfolio repository records the work; the four deployment files belong at the root of the application repository alongside its source.

## Intended deployment flow

```text
Push to main
    |
    v
CodePipeline source (GitHub connection)
    |
    v
CodeBuild: build Docker image -> push image to ECR
    |
    v
BuildArtifact: imageDetail.json + taskdef.json + appspec.yaml
    |
    v
CodeDeploy for ECS
    |                         |
    | test listener :8080     | production listener :80
    v                         v
Second target group  <---- traffic shift ---->  Active target group
```

CodeDeploy deploys the replacement task set to the inactive target group, validates it through the test listener, and then moves production traffic. The previous task set is retained for the configured termination wait before cleanup.

## Assignment configuration record

| Area | Required configuration |
|---|---|
| Region | `ap-south-1` — Asia Pacific (Mumbai) |
| Source | GitHub application repository, branch `main`, push trigger |
| Build | CodeBuild managed Linux image, Docker privileged mode enabled, `buildspec.yml` |
| Image registry | Private ECR repository |
| Deployment | ECS with CodeDeploy deployment controller |
| Load balancer | ALB production listener `80` and test listener `8080` |
| Target groups | Two instance target groups, one active and one replacement |
| Pipeline artifacts | Private S3 bucket in Mumbai |
| Deployment definition files | `taskdef.json` and `appspec.yaml` in the build artifact |
| Traffic policy | Reroute immediately; terminate the original revision after one hour or less |

Use the real resource names, ARNs, account ID, container name, application port, and database connection details only in the application repo's deployment configuration. Do not copy credentials into this portfolio.

## Relationship to Task 5

Task 5 documents an ECS service using the standard ECS deployment controller. Assignment 6 requires a service created with the **CodeDeploy** deployment controller. AWS does not allow changing an existing service's deployment controller in place. Therefore, the Task 5 service must not be assumed to satisfy this prerequisite: create a separate CodeDeploy-controlled service or deliberately replace the old service after confirming the impact and recovery plan.

The Task 5 ALB and network may be reusable only after verifying their VPC, security groups, listener rules, target-group target type, health-check path, and service compatibility. Do not attach the existing target group to two unrelated services or overwrite its current routing without a planned cutover.

## Repository files and implementation checks

The application repository needs these exact root-level files:

- `Dockerfile` — use an ECR Public base image, such as `public.ecr.aws/docker/library/node:20-slim`, to avoid Docker Hub rate limits in CodeBuild.
- `buildspec.yml` — authenticate to ECR, tag with the source commit, build and push the image, and publish `imageDetail.json`, `taskdef.json`, and `appspec.yaml`.
- `taskdef.json` — define the ECS task family, execution role, container, port mapping, log configuration, and image placeholder `IMAGE1_NAME`.
- `appspec.yaml` — define the ECS service, `TASK_DEFINITION` placeholder, container name, and application port.

Keep the CodePipeline image placeholder and the CodeDeploy task-definition placeholder exactly as required by the pipeline configuration. Save JSON/YAML files as UTF-8 without a BOM and verify the tracked filename is exactly `Dockerfile` (case-sensitive in Git).

**Secret handling:** the assignment's sample task definition places a database password in an environment variable. Do not commit a real password in `taskdef.json`. Use an approved secret store such as AWS Secrets Manager or Systems Manager Parameter Store and grant only the task execution role the required access. Keep the repository free of credentials and account-specific secret values.

## IAM and AWS resources to provision

Follow the assignment's console-based procedure in the target account and region. Create or verify:

1. A private S3 artifact bucket with Block Public Access enabled.
2. Two ALB target groups with the application's health check, and distinct ALB listeners on `80` and `8080`.
3. ECS task execution and EC2 instance roles, a CodeDeploy ECS role, a CodeBuild role, and a CodePipeline role.
4. An ECR repository containing an initial image so the ECS service can start.
5. A CodeDeploy-controlled ECS service with the ALB, both target groups, desired count `2`, and a `90` second health-check grace period.
6. A CodeBuild project, CodeDeploy application and deployment group, then a CodePipeline using the custom artifact bucket.

Grant only the required bucket, ECR, build, deployment, ECS task-definition, GitHub connection, and `iam:PassRole` permissions. Scope resource ARNs to the created resources wherever supported.

## Validation and evidence

The supplied all-green pipeline screenshot is recorded in [Task 7 evidence](../Task-7/README.md#evidence-received). Do not mark the remaining Task 6 validation complete until the following are verified in the target account:

- CodeBuild succeeds and the expected commit-tagged image appears in ECR.
- The initial ECS service has two running tasks and healthy targets.
- The pipeline's Source, Build, and Deploy stages all succeed after a push to `main`.
- The CodeDeploy deployment shows traffic moved to the replacement target group.
- The ALB serves the changed application, and `/health` returns success with database connectivity.
- The old revision is retained for the configured period and then terminated.

The screenshots below cover the requested repository files, AWS configuration, build and deployment results, application, and health endpoint. They do not by themselves confirm that the commit-tagged image appears in ECR or that the old revision is terminated after the configured wait; keep those checks pending until verified in AWS. Store screenshots separately from source files; do not make a ZIP.

### Screenshots

Sensitive AWS account details and the load balancer ARN are obscured in console captures. The task-definition screenshot also has the execution-role ARN, database host, and `DB_PASSWORD` value redacted.

- [Required application repository files](screenshots/01-repo-four-files.png)
- [Buildspec](screenshots/02-buildspec-yml.png)
- [Task definition (sensitive values redacted)](screenshots/03-taskdef-json.png)
- [AppSpec](screenshots/04-appspec-yaml.png)
- [Target groups](screenshots/05-target-groups.png)
- [ALB listeners](screenshots/06-alb-listeners.png)
- [IAM roles](screenshots/07-iam-roles.png)
- [ECS CodeDeploy blue/green service](screenshots/08-ecs-codedeploy-controller.png)
- [Successful CodeBuild project](screenshots/09-codebuild-success.png)
- [Successful Source, Build, and Deploy pipeline stages](screenshots/10-pipeline-green.png)
- [Successful CodeDeploy deployment and traffic shift](screenshots/11-codedeploy-succeeded.png)
- [Application after deployment](screenshots/12-app-browser.png)
- [`/health` response with database connected](screenshots/13-health-db-connected.png)

## Known failure checks

- `429` during image build: verify the Dockerfile base image uses ECR Public.
- Build cannot find the Dockerfile: verify its exact case and that it is at the application repository root.
- CodeDeploy rejects the listeners: verify production and test listeners use different ports.
- Task-definition deployment fails: preserve `IMAGE1_NAME` and `TASK_DEFINITION` placeholders and remove any UTF-8 BOM.
- Artifact upload is denied: verify CodePipeline uses the intended private artifact bucket and has the scoped S3 permissions.
- `iam:PassRole` is denied: verify the pipeline role can pass the specific task execution, CodeDeploy, and CodeBuild roles.

## Submission record

Assignment 6 asks for a `submission.txt` containing the ALB DNS name, GitHub repository link, pipeline name, deployment-group name, and shared Drive folder link. Fill these from verified resources and the final upload; none are supplied as Task 6 evidence in this repository yet.
