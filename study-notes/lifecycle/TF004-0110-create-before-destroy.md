# TF004-0110 — Create a Replacement Before Destroying the Existing Resource

**Exam area:** Maintain infrastructure with Terraform  
**Focus:** Lifecycle rules and resource replacement  
**Question ID:** `TF004-0110`

## Question

A resource replacement is required, and you want Terraform to create the replacement before deleting the existing object where the provider and resource constraints allow it. Which lifecycle rule should you use?

**Answer: `create_before_destroy`.**

The `create_before_destroy` lifecycle rule tells Terraform to create the replacement object first and destroy the previous object only after the replacement has been created.

By default, Terraform often destroys the existing object before creating its replacement. This can cause downtime or an interruption. `create_before_destroy` changes that order when the provider and remote service allow both objects to exist at the same time.

## 1. Basic syntax

Add a `lifecycle` block inside the resource:

```hcl
resource "aws_instance" "web" {
  ami           = var.ami_id
  instance_type = "t3.micro"

  lifecycle {
    create_before_destroy = true
  }
}
```

The important part is:

```hcl
lifecycle {
  create_before_destroy = true
}
```

This controls the replacement order. It does not, by itself, force Terraform to replace the resource. A replacement must already be required by a configuration change, provider behaviour, or an explicit replacement request.

## 2. Copy-and-paste AWS EC2 exercise

This example creates an EC2 instance and configures Terraform to create a replacement before deleting the original when replacement is required.

Create a new folder and save the following files:

```text
create-before-destroy-lab/
├── versions.tf
├── variables.tf
├── main.tf
└── outputs.tf
```

### versions.tf

```hcl
terraform {
  required_version = ">= 1.1.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

provider "aws" {
  region = var.aws_region
}
```

### variables.tf

```hcl
variable "aws_region" {
  description = "AWS region for the exercise"
  type        = string
  default     = "eu-west-1"
}

```

### main.tf

```hcl
# Look up a current Ubuntu 22.04 AMI in the selected region.
data "aws_ami" "ubuntu" {
  most_recent = true
  owners      = ["099720109477"] # Canonical

  filter {
    name   = "name"
    values = ["ubuntu/images/hvm-ssd/ubuntu-jammy-22.04-amd64-server-*"]
  }

  filter {
    name   = "virtualization-type"
    values = ["hvm"]
  }
}

resource "aws_instance" "web" {
  ami           = data.aws_ami.ubuntu.id
  instance_type = "t3.micro"

  tags = {
    Name        = "terraform-create-before-destroy-lab"
    Environment = "training"
  }

  lifecycle {
    create_before_destroy = true
  }
}
```

### outputs.tf

```hcl
output "instance_id" {
  description = "ID of the EC2 instance managed by this configuration"
  value       = aws_instance.web.id
}

output "public_ip" {
  description = "Public IP address of the EC2 instance, if assigned"
  value       = aws_instance.web.public_ip
}
```

The data source selects the latest matching Ubuntu 22.04 AMI published by Canonical in the selected region. The AWS account must have permission to describe images and create/terminate EC2 instances. This example assumes the selected region/account has a usable default VPC and subnet; in a locked-down VPC, add an appropriate `subnet_id` and security group configuration.

## 3. Create the first EC2 instance

Initialize the project:

```bash
terraform init
terraform fmt
terraform validate
```

The data source selects a current Canonical Ubuntu 22.04 image in `eu-west-1`. Plan the configuration:

```bash
terraform plan
```

Apply the configuration:

```bash
terraform apply
```

Approve the plan. Terraform creates the first EC2 instance.

Check its address in state:

```bash
terraform state list
```

Expected resource address:

```text
aws_instance.web
```

## 4. Force a replacement and observe the order

For a safe learning exercise, you can explicitly request replacement without changing the AMI:

```bash
terraform plan \
  -replace="aws_instance.web" \
  -var="ami_id=ami-0123456789abcdef0"
```

Review the plan. With `create_before_destroy = true`, Terraform plans to create the replacement before destroying the current EC2 instance. The replacement action is commonly shown as:

```text
+/- resource "aws_instance" "web" {
      # ...
    }
```

The `+/-` action order represents create first, then destroy. The exact plan text can vary by Terraform and provider versions.

To perform the replacement after reviewing the plan:

```bash
terraform apply \
  -replace="aws_instance.web" \
  -var="ami_id=ami-0123456789abcdef0"
```

Terraform creates the new instance first. Once creation succeeds, it can destroy the old instance.

**Important:** This command incurs AWS charges and may briefly run two EC2 instances. Use a disposable training resource, not a production instance.

## 5. What happens without create_before_destroy?

If you remove the lifecycle block:

```hcl
lifecycle {
  create_before_destroy = true
}
```

Terraform returns to its default replacement ordering for resources that require replacement. A typical replacement is destroy first, then create.

| Lifecycle configuration | Typical replacement order |
|---|---|
| No `create_before_destroy` | Destroy old object, then create new object |
| `create_before_destroy = true` | Create new object, then destroy old object |

The setting is especially useful where interruption is undesirable and the remote platform supports temporary overlap.

## 6. Constraints and important behaviour

The rule is not guaranteed to work for every resource.

- The remote service must allow the old and new objects to coexist temporarily.
- Some services require globally unique names or enforce a single object with a particular name. The replacement may fail if both cannot exist together.
- You may need to use a unique name or suffix so that the replacement can be created before the old object is removed.
- You may temporarily consume additional quota, capacity or cost while both objects exist.
- For an EC2 instance, the replacement may receive a different instance ID and public IP. Update load balancers, DNS, security controls and dependent systems appropriately.
- Terraform propagates `create_before_destroy` behaviour to dependencies where needed to preserve the dependency graph. This behaviour can affect the lifecycle ordering of related resources.
- If the replacement cannot be created, Terraform cannot proceed to the destroy step, so the existing object is normally left in place.

For production deployments, use health checks, load balancers, graceful connection draining and application-level rollout strategies as appropriate. The lifecycle setting alone does not guarantee zero downtime.

## 7. Compare Terraform lifecycle rules

| Lifecycle rule | Purpose |
|---|---|
| `create_before_destroy` | Create a replacement before destroying the existing object |
| `prevent_destroy` | Reject a plan that would destroy the resource while this rule remains in configuration |
| `ignore_changes` | Ignore changes to selected attributes during update planning |
| `replace_triggered_by` | Replace a resource when a referenced resource or attribute changes |

Do not confuse these rules:

- `create_before_destroy` controls **the order** of replacement.
- `replace_triggered_by` controls **when replacement is triggered** by another resource's planned change.
- The CLI `-replace` option requests that Terraform replace a selected resource instance.
- `prevent_destroy` is a protection rule; it does not provide create-before-destroy behaviour.

## 8. Exam memory tip

The question says:

> Create the replacement before deleting the existing object.

Look for:

```hcl
lifecycle {
  create_before_destroy = true
}
```

**Answer: `create_before_destroy`.**

## Official documentation

- [Terraform lifecycle meta-argument](https://developer.hashicorp.com/terraform/language/meta-arguments/lifecycle)
- [Manage resource lifecycle — create resources before they are destroyed](https://developer.hashicorp.com/terraform/tutorials/state/resource-lifecycle)
- [Resource block reference](https://developer.hashicorp.com/terraform/language/block/resource)
