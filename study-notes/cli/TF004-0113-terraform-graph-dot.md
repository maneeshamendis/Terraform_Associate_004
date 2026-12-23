# TF004-0113 — Generate Terraform Dependency Graphs in Graphviz DOT

**Exam area:** Understand Terraform CLI  
**Focus:** Inspect and visualise resource dependencies  
**Question ID:** `TF004-0113`

## Question

Which Terraform CLI command emits dependency graph data in Graphviz DOT format?

A. `terraform refresh`  
B. `terraform graph`  
C. `terraform output`  
D. `terraform show`

**Answer: B — `terraform graph`.**

The `terraform graph` command generates a dependency graph in DOT format. DOT is a text-based graph description language that Graphviz and other compatible tools can turn into a visual diagram.

## 1. The basic command

Run this from your Terraform project directory:

```bash
terraform graph
```

Terraform prints DOT-formatted text to the terminal. The output typically starts with:

```dot
digraph {
  // nodes and dependency edges
}
```

The actual output contains Terraform's graph nodes and edges. It may include resources, data sources, provider nodes and other internal graph details.

**Important:** `terraform graph` generates the DOT description. It does not itself create a PNG or SVG image. Use Graphviz to render the output.

## 2. Hands-on example you can copy and run

This exercise uses the Random and Local providers. It does not need an AWS account or cloud infrastructure.

### Step 1 — Create a project

```bash
mkdir terraform-graph-demo
cd terraform-graph-demo
mkdir output
```

Create `main.tf`:

```hcl
terraform {
  required_providers {
    random = {
      source  = "hashicorp/random"
      version = "~> 3.6"
    }

    local = {
      source  = "hashicorp/local"
      version = "~> 2.5"
    }
  }
}

resource "random_pet" "name" {
  length = 2
}

resource "local_file" "generated_name" {
  filename = "${path.module}/output/generated-name.txt"
  content  = random_pet.name.id
}

output "generated_name" {
  value = random_pet.name.id
}
```

### Step 2 — Initialize Terraform

```bash
terraform init
terraform validate
```

### Step 3 — Generate the dependency graph

```bash
terraform graph
```

Terraform outputs DOT text. The important dependency in this example is:

```text
random_pet.name
       |
       v
local_file.generated_name
```

The local file resource references `random_pet.name.id`, so Terraform knows that the random value must be available before it can create the file. Terraform infers this dependency automatically from the reference.

### Step 4 — Save the DOT output to a file

```bash
terraform graph > dependency-graph.dot
```

You now have a file named:

```text
dependency-graph.dot
```

This file contains the graph description, not an image.

## 3. Render the graph as an image with Graphviz

Install Graphviz separately if the `dot` command is not available.

macOS with Homebrew:

```bash
brew install graphviz
```

Ubuntu or Debian:

```bash
sudo apt-get update
sudo apt-get install graphviz
```

Check that Graphviz is installed:

```bash
dot -V
```

Render the DOT file as SVG:

```bash
dot -Tsvg dependency-graph.dot -o dependency-graph.svg
```

Or create a PNG:

```bash
dot -Tpng dependency-graph.dot -o dependency-graph.png
```

You can open the resulting `dependency-graph.svg` or `dependency-graph.png` in an image viewer or browser.

You can also generate and render it in one pipeline:

```bash
terraform graph | dot -Tsvg -o dependency-graph.svg
```

## 4. Useful terraform graph options

Terraform can generate different graph views.

| Command | Purpose |
|---|---|
| `terraform graph` | Generate the default simplified resource dependency graph |
| `terraform graph -type=plan` | Generate a more detailed plan-operation graph |
| `terraform graph -type=apply` | Generate an apply-operation graph |
| `terraform graph -type=plan-destroy` | Generate a destroy-plan graph |
| `terraform graph -type=plan-refresh-only` | Generate a refresh-only plan graph |
| `terraform graph -draw-cycles -type=plan` | Highlight dependency cycles in a detailed plan graph |

The detailed graph types expose more of Terraform's internal operation graph. For ordinary dependency understanding, the default graph is often easier to read.

## 5. Generate a graph from a saved plan

You can also visualise a specific saved Terraform plan.

First, create a saved plan:

```bash
terraform plan -out=tfplan
```

Then generate a graph from that plan and render it:

```bash
terraform graph -plan=tfplan | dot -Tsvg -o planned-changes.svg
```

The `-plan` option generates a graph for applying the specified plan and implies the apply graph type.

Saved plan files can contain sensitive values. Keep `tfplan` out of public repositories and treat it as sensitive.

## 6. Why are the other options incorrect?

| Command | What it does |
|---|---|
| `terraform refresh` | Legacy command that refreshes state from remote objects; it does not generate a dependency graph. |
| `terraform graph` | **Correct.** Emits a dependency graph in Graphviz DOT format. |
| `terraform output` | Displays root module output values. |
| `terraform show` | Displays a human-readable representation of a state or plan file, or JSON with `-json`; it does not emit the dependency graph in DOT format. |

## 7. When is this useful?

Dependency graphs are useful when:

- Understanding which resources depend on other resources.
- Troubleshooting dependency-cycle errors.
- Reviewing complex configurations with many modules and resources.
- Learning why Terraform creates or updates resources in a particular order.
- Visualising the operation graph for a saved plan.

A graph helps explain dependency order, but it is not a replacement for reviewing `terraform plan` before applying changes.

## Remember for the exam

The question asks which Terraform command emits dependency graph data in Graphviz DOT format.

```bash
terraform graph
```

To render the output as an SVG:

```bash
terraform graph | dot -Tsvg -o dependency-graph.svg
```

**Exam answer: B — `terraform graph`.**

## Official documentation

- [terraform graph command reference](https://developer.hashicorp.com/terraform/cli/commands/graph)
- [Terraform CLI inspect commands](https://developer.hashicorp.com/terraform/cli/inspect)
- [Graphviz documentation](https://graphviz.org/documentation/)
