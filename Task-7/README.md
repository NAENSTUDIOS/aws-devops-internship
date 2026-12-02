# Adding Pipeline Security and Observability

## Status

This page records the Assignment 7 requirements and verification plan. No Task 7 pipeline logs, AWS Config results, flow-log status, alarms, dashboard, EventBridge notification, or handover details have been added as evidence, so those outcomes are **not claimed as completed**.

## Objective

Assignment 7 extends the Task 6 delivery pipeline with source and container checks, then adds AWS Config compliance recording, VPC Flow Logs, CloudWatch alarms and a dashboard, SNS email notifications, EventBridge notifications for noncompliance, and a project handover record. The required Region is Mumbai (`ap-south-1`).

## Part 1: Pipeline checks

The application repository's `buildspec.yml` is to install Terraform, Checkov, Hadolint, and Trivy, then run:

1. `terraform fmt -check`
2. `terraform init -backend=false` and `terraform validate`
3. A Checkov scan of the intended IaC files
4. Hadolint against the root `Dockerfile`
5. `npm ci`, `node --check server.js`, and `npm audit --audit-level=high`
6. A Trivy scan after Docker build and before ECR push

After adding the checks, the source, build, and deployment stages must all succeed. Fix findings in code or dependencies rather than disabling scanners or suppressing findings without a documented exception.

The checks are repository-dependent: Terraform commands need valid Terraform configuration, `npm ci` needs a committed lockfile, and `node --check server.js` assumes that file exists at the repository root. Confirm those prerequisites in the application repository before making these mandatory pipeline steps; do not turn missing inputs into successful no-op checks.

Pin scanner versions and use supported installation sources in CodeBuild. Set an explicit Trivy severity/failure policy appropriate to the assignment and preserve the scan output in build logs.

## Part 2: AWS Config

Configure continuous recording for all resource types with customizable overrides, use the AWS Config service-linked role, and deliver configuration history to a private S3 bucket. Add the four AWS-managed rules:

- `restricted-ssh`
- `s3-bucket-public-read-prohibited`
- `rds-storage-encrypted`
- `vpc-default-security-group-closed`

The assignment's drift demonstration is to add an SSH ingress rule, inspect the security group's AWS Config resource timeline, verify `restricted-ssh` reports noncompliance, and remove the test rule. Perform this only in a controlled test security group or maintenance window. Never leave SSH open to the internet; remove the temporary ingress as soon as the event and evaluation are captured.

## Part 3: Network logs, alarms, and dashboard

### VPC Flow Logs

Configure a VPC flow log with filter `All`, a one-minute aggregation interval, CloudWatch Logs as the destination, and a dedicated log group and delivery role. Set the required log-group retention to seven days.

### Email and alarms

Create a standard SNS topic and email subscription, then confirm the subscription from the email. Configure each CloudWatch alarm to notify that topic and treat missing data as good, as specified by the assignment.

| Resource / metric | Statistic and period | Alarm condition |
|---|---|---|
| ALB `HTTPCode_ELB_5XX_Count` | Sum, 1 minute | Greater than 5 for 2 of 3 datapoints |
| Each ALB target group's `UnHealthyHostCount` | Maximum | Greater than 0 for 2 of 3 datapoints |
| ECS service `CPUUtilization` | Use the service dimensions | Greater than 80% |
| RDS `CPUUtilization` | Use the DB instance dimensions | Greater than 80% |
| RDS `FreeStorageSpace` | Use the DB instance dimensions | Below a documented low-storage threshold |

Select the correct ALB, target group, ECS service, and RDS dimensions. Record the chosen RDS storage threshold in the handover after verifying it against allocated storage and expected workload.

### CloudWatch dashboard

Create and save a dashboard with:

- ALB: `RequestCount`, 5xx responses, and `TargetResponseTime`
- ECS: `CPUUtilization` and `MemoryUtilization`
- RDS: `CPUUtilization`, `DatabaseConnections`, and `FreeStorageSpace`

## Part 4: EventBridge notification

Create a rule on the default event bus for AWS Config compliance changes to `NON_COMPLIANT`, targeting the SNS topic. The assignment's event pattern is:

```json
{
  "source": ["aws.config"],
  "detail-type": ["Config Rules Compliance Change"],
  "detail": {
    "newEvaluationResult": {
      "complianceType": ["NON_COMPLIANT"]
    }
  }
}
```

Test in the controlled security-group setup, confirm the email arrives, and remove the temporary SSH rule immediately. Verify the SNS topic policy permits EventBridge to publish, if the console has not added the permission automatically.

## Part 5: Handover and deliverables

The handover must use the sample referenced by the assignment, but that sample was not included with the supplied PDF. Fill the handover from actual AWS console values; do not guess resource IDs, names, thresholds, or statuses.

Collect the requested screenshots: green pipeline stages, Config rules, security-group resource timeline, active VPC flow log, alarms, dashboard, EventBridge rule, and received notification email. Keep screenshots and text files as separate Drive files, not a ZIP. The final `submission.txt` must contain the verified pipeline name and dashboard name.

## Completion criteria

Mark Task 7 complete only after evidence confirms all of the following:

- All required scans execute in CodeBuild and the pipeline completes Source, Build, and Deploy successfully.
- AWS Config is recording and each requested managed rule is present.
- The temporary test change appears in the resource timeline and is evaluated; the temporary ingress is removed.
- Flow Logs are active and CloudWatch retention is seven days.
- The email subscription is confirmed; required alarms notify the topic.
- The dashboard contains all required ALB, ECS, and RDS metrics.
- The EventBridge rule delivers a noncompliance notification to the confirmed email.
- Handover and submission values match the live resources.
