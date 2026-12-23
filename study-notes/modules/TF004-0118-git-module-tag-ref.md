# TF004-0118 — Select a Git Tag for a Terraform Module

**Exam area:** Terraform modules  
**Focus:** Git-sourced modules and refs  
**Question ID:** `TF004-0118`

## Question

A module is sourced from a Git repository. How do you select the Git tag named `v1.0.0`?

**Correct answer:** Add `?ref=v1.0.0` to the Git source URL.

For Git-based module sources, Terraform uses the `ref` query parameter to select a Git branch, tag or commit. The `version` argument is for modules from a Terraform Registry, not ordinary Git sources.

## 1. Basic example — select tag v1.0.0

```hcl
module "network" {
  source = "git::https://github.com/example-company/terraform-aws-network.git?ref=v1.0.0"
}
```

Breakdown:

| Part | Meaning |
|---|---|
| `git::` | Tells Terraform to use a Git source |
| `https://github.com/example-company/terraform-aws-network.git` | Git repository URL |
| `?` | Begins the URL query parameters |
| `ref=v1.0.0` | Selects the Git tag named `v1.0.0` |

Replace the example organisation and repository with the real Git repository containing your module.

After changing a module's source or ref, run:

```bash
terraform init
```

Terraform downloads the module source selected by the ref.

## 2. Full example — use a Git module and pass variables

Imagine your Git repository contains a reusable AWS VPC module with this structure:

```text
terraform-aws-network/
├── main.tf
├── variables.tf
└── outputs.tf
```

Your root project can call the module like this:

```hcl
module "network" {
  source = "git::https://github.com/example-company/terraform-aws-network.git?ref=v1.0.0"

  name       = "production-vpc"
  cidr_block = "10.20.0.0/16"
}
```

The module source is pinned to the repository's `v1.0.0` tag. The arguments below `source` are input values passed to that module. They must match the variables declared by the module.

## 3. What if the module is inside a subdirectory?

Some Git repositories contain several Terraform modules:

```text
terraform-modules/
├── modules/
│   ├── vpc/
│   │   ├── main.tf
│   │   └── variables.tf
│   ├── security-group/
│   │   ├── main.tf
│   │   └── variables.tf
│   └── iam/
│       ├── main.tf
│       └── variables.tf
└── README.md
```

To select the VPC module from the `modules/vpc` directory and use tag `v1.0.0`:

```hcl
module "network" {
  source = "git::https://github.com/example-company/terraform-modules.git//modules/vpc?ref=v1.0.0"

  name       = "production-vpc"
  cidr_block = "10.20.0.0/16"
}
```

Notice the double slash:

```text
.git//modules/vpc?ref=v1.0.0
```

The `//modules/vpc` part selects the module's subdirectory inside the repository. The query parameter comes after the subdirectory path.

## 4. Can I use a branch or commit instead of a tag?

Yes. The `ref` parameter can select a branch, tag, or commit reference supported by Git.

### Select a branch

```hcl
module "network" {
  source = "git::https://github.com/example-company/terraform-aws-network.git?ref=main"
}
```

This uses the latest commit at the `main` branch when Terraform installs the module. Since the branch can move, the code you receive can change over time.

### Select a tag

```hcl
module "network" {
  source = "git::https://github.com/example-company/terraform-aws-network.git?ref=v1.0.0"
}
```

This selects the commit referenced by the `v1.0.0` tag.

### Select a specific commit

```hcl
module "network" {
  source = "git::https://github.com/example-company/terraform-aws-network.git?ref=51d462976d84fdea54b47d80dcabbf680badcdb8"
}
```

Using a full commit SHA provides a precise reference to a particular commit. This is useful when you need highly repeatable builds.

## 5. How do you create and push the v1.0.0 tag?

If you own the Git repository, create a tag after committing and testing the module code.

From inside the module repository:

```bash
# Review the current branch and commit
git status
git log -1 --oneline

# Create an annotated release tag
git tag -a v1.0.0 -m "Release Terraform network module v1.0.0"

# Push the tag to the remote repository
git push origin v1.0.0
```

Check that the tag exists:

```bash
git tag --list
git show v1.0.0
```

You can now reference that tag in your Terraform module source:

```hcl
source = "git::https://github.com/example-company/terraform-aws-network.git?ref=v1.0.0"
```

**Release practice:** Treat published release tags as immutable. For a breaking change, publish a new tag such as `v1.1.0` or `v2.0.0` rather than moving an existing release tag.

## 6. HTTPS versus SSH Git sources

You can use HTTPS or SSH, depending on how your Git repository is accessed.

HTTPS example:

```hcl
module "network" {
  source = "git::https://github.com/example-company/terraform-aws-network.git?ref=v1.0.0"
}
```

SSH example:

```hcl
module "network" {
  source = "git::ssh://git@github.com/example-company/terraform-aws-network.git?ref=v1.0.0"
}
```

For a private repository, configure Git authentication outside the Terraform source code. Do not put passwords or personal access tokens directly into the module URL. Terraform uses the Git configuration and credentials available to the environment running the command. HCP Terraform VCS and remote-run workflows have their own SSH key configuration requirements.

## 7. Git ref versus Terraform Registry version

This is a common exam distinction.

| Module source | How to select a version |
|---|---|
| Git repository | `?ref=v1.0.0` |
| Public Terraform Registry | `version = "1.0.0"` |
| HCP Terraform private Registry | `version = "1.0.0"` |
| Local path | No module version selector; the local source is used |

Registry example:

```hcl
module "vpc" {
  source  = "terraform-aws-modules/vpc/aws"
  version = "5.21.0"
}
```

Git example:

```hcl
module "network" {
  source = "git::https://github.com/example-company/terraform-aws-network.git?ref=v1.0.0"
}
```

Do not add `version = "1.0.0"` to a Git-sourced module block. The Registry version argument does not select Git tags.

## 8. Useful commands after changing the ref

After updating the `source` URL:

```bash
terraform init
terraform fmt
terraform validate
terraform plan
```

If you change the source from `?ref=v1.0.0` to `?ref=v1.1.0`, run `terraform init` again so Terraform installs the newly selected module source.

## Remember for the exam

The question asks how to select the Git tag `v1.0.0`.

Use:

```hcl
module "network" {
  source = "git::https://github.com/example-company/terraform-aws-network.git?ref=v1.0.0"
}
```

- Git source: use `?ref=`.
- Registry source: use `version =`.
- Git subdirectory: use `//path/to/module` before the query parameter.
- After changing the source/ref: run `terraform init`.

**Exam answer:** Add `?ref=v1.0.0` to the Git source URL.

## Official documentation

- [Use modules in your configuration](https://developer.hashicorp.com/terraform/language/modules/configuration)
- [Module block reference — source and version](https://developer.hashicorp.com/terraform/language/block/module)
- [Terraform module sources](https://developer.hashicorp.com/terraform/language/modules/sources)
