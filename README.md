# Image Service Infrastructure

Terraform infrastructure for an image service running on AWS. The code is
organised as reusable modules with a separate bootstrap stack for remote
state, so environments can be created consistently and safely.

## Architecture

The `dev` environment provisions:

- **VPC** across two Availability Zones, with a single NAT gateway option
  for cost control in non-production
- **ECR** repositories for the backend, frontend and image-processor
  Lambda container images
- **S3** bucket for storing images
- **RDS** database in private subnets, with configurable Multi-AZ,
  deletion protection and final-snapshot behaviour
- **ECS** compute, an **ALB**, **SQS** queues and **Lambda** functions
  for image processing
- **GitHub OIDC** roles so CI/CD can deploy to AWS without long-lived
  access keys

## Repository structure

```text
.
├── bootstrap/        # Remote-state backend: versioned, encrypted S3
│                     # bucket with public access blocked and TLS-only policy
├── envs/
│   └── dev/          # Development environment wiring the modules together
└── modules/
    ├── alb/          # Application Load Balancer
    ├── ecr/          # Container image repositories
    ├── ecs/          # Container compute
    ├── github-oidc/  # GitHub Actions OIDC deployment roles
    ├── lambda/       # Image-processing Lambda functions
    ├── rds/          # Relational database
    ├── s3/           # Image storage bucket
    ├── sqs/          # Queues for async processing
    └── vpc/          # Networking
```

## Prerequisites

- Terraform `1.16.0` (see `.terraform-version`)
- AWS credentials with permission to create the resources above
- An S3 backend for state, created once from `bootstrap/`

## Usage

Create the remote-state backend first (one time):

```bash
cd bootstrap
terraform init
terraform apply
```

Then deploy the development environment:

```bash
cd envs/dev
terraform init
terraform plan
terraform apply
```

Review the plan carefully before applying, and use the variables in
`envs/dev/variables.tf` to adjust region, VPC CIDR and safety settings
such as deletion protection for your account.

## Notes

- State bucket has versioning, default encryption, public-access block
  and `prevent_destroy` enabled.
- Cost-sensitive defaults (single NAT gateway, mutable ECR tags,
  optional force-destroy) are intended for development; tighten them
  before using this in production.
