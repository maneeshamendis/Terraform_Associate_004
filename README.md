# Terraform Associate 004 — Study Notes

Short, practical study notes for Terraform Associate (004), with explanations, working HCL examples where useful, and links to HashiCorp documentation.

## Study notes

| Question ID | Topic | Notes |
|---|---|---|
| TF004-0010 | Extract attributes from a list of objects | [Read notes](study-notes/configuration/TF004-0010-list-object-ids.md) |
| TF004-0011 | Expose child-module outputs to the root module | [Read notes](study-notes/modules/TF004-0011-child-module-outputs.md) |
| TF004-0015 | Enable Terraform TRACE logging | [Read notes](study-notes/maintain-infrastructure/TF004-0015-terraform-trace-logging.md) |
| TF004-0016 | State locking across AWS, Azure and GCP | [Read notes](study-notes/state/TF004-0016-state-locking-aws-azure-gcp.md) |
| TF004-0019 | Install a third-party provider | [Read notes](study-notes/providers/TF004-0019-install-third-party-provider.md) |
| TF004-0022 | Refactor resources with moved blocks | [Read notes](study-notes/state/TF004-0022-refactor-with-moved-blocks.md) |
| TF004-0031 | Export a child module's EC2 public IP | [Read notes](study-notes/modules/TF004-0031-export-child-module-public-ip.md) |
| TF004-0036 | Remote backend mapping to one or multiple HCP Terraform workspaces | [Read notes](study-notes/hcp-terraform/TF004-0036-remote-backend-workspace-mapping.md) |
| TF004-0037 | Declarative Infrastructure as Code | [Read notes](study-notes/iac/TF004-0037-declarative-infrastructure-as-code.md) |
| TF004-0041 | HCP Terraform workspaces | [Read notes](study-notes/hcp-terraform/TF004-0041-hcp-terraform-workspaces.md) |
| TF004-0048 | Module input variables are passed explicitly | [Read notes](study-notes/modules/TF004-0048-module-input-variables.md) |
| TF004-0050 | Object type constraints in HCL | [Read notes](study-notes/configuration/TF004-0050-object-type-constraints.md) |
| TF004-0062 | Set TRACE logging with TF_LOG | [Read notes](study-notes/maintain-infrastructure/TF004-0015-terraform-trace-logging.md) |
| TF004-0066 | Experiment with expressions using terraform console | [Read notes](study-notes/cli/TF004-0066-terraform-console.md) |
| TF004-0067 | Generate nested configuration with dynamic blocks | [Read notes](study-notes/configuration/TF004-0067-dynamic-blocks.md) |
| TF004-0069 | Re-running terraform apply with no changes | [Read notes](study-notes/cli/TF004-0069-terraform-apply-no-changes.md) |
| TF004-0070 | Refresh-only plan versus apply | [Read notes](study-notes/state/TF004-0070-refresh-only-plan-vs-apply.md) |
| TF004-0074 | Backend state locking | [Read notes](study-notes/state/TF004-0074-backend-state-locking.md) |
| TF004-0081 | Configure multiple providers correctly | [Read notes](study-notes/providers/TF004-0081-configure-multiple-providers.md) |
| TF004-0085 | Speculative plans in VCS-driven workspaces | [Read notes](study-notes/hcp-terraform/TF004-0085-vcs-speculative-plans.md) |
| TF004-0087 | Local backend state-file location | [Read notes](study-notes/state/TF004-0087-local-backend-state-file.md) |
| TF004-0088 | Terraform module source types | [Read notes](study-notes/modules/TF004-0088-module-source-types.md) |
| TF004-0094 | Keep secrets out of version control | [Read notes](study-notes/security/TF004-0094-keep-secrets-out-of-version-control.md) |
| TF004-0096 | Force resource replacement with -replace | [Read notes](study-notes/cli/TF004-0096-force-resource-replacement.md) |
| TF004-0097 | HCP Terraform UI and remote state storage | [Read notes](study-notes/hcp-terraform/TF004-0097-hcp-terraform-ui-and-remote-state.md) |
| TF004-0099 | Check formatting recursively without modifying files | [Read notes](study-notes/cli/TF004-0099-terraform-fmt-check-recursive.md) |
| TF004-0110 | Create replacement before destroy with lifecycle rules | [Read notes](study-notes/lifecycle/TF004-0110-create-before-destroy.md) |
| TF004-0111 | Validate input variables against approved values | [Read notes](study-notes/configuration/TF004-0111-input-variable-validation.md) |
| TF004-0113 | Generate dependency graphs in Graphviz DOT format | [Read notes](study-notes/cli/TF004-0113-terraform-graph-dot.md) |
| TF004-0117 | Resource preconditions and postconditions | [Read notes](study-notes/configuration/TF004-0117-resource-preconditions.md) |
| TF004-0118 | Select Git tags for modules with ref | [Read notes](study-notes/modules/TF004-0118-git-module-tag-ref.md) |
| TF004-0126 | Find the largest value in a list with max() | [Read notes](study-notes/configuration/TF004-0126-max-list-argument-expansion.md) |
| Supplemental | Hands-on lab: move resources with moved blocks | [Read lab](study-notes/state/SUPPLEMENTAL-moving-resources-with-moved-blocks.md) |
| Supplemental | Scripted CLI commands as Infrastructure as Code | [Read notes](study-notes/iac/SUPPLEMENTAL-scripted-cli-infrastructure-as-code.md) |

## About this repository

These notes are intended as concise learning references alongside the practice questions. They are not a substitute for the official documentation or hands-on practice.

Examples are illustrative. Review provider requirements, access permissions, and environment-specific values before using code in a real deployment.

## Official resources

- [Terraform documentation](https://developer.hashicorp.com/terraform/docs)
- [Terraform Associate certification](https://developer.hashicorp.com/certifications/terraform-associate)
