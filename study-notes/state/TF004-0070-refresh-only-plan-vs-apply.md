# TF004-0070 — Refresh-Only Plan Does Not Persist State Changes

**Exam area:** Implement and maintain Terraform state  
**Focus:** Difference between refresh-only plan and refresh-only apply  
**Question ID:** `TF004-0070`

## Question

The `-refresh-only` parameter will update your state file when used with `terraform plan`.

**Answer: False.**

`terraform plan -refresh-only` checks for changes made outside Terraform and displays what Terraform would update in its state. It does not persist those state changes.

To save the refreshed information to the state file, use `terraform apply -refresh-only` and approve the operation.

## Understand with an example

Imagine Terraform manages an EC2 instance:

```hcl
resource "aws_instance" "web" {
  ami           = "ami-0123456789abcdef0"
  instance_type = "t3.micro"

  tags = {
    Name = "web-server"
  }
}
```

Terraform has recorded the instance details in its state file.

Now an administrator changes a tag directly in the AWS console, outside Terraform.

The real AWS resource and Terraform's last recorded state may no longer match. This is called **drift**.

### Step 1 — Preview the drift

Run:

```bash
terraform plan -refresh-only
```

Terraform reads the real resource and shows the state changes it has detected.

At this stage, you are reviewing a proposed state update. The command does not save that update to the state file.

### Step 2 — Persist the refreshed state

If the detected changes are expected and you want Terraform's state to reflect the real infrastructure, run:

```bash
terraform apply -refresh-only
```

Review the proposed state update and approve it.

Terraform updates the state to reflect the current remote objects. Refresh-only mode does not attempt to change those remote objects to match the configuration.

### Step 3 — Check the normal plan

After the refresh-only apply, run:

```bash
terraform plan
```

Terraform now compares the configuration with the refreshed state and real infrastructure. If the configuration still differs from reality, a normal plan may propose changes to bring the infrastructure back to the declared configuration.

## Plan vs apply — easy comparison

| Command | What it does | Writes refreshed state? |
|---|---|---|
| `terraform plan -refresh-only` | Previews detected changes to state | No |
| `terraform apply -refresh-only` | Reviews and applies the state refresh | Yes, after approval |
| `terraform plan` | Previews normal infrastructure changes | No |
| `terraform apply` | Applies normal infrastructure changes and updates state | Yes |

## Which Terraform version supports this?

The `-refresh-only` planning mode was introduced in **Terraform v0.15.4**.

For Terraform v0.15.4 and later:

```bash
terraform plan -refresh-only
terraform apply -refresh-only
```

## What about older Terraform versions?

Before v0.15.4, the refresh-only option was not available.

The older command was:

```bash
terraform refresh
```

This command directly refreshes and writes the state without first presenting a reviewable refresh-only plan. It is now deprecated because automatically writing refreshed state can be risky, particularly if provider credentials or access are misconfigured.

Prefer the modern two-step workflow:

```bash
terraform plan -refresh-only
terraform apply -refresh-only
```

Do not use the legacy `terraform refresh` command as your normal workflow when you can use the safer review-and-approve approach.

## Important exam points

- `plan` previews; it does not persist the proposed state update.
- `apply` performs the approved operation and persists the state update.
- Refresh-only mode updates Terraform's view of remote objects; it does not modify those remote objects.
- The `-refresh-only` option requires Terraform v0.15.4 or later.
- The old `terraform refresh` command is deprecated.

**Exam answer: False — `terraform plan -refresh-only` previews the state update; `terraform apply -refresh-only` persists it.**

## Official documentation

- [terraform plan](https://developer.hashicorp.com/terraform/cli/commands/plan)
- [terraform apply](https://developer.hashicorp.com/terraform/cli/commands/apply)
- [terraform refresh — deprecated](https://developer.hashicorp.com/terraform/cli/commands/refresh)
- [Manage resource drift](https://developer.hashicorp.com/terraform/tutorials/state/resource-drift)
