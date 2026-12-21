# TF004-0085 — Speculative Plans in VCS-Driven Workspaces

**Exam area:** HCP Terraform  
**Focus:** Speculative plans and VCS-triggered runs  
**Question ID:** `TF004-0085`

## Question

In a Terraform Cloud workspace linked to a version control repository, speculative plan runs start automatically when you merge or commit changes to version control.

**Answer: B — False.**

The important distinction is between a proposed change (such as a pull request) and a merged change.

## 1. When does a speculative plan run?

In a VCS-connected HCP Terraform workspace, opening a pull request or updating an existing pull request can automatically trigger a speculative plan, depending on the workspace's VCS settings and integration.

A speculative plan:

- Shows what Terraform would change if the proposed code were applied.
- Does not apply infrastructure changes.
- Can be reported back as a status/check on the pull request.
- Helps reviewers understand the infrastructure impact before merging.

## 2. What happens when code is merged?

When changes are merged into the branch that the HCP Terraform workspace tracks, HCP Terraform can start a normal workspace run.

That run performs a plan and, depending on workspace settings and approval requirements, may proceed to apply.

A merge-triggered run is not the same thing as a speculative plan.

## 3. Typical workflow example

Imagine your workspace tracks the `main` branch.

```text
Developer creates feature branch
          |
          v
Developer opens pull request
          |
          v
HCP Terraform runs speculative plan
          |
          v
Review plan and approve pull request
          |
          v
Merge pull request into main
          |
          v
HCP Terraform starts normal workspace run
          |
          v
Plan -> approval/auto-apply -> Apply
```

## 4. Compare the run types

| Behaviour | Speculative plan | Normal workspace run |
|---|---|---|
| Typical trigger | Pull request opened or updated | Change to tracked branch, manual/API/CLI trigger |
| Purpose | Preview proposed changes | Execute the workspace workflow |
| Can apply infrastructure? | No | Yes, subject to settings and approvals |
| Used for review before merge? | Yes | Usually after changes are accepted or for other run triggers |

## 5. What should you remember for the exam?

- A speculative plan is a preview, not an apply.
- Pull requests are commonly used to trigger speculative plans.
- Merging to the tracked branch triggers a normal run according to workspace settings.
- VCS integration behaviour can be configured, so do not assume every commit to every branch triggers the same workflow.

**Exam answer: False.** The statement incorrectly describes speculative plans as being triggered by merging or committing changes. The common speculative-plan trigger is a proposed pull request change.

## Official documentation

- [Trigger HCP Terraform runs from VCS changes](https://developer.hashicorp.com/terraform/cloud-docs/vcs)
- [Speculative plans](https://developer.hashicorp.com/terraform/cloud-docs/run/remote-operations#speculative-plans)
- [VCS-driven workflow](https://developer.hashicorp.com/terraform/cloud-docs/run/ui)
