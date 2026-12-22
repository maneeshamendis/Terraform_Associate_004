# TF004-0094 — Do Not Store Secrets in Version Control

**Exam area:** Use Terraform securely  
**Focus:** Separating sensitive values from Terraform configuration and source control  
**Question ID:** `TF004-0094`

## Question

It is best practice to store secret data in the same version control repository as your Terraform configuration.

**Answer: False.**

Secrets such as passwords, API keys, access tokens and private keys should not be committed to a Git repository alongside Terraform code. Anyone with access to the repository may be able to read the values, and secrets can remain in Git history even after a file is deleted.

## 1. Declare a variable without hardcoding the secret

```hcl
variable "database_password" {
  description = "Password used by the database"
  type        = string
  sensitive   = true
}
```

Use the variable in a resource:

```hcl
resource "aws_db_instance" "example" {
  identifier        = "example-database"
  engine            = "postgres"
  instance_class    = "db.t3.micro"
  allocated_storage = 20

  username = "app_user"
  password = var.database_password

  skip_final_snapshot = true
}
```

This is an illustrative configuration. Review the database engine, provider requirements, and production safeguards before applying a real database resource.

## 2. Supply the value at runtime using an environment variable

On Linux or macOS:

```bash
export TF_VAR_database_password='replace-with-a-secure-value'
terraform plan
terraform apply
```

Terraform automatically maps the `TF_VAR_database_password` environment variable to the input variable `database_password`.

In a CI/CD pipeline, retrieve the secret from the pipeline's secret store and inject it as a protected environment variable for the Terraform job. Do not print it in job logs.

Unset it when finished:

```bash
unset TF_VAR_database_password
```

For Windows PowerShell:

```powershell
$env:TF_VAR_database_password = "replace-with-a-secure-value"
terraform plan
terraform apply
Remove-Item Env:TF_VAR_database_password
```

## 3. Alternative — HCP Terraform sensitive variables

For a team using HCP Terraform, create a workspace variable named:

```text
database_password
```

Set it as a Terraform variable and mark it sensitive. Store the value in the workspace or an appropriate variable set rather than in the repository.

You can also integrate a dedicated secrets manager such as HashiCorp Vault or your CI/CD platform's secret store.

## 4. What does sensitive = true actually do?

The `sensitive = true` setting redacts the value in normal Terraform CLI output and other supported displays. It does **not** make a hardcoded value safe, and it does not automatically remove the value from Terraform state.

| Approach | Keeps the secret out of the `.tf` source? | Important note |
|---|---|---|
| Hardcode the password in `.tf` | No | Do not do this |
| Set `sensitive = true` only | No | Hides normal output; does not secure the source |
| Protected `TF_VAR_*` environment variable | Yes | Protect the environment and CI/CD logs |
| HCP Terraform sensitive variable | Yes | Restrict workspace and variable-set access |
| Vault or another secrets manager | Yes | Retrieve secrets securely at runtime |

## 5. Protect state as well

Even when a secret is supplied outside the Terraform source code, the provider resource may store that value in Terraform state. Treat state files, saved plans and logs as sensitive.

For shared projects:

- Use a remote backend with access controls and encryption.
- Restrict who can read state and saved plan files.
- Do not commit local state files or saved plan files.
- Avoid exposing secret values in shell tracing or CI/CD logs.
- Rotate any secret that was accidentally committed.

A sample `.gitignore`:

```gitignore
.terraform/
*.tfstate
*.tfstate.*
*.tfplan
secret*.tfvars
```

A `.gitignore` file does not remove a secret that has already been committed. Revoke or rotate exposed credentials and follow your repository's secret-removal process.

## Remember

- Do not commit secrets to version control.
- Supply credentials through protected environment variables, HCP Terraform sensitive variables, or a secrets manager.
- `sensitive = true` controls display; it is not a secret-storage mechanism.
- Protect Terraform state and saved plan files because they can contain sensitive values.

**Exam answer: False — keep secrets out of the Terraform configuration repository.**

## Official documentation

- [Manage sensitive data in Terraform](https://developer.hashicorp.com/terraform/language/manage-sensitive-data)
- [Input variable sensitive argument](https://developer.hashicorp.com/terraform/language/values/variables#sensitive-values)
- [Environment variables](https://developer.hashicorp.com/terraform/cli/config/environment-variables)
