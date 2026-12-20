# TF004-0050 — Object Type Constraints in HCL

**Exam area:** Understand Terraform language  
**Focus:** Object types and matching values  
**Question ID:** `TF004-0050`

## Answer

The correct value is:

```hcl
{
  name = "John"
  age  = 52
}
```

The question's printed type expression appears to contain a typo: `age-number` should be `age = number`. The intended constraint is:

```hcl
object({
  name = string
  age  = number
})
```

## Understand the structure

An object is a collection of named attributes. Each attribute has its own required type.

| Attribute | Required type | Valid example | Invalid example |
|---|---|---|---|
| `name` | `string` | `"John"` | `John` |
| `age` | `number` | `52` | `"fifty two"` |

Strings must be quoted. Numbers are numeric values and are not quoted.

## Complete Terraform example

```hcl
variable "person" {
  description = "Person details"
  type = object({
    name = string
    age  = number
  })
  default = {
    name = "John"
    age  = 52
  }
}

output "person_name" {
  value = var.person.name
}

output "person_age" {
  value = var.person.age
}
```

You can also provide the value in a `.tfvars` file:

```hcl
person = {
  name = "John"
  age  = 52
}
```

## Try it

Run:

```bash
terraform init
terraform validate
terraform plan
```

If you change `age = 52` to `age = "fifty two"`, Terraform will report a type mismatch because the object requires a number.

## Remember

- `object({...})` defines a fixed set of named attributes.
- Each attribute has a declared type.
- Use `var.person.name` to access an object attribute.
- A value must match the declared object shape and types.

## Official documentation

- [Type constraints — object types](https://developer.hashicorp.com/terraform/language/expressions/type-constraints#object)
- [Input variables](https://developer.hashicorp.com/terraform/language/values/variables)
