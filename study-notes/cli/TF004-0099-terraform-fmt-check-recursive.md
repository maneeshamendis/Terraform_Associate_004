# TF004-0099 — Check Formatting Recursively Without Modifying Files

**Exam area:** Understand Terraform CLI and configuration style  
**Focus:** Check formatting across root and child module directories without changing files  
**Question ID:** `TF004-0099`

## Question

Which command should you run to check if all code in a Terraform configuration that references multiple modules is properly formatted without making changes?

A. `terraform fmt -write-false`  
B. `terraform fmt -list -recursive`  
C. `terraform fmt -check -recursive`  
D. `terraform fmt -check`

**Answer: C — `terraform fmt -check -recursive`.**

The command combines two important options:

- `-check`: checks formatting without rewriting the files.
- `-recursive`: also processes Terraform configuration files in subdirectories, including child module folders.

The default `terraform fmt` command only processes the current directory unless you specify `-recursive`.

## 1. Understand the project structure

Imagine a project that uses several local modules:

```text
terraform-project/
├── main.tf
├── variables.tf
├── outputs.tf
└── modules/
    ├── network/
    │   ├── main.tf
    │   └── variables.tf
    └── web/
        ├── main.tf
        └── outputs.tf
```

You want to check the formatting of the root Terraform files and the files inside both module folders.

## 2. Create a small example

Use intentionally inconsistent spacing so you can see the formatter working.

**Root main.tf**

```hcl
module "network" {
source="./modules/network"
  cidr="10.20.0.0/16"
}

module "web" {
  source="./modules/web"
}
```

**modules/network/main.tf**

```hcl
output "network_name"{
value="training-network"
}
```

**modules/web/main.tf**

```hcl
output "web_name"{
    value="training-web"
}
```

These snippets are intentionally poorly formatted. They demonstrate formatting only; the module folders would need their own valid module inputs and resource definitions before you could use this as a complete infrastructure deployment.

## 3. Check formatting without changing files

From the root `terraform-project/` directory, run:

```bash
terraform fmt -check -recursive
```

If all files are already formatted, Terraform exits with status code `0`.

If some files need formatting, Terraform lists the files that do not follow the canonical style and exits with a non-zero status. It does **not** rewrite the files.

You can also see the proposed formatting differences:

```bash
terraform fmt -check -recursive -diff
```

This is useful in code review and CI/CD pipelines because you can see what would change without modifying the working files.

## 4. Format the files when the check fails

To actually rewrite the configuration files into Terraform's canonical format, run:

```bash
terraform fmt -recursive
```

Terraform formats eligible files in the current directory and its subdirectories.

For example, the root module call becomes:

```hcl
module "network" {
  source = "./modules/network"
  cidr   = "10.20.0.0/16"
}

module "web" {
  source = "./modules/web"
}
```

Now run the check again:

```bash
terraform fmt -check -recursive
```

It should return success if all files are correctly formatted.

## 5. Why are the other options incorrect?

| Option | Why it is not the best answer |
|---|---|
| A. `terraform fmt -write-false` | Invalid syntax. The valid option is `-write=false`, but this alone does not check formatting in all subdirectories. |
| B. `terraform fmt -list -recursive` | Recursively lists files that need formatting, but it does not express the explicit check-only mode requested by the question. |
| C. `terraform fmt -check -recursive` | **Correct.** Checks formatting without rewriting and includes subdirectories. |
| D. `terraform fmt -check` | Checks without rewriting, but by default it does not recursively process child module directories. |

## 6. Add the check to a CI/CD pipeline

This is particularly useful when several engineers contribute to the same Terraform repository.

Example shell step:

```bash
terraform fmt -check -recursive
terraform validate
```

If the formatting check fails, the command returns a non-zero exit code and the pipeline can fail before the change is merged.

You can also use this in a GitHub Actions workflow:

```yaml
name: Terraform formatting

on:
  pull_request:
  push:
    branches:
      - main

jobs:
  format:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Install Terraform
        uses: hashicorp/setup-terraform@v3

      - name: Check Terraform formatting
        run: terraform fmt -check -recursive
```

This workflow checks formatting. It does not run `terraform init`, `terraform plan`, or `terraform apply`.

## 7. Easy way to remember the flags

| Flag | Meaning |
|---|---|
| `-check` | Check only; do not rewrite files |
| `-recursive` | Include subdirectories |
| `-diff` | Show formatting differences |
| `-write=false` | Do not overwrite source files |
| `-list=false` | Do not list files that need formatting |

**Exam tip:** When the question says *check*, *without making changes*, and *multiple modules/subdirectories*, choose:

```bash
terraform fmt -check -recursive
```

## Official documentation

- [terraform fmt command reference](https://developer.hashicorp.com/terraform/cli/commands/fmt)
- [Terraform configuration style guide](https://developer.hashicorp.com/terraform/language/style)
- [Format and validate Terraform configuration](https://developer.hashicorp.com/terraform/cli/code)
