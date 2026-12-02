# Adding Pipeline Security and Observability

## Status

**Evidence status: partial.** Screenshots show a successful Source/Build/Deploy pipeline execution, the four requested AWS Config rules, a compliance timeline, a VPC Flow Logs entry, CloudWatch alarms and a dashboard, an enabled EventBridge rule, and an AWS Config alert email. A separate screenshot shows the SNS subscription-confirmation email, but not that the link was followed. These are point-in-time captures, not live verification; the gaps below remain open.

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

## Evidence received

The date below is included only where it is visible in the supplied evidence; other screenshot capture dates are not recorded here.

| Area | Evidence visible in the supplied screenshots | Remaining verification |
|---|---|---|
| Pipeline | `nasir-pipeline` shows Source, Build, and Deploy all succeeded for commit `e913f44c`. | The screenshot does not show CodeBuild scan commands or reports; retain the build log/report proving Terraform, Checkov, Hadolint, npm, and Trivy checks ran. |
| AWS Config | The four requested managed rules are present and show `Compliant` at capture time. | Recorder settings (all resource types and continuous recording) and delivery-bucket configuration are not shown. |
| Compliance test | The security-group timeline shows a noncompliant event at 13:13:06 followed by `All compliant` at 13:17:37 on November 27, 2026. | The timeline rows are collapsed, so the screenshot does not show the individual port-22 configuration details. Verify the temporary ingress was removed; the final compliant evaluation is consistent with cleanup. |
| Flow Logs | The VPC flow-log screenshot shows traffic type `All` and CloudWatch Logs as the destination. | The status and log-group retention are not visible in the captured table; verify `Active` and seven-day retention in the console. |
| CloudWatch alarms | The alarm list shows the ALB 5xx, blue/green unhealthy-target, ECS CPU, RDS CPU, and RDS free-storage alarms with actions enabled and state `OK`. The visible conditions include a free-storage threshold of `2,147,483,648` bytes, 2 datapoints within 3 minutes for ALB 5xx, target health, and CPU alarms, and 1 datapoint within 5 minutes for free storage. | Confirm each alarm's metric statistic, period, evaluation count, missing-data behavior, and SNS topic action in its details. |
| Dashboard | The visible portion of `nasir-dashboard` shows ALB RequestCount, 5xx, TargetResponseTime, and ECS CPU and memory widgets. | RDS CPU, DatabaseConnections, and FreeStorageSpace widgets are outside the visible screenshot area and need confirmation. The 5xx widget currently shows no data in the captured time range. |
| EventBridge and SNS | Enabled rule `nasir-config-noncompliant` is listed on the default bus. The received message is an AWS Config compliance-change event for `restricted-ssh` with `NON_COMPLIANT`; it was delivered through topic `nasir-alerts`. A separate screenshot shows the SNS subscription-confirmation email. | The EventBridge screenshot does not show the event pattern or target configuration. The confirmation screenshot shows the confirmation link, not a completed subscription; verify subscription status and rule target in the console. |
| Handover | No handover or submission file was supplied. | Fill in `handover.txt` and `submission.txt` from verified resource details and the required sample format. |

The notification screenshot has been redacted to remove the recipient email address and unsubscribe URL before being stored in this public repository.

## Screenshots

![CodePipeline with Source, Build, and Deploy stages green](screenshots/01-pipeline-all-green.png)

![AWS Config managed rules](screenshots/02-config-rules.png)

![AWS Config security-group resource timeline](screenshots/03-config-resource-timeline.png)

![VPC Flow Logs entry](screenshots/04-vpc-flow-log.png)

![CloudWatch alarms](screenshots/05-cloudwatch-alarms.png)

![CloudWatch dashboard](screenshots/06-cloudwatch-dashboard.png)

![Enabled EventBridge noncompliance rule](screenshots/07-eventbridge-rule.png)

![Redacted AWS Config noncompliance email alert](screenshots/08-config-alert-email-redacted.png)

![SNS subscription-confirmation email](screenshots/09-sns-subscription-confirmation.png)

## Completion criteria

Keep Task 7 marked partially evidenced until the remaining verification in the table is complete, CodeBuild logs confirm the required scans ran, the SNS subscription and EventBridge target are verified, and the required handover/submission details are completed in their intended location. Confirm any temporary SSH ingress rule has been removed. Do not copy AWS account IDs, resource IDs, endpoint hostnames, or secrets into public notes unless they are necessary and approved for publication.
