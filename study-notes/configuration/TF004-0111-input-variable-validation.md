# TF004-0111 — Validate Input Variables Against Approved Environment Names

**Exam area:** Terraform configuration  
**Focus:** Input variable validation  
**Question ID:** `TF004-0111`

## Question

You need an input variable to accept only approved environment names and reject invalid values before resource changes proceed. Where does the validation rule belong?

**Answer: Inside a `validation` block nested within the relevant `variable` block.**

Input variable validation lets a module author define rules for values supplied by users or calling modules. The validation block requires:

- `condition`: an expression that must evaluate to `true` for the value to be accepted.
- `error_message`: the message Terraform displays if the condition evaluates to `false`.

## 1. Basic example — allow only dev, staging or prod

Create `variables.tf`:

```hcl
variable "environment" {
  description = "Deployment environment"
  type        = string

  validation {
    condition     = contains(["dev", "staging", "prod"], var.environment)
    error_message = "Environment must be one of: dev, staging, prod."
  }
}
```

The `contains` function checks whether the supplied value exists in the approved list.

Valid values:

```hcl
environment = "dev"
environment = "staging"
environment = "prod"
```

Invalid values:

```hcl
environment = "development"
environment = "production"
environment = "test"
```

The validation rejects values that are not in the approved list.

## 2. Use the variable in a resource

For example, you can use the validated value in an AWS resource:

```hcl
resource "aws_s3_bucket" "application" {
  bucket = "company-application-${var.environment}"

  tags = {
    Environment = var.environment
    ManagedBy   = "Terraform"
  }
}
```

The resource receives the environment value only after the variable passes its validation rule.

The bucket name is illustrative and must be globally unique if you apply the example. Configure the AWS provider and credentials for your own account before running it.

## 3. Supply a valid value

Create a file named `dev.tfvars`:

```hcl
environment = "dev"
```

Run:

```bash
terraform init
terraform validate
terraform plan -var-file="dev.tfvars"
```

The plan can proceed because `dev` is in the approved list.

## 4. Test an invalid value

Create `invalid.tfvars`:

```hcl
environment = "development"
```

Run:

```bash
terraform plan -var-file="invalid.tfvars"
```

Terraform stops with an error similar to:

```text
Error: Invalid value for input variable

Environment must be one of: dev, staging, prod.
```

The plan does not proceed to propose resource changes using the invalid environment value.

**Important:** `terraform validate` checks configuration syntax and internal consistency. To test a particular supplied variable value, pass that value to a plan, for example with `-var` or `-var-file`.

## 5. Another example — validate a numeric range

The same validation mechanism can check numeric values.

```hcl
variable "instance_count" {
  description = "Number of application instances"
  type        = number
  default     = 2

  validation {
    condition     = var.instance_count >= 1 && var.instance_count <= 5
    error_message = "instance_count must be between 1 and 5."
  }
}
```

Valid values include `1`, `2`, `3`, `4` and `5`. Values such as `0` or `6` fail the validation.

## 6. Another example — validate a naming pattern

You can also validate a string with a regular expression.

```hcl
variable "project_name" {
  description = "Lowercase project name with letters, numbers and hyphens"
  type        = string

  validation {
    condition     = can(regex("^[a-z][a-z0-9-]{2,19}$", var.project_name))
    error_message = "project_name must be 3 to 20 characters, start with a lowercase letter, and contain only lowercase letters, numbers or hyphens."
  }
}
```

The `can` function converts an expression error into a boolean result. It is useful when a validation rule relies on a function such as `regex` that can return an error when the input does not match.

## 7. Where does this validation belong?

| Validation mechanism | Main purpose |
|---|---|
| `validation` inside a `variable` block | Validate user-supplied input values |
| `precondition` | Check assumptions about a resource, data source or output before Terraform proceeds with the associated operation |
| `postcondition` | Check the result returned by a resource or data source |
| `check` block | Monitor broader infrastructure conditions; a failed check reports a warning and does not block the operation |

For this question, the value comes from an input variable and must be rejected before resource changes proceed. Therefore, use the variable's nested `validation` block.

## 8. Version support

Custom input variable validation became generally available in **Terraform v0.13.0**.

It was previously available as an experimental language feature in Terraform v0.12.20.

Terraform v1.9.0 later expanded input variable validation to support references to other objects in the same module. For the simple approved environment list shown in this guide, Terraform v0.13.0 or later is sufficient.

## Remember for the exam

The question asks where to define a rule that restricts an input variable to approved values.

Use this structure:

```hcl
variable "environment" {
  type = string

  validation {
    condition     = contains(["dev", "staging", "prod"], var.environment)
    error_message = "Environment must be dev, staging, or prod."
  }
}
```

**Answer: A `validation` block nested inside the `variable` block.**

## Official documentation

- [Input variable block reference](https://developer.hashicorp.com/terraform/language/block/variable)
- [Validate Terraform configurations](https://developer.hashicorp.com/terraform/language/validate)
- [Terraform 0.13 — Custom variable validation](https://www.hashicorp.com/en/blog/custom-variable-validation-in-terraform-0-13)
- [Terraform 1.9 — Enhanced input variable validations](https://www.hashicorp.com/en/blog/terraform-1-9-enhances-input-variable-validations)
