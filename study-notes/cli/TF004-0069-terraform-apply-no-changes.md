# TF004-0069 — Running terraform apply Again Without Changes

**Exam area:** Understand Terraform basics and CLI  
**Focus:** Declarative configuration and idempotent apply operations  
**Question ID:** `TF004-0069`

## Question

You have a simple Terraform configuration containing one virtual machine (VM) in a cloud provider. You run `terraform apply` and the VM is created successfully. What happens if you run `terraform apply` again immediately afterward without changing any Terraform code?

**Answer: D — Nothing.**

Terraform checks the configuration, state and real infrastructure. If they already match, Terraform reports that there are no changes to make. It does not create a duplicate VM or replace the existing one.

## Example

Imagine this configuration:

```hcl
resource "aws_instance" "web" {
  ami           = "ami-0123456789abcdef0"
  instance_type = "t3.micro"

  tags = {
    Name = "web-server"
  }
}
```

First run:

```bash
terraform init
terraform plan
terraform apply
```

Terraform creates the EC2 instance and records its details in the state.

Run the same command again, without changing the configuration:

```bash
terraform apply
```

Terraform compares the desired configuration with the tracked and real resource details. If nothing has changed, the result is similar to:

```text
No changes. Your infrastructure matches the configuration.
```

No new EC2 instance is created.

## Why does this happen?

Terraform uses a declarative model. You describe the desired end state, rather than writing a sequence of instructions such as "create one more VM every time this script runs".

Terraform works out whether any action is needed to make reality match the configuration.

| Situation | Typical Terraform result |
|---|---|
| Configuration, state and infrastructure match | No changes |
| A resource is added to configuration | Plan to create it |
| A configurable argument is changed | Plan to update or replace, depending on the provider/resource |
| A resource is removed from configuration | Plan to destroy the managed resource |
| A resource is changed outside Terraform | Terraform may detect drift and propose reconciliation |

**Important:** A no-change result assumes Terraform can successfully read the relevant infrastructure and state. Provider errors, missing permissions or inaccessible resources can prevent Terraform from reaching that conclusion.

## Try it safely

After the first successful apply:

```bash
terraform plan
```

Review the result. If there are no changes, applying again will not create another copy.

## Separate additional learning — importing existing infrastructure

This import topic is not part of Question 69, but it is closely related to understanding how Terraform starts managing infrastructure that already exists.

### What does import mean?

Import means associating an existing real-world resource with a Terraform resource address in Terraform state. It does not normally create the resource again.

For example, suppose an EC2 instance already exists in AWS and its ID is `i-0123456789abcdef0`. You want Terraform to manage it.

There are two main workflows.

### Method 1 — Traditional CLI import (older and current Terraform versions)

The `terraform import` command has been available since Terraform 0.7. It is still supported.

First, write a matching resource block:

```hcl
resource "aws_instance" "existing_web" {
  # Add the configuration that matches the existing EC2 instance.
}
```

Then run:

```bash
terraform init
terraform import aws_instance.existing_web i-0123456789abcdef0
```

The format is:

```bash
terraform import RESOURCE_ADDRESS PROVIDER_RESOURCE_ID
```

The import command maps the existing EC2 instance into state at `aws_instance.existing_web`.

**Important:** The traditional CLI import command updates state; it does not automatically write a complete resource configuration file for you. You must write and verify the configuration yourself.

After importing:

```bash
terraform plan
```

Review any proposed changes carefully. Adjust the resource configuration until it accurately represents the existing resource and the plan is safe.

### Method 2 — Declarative import using an import block (Terraform 1.5.0+)

Terraform 1.5.0 introduced configuration-driven, or declarative, import.

Instead of issuing the import as a one-off command, you describe the import in Terraform configuration. Terraform can then include the import in a normal plan so you can review it before applying.

Example:

```hcl
resource "aws_instance" "existing_web" {
  # Define the configuration for the existing EC2 instance.
  ami           = "ami-0123456789abcdef0"
  instance_type = "t3.micro"
}

import {
  to = aws_instance.existing_web
  id = "i-0123456789abcdef0"
}
```

Run:

```bash
terraform init
terraform plan
```

Review the proposed import. If the plan is correct:

```bash
terraform apply
```

Terraform imports the existing instance into state. The import block can remain in the configuration as a record of the intended import; teams commonly remove it after the import has completed.

### Optional — Generate starter configuration (Terraform 1.5.0+)

If you do not yet have the resource block, Terraform 1.5.0 also introduced configuration generation with `-generate-config-out` alongside an import block.

For example:

```hcl
import {
  to = aws_instance.existing_web
  id = "i-0123456789abcdef0"
}
```

Then:

```bash
terraform plan -generate-config-out=generated.tf
```

Terraform attempts to write a starter resource configuration to `generated.tf`. Review and edit the generated configuration; it may include attributes that need adjustment. Then run plan again and apply only after reviewing the result.

### Import methods compared

| Method | Available since | How it works |
|---|---:|---|
| CLI import | Terraform 0.7.0 | Run `terraform import ADDRESS ID` explicitly |
| Declarative import block | Terraform 1.5.0 | Declare `import { to = ... id = ... }` in configuration, then plan and apply |
| Configuration generation | Terraform 1.5.0 | Use an import block with `terraform plan -generate-config-out=...` to create starter HCL |

Declarative import is not a separate kind of infrastructure resource. It is a configuration-driven way to declare and review an import operation. The traditional CLI method remains available.

## Remember

- Re-running `terraform apply` with no changes does not create duplicate resources.
- Terraform aims to make real infrastructure match the declared configuration.
- Import brings an existing resource under Terraform state management; it is not the same as creating a new resource.
- Traditional CLI import: `terraform import ADDRESS ID`.
- Declarative import blocks were introduced in Terraform 1.5.0.

## Official documentation

- [terraform apply](https://developer.hashicorp.com/terraform/cli/commands/apply)
- [Import existing resources](https://developer.hashicorp.com/terraform/language/import)
- [terraform import command](https://developer.hashicorp.com/terraform/cli/commands/import)
- [Import block reference](https://developer.hashicorp.com/terraform/language/block/import)
