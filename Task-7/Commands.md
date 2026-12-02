# Task-7 Commands

The assignment's AWS configuration steps are performed in the AWS console. These commands are local checks for the **application repository** before pushing changes to `main`; run them from that repository root.

## Confirm required pipeline inputs exist

```bash
test -f buildspec.yml
test -f Dockerfile
test -f server.js
test -f package.json
test -f package-lock.json
```

Terraform formatting, initialization, validation, and Checkov must target the actual IaC directory. Run these only when that configuration is present:

```bash
terraform fmt -check
terraform init -backend=false
terraform validate
checkov -d .
```

Run the application and Dockerfile checks:

```bash
npm ci
node --check server.js
npm audit --audit-level=high
hadolint Dockerfile
```

Build the image and scan it before pushing. Use the same image tag and repository that the CodeBuild buildspec will publish:

```bash
docker build -t <ECR-IMAGE-URI>:<TAG> .
trivy image --severity HIGH,CRITICAL --exit-code 1 <ECR-IMAGE-URI>:<TAG>
```

The Trivy severity policy above is an explicit example; align it with the agreed build policy and assignment expectations. Do not push an image until the configured scan passes or an approved exception is documented.

## Commit and monitor

```bash
git status --short
git add buildspec.yml
git commit -m "ci: add security and quality checks"
git push origin main
```

Monitor the CodePipeline execution and inspect CodeBuild logs for the first failed command if a stage turns red.

## Console verification checklist

- In AWS Config, check the recorder status, rule evaluations, and the test security group's resource timeline.
- In VPC, check that the flow log status is `Active`; in CloudWatch Logs, verify events and seven-day retention.
- In CloudWatch, verify each alarm's metric dimensions, evaluation settings, missing-data behavior, and SNS action.
- Open the dashboard and verify the ALB, ECS, and RDS widgets show the intended resources.
- In EventBridge, verify the rule is enabled and targets the correct SNS topic; confirm the test notification email.
- Remove the temporary SSH ingress rule after the compliance and notification test.
