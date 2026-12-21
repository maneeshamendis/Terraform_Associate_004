# TF004-0088 — Terraform Modules Can Come From Multiple Sources

**Exam area:** Interact with Terraform modules  
**Focus:** Module source locations  
**Question ID:** `TF004-0088`

## Question

Terraform configuration can only call modules from the public registry.

**Answer: B — False.**

Terraform modules can be sourced from several locations, not just the public Terraform Registry.

Common sources include:

- Public Terraform Registry
- Private Terraform Registry, including HCP Terraform private registry
- Local filesystem paths
- Git repositories such as GitHub, GitLab and Bitbucket
- Other supported package sources such as HTTP URLs, S3 and GCS

The module's `source` argument tells Terraform where to retrieve the module code.

## 1. Local module

Use a local path when the module is part of the same project.

Example structure:

```text
project/
├── main.tf
└── modules/
    └── network/
        ├── main.tf
        ├── variables.tf
        └── outputs.tf
```

Call the module:

```hcl
module "network" {
  source = "./modules/network"

  vpc_cidr = "10.20.0.0/16"
}
```

The `./` prefix tells Terraform that the source is a local directory.

## 2. Public Terraform Registry

Example using a public registry module:

```hcl
module "vpc" {
  source  = "terraform-aws-modules/vpc/aws"
  version = "5.21.0"

  name = "production-vpc"
  cidr = "10.20.0.0/16"

  azs             = ["eu-west-1a", "eu-west-1b"]
  private_subnets = ["10.20.1.0/24", "10.20.2.0/24"]
  public_subnets  = ["10.20.101.0/24", "10.20.102.0/24"]
}
```

The `version` argument is supported for registry modules and allows you to constrain which module release Terraform uses. Check the registry for the current versions and required inputs before using a module.

## 3. GitHub repository

You can call a module directly from a Git repository:

```hcl
module "network" {
  source = "git::https://github.com/example-org/terraform-aws-network.git?ref=v1.2.0"

  vpc_cidr = "10.30.0.0/16"
}
```

The `git::` prefix tells Terraform to use a Git source. The `ref` query parameter selects a branch, tag or commit reference. Prefer a release tag or immutable commit for repeatable deployments.

For a private repository, configure Git authentication securely outside the Terraform source code.

## 4. Private module registry

Organizations can publish modules to a private registry and use them in a similar way to public registry modules.

Example:

```hcl
module "network" {
  source  = "app.terraform.io/acme/network/aws"
  version = "2.1.0"

  environment = "production"
}
```

The registry hostname and organization name in this example are illustrative. Authenticate to the relevant HCP Terraform organization and use the actual module address published there.

## 5. Install the module

After adding or changing a module source, run:

```bash
terraform init
```

Terraform downloads modules from remote sources and makes them available to the configuration. For local path modules, Terraform uses the local files directly.

## 6. Compare module sources

| Source type | Example | Version selection |
|---|---|---|
| Local path | `./modules/network` | Managed through your local source control |
| Public Registry | `terraform-aws-modules/vpc/aws` | Use `version` constraint |
| Private Registry | `app.terraform.io/acme/network/aws` | Use `version` constraint |
| Git repository | `git::https://github.com/org/repo.git?ref=v1.2.0` | Use Git `ref` |
| S3/GCS/HTTP package | Supported package URL | Depends on source/package addressing |

## Important points to remember

- The public registry is only one module source.
- The `source` argument identifies the module's location.
- Registry modules support the `version` argument.
- Git sources use `ref` to select a branch, tag or commit.
- Local paths usually start with `./` or `../`.
- Run `terraform init` after changing module sources.

**Exam answer: False — Terraform supports public and private registries, local paths, Git repositories and other supported sources.**

## Official documentation

- [Module sources](https://developer.hashicorp.com/terraform/language/modules/sources)
- [Module block reference](https://developer.hashicorp.com/terraform/language/block/module)
- [Terraform Registry modules](https://developer.hashicorp.com/terraform/registry/modules)
