# TF004-0019 — Install a Third-Party Terraform Provider

**Exam area:** Terraform fundamentals and configuration  
**Focus:** Providers, provider source addresses and initialization  
**Question ID:** `TF004-0019`

## Short explanation

Terraform providers are plugins that let Terraform communicate with cloud platforms and other services. A provider does not have to be published by HashiCorp: third-party publishers can distribute providers through the Terraform Registry or other supported installation sources.

Declare the provider in `required_providers`, including its source address and version constraint. Then run `terraform init`. Terraform resolves and installs the provider and records the selected version and checksums in `.terraform.lock.hcl`.

## Example: install the community Docker provider

Create a directory and add this configuration.

### main.tf

```hcl
terraform {
  required_providers {
    docker = {
      source  = "kreuzwerker/docker"
      version = "~> 3.0"
    }
  }
}

provider "docker" {
  host = "unix:///var/run/docker.sock"
}

resource "docker_image" "nginx" {
  name         = "nginx:latest"
  keep_locally = true
}
```

The provider source address `kreuzwerker/docker` identifies a third-party provider in the Terraform Registry. The local name used in this configuration is `docker`.

Run:

```bash
terraform init
terraform providers
terraform validate
```

During `terraform init`, Terraform downloads the provider version that satisfies the version constraint, installs it into the working directory's provider cache, and updates `.terraform.lock.hcl`.

## Upgrade the provider

To select a newer provider version that still satisfies the configured version constraint:

```bash
terraform init -upgrade
```

Review and commit the updated `.terraform.lock.hcl` so team members and CI use consistent provider selections.

## What if the provider is not in the public Registry?

Terraform supports alternate provider installation methods, including filesystem mirrors and network mirrors. These are configured in the Terraform CLI configuration file (commonly `~/.terraformrc` on Linux/macOS or `%APPDATA%/terraform.rc` on Windows), not by inventing a provider block argument.

For example, a filesystem mirror can be configured in the CLI configuration:

```hcl
provider_installation {
  filesystem_mirror {
    path    = "/opt/terraform/provider-mirror"
    include = ["example.com/acme/*"]
  }

  direct {
    exclude = ["example.com/acme/*"]
  }
}
```

The provider must be available in the mirror using Terraform's expected directory structure. The `terraform providers mirror` command can populate a mirror for providers required by the current configuration.

## Exam takeaways

- `terraform init` installs the providers declared by the configuration.
- Third-party providers are supported.
- Declare the provider's source address and version in `required_providers`.
- `terraform init -upgrade` updates provider selections within the configured constraints.
- `.terraform.lock.hcl` records provider selections; it is not the same as the state file.

## Official documentation

- [Provider requirements](https://developer.hashicorp.com/terraform/language/providers/requirements)
- [Manage Terraform plugins](https://developer.hashicorp.com/terraform/cli/plugins)
- [terraform init](https://developer.hashicorp.com/terraform/cli/commands/init)
- [Provider mirror command](https://developer.hashicorp.com/terraform/cli/commands/providers/mirror)
