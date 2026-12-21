# TF004-0081 — Configure Multiple Terraform Providers Correctly

**Exam area:** Understand Terraform providers  
**Focus:** Declare and configure multiple providers  
**Question ID:** `TF004-0081`

## Question

You are configuring Terraform to use both AWS and Datadog. Which configuration correctly declares and configures both providers?

**Correct approach:** Declare each provider separately inside `required_providers`, then configure each provider with its own `provider` block.

## 1. Correct configuration — AWS and Datadog

```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }

    datadog = {
      source  = "DataDog/datadog"
      version = "~> 3.0"
    }
  }
}

provider "aws" {
  region = "eu-west-1"
}

provider "datadog" {
  # Credentials are supplied through environment variables.
}
```

The version constraints above are illustrative examples. Choose versions compatible with your project and review the provider's versioned documentation.

For AWS, use the standard AWS credential chain, such as an IAM role, environment variables, or a shared credentials profile.

For Datadog, set the credentials in the environment rather than committing them to the Terraform files:

```bash
export DD_API_KEY="your-datadog-api-key"
export DD_APP_KEY="your-datadog-application-key"
```

Then initialize:

```bash
terraform init
terraform validate
terraform plan
```

## 2. Understand the two different blocks

| Block | Purpose |
|---|---|
| `required_providers` | Declares the provider's local name, source address and version constraint |
| `provider "aws"` | Configures the AWS provider, such as its region |
| `provider "datadog"` | Configures the Datadog provider; credentials can be supplied using supported environment variables |

A provider's source address belongs in `required_providers`, not inside the provider configuration block.

## 3. Example — AWS provider with two regions

You can configure the same provider more than once using aliases.

```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

# Default AWS provider
provider "aws" {
  region = "eu-west-1"
}

# Additional AWS provider configuration
provider "aws" {
  alias  = "ireland_backup"
  region = "eu-west-2"
}

resource "aws_s3_bucket" "primary" {
  bucket = "example-primary-bucket"
}

resource "aws_s3_bucket" "backup" {
  provider = aws.ireland_backup
  bucket   = "example-backup-bucket"
}
```

The first bucket uses the default provider configuration. The second explicitly uses the aliased configuration.

The bucket names are illustrative and must be globally unique if you apply this example.

## 4. Example — Passing a provider to a child module

Provider configurations are normally defined in the root module and passed to child modules when required.

Root module:

```hcl
provider "aws" {
  region = "eu-west-1"
}

module "web" {
  source = "./modules/web"

  providers = {
    aws = aws
  }
}
```

Child module resources can then use the inherited AWS provider configuration. Avoid defining provider configuration blocks inside reusable child modules unless you have a specific legacy requirement.

## Common mistakes

- Putting `source = "hashicorp/aws"` inside `provider "aws"` — incorrect.
- Declaring AWS and Datadog under one combined provider name — incorrect.
- Forgetting to declare each provider in `required_providers`.
- Hardcoding API keys in version-controlled Terraform files.
- Confusing the provider's source address with its local name.

## Remember

The correct pattern is:

1. Declare each provider separately in `required_providers`.
2. Set its source address and version constraint.
3. Configure it using a matching `provider` block.
4. Run `terraform init` to install the providers.

## Official documentation

- [Provider requirements](https://developer.hashicorp.com/terraform/language/providers/requirements)
- [Provider configuration](https://developer.hashicorp.com/terraform/language/providers/configuration)
- [Provider block reference](https://developer.hashicorp.com/terraform/language/block/provider)
