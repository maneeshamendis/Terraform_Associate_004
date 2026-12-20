# TF004-0037 — Declarative Infrastructure as Code

**Exam area:** Infrastructure as Code concepts  
**Focus:** Desired state versus imperative API calls  
**Question ID:** `TF004-0037`

## Short explanation

A key benefit of Infrastructure as Code (IaC) is that you describe the **desired end state** of your infrastructure. Terraform works out which API operations are needed to make the real infrastructure match that configuration.

You do not need to write every individual API call or manually define the exact sequence of create, update and delete operations.

This is called a declarative approach.

## Example: describe the desired infrastructure

The following AWS example describes a virtual private cloud and a subnet.

### main.tf

```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.0"
    }
  }
}

provider "aws" {
  region = "eu-west-1"
}

resource "aws_vpc" "main" {
  cidr_block = "10.20.0.0/16"

  tags = {
    Name = "training-vpc"
  }
}

resource "aws_subnet" "public" {
  vpc_id                  = aws_vpc.main.id
  cidr_block              = "10.20.1.0/24"
  map_public_ip_on_launch = true

  tags = {
    Name = "public-subnet"
  }
}
```

You describe what should exist:

- A VPC with CIDR `10.20.0.0/16`.
- A subnet inside that VPC.
- A subnet CIDR of `10.20.1.0/24`.

Terraform understands that the subnet depends on the VPC because the subnet references `aws_vpc.main.id`. It builds a dependency graph and determines a valid operation order.

Run:

```bash
terraform init
terraform plan
terraform apply
```

Terraform compares the configuration with its state and the provider's view of the infrastructure, then proposes the required actions.

## Declarative versus imperative

| Declarative (Terraform) | Imperative approach |
|---|---|
| Describe the desired end state | Write the steps to perform |
| Terraform determines required actions | You define the API calls or commands |
| Plan shows proposed changes | You manage sequencing and change logic |
| Configuration can be reviewed and reused | Scripts can become tightly coupled to execution steps |

An imperative workflow might require separate scripts to create a VPC, capture its ID, create a subnet, and handle failures or retries. With Terraform, the resource declarations and references describe the desired result and dependency.

## Important clarification

Terraform still uses provider plugins and cloud APIs behind the scenes. The benefit is that you generally do not write those low-level API calls yourself.

Terraform configuration represents the desired state; Terraform state records Terraform's current knowledge of managed objects.

## Exam takeaways

- IaC describes infrastructure in code.
- Terraform is primarily declarative.
- You describe the end state, not every step to reach it.
- Terraform builds a dependency graph and determines the actions to converge infrastructure.
- Configuration can be version-controlled, reviewed, reused and automated.

## Official documentation

- [Terraform language overview](https://developer.hashicorp.com/terraform/language)
- [What is Terraform?](https://developer.hashicorp.com/terraform/intro)
- [Resource dependencies](https://developer.hashicorp.com/terraform/language/resources/behavior)
