# TF004-0011 — Expose Child-Module Outputs to the Root Module

**Exam area:** Terraform modules  
**Focus:** Module outputs and module interfaces  
**Question ID:** `TF004-0011`

## Summary

A child module can expose resource attributes to its caller by declaring an `output` block.

To display that value in the Terraform CLI after an apply, the root module must declare its own output that references the child module output.

The reference pattern is:

```hcl
module.<MODULE_LABEL>.<OUTPUT_NAME>
```

## Example directory layout

```text
.
├── main.tf
├── outputs.tf
└── modules
    └── network
        ├── main.tf
        └── outputs.tf
```

### 1. Child module — modules/network/main.tf

This example creates a VPC in the child module.

```hcl
resource "aws_vpc" "this" {
  cidr_block = "10.20.0.0/16"

  tags = {
    Name = "example-network"
  }
}
```

### 2. Child module — modules/network/outputs.tf

Expose the VPC ID from the child module:

```hcl
output "vpc_id" {
  description = "ID of the VPC created by this module"
  value       = aws_vpc.this.id
}
```

### 3. Root module — main.tf

Call the child module:

```hcl
module "network" {
  source = "./modules/network"
}
```

### 4. Root module — outputs.tf

Expose the child module's output at the root level:

```hcl
output "network_vpc_id" {
  description = "VPC ID returned by the network module"
  value       = module.network.vpc_id
}
```

After a successful apply, Terraform displays the root output:

```text
network_vpc_id = "vpc-..."
```

## Why are there two output blocks?

The child module output defines the module's public interface. It makes the value available to the calling module.

The root module output then exports that value from the root configuration, making it visible in the CLI output and available through root-module output mechanisms.

A child-module output is not automatically printed as a root-module CLI output.

## Common mistake

Declaring an output only inside the child module is not enough when the goal is to display it as a root-module output. Add a root output that references `module.network.vpc_id`.

## Official documentation

- [Use outputs to expose module data](https://developer.hashicorp.com/terraform/language/values/outputs)
- [Use modules in your configuration](https://developer.hashicorp.com/terraform/language/modules/configuration)
- [Output block reference](https://developer.hashicorp.com/terraform/language/block/output)
