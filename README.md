# 8byte DevOps Assignment — Documentation

This repo documents the infrastructure, architecture, and operational practices for the 8byte DevOps assignment. The actual code lives in two sibling repos:

- **8byte-devops-assignment** — Terraform infra, the sample Flask app, and the GitHub Actions CI/CD pipeline
- **8byte-grafana** — Grafana dashboards-as-code + the scripts that push them to Grafana Cloud


## How to set up and run the infrastructure

### Prerequisites

- An AWS account with credentials configured locally (`aws configure` or SSO)
- Terraform >= 1.5.0
- Docker (only needed to build/test the app image locally)
- A GitHub repo with Actions enabled, for the CI/CD pipeline

### 1. Bootstrap the Terraform state backend (one-time, per AWS account)

```
cd terraform/bootstrap
terraform init
terraform apply
```

Creates the S3 bucket (versioned, encrypted, public access blocked) and DynamoDB lock table that `terraform/backend.tf` uses for remote state. The bucket name is suffixed with the AWS account ID, so it won't collide with anyone else's.

### 2. Configure variables

```
cp terraform/terraform.tfvars.example terraform/terraform.tfvars
```

Edit as needed — region, instance sizes, `environment` name, and `github_repository` (must match your GitHub `owner/repo`, since it's used in the OIDC trust policy).

### 3. Deploy the infrastructure

```
cd terraform
terraform init
terraform plan
terraform apply
```

This provisions: a VPC with public/private subnets across 2 AZs + NAT Gateway, an Application Load Balancer, an EC2 Auto Scaling Group (1–2 instances in private subnets), an RDS PostgreSQL instance (private), an ECR repository, IAM roles (EC2 instance profile + a GitHub OIDC deploy role), a Secrets Manager secret for DB credentials, and an SSM parameter tracking the deployed image tag.

Check `terraform output` for `alb_dns_name`, `rds_endpoint`, `vpc_id`, and `subnet_ids`.

### 4. One-time CI/CD setup (manual, in GitHub)

1. **Production approval gate**: repo Settings → Environments → New environment named `main` → add required reviewers. Without this, merges to `main` deploy immediately with no approval step.
2. **Slack notifications** (optional): create a Slack Incoming Webhook, add it as a repo secret named `SLACK_WEBHOOK_URL`. All notification steps are `continue-on-error`, so the pipeline works fine without it — it just silently skips the Slack post.

### 5. Deploying app changes

- PR → `develop`: CI runs (unit + integration tests, Trivy dependency scan, Docker build check)
- Merge to `develop`: auto-builds the image, scans it, pushes to ECR, updates the SSM image-tag parameter, and triggers an ASG instance refresh — fully automatic
- PR → `main`: same CI checks, gating the promotion
- Merge to `main`: same deploy flow, held behind the `main` GitHub Environment's manual approval

### 6. Tearing down

```
cd terraform
terraform destroy
```

The bootstrap state bucket/lock table are separate and untouched by this — only run `terraform destroy` inside `terraform/bootstrap` if you're permanently done and want to delete the state history too.

## Architecture decisions

- **Single environment, not per-branch stacks.** Both `develop` and `main` deploy to the same ASG/RDS/ALB. A second full stack means a second NAT Gateway and a second ALB — neither is Free Tier eligible, so duplicating them would roughly double the always-on cost. The `main` GitHub Environment's manual approval gate substitutes for a separate "production" stack.
- **Private subnets for compute and the database.** EC2 instances and RDS have no public IP; only the ALB sits in public subnets. The NAT Gateway gives private subnets outbound internet access (ECR pulls, SSM, package installs) without any inbound exposure.
- **No SSH.** EC2 instances have no port 22 open anywhere. Access is only via the instance profile's SSM permissions (`aws ssm start-session`), which removes an entire class of exposed-port / weak-key-pair risk and gives IAM-authenticated, CloudTrail-audited access instead.
- **ALB + Auto Scaling Group instead of a single instance.** Health-check-based instance replacement and a stable DNS endpoint, with `min_size = 1` / `max_size = 2` keeping the always-on footprint minimal.
- **Docker image pulled at boot, not baked into the AMI.** The launch template's `user_data` logs into ECR and pulls whatever tag is in the SSM parameter `/{environment}/app/image-tag`. A deploy is just "update the parameter, then refresh the ASG" — no AMI-build pipeline needed.
- **GitHub OIDC instead of long-lived AWS keys.** The `ci_deploy` IAM role trusts GitHub's OIDC provider, scoped by the `sub` claim to this one repository. CI/CD gets short-lived, auto-rotated credentials — no static AWS access keys stored in GitHub Secrets.
- **Composite GitHub Actions for repeated logic** (`test-python-app`, `docker-build`, `deploy-ec2`, `notify-slack`). Keeps each of the 4 workflow files readable as a short list of named steps instead of duplicating shell blocks across all of them.
- **Remote Terraform state in S3 + DynamoDB**, bootstrapped as a separate one-time config. Keeps state out of git, supports concurrent-safe applies, and S3 versioning gives a rollback path if state gets corrupted.
- **Monitoring via CloudWatch + Grafana dashboards-as-code**, not a self-hosted Prometheus/Grafana stack. CPU/RDS/ALB metrics are already collected natively by AWS at no extra cost; a self-hosted monitoring stack would mean another always-on, non-Free-Tier EC2 instance just to re-collect metrics AWS already has.

## Security considerations

- **No inbound SSH anywhere.** EC2 access is exclusively via SSM Session Manager — IAM-authenticated and logged in CloudTrail, not key-pair SSH.
- **RDS is not publicly accessible** and only reachable from the app's security group on port 5432 — not from the internet, not even directly from the ALB.
- **Security groups reference other security groups, not CIDR blocks, between tiers.** ALB → EC2 allows only port 80 from the ALB's own SG; EC2 → RDS allows only port 5432 from the EC2 SG. Only the ALB's SG accepts `0.0.0.0/0`, and only on ports 80/443.
- **Database credentials live in AWS Secrets Manager**, generated with Terraform's `random_password` at apply time — never hardcoded, never committed, never passed as a plain environment variable.
- **CI/CD uses GitHub OIDC federation**, scoped by `sub` claim to this exact repository — no long-lived AWS access keys stored in GitHub Secrets.
- **IAM roles follow least privilege per use case.** The EC2 instance role can only pull from this one ECR repo, read this one Secrets Manager secret, and read this one SSM parameter — not broad wildcard resource access. Same pattern for the CI deploy role, scoped to specific ASG/ECR/SSM parameter ARNs.
- **Dependency and image scanning gate every deploy.** Trivy scans the app's Python dependencies (CI) and the built Docker image (CD) for CRITICAL/HIGH vulnerabilities before anything reaches ECR.
- **Terraform state is encrypted at rest** (S3 SSE) and the state bucket blocks all public access — state files can contain sensitive resource attributes, so this isn't optional.

## Cost optimization measures

- **Single shared environment** for `develop` and `main`, avoiding a second NAT Gateway (~$32/mo) and a second ALB (~$16/mo) — the two priciest non-Free-Tier components in this stack.
- **Small instance sizes by default**: `t3.small` for app EC2, `db.t3.micro` for RDS (Free Tier eligible for 12 months on a new AWS account).
- **ASG `min_size = 1`**, keeping only one instance running at baseline; `max_size = 2` only for brief overlap during instance refresh or a genuine traffic spike, not a permanently-on second instance.
- **RDS storage sized for a demo workload** (20 GB `gp3`), with `backup_retention_period` set to 7 days rather than the AWS max of 35, balancing recovery window against backup storage cost.
- **No self-hosted monitoring stack.** Dashboards read CloudWatch metrics AWS already collects for free, instead of paying for an additional EC2 instance to run Prometheus/Grafana.
- **ECR's built-in `scan_on_push`** for vulnerability scanning, avoiding a separate paid image-scanning service.
- **DynamoDB lock table uses `PAY_PER_REQUEST` billing** — a lock table used briefly per `terraform apply` doesn't justify provisioned throughput cost.
- **SSM Session Manager instead of a bastion host** — no extra always-on EC2 instance just to allow instance access.

## Secret management (implemented)

Database credentials are stored in AWS Secrets Manager, not in code, `.tfvars`, or environment variables:

- Terraform's `random_password` generates a 24-character password at `apply` time — never chosen or typed by a human, never appears in the Terraform config.
- The secret (username, password, host, port, dbname) is stored as a single JSON blob in Secrets Manager, versioned automatically.
- Only the EC2 instance role can read it, scoped to that one secret's ARN — not a wildcard grant.
- CI/CD needs no AWS credentials beyond the OIDC-federated `ci_deploy` role — there are no static AWS access keys or database passwords stored as GitHub Secrets, aside from the optional Slack webhook URL.

To read the current DB credentials (e.g. for manual debugging from an SSM session on an app instance):

```
aws secretsmanager get-secret-value --secret-id dev/app/db-credentials --query SecretString --output text | jq
```

## Backup strategy (implemented)

RDS takes automated daily backups with a 7-day retention period, during an explicit backup window (`03:00–04:00` UTC) that doesn't overlap the weekly maintenance window (`mon 04:30–05:30` UTC), with `copy_tags_to_snapshot` enabled for traceability.

This gives point-in-time recovery to any second within the last 7 days:

```
aws rds restore-db-instance-to-point-in-time \
  --source-db-instance-identifier dev-postgres \
  --target-db-instance-identifier dev-postgres-restored \
  --restore-time 2026-07-01T12:00:00Z
```

(RDS always restores to a new instance — there's no in-place restore.)

`skip_final_snapshot = true` is a deliberate trade-off for this assignment: it lets `terraform destroy` tear the DB down cleanly without needing a unique final-snapshot name on every teardown. In a real production setup this would flip to `skip_final_snapshot = false` with `deletion_protection = true`, so a deletion can't happen without a final backup and an explicit protection override.
