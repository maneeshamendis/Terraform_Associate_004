# TF004-0074 — Which Backends Support State Locking?

**Exam area:** Implement and maintain Terraform state  
**Focus:** Backend state locking  
**Question ID:** `TF004-0074`

## Question

_______ backends support state locking.

**Answer: C — Some.**

Not every Terraform backend supports state locking. A backend is responsible for storing state and may also provide a mechanism to lock it during operations that could write to state.

When supported, Terraform automatically acquires a lock for operations that could write state. This helps prevent two users or automation jobs from modifying the same state at the same time.

## Why is state locking important?

Imagine two engineers run `terraform apply` against the same state at almost the same time.

Without locking, both operations could try to update the same state concurrently. This can cause conflicting changes or state corruption.

With locking:

1. Engineer A starts an operation and Terraform acquires the state lock.
2. Engineer B attempts an operation against the same state.
3. Terraform waits for the lock or reports that it cannot acquire it.
4. When Engineer A's operation finishes, Terraform releases the lock.
5. Engineer B can then continue.

Locking is normally automatic when the backend supports it. You do not need to add a separate lock command to every apply.

## 1. Example — AWS S3 backend with native state locking

Terraform's S3 backend supports native S3 state locking using `use_lockfile`.

```hcl
terraform {
  required_version = ">= 1.10.0"

  backend "s3" {
    bucket       = "company-terraform-state"
    key          = "production/network/terraform.tfstate"
    region       = "eu-west-1"
    encrypt      = true
    use_lockfile = true
  }
}
```

The `use_lockfile` argument enables a lock file in S3 alongside the state object.

**Version note:**
- Native S3 locking was introduced experimentally in Terraform v1.10.0.
- It became generally available in Terraform v1.11.0.
- For production use, prefer Terraform v1.11.0 or later.

The S3 bucket should have versioning enabled so you can recover earlier state object versions if necessary.

After configuring or changing the backend, initialize it:

```bash
terraform init
```

## 2. Older S3 backend configuration — DynamoDB locking

Before native S3 locking was available, a common pattern was to store state in S3 and use a DynamoDB table for locking.

```hcl
terraform {
  backend "s3" {
    bucket         = "company-terraform-state"
    key            = "production/network/terraform.tfstate"
    region         = "eu-west-1"
    encrypt        = true
    dynamodb_table = "terraform-state-lock"
  }
}
```

The DynamoDB table must have a string partition key named `LockID`.

**Important:** DynamoDB-based S3 locking is now deprecated in the Terraform S3 backend documentation. Existing setups may continue to use it for compatibility, but new deployments should plan to use native S3 locking with a supported Terraform version.

During migration, the S3 backend supports configuring both `use_lockfile` and `dynamodb_table` at the same time. Follow the current backend documentation and test the migration before removing the old mechanism.

## 3. Other backend examples

Some other backends also support locking. For example, the local backend uses operating-system APIs to lock local state, and Consul provides locking through its API.

A simplified local backend example:

```hcl
terraform {
  backend "local" {
    path = "terraform.tfstate"
  }
}
```

The local backend can lock the local state file, but local storage is not a shared remote state solution for a team.

## 4. What if the backend does not support locking?

Terraform cannot provide backend state locking if the backend does not implement it.

Always check the documentation for the backend you choose. Do not assume that every remote backend automatically supports locking.

## 5. Force-unlock — use with caution

If a Terraform operation fails and leaves a lock behind, Terraform may provide a lock ID.

The command is:

```bash
terraform force-unlock LOCK_ID
```

Only use this when you are certain the lock belongs to your failed operation and no other Terraform operation is still running. Force-unlocking an active operation can allow concurrent state modifications and cause problems.

## Remember

| Concept | What to remember |
|---|---|
| State locking | Prevents concurrent state writes |
| Automatic locking | Terraform locks and unlocks automatically when the backend supports it |
| All backends? | No — only some backends support locking |
| S3 native locking | `use_lockfile = true`, introduced in 1.10.0 and GA in 1.11.0 |
| Older S3 locking | Used DynamoDB through `dynamodb_table`; now deprecated |
| Force unlock | Use only when you have verified the lock is stale |

**Exam tip:** The answer is **Some**. Locking support depends on the backend implementation.

## Official documentation

- [State locking](https://developer.hashicorp.com/terraform/language/state/locking)
- [Backends — state storage and locking](https://developer.hashicorp.com/terraform/language/state/backends)
- [S3 backend](https://developer.hashicorp.com/terraform/language/backend/s3)
- [Local backend](https://developer.hashicorp.com/terraform/language/backend/local)
