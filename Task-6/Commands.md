# Task-6 Commands

The assignment requires AWS resources to be configured in the AWS console. Run Git commands on your own PC in the **application repository** (`meysamraza/E-com-site`), not in this portfolio repository unless you are committing Task 6 documentation.

## Verify the deployment files

```bash
git status --short
git ls-files Dockerfile buildspec.yml taskdef.json appspec.yaml
```

The output should include all four exact root-level paths. If the Dockerfile is tracked with the wrong case, use the two-step rename on case-insensitive filesystems:

```bash
git mv dockerfile Dockerfile-tmp
git mv Dockerfile-tmp Dockerfile
```

Check JSON syntax and ensure there is no BOM:

```bash
python -m json.tool taskdef.json >/dev/null
```

## Commit and push a test change

```bash
git add .
git commit -m "cicd files"
git push origin main
```

For the final deployment test, change one application line, then commit and push:

```bash
git add .
git commit -m "test"
git push origin main
```

Watch the CodePipeline execution in the AWS console. Confirm Source, Build, and Deploy are green, then check the CodeDeploy traffic-shift result and the application through the ALB DNS name.

## Local application check

Replace the hostname with the ALB DNS name shown in the AWS console:

```bash
curl -i http://<ALB-DNS-NAME>/health
```

The endpoint should return HTTP `200` and report database connectivity. A short-lived `503` immediately after traffic shifting can occur while replacement targets register; check target health before treating it as a persistent failure.
