# TF004-0117 — Resource Preconditions

**Exam area:** Terraform configuration  
**Focus:** Preconditions and postconditions  
**Question ID:** `TF004-0117`

## Question

Which two statements about resource preconditions are correct?

1. When a resource uses `count`, Terraform evaluates the precondition for each instance.
2. A precondition cannot refer to a value that is unknown until apply; Terraform always errors immediately.
3. A failed precondition can prevent Terraform from creating or changing the resource.
4. A failed postcondition is ignored by all dependent resources.

**Correct answers: 1 and 3.**

Preconditions check assumptions that must be true before Terraform performs the relevant resource operation. They are written inside a resource's `lifecycle` block and contain a `condition` and an `error_message`.

## 1. Basic syntax

```hcl
resource "aws_instance" "web" {
  ami           = var.ami_id
  instance_type = var.instance_type

  lifecycle {
    precondition {
      condition     = var.environment == "prod"
      error_message = "This resource can only be deployed in the production environment."
    }
  }
}
```

The condition must evaluate to `true`. If it evaluates to `false`, Terraform reports the custom error and does not proceed with the relevant resource operation.

This example intentionally allows only `prod`. For a rule allowing multiple values, use `contains`, as shown below.

## 2. Practical example — allow only approved instance types

Imagine your team only permits selected EC2 instance types. Add a precondition to reject anything outside the approved list.

```hcl
variable "instance_type" {
  description = "Approved EC2 instance type"
  type        = string
  default     = "t3.micro"
}

resource "aws_instance" "web" {
  ami           = var.ami_id
  instance_type = var.instance_type

  lifecycle {
    precondition {
      condition = contains(
        ["t3.micro", "t3.small", "t3.medium"],
        var.instance_type
      )

      error_message = "Instance type must be t3.micro, t3.small, or t3.medium."
    }
  }
}
```

If the input is `t3.micro`, the condition passes. If it is `m6i.large`, the precondition fails and Terraform displays the custom error.

This is useful for enforcing configuration assumptions at the resource level. For validating a simple input value on its own, a variable validation block may be more appropriate.

## 3. Important exam statement — count evaluates each instance separately

The first correct statement says that Terraform evaluates a precondition for every resource instance created using `count`.

Here is a practical example.

### variables.tf

```hcl
variable "ami_id" {
  description = "AMI ID to use for the EC2 instances"
  type        = string
}

variable "environments" {
  description = "Environment assigned to each EC2 instance"
  type        = list(string)
  default     = ["dev", "staging", "prod"]
}
```

### main.tf

```hcl
resource "aws_instance" "app" {
  count         = length(var.environments)
  ami           = var.ami_id
  instance_type = "t3.micro"

  tags = {
    Name        = "app-${var.environments[count.index]}"
    Environment = var.environments[count.index]
  }

  lifecycle {
    precondition {
      condition = contains(
        ["dev", "staging", "prod"],
        var.environments[count.index]
      )

      error_message = "Every instance environment must be dev, staging, or prod."
    }
  }
}
```

### What happens?

The list contains three values:

```hcl
["dev", "staging", "prod"]
```

Terraform creates three resource instances and evaluates the precondition separately for each one.

| Instance address | Value checked | Result |
|---|---|---|
| `aws_instance.app[0]` | `dev` | Pass |
| `aws_instance.app[1]` | `staging` | Pass |
| `aws_instance.app[2]` | `prod` | Pass |

Now change the list:

```hcl
environments = ["dev", "testing", "prod"]
```

The precondition for the second instance fails because `testing` is not an approved environment. Terraform reports the error instead of proceeding with that invalid resource instance.

**Remember:** Terraform evaluates `count` and `for_each` before evaluating the precondition. Therefore, the condition can use `count.index` or `each.key` / `each.value` to validate each instance.

## 4. Example — verify an AMI before creating an EC2 instance

A common use case is checking metadata returned by a data source before using it to create a resource.

```hcl
variable "ami_id" {
  description = "AMI ID to validate"
  type        = string
}

data "aws_ami" "selected" {
  filter {
    name   = "image-id"
    values = [var.ami_id]
  }
}

resource "aws_instance" "web" {
  ami           = data.aws_ami.selected.id
  instance_type = "t3.micro"

  lifecycle {
    precondition {
      condition     = data.aws_ami.selected.architecture == "x86_64"
      error_message = "The selected AMI must use x86_64 architecture."
    }
  }
}
```

Terraform reads the AMI metadata through the AWS provider. Before creating the EC2 instance, the precondition checks that the selected AMI architecture is `x86_64`.

This is a useful example of checking a value that comes from a provider data source, rather than only checking a variable supplied by the user.

## 5. What if the value is unknown until apply?

The second exam statement is false.

Terraform does not always fail immediately just because a condition depends on a value that is not known during planning. Terraform evaluates conditions as early as possible. When a condition depends on an apply-time value, Terraform can defer evaluating it until the value becomes known during apply.

For example, a resource can depend on an upstream resource whose generated identifier or address is not known until creation completes. A condition that uses that generated value may be deferred.

The key distinction:

| Situation | Behaviour |
|---|---|
| Condition is known and evaluates to `true` | Precondition passes |
| Condition is known and evaluates to `false` | Terraform reports the custom error and blocks the relevant operation |
| Condition depends on an unknown value | Terraform may defer evaluation until the value is known |

A value being unknown during planning does not automatically mean the condition has failed.

## 6. Difference between preconditions and postconditions

These two features are related, but they run at different stages.

| Feature | When it is evaluated | Purpose |
|---|---|---|
| `precondition` | Before the associated resource operation | Verify assumptions before creating or changing the resource |
| `postcondition` | After the resource is created/updated or data source is read | Verify that the resulting object satisfies a required guarantee |

Example precondition:

```hcl
resource "aws_instance" "web" {
  ami           = var.ami_id
  instance_type = "t3.micro"

  lifecycle {
    precondition {
      condition     = var.environment == "prod"
      error_message = "This instance is only allowed in production."
    }
  }
}
```

Example postcondition:

```hcl
resource "aws_instance" "web" {
  ami           = var.ami_id
  instance_type = "t3.micro"

  lifecycle {
    postcondition {
      condition     = self.private_ip != ""
      error_message = "The EC2 instance must have a private IP address."
    }
  }
}
```

A failed postcondition is not ignored by dependent resources. Terraform prevents downstream resources that depend on the failing object from proceeding.

## 7. Why the other exam statements are incorrect

| Statement | Correct? | Explanation |
|---|---|---|
| With `count`, evaluate the precondition for each instance | **Yes** | Terraform evaluates `count` first and makes `count.index` available to each instance's condition. |
| Unknown-until-apply values always cause an immediate error | No | Terraform can defer evaluation until the required value is known. |
| A failed precondition can prevent resource creation or change | **Yes** | The condition is an assumption that must pass before the relevant operation proceeds. |
| Failed postconditions are ignored by all dependent resources | No | A failed postcondition prevents dependent resources from proceeding. |

## 8. Version support

Precondition and postcondition blocks were introduced and made generally available in **Terraform v1.2.0**.

Example:

```hcl
terraform {
  required_version = ">= 1.2.0"
}
```

## Remember for the exam

The two correct statements are:

1. A resource using `count` has its precondition evaluated separately for each instance.
2. A failed precondition can prevent Terraform from creating or changing the relevant resource.

A precondition is written inside:

```hcl
resource "TYPE" "NAME" {
  lifecycle {
    precondition {
      condition     = EXPRESSION
      error_message = "Explain what must be true."
    }
  }
}
```

**Exam answers: 1 and 3.**

## Official documentation

- [Custom conditions — preconditions and postconditions](https://developer.hashicorp.com/terraform/language/expressions/custom-conditions)
- [Terraform lifecycle meta-argument](https://developer.hashicorp.com/terraform/language/meta-arguments/lifecycle)
- [Terraform 1.2 release — preconditions and postconditions](https://www.hashicorp.com/en/blog/terraform-1-2-improves-exception-handling-and-updates-to-the-cli-driven-workflow)
