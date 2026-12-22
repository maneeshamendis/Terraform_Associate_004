# TF004-0096 — Force Resource Replacement with -replace

**Exam area:** Manage Terraform resources and understand the CLI  
**Focus:** Force Terraform to destroy and recreate a selected resource  
**Question ID:** `TF004-0096`

## Question

Why would you use the `-replace` flag for `terraform apply`?

A. You want to force Terraform to destroy a resource on the next apply.  
B. You want Terraform to ignore a resource on the next apply.  
C. You want to force Terraform to destroy and recreate a resource on the next apply.  
D. You want Terraform to destroy all the infrastructure in your workspace.

**Answer: C — Force Terraform to destroy and recreate a specific resource on the next apply.**

The `-replace` option tells Terraform to replace a particular resource instance even when the configuration has no change that would normally require replacement. It is useful when a resource is unhealthy, damaged or needs to be reprovisioned.

## 1. Understand with a simple AWS example

Imagine Terraform manages this EC2 instance:

```hcl
resource "aws_instance" "web" {
  ami           = "ami-0123456789abcdef0"
  instance_type = "t3.micro"

  tags = {
    Name = "web-server"
  }
}
```

Assume the EC2 instance exists and Terraform state contains it.

You discover that the instance is unhealthy and decide it must be replaced with a fresh instance using the same Terraform configuration.

You do not need to edit the HCL just to force this replacement.

First, check the resource address:

```bash
terraform state list
```

Example output:

```text
aws_instance.web
```

## 2. Preview the replacement

Run:

```bash
terraform plan -replace="aws_instance.web"
```

Terraform creates a plan that marks the selected instance for replacement. Review the plan before proceeding.

A typical plan shows a replacement action:

```text
# aws_instance.web will be replaced, as requested
-/+ resource "aws_instance" "web" {
      ...
  }
```

The symbol `-/+` commonly means destroy and then create. If the resource has `create_before_destroy = true` and the provider/resource supports that lifecycle, Terraform can instead create the replacement first and destroy the old one afterward.

## 3. Apply the replacement

You can ask Terraform to create a replacement plan and apply it interactively in one command:

```bash
terraform apply -replace="aws_instance.web"
```

Terraform displays the proposed replacement and asks for approval. Review the actions and type `yes` only when you are ready.

### Alternative — save and apply the exact reviewed plan

For a more controlled workflow, create a saved plan first:

```bash
terraform plan -replace="aws_instance.web" -out="replace.tfplan"
```

Review the saved plan:

```bash
terraform show "replace.tfplan"
```

Apply that exact saved plan:

```bash
terraform apply "replace.tfplan"
```

When you pass a saved plan file to `terraform apply`, Terraform applies the operations already recorded in that plan; it does not ask for another approval prompt.

Treat saved plan files as sensitive because they can contain sensitive configuration and planned values. Do not commit them to Git.

## 4. Replace a resource inside a module

If the resource is inside a child module, provide its full resource address.

For example:

```hcl
module "web" {
  source = "./modules/web"
}
```

If the child module contains:

```hcl
resource "aws_instance" "server" {
  # EC2 configuration
}
```

The full address is:

```text
module.web.aws_instance.server
```

Plan its replacement:

```bash
terraform plan -replace="module.web.aws_instance.server"
```

## 5. Replace one instance created with count

If a resource uses `count`, you can target a particular instance using its index.

Example:

```hcl
resource "aws_instance" "web" {
  count         = 2
  ami           = "ami-0123456789abcdef0"
  instance_type = "t3.micro"
}
```

State addresses may look like:

```text
aws_instance.web[0]
aws_instance.web[1]
```

Replace only the second instance:

```bash
terraform plan -replace='aws_instance.web[1]'
```

To apply the replacement interactively:

```bash
terraform apply -replace='aws_instance.web[1]'
```

Use quotes around addresses containing brackets so the shell does not interpret them.

## 6. Replace more than one resource

You can pass the `-replace` option multiple times:

```bash
terraform plan \
  -replace="aws_instance.web" \
  -replace="aws_instance.worker"
```

Review the plan to ensure that only the intended resource instances are being replaced.

## 7. What happens to the other resources?

The `-replace` option targets the selected resource instance. It does not request destruction of the entire workspace.

Terraform still considers dependencies and the resource graph. Other resources may also need changes if they depend on the selected resource, but Terraform does not replace every resource simply because one address was selected.

## 8. Older Terraform versions — terraform taint

The `-replace` option was introduced in **Terraform v0.15.2**.

For versions older than v0.15.2, the traditional method was the `terraform taint` command.

Example:

```bash
terraform taint aws_instance.web
terraform plan
terraform apply
```

The `terraform taint` command marks the resource as tainted in state. Terraform then proposes to destroy and recreate it during the next plan/apply operation.

**Important:** `terraform taint` changes state immediately and is deprecated. Prefer `terraform plan -replace=ADDRESS` or `terraform apply -replace=ADDRESS` when using Terraform v0.15.2 or later. The modern option allows you to review the replacement plan before the operation takes place.

If you have tainted a resource but decide not to replace it, the legacy workflow also provides:

```bash
terraform untaint aws_instance.web
```

## 9. Understand the difference

| Command | Purpose |
|---|---|
| `terraform apply -replace=ADDRESS` | Plan and apply replacement of a selected resource instance |
| `terraform plan -replace=ADDRESS` | Preview replacement without applying it |
| `terraform taint ADDRESS` | Legacy method; marks the resource tainted in state |
| `terraform untaint ADDRESS` | Removes the tainted status before replacement |
| `terraform destroy` | Destroys all resources managed by the current configuration/workspace |
| `lifecycle { ignore_changes = [...] }` | Ignores specified attribute changes during update planning; it does not replace a resource |

## Important safety points

- Replacing an EC2 instance can cause downtime and may change its public IP address or other generated attributes.
- Check attached storage, backups, data persistence, load balancer registration and dependent resources before replacing production infrastructure.
- Review the complete plan. Do not assume replacement is harmless.
- `-replace` is for selected resource instances, not an instruction to destroy the entire workspace.
- Do not use `-target` as a substitute for `-replace`; they solve different problems.

## Remember for the exam

**Question 96 answer: C.**

The `-replace` flag forces Terraform to destroy and recreate a selected resource instance on the next apply. It was introduced in Terraform **v0.15.2**. The older `terraform taint` workflow is deprecated.

## Official documentation

- [terraform apply command](https://developer.hashicorp.com/terraform/cli/commands/apply)
- [terraform plan command](https://developer.hashicorp.com/terraform/cli/commands/plan)
- [Replace resources in Terraform state](https://developer.hashicorp.com/terraform/tutorials/state/state-cli)
- [terraform taint command — deprecated](https://developer.hashicorp.com/terraform/cli/commands/taint)
