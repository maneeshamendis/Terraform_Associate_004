# TF004-0097 — HCP Terraform UI and Remote State Storage

**Exam area:** HCP Terraform  
**Focus:** Web-based workspace management and remote state  
**Question ID:** `TF004-0097`

## Question

Which of these are features of Terraform Cloud? Choose two correct answers.

A. A web-based user interface (UI)  
B. Automated infrastructure deployment visualization  
C. Automatic backups  
D. Remote state storage

**Answers from the uploaded question bank: A and D.**

Terraform Cloud is now called **HCP Terraform**. It provides a web-based interface for managing Terraform workspaces and runs, and it can store Terraform state remotely for those workspaces.

## 1. Feature A — Web-based user interface

HCP Terraform provides a central web interface where team members can:

- Create and manage workspaces.
- Connect workspaces to version control repositories.
- View plan and apply results.
- Review run history and logs.
- Manage workspace variables and sensitive values.
- Inspect resources and state versions.
- Control team and user access.

You can access the hosted service at:

[https://app.terraform.io](https://app.terraform.io)

### Example — What you can do in the UI

1. Sign in to HCP Terraform.
2. Open your organization.
3. Create or select a project and workspace.
4. Connect the workspace to a GitHub, GitLab or other supported VCS repository, or use a CLI-driven workflow.
5. Open the workspace's **Runs** area to inspect plan/apply history.
6. Open **Variables** to manage workspace inputs and environment variables.
7. Open **States** to inspect current and historical state versions.

The exact navigation labels may vary as the product UI evolves.

## 2. Feature D — Remote state storage

Terraform state records the resources Terraform manages and the information Terraform needs to map configuration to real infrastructure.

With local Terraform, the default local backend normally writes state to:

```text
terraform.tfstate
```

With HCP Terraform, each workspace has its own remote state. HCP Terraform stores and manages that state centrally, rather than requiring each team member to keep an independent local state file.

This helps teams collaborate using a shared state and workspace access controls.

## 3. Hands-on example — Store state in HCP Terraform

This small example uses the Random provider to create a generated name. It is intentionally cloud-provider independent, so you can practise the HCP Terraform remote state workflow without provisioning an AWS or Azure resource.

### Step 1: Create a project

Create a new directory:

```bash
mkdir hcp-terraform-q97
cd hcp-terraform-q97
```

Create a file named `main.tf`:

```hcl
terraform {
  required_version = ">= 1.1.0"

  cloud {
    organization = "YOUR_HCP_TERRAFORM_ORGANIZATION"

    workspaces {
      name = "q97-remote-state-demo"
    }
  }

  required_providers {
    random = {
      source  = "hashicorp/random"
      version = "~> 3.6"
    }
  }
}

resource "random_pet" "demo" {
  length = 2
}

output "generated_name" {
  description = "A generated value stored in Terraform state"
  value       = random_pet.demo.id
}
```

Replace `YOUR_HCP_TERRAFORM_ORGANIZATION` with the exact name of your HCP Terraform organization. The workspace must exist or be created as part of the workflow, and your account needs permission to use it.

### Step 2: Authenticate to HCP Terraform

If you have not already authenticated on this machine, run:

```bash
terraform login
```

Follow the instructions to create and save a Terraform API token securely.

### Step 3: Initialize the project

```bash
terraform init
```

Terraform configures the HCP Terraform workspace integration and installs the Random provider.

### Step 4: Preview the changes

```bash
terraform plan
```

The plan should show one `random_pet` resource to create.

### Step 5: Apply the configuration

```bash
terraform apply
```

Review the plan and type `yes` when prompted.

Terraform runs the operation using the selected HCP Terraform workspace. The resulting state is stored remotely in that workspace.

### Step 6: Verify the state in the UI

1. Open [HCP Terraform](https://app.terraform.io).
2. Select your organization.
3. Open the `q97-remote-state-demo` workspace.
4. Open **States** to see the current state version.
5. Open **Runs** to review the run history and its output.

You can also run:

```bash
terraform output
terraform state list
```

These commands use the workspace configured in the `cloud` block. The state is managed remotely by HCP Terraform, not stored as the project's ordinary local `terraform.tfstate` file.

## 4. What happens to state versions?

HCP Terraform retains the current state and historical state versions for each workspace. You can inspect previous versions and compare them with newer versions.

This history is useful for reviewing changes and recovering from certain state problems. However, state can contain sensitive values, so access to state versions should be restricted.

**Important:** Remote state storage and state version history do not mean that every file, secret, application or cloud resource is automatically backed up. You still need appropriate backup and disaster-recovery plans for your actual infrastructure and data.

## 5. Why are the other options not the two answers in this question?

| Option | Explanation |
|---|---|
| A. Web-based UI | **Correct.** HCP Terraform provides a browser-based interface for workspaces, runs, state and collaboration. |
| B. Automated infrastructure deployment visualization | Not one of the two answers in the supplied question key. HCP Terraform does provide structured run output and resource views, but this wording is not the core feature being tested here. |
| C. Automatic backups | Not one of the two answers in the supplied key. However, note the nuance below: HCP Terraform does retain historical workspace state versions. |
| D. Remote state storage | **Correct.** HCP Terraform stores state remotely and associates it with a workspace. |

### A note about option C

The wording "Automatic backups" is broad and can be confusing. Current HCP Terraform documentation confirms that workspaces retain historical state versions, which function as previous state snapshots. That is a real state-history capability.

However, it should not be interpreted as a full automatic backup service for all infrastructure, application data, configuration repositories or secrets. For this exam question, follow the supplied answer key: **A and D**.

## 6. Remember for the exam

| Feature | Remember |
|---|---|
| Web UI | Manage workspaces, runs, variables and state through a browser |
| Remote state | Shared state stored by HCP Terraform for each workspace |
| State history | Previous state versions are retained and can be reviewed |
| Collaboration | Team access controls and run history support shared workflows |

**Exam answer: A and D — a web-based user interface and remote state storage.**

## Official documentation

- [What is HCP Terraform?](https://developer.hashicorp.com/terraform/cloud-docs)
- [HCP Terraform workspaces](https://developer.hashicorp.com/terraform/cloud-docs/workspaces)
- [Manage workspace state](https://developer.hashicorp.com/terraform/cloud-docs/workspaces/state)
- [HCP Terraform remote operations](https://developer.hashicorp.com/terraform/cloud-docs/workspaces/run/remote-operations)
- [Terraform cloud block](https://developer.hashicorp.com/terraform/language/terraform#cloud)
