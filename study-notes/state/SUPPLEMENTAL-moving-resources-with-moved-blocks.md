# Supplemental Lab — Move Terraform Resources Without Recreating Them

**Topic:** Refactor resource addresses using the `moved` block  
**Based on:** [HashiCorp tutorial — Use configuration to move resources](https://developer.hashicorp.com/terraform/tutorials/configuration-language/move-config)

> This is an additional hands-on lab, not Question 94 from the uploaded practice PDF. The PDF's Q94 is about keeping secrets out of version control.

## What you will practise

You will create a local file using Terraform, apply it, then move the resource into a child module without deleting and recreating the file.

This lab uses the `hashicorp/local` provider, so it does not require an AWS account or cloud resources.

## Prerequisites

- Terraform **v1.1.0 or later** for the `moved` block.
- A terminal and a text editor.
- Internet access for the first provider installation.

HashiCorp's linked end-to-end tutorial currently lists Terraform v1.3+ as its prerequisite. The `moved` block feature itself was introduced in Terraform v1.1.0.

Check your version:

```bash
terraform version
```

## Part 1 — Create the original resource

### Step 1: Create a project folder

Run:

```bash
mkdir terraform-move-lab
cd terraform-move-lab
mkdir generated
```

Create a file named `main.tf` with this exact content:

### main.tf — before the move

```hcl
terraform {
  required_version = ">= 1.1.0"

  required_providers {
    local = {
      source  = "hashicorp/local"
      version = "~> 2.5"
    }
  }
}

resource "local_file" "welcome" {
  filename        = "${path.root}/generated/hello.txt"
  content         = "Hello! This file is managed by Terraform."
  file_permission = "0644"
}
```

### Step 2: Initialize and inspect the plan

```bash
terraform init
terraform fmt
terraform validate
terraform plan
```

The plan should show one resource to create:

```text
Plan: 1 to add, 0 to change, 0 to destroy.
```

### Step 3: Create the file

Run:

```bash
terraform apply
```

Type `yes` when Terraform asks for approval.

Check the file:

```bash
cat generated/hello.txt
```

Expected content:

```text
Hello! This file is managed by Terraform.
```

Check the resource address stored in state:

```bash
terraform state list
```

You should see:

```text
local_file.welcome
```

At this point, Terraform manages the file using the address `local_file.welcome`.

## Part 2 — Move the resource into a child module

Now refactor the configuration. We will move the resource from the root module into a child module.

### Step 4: Create the child module

Run:

```bash
mkdir -p modules/message
```

Create `modules/message/main.tf`:

```hcl
resource "local_file" "welcome" {
  filename        = "${path.root}/generated/hello.txt"
  content         = "Hello! This file is managed by Terraform."
  file_permission = "0644"
}
```

Notice that the filename and content are deliberately unchanged. The only change is where the resource is declared in the module structure.

### Step 5: Replace the root main.tf

Replace the contents of the root `main.tf` with:

```hcl
terraform {
  required_version = ">= 1.1.0"

  required_providers {
    local = {
      source  = "hashicorp/local"
      version = "~> 2.5"
    }
  }
}

module "message" {
  source = "./modules/message"
}

moved {
  from = local_file.welcome
  to   = module.message.local_file.welcome
}
```

The old resource block is removed from the root module. The new resource is declared inside `modules/message`.

The `moved` block tells Terraform that the old state address should now be identified by the new address.

### Step 6: Reinitialize and inspect the plan

Run:

```bash
terraform init
terraform fmt -recursive
terraform validate
terraform plan
```

Look for output similar to:

```text
local_file.welcome has moved to module.message.local_file.welcome

Plan: 0 to add, 0 to change, 0 to destroy.
```

The exact output may differ slightly by Terraform and provider version. The important point is that Terraform recognises the resource move instead of planning to destroy the old resource and create a replacement.

**Do not approve an unexpected destroy/create plan.** Stop and check that the old and new resource configurations describe the same object and that the `moved` block addresses are correct.

### Step 7: Apply the move

Once you have reviewed the plan:

```bash
terraform apply
```

Approve the plan when prompted.

Check the state again:

```bash
terraform state list
```

Expected address:

```text
module.message.local_file.welcome
```

The old address `local_file.welcome` is no longer listed.

Check the file still exists and still contains the same data:

```bash
cat generated/hello.txt
```

Terraform has changed the resource address in state. It has not needed to delete and recreate the file.

## Part 3 — Try a simple resource rename

You can also use a `moved` block just to rename a resource label.

For example, inside `modules/message/main.tf`, change:

```hcl
resource "local_file" "welcome" {
  filename        = "${path.root}/generated/hello.txt"
  content         = "Hello! This file is managed by Terraform."
  file_permission = "0644"
}
```

to:

```hcl
resource "local_file" "greeting" {
  filename        = "${path.root}/generated/hello.txt"
  content         = "Hello! This file is managed by Terraform."
  file_permission = "0644"
}
```

Add a second `moved` block for the rename, and **keep the first block as well**:

```hcl
# Original root resource -> child module
moved {
  from = local_file.welcome
  to   = module.message.local_file.welcome
}

# Resource rename inside the child module
moved {
  from = module.message.local_file.welcome
  to   = module.message.local_file.greeting
}
```

This creates a chain of address changes. Keeping both mappings also helps users whose state still uses the original root-module address.

Run:

```bash
terraform plan
terraform apply
terraform state list
```

The new address should be:

```text
module.message.local_file.greeting
```

Again, Terraform updates the address in state rather than treating the renamed address as an unrelated new resource.

## What happens if you forget the moved block?

If you change the resource address in configuration but do not tell Terraform about the move, Terraform normally sees the old address as no longer configured and the new address as a new resource.

The resulting plan can propose destroying the old address and creating the new one. For real infrastructure, that may cause an outage or data loss.

Always inspect the plan before applying a refactor.

## What if I use Terraform older than v1.1.0?

The `moved` configuration block is not available before Terraform v1.1.0.

For older Terraform versions, the equivalent operation can be performed with the CLI `terraform state mv` command.

For this lab, after updating the configuration to use the new module address, run:

```bash
terraform state mv \
  'local_file.welcome' \
  'module.message.local_file.welcome'
```

Then inspect the result:

```bash
terraform state list
terraform plan
```

The target address must exist in the updated Terraform configuration. Review the plan before applying any further changes.

The CLI method changes the state immediately when you execute the command. The `moved` block method records the mapping in configuration so Terraform can plan and apply the move. Terraform versions older than v1.1 cannot parse `moved` blocks, so do not leave one in the configuration when using the older CLI workflow.

## Important points to remember

| Concept | Meaning |
|---|---|
| Resource address | Terraform's unique address for a resource in configuration and state |
| `moved` block | Declares that an existing address has been renamed or moved |
| `from` | The previous resource address |
| `to` | The new resource address |
| Terraform v1.1.0+ | Supports configuration `moved` blocks |
| Older versions | Use `terraform state mv` |
| Plan result | A successful address move should not show the resource being destroyed and recreated just because of the move |

Keep the `moved` block in the configuration so other state instances and users upgrading from the old address can also perform the move. HashiCorp recommends retaining moved blocks as part of the configuration's migration history.

## Clean up

When you have finished experimenting, run:

```bash
terraform destroy
```

Approve the destruction only for this disposable practice project.

## Official documentation

- [HashiCorp tutorial — Use configuration to move resources](https://developer.hashicorp.com/terraform/tutorials/configuration-language/move-config)
- [The moved configuration block](https://developer.hashicorp.com/terraform/language/moved)
- [terraform state mv command](https://developer.hashicorp.com/terraform/cli/commands/state/mv)
