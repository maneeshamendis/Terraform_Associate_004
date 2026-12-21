# TF004-0087 — Where the Local Backend Stores State

**Exam area:** Implement and maintain Terraform state  
**Focus:** Local backend state-file location  
**Question ID:** `TF004-0087`

## Question

Where does the Terraform local backend store its state?

**Answer: C — In the `terraform.tfstate` file.**

By default, Terraform uses the local backend when you do not configure another backend. It stores the default workspace state in a file named:

```text
terraform.tfstate
```

The file is stored in the root module's working directory.

## 1. Example — default local backend

You do not need to add a backend block to use the local backend.

Example project:

```text
terraform-project/
├── main.tf
├── variables.tf
├── outputs.tf
└── terraform.tfstate
```

After you run:

```bash
terraform init
terraform apply
```

Terraform creates or updates `terraform.tfstate` in the working directory.

## 2. Explicitly configure a local backend

You can also specify the local backend and its state-file path:

```hcl
terraform {
  backend "local" {
    path = "state/production.tfstate"
  }
}
```

After changing backend configuration, initialize the working directory:

```bash
terraform init
```

Terraform stores the state at the configured path, relative to the root module's working directory.

## 3. What about workspaces?

The default workspace uses `terraform.tfstate`.

For additional CLI workspaces, the local backend normally stores state under:

```text
terraform.tfstate.d/
```

For example:

```text
terraform.tfstate
terraform.tfstate.d/
├── dev/
│   └── terraform.tfstate
└── prod/
    └── terraform.tfstate
```

The exact layout can depend on the configured local backend paths.

## 4. Inspect the state

Useful commands:

```bash
# List resources tracked in state
terraform state list

# Inspect a specific resource
terraform state show aws_instance.web

# Display the current state snapshot
terraform show
```

Avoid editing `terraform.tfstate` manually. Use Terraform state commands for supported state operations.

## 5. Is local state suitable for a team?

Local state is useful for learning and small individual projects. It is usually not the best choice for collaborative environments because:

- The state file exists on one machine unless you share it separately.
- Team members can end up with different state copies.
- Losing the file can make resource management difficult.
- It does not provide the shared access and operational controls of a remote backend.

For team environments, consider HCP Terraform or a suitable remote backend with secure access controls and state locking.

## Remember

| Question | Answer |
|---|---|
| Default backend? | Local |
| Default state filename? | `terraform.tfstate` |
| Default location? | Root module's working directory |
| Can you change the path? | Yes, using the local backend's `path` argument |
| Should you manually edit the file? | No |

**Exam answer: C — the `terraform.tfstate` file.**

## Official documentation

- [Local backend](https://developer.hashicorp.com/terraform/language/backend/local)
- [Terraform state](https://developer.hashicorp.com/terraform/language/state)
- [terraform state command](https://developer.hashicorp.com/terraform/cli/commands/state)
