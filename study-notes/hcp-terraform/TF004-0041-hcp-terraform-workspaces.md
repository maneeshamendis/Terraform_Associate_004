# TF004-0041 — Understanding HCP Terraform Workspaces

**Exam area:** HCP Terraform  
**Focus:** HCP Terraform workspaces, run workflows and CLI workspaces  
**Question ID:** `TF004-0041`

## Short explanation

HCP Terraform workspaces and Terraform CLI workspaces are related concepts, but they are not the same thing.

An **HCP Terraform workspace** is a managed environment that brings together a Terraform configuration, variables, state, run history and workspace settings. You can work with it through the HCP Terraform web UI, a VCS integration, the API, or the Terraform CLI.

You do **not** have to use `terraform workspace select` to switch between HCP Terraform workspaces in every workflow. That command is for selecting CLI workspaces in a local working directory, including when configured to map to remote workspaces.

## What an HCP Terraform workspace provides

An HCP Terraform workspace can contain:

- A connection to a VCS repository and working directory.
- Terraform and environment variables, including sensitive values.
- State and state version history.
- Run history, plans, applies and logs.
- Workspace execution and permission settings.
- Integration with policy checks and other HCP Terraform features, depending on the organisation's edition and configuration.

## Three ways to run Terraform with HCP Terraform

### 1. VCS-driven workflow

Connect an HCP Terraform workspace to a GitHub, GitLab or other supported VCS repository.

Typical flow:

1. A developer creates a branch and changes Terraform code.
2. The developer opens a pull request.
3. HCP Terraform can create a speculative plan for the pull request.
4. After the change is merged, HCP Terraform queues a run based on the connected VCS configuration and workspace settings.

This is useful when you want code review and version control to drive infrastructure changes.

### 2. CLI-driven workflow

You can use normal Terraform CLI commands while HCP Terraform performs remote operations.

Example configuration using the modern `cloud` block:

```hcl
terraform {
  cloud {
    organization = "my-company"

    workspaces {
      name = "networking-prod"
    }
  }
}
```

Authenticate and initialise:

```bash
terraform login
terraform init
terraform plan
```

The `terraform plan` command starts a run in HCP Terraform when the workspace is configured for remote execution.

### 3. API-driven workflow

You can use the HCP Terraform API to create runs, upload configuration versions and integrate Terraform operations into external automation systems.

This is useful when a custom platform or deployment system needs to control Terraform programmatically.

## CLI workspaces versus HCP Terraform workspaces

| Terraform CLI workspace | HCP Terraform workspace |
|---|---|
| Selected with `terraform workspace select` | Managed in HCP Terraform UI/API and can be linked to CLI |
| Separates state instances for one configuration directory | Provides a managed configuration/run/state environment |
| Local workspace selection is stored in local metadata | Has remote settings, variables, run history and permissions |
| Does not by itself provide team collaboration or remote execution | Supports collaboration and remote operations |

## Example: map CLI workspaces to multiple HCP Terraform workspaces

The legacy `remote` backend supports mapping CLI workspace names to HCP Terraform workspaces using a common prefix.

```hcl
terraform {
  backend "remote" {
    hostname     = "app.terraform.io"
    organization = "my-company"

    workspaces {
      prefix = "networking-"
    }
  }
}
```

With this configuration, CLI workspaces such as `dev` and `prod` map to HCP Terraform workspaces named:

```text
networking-dev
networking-prod
```

Then:

```bash
terraform init
terraform workspace list
terraform workspace select dev
terraform plan
```

**Note:** This example uses the `remote` backend to explain workspace prefix mapping. For new HCP Terraform CLI integrations, HashiCorp recommends the `cloud` block. The `cloud` block and backend blocks cannot be used together in the same root module.

## Understand the exam statement

The statement **"You must use the CLI to switch between workspaces"** is false for HCP Terraform workspaces generally.

HCP Terraform workspaces can be managed through the web UI and can run through VCS-driven, API-driven or CLI-driven workflows. CLI workspace commands are only one way to interact with workspace selection in a CLI-driven setup.

## Official documentation

- [HCP Terraform workspaces](https://developer.hashicorp.com/terraform/cloud-docs/workspaces)
- [Use HCP Terraform with the Terraform CLI](https://developer.hashicorp.com/terraform/cli/cloud)
- [VCS-driven workflow](https://developer.hashicorp.com/terraform/tutorials/cloud-get-started/cloud-create-vcs-workspace)
- [CLI workspace commands](https://developer.hashicorp.com/terraform/cli/commands/workspace)
- [Remote backend](https://developer.hashicorp.com/terraform/language/backend/remote)
