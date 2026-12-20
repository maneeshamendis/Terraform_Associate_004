# TF004-0022 — Refactor Resources Without Recreating Them

**Exam area:** Terraform state management  
**Focus:** Resource addresses, modules and `moved` blocks  
**Question ID:** `TF004-0022`

## Short explanation

When you move a resource into a child module or rename its Terraform address, Terraform may interpret the new address as a new resource and plan to destroy the old one and create another.

A `moved` block tells Terraform that the object at the old address should now be tracked at the new address. Terraform updates the address recorded in state without destroying the real infrastructure.

Use `moved` blocks for configuration refactoring. Do not manually edit the state JSON file.

## Example: move an AWS instance into a module

### Before refactoring

The root module originally contains:

```hcl
resource "aws_instance" "web" {
  ami           = "ami-0123456789abcdef0"
  instance_type = "t3.micro"

  tags = {
    Name = "web-server"
  }
}
```

The resource address is:

```text
aws_instance.web
```

### After refactoring

Create a child module at `modules/web-server/main.tf`:

```hcl
resource "aws_instance" "this" {
  ami           = "ami-0123456789abcdef0"
  instance_type = "t3.micro"

  tags = {
    Name = "web-server"
  }
}
```

Call the module from the root module:

```hcl
module "web_server" {
  source = "./modules/web-server"
}
```

The new resource address is:

```text
module.web_server.aws_instance.this
```

### Add a moved block in the root module

Keep this block in the root module configuration:

```hcl
moved {
  from = aws_instance.web
  to   = module.web_server.aws_instance.this
}
```

### Run a plan

```bash
terraform init
terraform plan
```

Terraform should show that it is moving the resource address rather than destroying and recreating the instance. Review the plan carefully before applying:

```bash
terraform apply
```

## Important details

- `moved` blocks require Terraform 1.1 or later.
- The `from` argument is the previous resource address.
- The `to` argument is the new resource address.
- The moved block must be in a module configuration that Terraform processes for the refactor.
- Keep moved blocks in shared modules long enough for existing callers and state histories to migrate. Removing a moved block can break users whose state still uses the old address.

For older Terraform versions, the CLI command `terraform state mv` is the alternative, but it requires careful coordination and a backup of state.

## Exam takeaways

**Use a `moved` block to change a Terraform resource address without recreating the underlying resource.**

Never manually edit `terraform.tfstate` to perform an ordinary refactor.

## Official documentation

- [Refactor modules](https://developer.hashicorp.com/terraform/language/modules/develop/refactoring)
- [moved block reference](https://developer.hashicorp.com/terraform/language/block/moved)
- [terraform state mv](https://developer.hashicorp.com/terraform/cli/commands/state/mv)
