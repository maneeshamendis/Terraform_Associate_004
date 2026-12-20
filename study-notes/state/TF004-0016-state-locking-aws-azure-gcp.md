# TF004-0016 — Terraform State Locking Across AWS, Azure and GCP

**Exam area:** Terraform state management  
**Focus:** Remote state, collaboration and state locking  
**Question ID:** `TF004-0016`

## Short summary

**State locking prevents two Terraform operations from writing to the same state at the same time.**

When a backend supports locking, Terraform automatically attempts to acquire a lock before an operation that could write state. If another operation already holds the lock, Terraform cannot continue until the lock is released or the operation times out.

This helps prevent concurrent state modifications, conflicting updates and state corruption.

> State locking protects a particular state file. It does not lock every resource in your cloud account.

## How the three cloud backends handle locking

| Cloud | Remote backend | Locking mechanism |
|---|---|---|
| AWS | Amazon S3 | Native S3 lockfile, enabled with `use_lockfile = true` |
| Microsoft Azure | Azure Blob Storage | Blob locking through Azure Storage capabilities |
| Google Cloud | Google Cloud Storage | GCS backend's built-in state locking |

The examples below are alternative backend configurations. Use the one for the cloud storage location where you keep the Terraform state. A Terraform configuration can have only one backend configuration.

---

## 1. AWS — S3 native state locking

The S3 backend supports native state locking using an S3 lockfile. Set `use_lockfile = true` to enable it.

### backend.tf

```hcl
terraform {
  backend "s3" {
    bucket       = "company-terraform-state"
    key          = "networking/prod/terraform.tfstate"
    region       = "eu-west-1"
    use_lockfile = true
  }
}
```

### What happens?

Terraform stores the state at the configured S3 object key and uses a companion lock object with the `.tflock` suffix while a state-writing operation is in progress.

For this example, the lock object is:

```text
networking/prod/terraform.tfstate.tflock
```

Terraform creates and removes this lock object as it acquires and releases the lock.

### Prerequisites and permissions

- The S3 bucket must already exist.
- Enable S3 bucket versioning to help recover previous state versions.
- The Terraform identity needs permission to list and read/write the state object.
- With `use_lockfile = true`, it also needs `s3:GetObject`, `s3:PutObject`, and `s3:DeleteObject` on the lock object.

**Important:** DynamoDB-based S3 state locking is deprecated in current Terraform documentation. Prefer S3 native locking for new configurations. Terraform 1.11 made S3 native locking generally available; use a current Terraform release and check compatibility before migrating existing state workflows.

---

## 2. Azure — Azure Blob Storage state locking

The `azurerm` backend stores the Terraform state as a blob in an Azure Storage container. Azure Blob Storage automatically locks the state blob before Terraform performs an operation that writes state.

### backend.tf

```hcl
terraform {
  backend "azurerm" {
    resource_group_name  = "rg-terraform-state"
    storage_account_name = "companytfstate"
    container_name       = "tfstate"
    key                  = "networking/prod.terraform.tfstate"
  }
}
```

### What happens?

Azure Storage uses its blob locking capabilities to protect the state blob while Terraform is updating it. Another Terraform operation attempting to write to the same state cannot take the lock until the existing lock is released.

You do not add a separate Terraform argument such as `use_lockfile` to enable locking in this backend.

### Prerequisites

- The resource group and Storage Account must exist.
- The blob container must exist before the backend is initialized.
- Configure authentication to the Azure Storage data plane. Microsoft Entra ID authentication is recommended for suitable environments.
- Grant the Terraform identity the required blob data permissions, such as the appropriate Storage Blob Data role.

For production, protect the storage account with appropriate network restrictions, access control and recovery settings.

---

## 3. GCP — Google Cloud Storage state locking

The GCS backend stores Terraform state as an object in a pre-existing Google Cloud Storage bucket. The GCS backend supports state locking automatically.

### backend.tf

```hcl
terraform {
  backend "gcs" {
    bucket = "company-terraform-state"
    prefix = "networking/prod"
  }
}
```

### What happens?

The GCS backend coordinates state-writing operations using Google Cloud Storage's object-generation and precondition capabilities. Terraform handles the locking process through the backend; you do not need to add a separate locking argument to the configuration.

### Prerequisites

- The GCS bucket must already exist.
- Configure authentication, commonly through Google Application Default Credentials or an appropriate service account identity.
- Grant the Terraform identity the required permissions to read and write state objects and perform the locking operations.
- Enable Object Versioning on the bucket to help recover from accidental deletion or unwanted state changes.

---

## Initializing the backend

After creating the backend configuration and ensuring the remote storage exists, initialize the working directory:

```bash
terraform init
```

For a new backend, Terraform configures the remote state location. When migrating an existing state to a different backend, review Terraform's migration prompt and follow the documented state migration procedure. Do not delete the existing state file as a migration method.

## Waiting for a state lock

Terraform normally reports an error if it cannot acquire a lock immediately. You can ask Terraform to wait for a lock for a specified duration:

```bash
terraform plan -lock-timeout=5m
terraform apply -lock-timeout=5m
```

This waits for up to five minutes for the lock to become available. It does not disable locking.

## What if a state lock gets stuck?

Terraform normally releases the lock when the operation completes. If an operation fails unexpectedly and leaves a lock behind, first confirm that no Terraform process or pipeline is still using the state.

Only when you have confirmed that the lock belongs to your failed operation should you consider:

```bash
terraform force-unlock LOCK_ID
```

Use the exact lock ID reported by Terraform. Force-unlocking someone else's active operation can allow concurrent writes and corrupt state.

Avoid using:

```bash
terraform apply -lock=false
```

Disabling locking removes an important protection against simultaneous state modifications.

## Exam takeaways

- The feature that prevents concurrent state writes is **state locking**.
- Locking is handled by the backend, not by the cloud provider resource configuration.
- Terraform automatically locks state for operations that could write to it when the backend supports locking.
- AWS S3 native locking is enabled with `use_lockfile = true`.
- Azure Blob Storage and GCS backends support locking without an extra locking argument.
- Not every Terraform backend supports state locking.
- Do not confuse `.terraform.lock.hcl` (provider dependency selections) with a backend state lock.
- Use `terraform force-unlock` only as a carefully controlled recovery action.

## Official documentation

- [Terraform state locking](https://developer.hashicorp.com/terraform/language/state/locking)
- [AWS S3 backend](https://developer.hashicorp.com/terraform/language/backend/s3)
- [AzureRM backend](https://developer.hashicorp.com/terraform/language/backend/azurerm)
- [Google Cloud Storage backend](https://developer.hashicorp.com/terraform/language/backend/gcs)
- [Microsoft Learn — Store Terraform state in Azure Storage](https://learn.microsoft.com/en-us/azure/developer/terraform/store-state-in-azure-storage)
- [AWS — S3 backend locking best practices](https://docs.aws.amazon.com/prescriptive-guidance/latest/terraform-aws-provider-best-practices/backend.html)
