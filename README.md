# AWS Infrastructure with Terraform

Terraform code I wrote to learn how cloud infrastructure is set up as code. It creates a basic AWS network with public and private subnets, security groups, an EC2 server and IAM roles, split into reusable modules.

I haven't applied this to a live AWS account. The code passes `terraform fmt` and `terraform validate`, and those checks run automatically on every pull request.

## Tools

Terraform, AWS (VPC, EC2, IAM, S3, DynamoDB), GitHub Actions

## What's in it

- `modules/vpc` - a VPC with a public and private subnet in each availability zone, an internet gateway and an optional NAT gateway.
- `modules/security-groups` - a web security group (ports 80 and 443, with SSH limited to one IP range) and a database security group.
- `modules/ec2` - an EC2 server with a start up script.
- `modules/iam` - IAM role and instance profile for the server.
- `environments/dev` - puts the modules together for a dev environment.
- `bootstrap` - creates the S3 bucket and DynamoDB table that store and lock the Terraform state. This is run once, by hand, before everything else.

Every resource gets the same tags (Project, Environment, Owner, ManagedBy).

## Checks on pull requests

The workflow in `.github/workflows/terraform-ci.yml` runs:

1. `terraform fmt` to check formatting.
2. `terraform validate` on each module and the dev environment.
3. `terraform plan`, but only if an AWS role is set up in the repo settings. It logs in to AWS with GitHub OIDC, so no AWS keys are stored, and posts the plan as a comment on the pull request.

To turn on the plan step, add these repository variables: `AWS_ROLE_ARN`, `AWS_REGION`, `TF_STATE_BUCKET` and `TF_LOCK_TABLE`.

## How to use it

```bash
# 1. Create the state bucket and lock table (once)
cd bootstrap
terraform init
terraform apply

# 2. Set up the dev environment
cd ../environments/dev
cp backend.hcl.example backend.hcl            # add your bucket and table names
cp terraform.tfvars.example terraform.tfvars  # add your settings
terraform init -backend-config=backend.hcl

# 3. Check before applying anything
terraform fmt -check -recursive
terraform validate
terraform plan
```

## Cost warning

Applying this creates AWS resources that cost money. The NAT gateway costs the most, even when idle. Set `enable_nat_gateway = false` if you don't need it, and run `terraform destroy` when you're finished.

## Licence

MIT

Saianirudh Boorla
[LinkedIn](https://www.linkedin.com/in/sai-anirudh-boorla-17a110142/)
