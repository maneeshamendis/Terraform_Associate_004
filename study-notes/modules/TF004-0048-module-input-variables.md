# TF004-0048 — Module Input Variables Are Not Automatically Inherited

**Exam area:** Understand Terraform modules  
**Focus:** Passing input values from a parent module to a child module  
**Question ID:** `TF004-0048`

## Answer

**False.** A child module does not automatically inherit the parent module's input variable values. The calling (parent) module must explicitly pass values through arguments in the `module` block.

The `source` argument tells Terraform where the child module is located. It does not pass variable values.

## Example

Imagine a root module that calls a reusable web-server module.

### Folder structure

```text
terraform-project/
├── main.tf
├── variables.tf
└── modules/
    └── web-server/
        ├── main.tf
        └── variables.tf
```

### 1. Child module declares the inputs

**modules/web-server/variables.tf**

```hcl
variable "instance_type" {
  description = "EC2 instance type"
  type        = string
}

variable "environment" {
  description = "Environment name"
  type        = string
}
```

**modules/web-server/main.tf**

```hcl
resource "aws_instance" "web" {
  ami           = "ami-0123456789abcdef0"
  instance_type = var.instance_type

  tags = {
    Name        = "web-${var.environment}"
    Environment = var.environment
  }
}
```

### 2. Parent module passes the values explicitly

**Root main.tf**

```hcl
module "web_server" {
  source = "./modules/web-server"

  instance_type = var.instance_type
  environment   = var.environment
}
```

**Root variables.tf**

```hcl
variable "instance_type" {
  type    = string
  default = "t3.micro"
}

variable "environment" {
  type    = string
  default = "dev"
}
```

The values flow from the root module into the child module because the parent explicitly assigns them in the module block.

## Remember

| Item | Purpose |
|---|---|
| `source` | Identifies where the child module is located |
| `variable` block in child | Declares an input the child module expects |
| Argument in parent `module` block | Passes a value into the child module |
| `var.name` | Reads an input variable inside the module where it is declared |

**Exam tip:** A child module can use its own declared input variables. It cannot directly read the root module's `var.*` values unless the parent passes those values in.

## Official documentation

- [Module configuration](https://developer.hashicorp.com/terraform/language/modules/syntax)
- [Input variables](https://developer.hashicorp.com/terraform/language/values/variables)
