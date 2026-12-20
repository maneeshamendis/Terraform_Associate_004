# TF004-0066 — Experiment with Expressions Using terraform console

**Exam area:** Understand Terraform CLI  
**Focus:** Interactively evaluate Terraform expressions  
**Question ID:** `TF004-0066` (topic supplied for this study note)

## What is terraform console?

`terraform console` opens an interactive console where you can type Terraform expressions and immediately see their results.

It is useful for testing:

- Variables and local values
- Lists, maps and objects
- Functions such as `length`, `upper`, `lookup` and `cidrsubnet`
- For expressions and conditional expressions
- Values derived from your Terraform configuration and state

It does **not** create, update or destroy infrastructure.

## 1. Start the console

Run this from the directory containing your Terraform configuration:

```bash
terraform init
terraform console
```

You will see a prompt similar to:

```text
>
```

Type an expression and press Enter.

## 2. Try simple expressions

**Convert text to uppercase**

```hcl
upper("terraform")
```

Result:

```text
" TERRAFORM "
```

(The returned string is `"TERRAFORM"`.)

**Count items in a list**

```hcl
length(["dev", "test", "prod"])
```

Result:

```text
3
```

**Join strings**

```hcl
join("-", ["web", "server", "01"])
```

Result:

```text
"web-server-01"
```

## 3. Test lists, maps and objects

**List and index**

```hcl
servers = ["web-01", "web-02", "api-01"]
```

In the console, enter the expression directly (without assigning it to a variable):

```hcl
["web-01", "web-02", "api-01"][0]
```

Result:

```text
"web-01"
```

List indexes start at zero.

**Map lookup**

```hcl
lookup({
  dev  = "t3.micro"
  prod = "m6i.large"
}, "dev", "t3.small")
```

Result:

```text
"t3.micro"
```

The third argument is the fallback if the requested key is not present.

**Read an object attribute**

```hcl
{
  name = "web-server"
  port = 443
}.port
```

Result:

```text
443
```

## 4. Test for expressions

```hcl
[for name in ["web", "api"] : upper(name)]
```

Result:

```hcl
[
  "WEB",
  "API",
]
```

A for expression transforms each item in a collection and returns a new collection.

## 5. Test Terraform functions

**Calculate a subnet CIDR**

```hcl
cidrsubnet("10.0.0.0/16", 8, 1)
```

Result:

```text
"10.0.1.0/24"
```

This is useful when checking subnet calculations before using them in a resource.

## 6. Use your actual Terraform variables

Suppose your project contains:

```hcl
variable "environment" {
  type    = string
  default = "dev"
}

variable "instance_type" {
  type    = string
  default = "t3.micro"
}
```

Start the console:

```bash
terraform console
```

Then evaluate:

```hcl
var.environment
var.instance_type
"${var.environment}-web"
```

To load a particular variable file:

```bash
terraform console -var-file="dev.tfvars"
```

You can also pass an individual variable:

```bash
terraform console -var="environment=prod"
```

## 7. Exit the console

Type:

```text
exit
```

Or press `Ctrl+D`.

## Important points to remember

| Command | Purpose |
|---|---|
| `terraform console` | Opens an interactive expression evaluator |
| `terraform console -var-file="dev.tfvars"` | Opens it using values from a variable file |
| `terraform plan` | Previews infrastructure changes |
| `terraform apply` | Applies infrastructure changes |

**Exam tip:** If the question asks which command lets you experiment with Terraform expressions, the answer is `terraform console`.

## Official documentation

- [terraform console command](https://developer.hashicorp.com/terraform/cli/commands/console)
- [Terraform expressions](https://developer.hashicorp.com/terraform/language/expressions)
