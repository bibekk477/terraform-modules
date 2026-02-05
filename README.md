# Day 20: EKS Cluster with Custom Terraform Modules

A production-ready Amazon EKS (Elastic Kubernetes Service) cluster deployment using custom Terraform modules. This configuration demonstrates enterprise-level infrastructure design with complete control over every resource, rather than relying on public community modules.

## 📋 Table of Contents

- [Project Overview](#-project-overview)
- [Architecture](#-architecture)
- [Module Structure](#-module-structure)
- [Prerequisites](#prerequisites)
- [Quick Start](#quick-start)
- [Custom Modules Explained](#-custom-modules-explained)
- [Resources Provisioned](#-resources-provisioned)
- [Component Purpose & Dependencies](#-component-purpose--dependencies)
- [Deployment Steps](#-step-by-step-deployment)
- [Verification & Testing](#-verification--testing)
- [Cost Breakdown](#-cost-breakdown)
- [Configuration Options](#configuration-options)
- [Managing the Cluster](#managing-the-cluster)
- [Cleanup](#-cleanup)
- [Troubleshooting](#troubleshooting)
- [Next Steps](#next-steps)

---

## 🎯 Project Overview

This project demonstrates **production-ready EKS cluster deployment** using **4 custom Terraform modules** instead of public community modules. The infrastructure showcases enterprise-level practices including:

✅ **Full Infrastructure Ownership** - Every resource is defined in custom modules  
✅ **Multi-AZ High Availability** - 3 availability zones for fault tolerance  
✅ **Security Best Practices** - KMS encryption, IRSA, private subnets, IMDSv2  
✅ **Cost Optimization** - Single NAT Gateway, Spot instances  
✅ **Modular Design** - Reusable modules for VPC, IAM, EKS, Secrets Manager  
✅ **Complete Transparency** - Understand every resource created and why

### Why Custom Modules?

| Aspect            | Public Modules           | Custom Modules (This Project)       |
| ----------------- | ------------------------ | ----------------------------------- |
| **Control**       | Limited customization    | ✅ Full control over every resource |
| **Learning**      | Abstract complexity      | ✅ Learn exactly how EKS works      |
| **Customization** | Pre-defined patterns     | ✅ Tailor to your specific needs    |
| **Transparency**  | Need to read source code | ✅ All code is local & clear        |
| **Maintenance**   | Community maintained     | ✅ Self-maintained, no surprises    |

---

## 🏗️ Architecture

### High-Level Overview

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           AWS Cloud (us-east-1)                             │
│                                                                             │
│  Internet ──────────────────────────────────────────────────┐               │
│                                                             │               │
│  ┌──────────────────────────────────────────────────────────▼────────────┐  │
│  │                        VPC (10.0.0.0/16)                              │  │
│  │                                                                        │  │
│  │  ┌────────────────────────────┐    ┌─────────────────────────────┐    │  │
│  │  │   PUBLIC SUBNETS (3 AZs)   │    │  PRIVATE SUBNETS (3 AZs)    │    │  │
│  │  │  ┌──────────────────────┐  │    │  ┌───────────────────────┐  │    │  │
│  │  │  │ Internet Gateway     │  │    │  │   EKS Cluster v1.31   │  │    │  │
│  │  │  │ (IGW)               │  │    │  │                       │  │    │  │
│  │  │  └──────────┬───────────┘  │    │  │  ┌─────────────────┐  │  │    │  │
│  │  │             │              │    │  │  │ Control Plane   │  │  │    │  │
│  │  │  ┌──────────▼───────────┐  │    │  │  │ (AWS Managed)   │  │  │    │  │
│  │  │  │  NAT Gateway        │──┼────┼──┼─►└─────────────────┘  │  │    │  │
│  │  │  │  (with Elastic IP)  │  │    │  │                       │  │    │  │
│  │  │  └─────────────────────┘  │    │  │  ┌─────────────────┐  │  │    │  │
│  │  │                            │    │  │  │ Worker Nodes    │  │  │    │  │
│  │  │  Public Subnets (3)        │    │  │  │ • General (2)   │  │  │    │  │
│  │  │  10.0.101.0/24             │    │  │  │ • Spot (1)      │  │  │    │  │
│  │  │  10.0.102.0/24             │    │  │  └─────────────────┘  │  │    │  │
│  │  │  10.0.103.0/24             │    │  │                       │  │    │  │
│  │  └────────────────────────────┘    │  │  Security Groups      │  │    │  │
│  │                                    │  │  • Cluster SG         │  │    │  │
│  │                                    │  │  • Node SG            │  │    │  │
│  │                                    │  │                       │  │    │  │
│  │                                    │  │  Private Subnets (3)  │  │    │  │
│  │                                    │  │  10.0.1.0/24          │  │    │  │
│  │                                    │  │  10.0.2.0/24          │  │    │  │
│  │                                    │  │  10.0.3.0/24          │  │    │  │
│  │                                    │  └───────────────────────┘  │    │  │
│  └────────────────────────────────────────────────────────────────┘    │  │
│                                                                         │  │
│  ┌─────────────────────────────────────────────────────────────────┐   │  │
│  │         IAM, KMS, CloudWatch, OIDC (Security & Logging)         │   │  │
│  └─────────────────────────────────────────────────────────────────┘   │  │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Traffic Flow

1. **Internet → IGW** - External traffic enters through Internet Gateway
2. **IGW → Public Subnets** - Routed to public subnets (load balancers)
3. **Public Subnets → NAT Gateway** - Outbound traffic from private subnets
4. **NAT → Private Subnets** - NAT translates private IPs to public (Kubernetes nodes)
5. **Private Subnets → EKS** - Kubernetes nodes communicate internally
6. **EKS → Internet** - Pods reach internet via NAT Gateway

---

## 📦 Module Structure

```
modules/
├── vpc/              # Custom VPC module
│   ├── main.tf       # VPC, subnets, IGW, NAT
│   ├── variables.tf  # Input variables
│   └── outputs.tf    # Output values
│
├── iam/              # Custom IAM roles module
│   ├── main.tf       # IAM roles and policies
│   ├── variables.tf  # Input variables
│   └── outputs.tf    # Output values
│
├── eks/              # Custom EKS cluster module
│   ├── main.tf       # EKS cluster, node groups
│   ├── variables.tf  # Input variables
│   ├── outputs.tf    # Output values
│   └── templates/
│       └── userdata.sh # Node startup script
│
└── secrets-manager/  # Custom Secrets Manager module
    ├── main.tf       # KMS key, secrets, policies
    ├── variables.tf  # Input variables
    └── outputs.tf    # Output values
```

---

## Prerequisites

### Required Tools

1. **Docker** installed and running

   ```bash
   docker --version
   docker ps
   ```

2. **Docker Compose** (optional, for easier LocalStack management)

   ```bash
   docker-compose --version
   ```

3. **AWS CLI** v2.x installed and configured (for LocalStack endpoint)

   ```bash
   aws --version
   ```

4. **Terraform** >= 1.3 installed

   ```bash
   terraform version
   ```

5. **kubectl** v1.31+ installed (for cluster verification)
   ```bash
   kubectl version --client
   ```

### System Requirements

- **RAM:** 4GB minimum (8GB recommended for LocalStack + Terraform)
- **Disk Space:** 2GB for LocalStack images
- **CPU:** 2 cores minimum

### Optional But Recommended

- **LocalStack CLI** for easier management
  ```bash
  pip install localstack
  ```

---

## LocalStack Setup

### Option 1: Docker Command (Quick Start)

```bash
# Start LocalStack with all services enabled
docker run -d \
  --name localstack \
  -p 4566:4566 \
  -p 4571:4571 \
  -e SERVICES=ec2,iam,eks,kms,logs,sts,elasticloadbalancing \
  -e DEBUG=1 \
  -e DATA_DIR=/tmp/localstack/data \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -v /tmp/localstack:/tmp/localstack \
  localstack/localstack:latest
```

**Wait for startup:**

```bash
# Check logs
docker logs localstack -f

# Once you see "Ready", LocalStack is running
# Press Ctrl+C to exit logs
```

### Option 2: Docker Compose (Recommended)

Create `docker-compose.yml`:

```yaml
version: "3.8"

services:
  localstack:
    image: localstack/localstack:latest
    ports:
      - "4566:4566" # Main endpoint
      - "4571:4571" # Alternative endpoint
    environment:
      - SERVICES=ec2,iam,eks,kms,logs,sts,elasticloadbalancing
      - DEBUG=1
      - DATA_DIR=/tmp/localstack/data
      - DOCKER_HOST=unix:///var/run/docker.sock
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - localstack_data:/tmp/localstack
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:4566/_localstack/health"]
      interval: 5s
      timeout: 5s
      retries: 5

volumes:
  localstack_data:
```

**Start LocalStack:**

```bash
# Start in background
docker-compose up -d

# Check status
docker-compose logs -f

# Stop LocalStack
docker-compose down

# Stop and remove all data
docker-compose down -v
```

### Option 3: LocalStack CLI

```bash
# Install
pip install localstack

# Start
localstack start -d

# Stop
localstack stop

# View logs
localstack logs
```

### Verify LocalStack is Running

```bash
# Check health endpoint
curl http://localhost:4566/_localstack/health

# Expected response:
{
  "services": {
    "ec2": "running",
    "iam": "running",
    "eks": "running",
    "kms": "running",
    "logs": "running",
    "sts": "running"
  },
  "version": "...",
  "features": {...}
}
```

---

## Quick Start

### 1. Configure AWS CLI for LocalStack

Create or edit `~/.aws/credentials`:

```ini
[localstack]
aws_access_key_id = test
aws_secret_access_key = test
```

Create or edit `~/.aws/config`:

```ini
[profile localstack]
region = us-east-1
output = json
```

### 2. Test LocalStack Connection

```bash
# Test with LocalStack endpoint
AWS_ACCESS_KEY_ID=test \
AWS_SECRET_ACCESS_KEY=test \
aws --endpoint-url http://localhost:4566 \
  ec2 describe-regions

# Expected output: returns mock AWS regions
```

### 3. Set Environment Variables for Terraform

```bash
export AWS_ACCESS_KEY_ID=test
export AWS_SECRET_ACCESS_KEY=test
export AWS_DEFAULT_REGION=us-east-1
export AWS_ENDPOINT_URL=http://localhost:4566
```

**Make it permanent:**

```bash
# Add to ~/.bashrc or ~/.zshrc
echo 'export AWS_ACCESS_KEY_ID=test' >> ~/.bashrc
echo 'export AWS_SECRET_ACCESS_KEY=test' >> ~/.bashrc
echo 'export AWS_DEFAULT_REGION=us-east-1' >> ~/.bashrc
echo 'export AWS_ENDPOINT_URL=http://localhost:4566' >> ~/.bashrc

# Reload shell
source ~/.bashrc
```

### 4. Configure Terraform for LocalStack

Create `provider.tf` or update your `main.tf`:

```hcl
terraform {
  required_version = ">= 1.3"
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"  # Use v5 for LocalStack compatibility
    }
  }
}

provider "aws" {
  region = "us-east-1"

  # LocalStack endpoint configuration
  endpoints {
    ec2            = "http://localhost:4566"
    iam            = "http://localhost:4566"
    eks            = "http://localhost:4566"
    kms            = "http://localhost:4566"
    logs           = "http://localhost:4566"
    sts            = "http://localhost:4566"
    elasticloadbalancing = "http://localhost:4566"
  }

  # Allow insecure connections (localhost)
  skip_credentials_validation = true
  skip_requesting_account_id  = true
  skip_region_validation      = true

  # Use LocalStack defaults
  access_key = "test"
  secret_key = "test"
}
```

### 5. Initialize Terraform

```bash
cd terraform-modules/
terraform init
```

**Expected output:**

```
Terraform has been successfully configured!
```

### 6. Review the Plan

```bash
terraform plan
```

**Expected output:**

```
Plan: 44 to add, 0 to change, 0 to destroy.
```

### 7. Apply Configuration

```bash
terraform apply
```

Type `yes` when prompted. **Deployment takes ~2-5 minutes (vs 15-25 on real AWS).**

### 8. Verify Deployment

```bash
# List created resources in LocalStack
AWS_ENDPOINT_URL=http://localhost:4566 \
aws ec2 describe-vpcs

# List EKS clusters
AWS_ENDPOINT_URL=http://localhost:4566 \
aws eks list-clusters

# Expected output:
{
  "clusters": ["eks-cluster"]
}
```

---

## 📦 Custom Modules Explained

### Module 1: VPC Module (`modules/vpc/`)

**Purpose:** Creates the networking foundation for EKS cluster.

**Why We Need It:**

- EKS requires specific VPC configuration with public and private subnets
- Proper subnet tagging is critical for Kubernetes service discovery
- NAT Gateway enables private nodes to access internet (pull images, updates)

**Resources Created:**

- 1 VPC (10.0.0.0/16)
- 3 Public Subnets (across 3 AZs for load balancers)
- 3 Private Subnets (across 3 AZs for worker nodes)
- 1 Internet Gateway (public internet access)
- 1 NAT Gateway (private subnet outbound traffic)
- 1 Elastic IP (for NAT Gateway)
- Route Tables and Associations

**Key Features:**

```hcl
# Automatic EKS subnet tagging
public_subnet_tags = {
  "kubernetes.io/role/elb" = "1"  # For public load balancers
}

private_subnet_tags = {
  "kubernetes.io/role/internal-elb" = "1"  # For internal LBs
}
```

---

### Module 2: IAM Module (`modules/iam/`)

**Purpose:** Creates IAM roles and policies for EKS cluster and worker nodes.

**Why We Need It:**

- EKS control plane needs permissions to manage AWS resources
- Worker nodes need permissions to join cluster and run workloads
- OIDC enables pods to assume IAM roles (IRSA)

**Resources Created:**

- EKS Cluster IAM Role with policies
- EKS Node Group IAM Role with policies
- OIDC Provider for IRSA (pod-level IAM permissions)

**Note on LocalStack:** IAM resources are fully emulated but don't enforce permissions. This is perfect for testing infrastructure code.

---

### Module 3: EKS Module (`modules/eks/`)

**Purpose:** Creates the Kubernetes cluster and worker nodes.

**Why We Need It:**

- Provisions the actual Kubernetes cluster (emulated in LocalStack)
- Creates managed node groups (worker nodes)
- Configures cluster security, logging, and encryption

**Resources Created:**

- EKS Cluster (Kubernetes v1.31 - simulated)
- KMS Key (for encryption - emulated)
- CloudWatch Log Group (cluster logs - emulated)
- 2 Node Groups (General + Spot)
- Security Groups and OIDC Provider

**LocalStack Limitations:**

- ⚠️ EKS is emulated at the API level (resources are created but not fully functional)
- ⚠️ Actual Kubernetes cluster won't be running (no `kubectl` access)
- ✅ Perfect for testing Terraform code and infrastructure design
- ✅ All API calls work correctly

---

### Module 4: Secrets Manager Module (`modules/secrets-manager/`)

**Status:** ❌ **DISABLED by Default** (0 resources created)

**Purpose:** Demonstrate how to securely store and manage application secrets.

**LocalStack Support:** ✅ Fully emulated (can be enabled)

**How to Enable:**

```hcl
# In terraform.tfvars
enable_db_secret = true
db_username      = "admin"
db_password      = "LocalStack123!"
db_host          = "localhost"
db_port          = 5432
db_name          = "myapp"
```

---

## 📊 Resources Provisioned

### Complete Resource List (LocalStack)

**Total Active Resources:** 44 (VPC + IAM + EKS only)

All resources are created in LocalStack exactly the same way as AWS:

#### VPC Module (18 resources)

- 1 VPC, 3 Public Subnets, 3 Private Subnets
- 1 Internet Gateway, 1 NAT Gateway, 1 Elastic IP
- Route Tables and Associations

#### IAM Module (8 resources)

- 1 Cluster Role + 2 Policy Attachments
- 1 Node Role + 3 Policy Attachments

#### EKS Module (18 resources)

- 1 EKS Cluster (emulated)
- 1 KMS Key + 1 Alias
- 1 CloudWatch Log Group
- Security Groups and Node Groups (emulated)
- 3 EKS Add-ons and 1 OIDC Provider

**Verification:**

```bash
# List all VPCs
AWS_ENDPOINT_URL=http://localhost:4566 \
aws ec2 describe-vpcs

# List all EKS clusters
AWS_ENDPOINT_URL=http://localhost:4566 \
aws eks list-clusters

# List all KMS keys
AWS_ENDPOINT_URL=http://localhost:4566 \
aws kms list-keys

# List all IAM roles
AWS_ENDPOINT_URL=http://localhost:4566 \
aws iam list-roles
```

---

## 🔗 Component Purpose & Dependencies

### Dependency Chain

```
1. VPC Module (networking foundation)
   ↓ (provides: vpc_id, subnet_ids, security_group_ids)

2. IAM Module (permissions)
   ↓ (provides: cluster_role_arn, node_role_arn, oidc_provider_arn)

3. EKS Module (Kubernetes cluster - emulated)
   ↓ (uses all outputs from VPC + IAM)
   ↓ (creates: OIDC provider, KMS keys, log groups, cluster, node groups)

4. Secrets Manager Module (optional - NOT DEPLOYED)
   ❌ (would depend on: EKS OIDC, KMS encryption, IAM policies)
```

---

## 🚀 Step-by-Step Deployment (LocalStack)

### Step 1: Start LocalStack

```bash
# Using Docker Compose (recommended)
docker-compose up -d

# Verify it's running
curl http://localhost:4566/_localstack/health

# Or check Docker
docker ps | grep localstack
```

**Expected output:**

```
CONTAINER ID   IMAGE                  STATUS
abc123def456   localstack/localstack  Up 2 minutes
```

### Step 2: Set Environment Variables

```bash
export AWS_ACCESS_KEY_ID=test
export AWS_SECRET_ACCESS_KEY=test
export AWS_DEFAULT_REGION=us-east-1
export AWS_ENDPOINT_URL=http://localhost:4566
```

### Step 3: Navigate to Project Directory

```bash
cd terraform-modules
```

### Step 4: Review Configuration Files

```bash
cat variables.tf
cat main.tf
tree modules/
```

### Step 5: Initialize Terraform

```bash
terraform init
```

### Step 6: Plan Deployment

```bash
terraform plan
```

**Expected:**

```
Plan: 44 to add, 0 to change, 0 to destroy.
```

### Step 7: Apply Configuration

```bash
terraform apply
```

Type `yes` when prompted. **Takes 2-5 minutes on LocalStack.**

**What Gets Created:**

```
1. VPC Module (18 resources) ...................... 1 min
2. IAM Module (8 resources) ....................... <1 min
3. EKS Module (18 resources) ...................... 1-2 min
───────────────────────────────────────────────────────
Total Time: 2-5 minutes (vs 15-25 on real AWS!)

Output shows:
✅ cluster_endpoint = http://localhost:4566/eks/day20-eks
✅ cluster_name = day20-eks
✅ vpc_id = vpc-xxxxx
✅ All LocalStack resources created!
```

### Step 8: Verify Deployment (LocalStack)

```bash
# List all VPCs
AWS_ENDPOINT_URL=http://localhost:4566 aws ec2 describe-vpcs

# List all EKS clusters
AWS_ENDPOINT_URL=http://localhost:4566 aws eks list-clusters

# List all IAM roles
AWS_ENDPOINT_URL=http://localhost:4566 aws iam list-roles

# Get VPC details
AWS_ENDPOINT_URL=http://localhost:4566 \
aws ec2 describe-vpcs --query 'Vpcs[0]'

# Get EKS cluster details
AWS_ENDPOINT_URL=http://localhost:4566 \
aws eks describe-cluster --name day20-eks
```

---

## ✅ Verification & Testing

### 1. Verify LocalStack Connection

```bash
curl http://localhost:4566/_localstack/health
```

**Expected:**

```json
{
  "services": {
    "ec2": "running",
    "iam": "running",
    "eks": "running",
    "kms": "running"
  }
}
```

### 2. List VPCs

```bash
AWS_ENDPOINT_URL=http://localhost:4566 \
aws ec2 describe-vpcs --query 'Vpcs[].VpcId'

# Expected: vpc-xxxxx
```

### 3. List EKS Clusters

```bash
AWS_ENDPOINT_URL=http://localhost:4566 \
aws eks list-clusters

# Expected:
{
  "clusters": ["day20-eks"]
}
```

### 4. Describe EKS Cluster

```bash
AWS_ENDPOINT_URL=http://localhost:4566 \
aws eks describe-cluster --name day20-eks

# Shows all cluster details (emulated)
```

### 5. List IAM Roles

```bash
AWS_ENDPOINT_URL=http://localhost:4566 \
aws iam list-roles

# Shows cluster role, node role, etc.
```

### 6. List KMS Keys

```bash
AWS_ENDPOINT_URL=http://localhost:4566 \
aws kms list-keys

# Shows encryption keys
```

### 7. List Subnets

```bash
AWS_ENDPOINT_URL=http://localhost:4566 \
aws ec2 describe-subnets --query 'Subnets[].SubnetId'

# Expected: 6 subnets (3 public + 3 private)
```

### 8. List Security Groups

```bash
AWS_ENDPOINT_URL=http://localhost:4566 \
aws ec2 describe-security-groups --query 'SecurityGroups[].GroupId'
```

### ⚠️ Important LocalStack Limitations

**What Works:**

- ✅ Creating VPCs, subnets, security groups
- ✅ Creating IAM roles and policies
- ✅ Creating EKS cluster (API level)
- ✅ Creating KMS keys
- ✅ Creating CloudWatch log groups
- ✅ Testing Terraform code
- ✅ Verifying infrastructure design

**What Doesn't Work:**

- ❌ No actual Kubernetes cluster running (no `kubectl` access)
- ❌ Can't deploy pods or containers
- ❌ Can't create LoadBalancers that actually work
- ❌ Can't test actual EKS functionality
- ❌ Can't run `kubectl` commands

**For these, you need real AWS or a local Kubernetes cluster (kind, minikube).**

---

## LocalStack-Specific Commands

### Create AWS CLI Alias for LocalStack

Add to `~/.bashrc` or `~/.zshrc`:

```bash
alias aws-ls='AWS_ENDPOINT_URL=http://localhost:4566 aws'
```

**Then use:**

```bash
aws-ls ec2 describe-vpcs
aws-ls eks list-clusters
aws-ls iam list-roles
```

### View LocalStack Logs

```bash
# Using Docker
docker logs localstack -f

# Using Docker Compose
docker-compose logs -f localstack

# Using LocalStack CLI
localstack logs
```

### Check LocalStack Health

```bash
# Detailed health check
curl -s http://localhost:4566/_localstack/health | jq .

# Quick check
curl -s http://localhost:4566/_localstack/health | jq '.services'
```

### List All LocalStack Resources

```bash
# Get LocalStack info
curl http://localhost:4566/_localstack/info

# Get running services
curl http://localhost:4566/_localstack/health
```

### Reset LocalStack (Clear All Data)

```bash
# Stop and remove containers with volumes
docker-compose down -v

# Or
docker-compose down && docker-compose up -d
```

**This removes ALL LocalStack data - useful for starting fresh!**

---

## 💰 Cost & Benefits

### Cost Comparison

| Metric                        | Real AWS                      | LocalStack                  |
| ----------------------------- | ----------------------------- | --------------------------- |
| **Initial Setup**             | Requires AWS account          | Free (Docker + 5 min setup) |
| **Monthly Cost**              | $195-225                      | ✅ $0 (FREE)                |
| **Cluster Creation Time**     | 15-25 minutes                 | ✅ 2-5 minutes              |
| **Development Cost per Test** | $2-5                          | ✅ $0                       |
| **Testing Iterations**        | Limited ($$)                  | ✅ Unlimited                |
| **Offline Usage**             | ❌ Requires AWS connection    | ✅ Works offline            |
| **Learning Cost**             | High (every mistake costs $$) | ✅ Low (free mistakes!)     |

### Real-World Scenario

**Scenario:** Test infrastructure changes 5 times during development

| Using Real AWS                | Using LocalStack               |
| ----------------------------- | ------------------------------ |
| 5 clusters × 20 min = 100 min | 5 clusters × 3 min = 15 min ⚡ |
| 5 clusters × $200 = $1000     | 5 clusters × $0 = $0 ✅        |
| 1 hour 40 minutes ⏱️          | 15 minutes ⚡                  |
| **Total: $1000 + Time cost**  | **Total: FREE! 🎉**            |

### Benefits of LocalStack

✅ **Development:** Develop locally without AWS account  
✅ **Testing:** Test infrastructure changes instantly  
✅ **Learning:** Learn AWS services without costs  
✅ **CI/CD:** Test infrastructure in automated pipelines  
✅ **Cost Control:** Zero cloud costs during development  
✅ **Speed:** Deploy in seconds, not minutes  
✅ **Isolation:** Your changes don't affect others  
✅ **Reliability:** No AWS service interruptions

---

## Configuration Options

### Customize Cluster Name

Edit `terraform.tfvars`:

```hcl
cluster_name = "my-local-eks"   # Your cluster name
```

### Customize VPC CIDR

```hcl
vpc_cidr        = "10.0.0.0/16"
private_subnets = ["10.0.1.0/24", "10.0.2.0/24", "10.0.3.0/24"]
public_subnets  = ["10.0.101.0/24", "10.0.102.0/24", "10.0.103.0/24"]
```

### Customize Node Groups

Edit `main.tf`:

```hcl
node_groups = {
  general = {
    instance_types = ["t3.medium"]
    desired_size   = 2
    min_size       = 2
    max_size       = 4
  }
}
```

Then apply:

```bash
terraform apply
```

### Enable Secrets Manager

```hcl
enable_db_secret = true
db_username      = "admin"
db_password      = "LocalStack123!"
```

Then apply:

```bash
terraform apply
```

---

## Managing the Cluster

### View All Resources Created

```bash
# List VPCs
AWS_ENDPOINT_URL=http://localhost:4566 aws ec2 describe-vpcs

# List Subnets
AWS_ENDPOINT_URL=http://localhost:4566 aws ec2 describe-subnets

# List Security Groups
AWS_ENDPOINT_URL=http://localhost:4566 aws ec2 describe-security-groups

# List EKS Clusters
AWS_ENDPOINT_URL=http://localhost:4566 aws eks list-clusters

# List IAM Roles
AWS_ENDPOINT_URL=http://localhost:4566 aws iam list-roles

# List KMS Keys
AWS_ENDPOINT_URL=http://localhost:4566 aws kms list-keys

# List CloudWatch Log Groups
AWS_ENDPOINT_URL=http://localhost:4566 aws logs describe-log-groups
```

### Modify Infrastructure

```bash
# Edit main.tf or variables
vim main.tf

# Plan changes
terraform plan

# Apply changes (instant in LocalStack!)
terraform apply

# Changes are reflected immediately
AWS_ENDPOINT_URL=http://localhost:4566 aws eks describe-cluster --name day20-eks
```

### Export Terraform State

```bash
# View current state
terraform show

# Export state as JSON
terraform show -json > state.json

# View specific resource
terraform state show aws_eks_cluster.main
```

---

## 🧹 Cleanup

### Option 1: Destroy via Terraform

```bash
# Destroy all resources
terraform destroy

# Type 'yes' when prompted

# Verify cleanup
AWS_ENDPOINT_URL=http://localhost:4566 aws eks list-clusters
# Expected: empty list
```

### Option 2: Reset LocalStack (Full Reset)

This removes all LocalStack data, not just Terraform resources:

```bash
# Stop and remove LocalStack with all data
docker-compose down -v

# Or
docker-compose down
docker-compose up -d  # Fresh LocalStack

# Verify it's running
curl http://localhost:4566/_localstack/health
```

### Option 3: Quick Clean for Testing

```bash
# Destroy Terraform resources
terraform destroy

# Start fresh LocalStack
docker-compose down && docker-compose up -d

# Reinitialize
terraform init
```

### Verify Cleanup

```bash
# Check no EKS clusters
AWS_ENDPOINT_URL=http://localhost:4566 aws eks list-clusters

# Check no VPCs (except default)
AWS_ENDPOINT_URL=http://localhost:4566 \
aws ec2 describe-vpcs --query 'Vpcs[?IsDefault==`false`]'

# Check no IAM roles (related to EKS)
AWS_ENDPOINT_URL=http://localhost:4566 \
aws iam list-roles --query 'Roles[?contains(RoleName, `eks`)]'
```

---
