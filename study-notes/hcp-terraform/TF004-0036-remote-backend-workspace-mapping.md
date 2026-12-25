# TF004-0036 — Remote Backend Workspace Mapping

**Exam area:** HCP Terraform  
**Focus:** Remote backend configuration and workspace mapping  
**Question ID:** `TF004-0036`

## Exam question

> One remote backend configuration always maps to exactly one remote workspace.

**Answer: False.**

A Terraform `backend "remote"` configuration can map to either:

- **One specific HCP Terraform workspace**, using `workspaces { name = "..." }`; or
- **Multiple similarly named HCP Terraform workspaces**, using `workspaces { prefix = "..." }`.

The `name` and `prefix` arguments are mutually exclusive.

## 1. Map to exactly one remote workspace with `name`

Use `name` when this Terraform configuration should always use one particular HCP Terraform workspace.

```hcl
terraform {
  backend "remote" {
    organization = "example-org"

    workspaces {
      name = "networking-prod"
    }
  }
}
```

This configuration maps to the single remote workspace:

```text
networking-prod
```

With the `name` mapping, only the default Terraform CLI workspace can be used. You cannot use this configuration to switch between several remote workspaces using CLI workspaces.

## 2. Map to multiple remote workspaces with `prefix`

Use `prefix` when one Terraform configuration should work with multiple HCP Terraform workspaces that share a naming prefix.

```hcl
terraform {
  backend "remote" {
    organization = "example-org"

    workspaces {
      prefix = "networking-"
    }
  }
}
```

This one backend configuration can map to remote workspaces such as:

| Terraform CLI workspace | HCP Terraform remote workspace |
|---|---|
| `dev` | `networking-dev` |
| `staging` | `networking-staging` |
| `prod` | `networking-prod` |

The common prefix is removed from the workspace name shown in local Terraform CLI commands.

For example, select the production workspace with:

```bash
terraform workspace select prod
```

Terraform uses the HCP Terraform workspace named:

```text
networking-prod
```

You can inspect the available CLI workspaces with:

```bash
terraform workspace list
```

A matching remote workspace must exist or be created as part of the backend's workspace handling. Make sure the HCP Terraform workspace has the required variables, permissions and run settings before running production operations.

## 3. Visual comparison

**Single workspace mapping**

```text
One remote backend configuration
              |
              v
      networking-prod
```

**Prefix mapping**

```text
One remote backend configuration
       prefix = "networking-"
              |
       +------+------+
       |      |      |
       v      v      v
 networking- networking- networking-
     dev      staging     prod
```

Each HCP Terraform workspace has its own state and workspace settings. The prefix mapping lets the same Terraform configuration be associated with several environment workspaces.

## 4. Important rules for the exam

| Setting | Mapping behaviour |
|---|---|
| `workspaces { name = "networking-prod" }` | Maps to one exact remote workspace |
| `workspaces { prefix = "networking-" }` | Maps to multiple remote workspaces sharing the prefix |
| Both `name` and `prefix` | Invalid — they are mutually exclusive |
| Neither `name` nor `prefix` | Invalid for the remote backend workspace mapping |

**Remember:** One backend configuration does not necessarily mean one remote workspace. The `prefix` option enables a single configuration to use multiple similarly named HCP Terraform workspaces.

## 5. Current implementation note

This question refers specifically to the `remote` backend configuration. HashiCorp's current documentation recommends the built-in `cloud` integration for HCP Terraform configurations (recommended since Terraform 1.1.0). The remote backend remains documented, and its `name` versus `prefix` mapping is the concept tested here.

When working with a newer `cloud` block, follow its workspace-selection options and current documentation rather than copying the legacy remote-backend syntax without checking.

## Official HashiCorp documentation

- [The remote backend — workspace mapping and examples](https://developer.hashicorp.com/terraform/language/backend/remote)
- [Connect to HCP Terraform — cloud integration and workspace configuration](https://developer.hashicorp.com/terraform/cli/cloud/settings)
- [Terraform CLI workspaces](https://developer.hashicorp.com/terraform/cli/workspaces)
