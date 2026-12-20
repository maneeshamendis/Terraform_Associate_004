# TF004-0010 — Extract IDs from a List of Objects

**Exam area:** Terraform configuration  
**Focus:** For expressions and splat expressions  
**Question ID:** `TF004-0010`

## Summary

When a variable contains a list of objects and every object has an `id` attribute, Terraform can return all IDs as a new list using either:

- A **for expression**: `[for o in var.list : o.id]`
- A **splat expression**: `var.list[*].id`

Both expressions produce the same list of IDs, in the same order as the input list.

## Sample Terraform code

### variables.tf

```hcl
variable "list" {
  description = "Example server objects"
  type = list(object({
    id   = string
    name = string
  }))

  default = [
    {
      id   = "i-0123456789abcdef0"
      name = "web-01"
    },
    {
      id   = "i-0fedcba9876543210"
      name = "web-02"
    }
  ]
}
```

### outputs.tf

```hcl
# Method 1: for expression
output "ids_using_for" {
  description = "IDs extracted with a for expression"
  value       = [for o in var.list : o.id]
}

# Method 2: splat expression
output "ids_using_splat" {
  description = "IDs extracted with a splat expression"
  value       = var.list[*].id
}
```

Run:

```bash
terraform init
terraform validate
terraform plan
```

Both outputs contain:

```hcl
[
  "i-0123456789abcdef0",
  "i-0fedcba9876543210"
]
```

## How the expressions work

In the for expression, Terraform iterates over each object in `var.list`. The temporary variable `o` represents the current object, and `o.id` selects its ID.

In the splat expression, `[*]` iterates over every element in the list and selects the `id` attribute from each element.

## Important exam point

Splat expressions are intended for lists, sets, and tuples. Resources declared with `for_each` are represented as a map, so use a for expression to collect their attributes.

For example:

```hcl
# A for_each resource is map-shaped.
output "instance_ids" {
  value = [for instance in aws_instance.example : instance.id]
}
```

## Official documentation

- [For expressions](https://developer.hashicorp.com/terraform/language/expressions/for)
- [Splat expressions](https://developer.hashicorp.com/terraform/language/expressions/splat)
- [Terraform type constraints](https://developer.hashicorp.com/terraform/language/expressions/type-constraints)
