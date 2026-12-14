# IT-Tools on AWS ECS

A production-style DevOps portfolio project that deployed **IT-Tools** on **AWS ECS Fargate** using Docker, Terraform, GitHub Actions, Amazon ECR, Route 53, and ACM.

Terraform provisioned **37 runtime resources**. After the ECS deployment passed its public HTTPS health check, I **intentionally decommissioned the runtime stack** to avoid ongoing charges for resources such as Fargate tasks, the Application Load Balancer, and the NAT Gateway.

The project demonstrates a complete infrastructure and deployment lifecycle:

**build → scan → publish → smoke-test → provision → deploy → validate → destroy**

## Architecture

![AWS ECS Architecture](docs/screenshots/architecture-diagram.png)

### Application Flow

Route 53 resolves the custom domain to the Application Load Balancer.

`Client → HTTPS ALB → Target Group → ECS Fargate → NGINX → IT-Tools`

### Deployment Flow

`GitHub Actions builds and verifies an ECR image → Manual Terraform deployment selects its Git SHA → ECS Fargate`

## Recorded AWS Demo

![Recorded AWS demo](docs/screenshots/live-demo.gif)

The recording shows IT-Tools running on ECS Fargate through its custom HTTPS domain. The original runtime was torn down after validation.

[Successful ECS deployment and health check](https://github.com/kkruze/it-tools-ecs/actions/runs/37100393369) · [Successful runtime teardown](https://github.com/kkruze/it-tools-ecs/actions/runs/37104752140)

## What I Built

- Containerized IT-Tools using a multi-stage Docker build
- Built production images for `linux/amd64`
- Deployed the application to AWS ECS Fargate
- Placed ECS tasks inside private subnets with no public IP
- Exposed the application through an Application Load Balancer
- Configured HTTP to HTTPS redirection
- Added TLS using AWS Certificate Manager
- Connected `tm.magidali.com` through Route 53
- Provisioned 37 runtime resources using modular Terraform
- Stored Docker images in Amazon ECR
- Tagged Docker images using the Git commit SHA
- Used GitHub Actions OIDC authentication instead of long-lived AWS credentials
- Added pre-deployment container health testing
- Added Trivy image scanning and used Checkov during Terraform development
- Added Terraform formatting and validation checks, TFLint, and pull request plans
- Added post-deployment `/health` verification
- Used Amazon S3 for remote Terraform state
- Added a manually triggered Terraform destroy workflow for runtime infrastructure

## CI/CD

### Pull Request Validation

[Terraform Plan](.github/workflows/plan.yaml) checks pull requests targeting `main`:

```text
terraform fmt
        ↓
terraform validate
        ↓
TFLint
        ↓
terraform plan
```

### Build, Scan, Publish & Smoke-Test

[Build and Push Image](.github/workflows/build-and-push.yml) runs when application or container build files change on `main`, or when started manually. It builds a `linux/amd64` image, scans it with Trivy, and pushes it to ECR with the Git commit SHA as the tag. A separate job pulls that exact image, starts it, and checks `/health`. Run the ECS deployment after this check passes.

[Successful image build and smoke test](https://github.com/kkruze/it-tools-ecs/actions/runs/38100071948)

![Build and Push Pipeline](docs/screenshots/build-and-push.png)

### Deploy to ECS

[Terraform Deploy](.github/workflows/deploy.yml) is started manually with the SHA tag of an image already in ECR. It initializes Terraform, creates and applies the plan, then checks the HTTPS `/health` endpoint. A push to `main` does not deploy to ECS.

These screenshots show a successful earlier deployment.

![Successful Deployment Workflow](docs/screenshots/deploy-workflow.png)

![Terraform Deployment](docs/screenshots/terraform-deploy.png)

### Infrastructure Destroy

Runtime infrastructure can be removed through the manually triggered [Destroy AWS Infrastructure](.github/workflows/destroy.yml) workflow:

```text
GitHub Actions
        ↓
AWS OIDC Authentication
        ↓
Terraform Init
        ↓
Terraform Destroy
        ↓
Runtime Infrastructure Removed
```

## AWS Infrastructure

```text
AWS
│
├── Route 53
│   └── tm.magidali.com
│
├── ACM
│   └── TLS Certificate
│
├── VPC
│   ├── Public Subnet A
│   │   ├── Application Load Balancer
│   │   └── NAT Gateway
│   │
│   ├── Public Subnet B
│   │   └── Application Load Balancer
│   │
│   ├── Private Subnet A
│   │   └── ECS Fargate
│   │
│   └── Private Subnet B
│       └── ECS Fargate
│
├── ECR
│   └── Docker Images
│
├── CloudWatch
│   └── ECS Logs
│
└── S3
    └── Terraform Remote State
```

The Application Load Balancer spans two public subnets across separate Availability Zones.

The ECS service runs inside private subnets with **no public IP** and accepts application traffic only from the ALB security group on port `8080`.

A single NAT Gateway provides outbound connectivity for the private subnets while keeping the architecture cost-conscious.

## Security

- GitHub Actions authenticates to AWS using OIDC
- The workflows assume an AWS IAM role with temporary credentials; they don’t require long-lived AWS access keys
- ECS tasks run inside private subnets
- ECS tasks have no public IP
- HTTPS is provided through AWS ACM
- HTTP traffic is redirected to HTTPS
- ECS accepts application traffic only from the ALB security group
- Trivy blocks image publication on HIGH or CRITICAL OS and library findings that have a fix available
- ECR uses immutable image tags and is configured to scan on push
- Pull requests run Terraform formatting and validation checks, TFLint, and a plan
- Application health is verified before and after deployment

**Checkov development scans:** Local Terraform scans went from **58 passed / 20 failed** to **67 passed / 11 failed** after hardening changes, including security-group descriptions, immutable ECR tags, and invalid-header filtering on the ALB. These are historical scan results; Checkov is not a gate in the current GitHub Actions workflows.

## Challenges & Solutions

### Docker Architecture Mismatch

A local Docker build on Apple Silicon can produce an ARM image, while this project deploys an `amd64` image to ECS.

**Solution:** Built the production image explicitly for `linux/amd64` using Docker Buildx.

### ALB Health Check Failures

The target group initially failed health checks because the application did not expose the expected `/health` endpoint correctly.

**Solution:** Added a dedicated NGINX `/health` route returning `200 OK` and configured the ALB target group to use that endpoint.

### Container Vulnerability Detected in CI

Trivy [blocked image publication](https://github.com/kkruze/it-tools-ecs/actions/runs/37093551032) after detecting a HIGH-severity vulnerability in Alpine’s `pcre2` package.

**Solution:** Updated the package during the Docker build. The [subsequent run](https://github.com/kkruze/it-tools-ecs/actions/runs/37100393369) passed the Trivy scan, deployed to ECS, and passed the HTTPS health check.

### Secure GitHub-to-AWS Authentication

The CI/CD pipeline required AWS access without storing permanent AWS credentials in GitHub.

**Solution:** Configured GitHub Actions to assume an AWS IAM role through GitHub OIDC.

### Infrastructure Cost Management

Cloud infrastructure such as NAT Gateways and Application Load Balancers can continue generating charges when left running.

**Solution:** Added a manually triggered Terraform destroy workflow and verified the runtime infrastructure was removed after project validation.

## Deployment Evidence

### ECS Service

The deployed ECS service reached the desired running state successfully.

![ECS Service](docs/screenshots/ecs-service.png)

### Application Health Endpoint

The public HTTPS health endpoint returned a successful response.

![Health Check](docs/screenshots/health-check.png)

### Infrastructure Destroy

The Terraform destroy workflow confirmed that all **37 runtime resources** were removed after deployment and validation. The Terraform bootstrap configuration is separate from that runtime stack.

![Destroy Workflow](docs/screenshots/destroy-workflow.png)

## Repository Structure

```text
.
├── .github/
│   └── workflows/
│       ├── build-and-push.yml
│       ├── deploy.yml
│       ├── destroy.yml
│       └── plan.yaml
│
├── app/
│
├── docs/
│   └── screenshots/
│
├── infra/
│   ├── bootstrap/
│   │   └── Terraform bootstrap configuration
│   │
│   ├── modules/
│   │   ├── acm/
│   │   ├── alb/
│   │   ├── ecr/
│   │   ├── ecs/
│   │   ├── security/
│   │   └── vpc/
│   │
│   └── Terraform root configuration
│
├── Dockerfile
├── nginx.conf
└── README.md
```

### Terraform Modules

| Module | Purpose |
|---|---|
| `acm` | TLS certificate creation and DNS validation |
| `alb` | Application Load Balancer, listeners, target group, and health checks |
| `ecr` | Amazon ECR repository for Docker images |
| `ecs` | ECS cluster, task definition, service, IAM execution role, and logging |
| `security` | ALB and ECS security groups and traffic rules |
| `vpc` | VPC, public/private subnets, Internet Gateway, NAT Gateway, and routing |

## Tech Stack

**AWS:** ECS Fargate, ECR, Application Load Balancer, Route 53, ACM, VPC, IAM, CloudWatch, S3

**Infrastructure:** Terraform

**CI/CD:** GitHub Actions, GitHub OIDC

**Containers:** Docker, Docker Buildx, NGINX

**Security & Validation:** Trivy, Terraform validation, TFLint, Checkov (local development)

**Application:** IT-Tools

## Infrastructure Lifecycle

```text
Provision
    ↓
Deploy
    ↓
Validate
    ↓
Destroy
```

The runtime AWS infrastructure can be recreated through Terraform and removed through the GitHub Actions destroy workflow after testing, helping prevent unnecessary cloud costs.

---

**Magdi Ali**  
DevOps Engineer
