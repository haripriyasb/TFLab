# PostgreSQL Lab on AWS with Terraform and GitHub Actions

Terraform that builds a small, three-node PostgreSQL lab on AWS, with separate dev and prod environments and a GitHub Actions workflow for `plan` and `apply`. I use it to practice PostgreSQL replication, high availability and disaster recovery on real infrastructure.

## What it builds

| Node | Region | Purpose |
|---|---|---|
| `pg1` | us-east-1 | Primary PostgreSQL node |
| `pg2` | us-east-1 (second availability zone) | Second node in the primary region |
| `pg3` | us-west-2 | Disaster recovery node in another region |

Each node:
- Runs Ubuntu 24.04 with PostgreSQL installed on first boot (`user_data.sh`)
- Uses AWS Systems Manager Session Manager for access, so no SSH keys or open SSH ports are needed
- `pg2` and `pg3` can have an optional extra EBS data volume (`data_volume_size`)

`pg2` and `pg3` use the reusable `modules/pg-node` module.

## Repo layout

```
bootstrap/          One-time setup: encrypted, versioned S3 state bucket, GitHub OIDC provider, and plan/apply IAM roles
backends/           S3 backend settings for each environment (dev, prod)
config/             Per-environment settings in YAML (names, regions, AZs, instance type, disk sizes)
modules/pg-node/    Reusable module for one PostgreSQL EC2 node
main.tf             pg1, plus pg2 and pg3 through the module
.github/workflows/  terraform.yml: manual plan/apply workflow
```

## How it works

1. **Bootstrap once** (from `bootstrap/`) to create the S3 state bucket and the IAM roles GitHub Actions uses through OIDC, so there are no long-lived AWS keys.
2. **Change settings in a pull request.** Edit `config/dev.yaml` or `config/prod.yaml` and merge.
3. **Run the workflow** from the Actions tab. Choose `dev` or `prod`, then `plan` or `apply`.
   - `plan` uses a read-only role. `apply` uses a separate apply role.
   - The workflow runs `fmt`, `validate` and `plan`, and posts the plan in the run summary.
   - Only one run per environment can happen at a time.
4. **Connect to a node** with the `connect_command` output:
   ```bash
   aws ssm start-session --target <instance-id> --region us-east-1
   ```

## Run locally

```bash
terraform init -backend-config=backends/dev.s3.tfbackend
terraform plan -var="environment=dev"
```

## Notes

- The default instance type is `t3.micro` to keep costs low. Remember to destroy the lab when you're done.
- This is a learning lab, not a production template.
