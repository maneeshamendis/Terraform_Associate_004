# TF004-0110 — Scripted CLI Commands as Infrastructure as Code

**Exam area:** Understand Infrastructure as Code (IaC)  
**Focus:** Provisioning cloud resources through repeatable code  
**Question ID:** `TF004-0110`

## Question

Which of the following methods, used to provision resources into a public cloud, demonstrates the concept of infrastructure as code?

A. `curl` commands manually run from a terminal  
B. A sequence of REST requests you pass to a public cloud API endpoint  
C. A script that contains a series of public cloud CLI commands  
D. A series of commands you enter into a public cloud console

**Answer: C — A script that contains a series of public cloud CLI commands.**

A script stores the provisioning steps as code. It can be version-controlled, reviewed, reused and executed consistently, rather than relying on someone manually entering each command.

## 1. Understand the difference

| Option | Why it is / is not the best answer |
|---|---|
| A. Manually run `curl` commands | One-off manual API calls are not a repeatable infrastructure code workflow. A reviewed script that sends API calls could be automation, but that is not what this option describes. |
| B. A sequence of REST requests | REST APIs are how tools communicate with cloud platforms. A sequence of requests alone does not necessarily provide a maintained, repeatable code-based workflow. If those requests are encoded in a script or program, they can be part of IaC automation. |
| C. Script containing cloud CLI commands | **Correct.** The provisioning commands are stored in a reusable code file that can be reviewed and executed again. |
| D. Commands entered in a cloud console | Manual, interactive provisioning. It is not a code-based repeatable workflow. |

## 2. Hands-on example — Create an AWS SQS queue using a script

This example uses the AWS CLI to create a small SQS queue. It demonstrates how a series of cloud CLI commands can be stored in a script and executed as a repeatable procedure.

### Prerequisites

- AWS CLI installed.
- AWS credentials configured, for example using an IAM role or an AWS profile.
- Permissions to create, tag, describe and delete SQS queues.
- A selected AWS region.

Check that your CLI is authenticated:

```bash
aws sts get-caller-identity
```

### Step 1: Create a script

Create a file named `create-sqs-queue.sh`:

```bash
#!/usr/bin/env bash
set -euo pipefail

# Choose the AWS region for this demonstration.
AWS_REGION="eu-west-1"

# Create a unique queue name for this run.
QUEUE_NAME="iac-demo-$(date +%s)"

echo "Creating SQS queue: ${QUEUE_NAME}"

# Create the queue and capture its URL.
QUEUE_URL=$(
  aws sqs create-queue \
    --queue-name "${QUEUE_NAME}" \
    --tags Project=Terraform-Associate,ManagedBy=CliScript \
    --region "${AWS_REGION}" \
    --query 'QueueUrl' \
    --output text
)

echo "Queue created successfully."
echo "Queue URL: ${QUEUE_URL}"

# Read the queue attributes to verify that it exists.
aws sqs get-queue-attributes \
  --queue-url "${QUEUE_URL}" \
  --attribute-names QueueArn ApproximateNumberOfMessages \
  --region "${AWS_REGION}"

# Save the URL so the cleanup script can remove this exact queue.
printf '%s\n' "${QUEUE_URL}" > queue-url.txt

echo "Queue URL saved to queue-url.txt"
```

### Step 2: Make it executable

```bash
chmod +x create-sqs-queue.sh
```

### Step 3: Run the script

```bash
./create-sqs-queue.sh
```

The script performs several operations in sequence:

1. Sets the AWS region.
2. Generates a unique queue name.
3. Calls the AWS CLI to create and tag the queue.
4. Reads back the queue attributes to verify the result.
5. Saves the queue URL for cleanup.

The AWS CLI's `create-queue` operation returns a queue URL, which the script captures and uses in the following command. See the AWS CLI references linked below.

### Step 4: Clean up the demonstration resource

Create `delete-sqs-queue.sh`:

```bash
#!/usr/bin/env bash
set -euo pipefail

AWS_REGION="eu-west-1"

if [[ ! -f queue-url.txt ]]; then
  echo "queue-url.txt was not found. Nothing to delete."
  exit 1
fi

QUEUE_URL="$(cat queue-url.txt)"

if [[ -z "${QUEUE_URL}" ]]; then
  echo "The saved queue URL is empty."
  exit 1
fi

echo "Deleting queue: ${QUEUE_URL}"

aws sqs delete-queue \
  --queue-url "${QUEUE_URL}" \
  --region "${AWS_REGION}"

rm -f queue-url.txt

echo "Delete request submitted."
```

Run:

```bash
chmod +x delete-sqs-queue.sh
./delete-sqs-queue.sh
```

**Note:** AWS SQS queue deletion can take time to complete. AWS requires you to wait at least 60 seconds before recreating a queue with the same name. Review AWS pricing and remove demonstration resources when finished.

## 3. How is this different from Terraform?

The shell script above is a form of scripted infrastructure automation. It gives you a repeatable set of imperative steps: create a queue, inspect it, and save its URL.

Terraform uses a declarative approach. Instead of scripting each API operation, you describe the desired resource in HCL and let Terraform and its provider determine the necessary API operations.

### Equivalent Terraform example

Create `main.tf`:

```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

provider "aws" {
  region = "eu-west-1"
}

resource "aws_sqs_queue" "demo" {
  name = "terraform-associate-iac-demo"

  tags = {
    Project   = "Terraform-Associate"
    ManagedBy = "Terraform"
  }
}

output "queue_url" {
  value = aws_sqs_queue.demo.url
}
```

Run the Terraform workflow:

```bash
terraform init
terraform fmt
terraform validate
terraform plan
terraform apply
```

Terraform compares the desired configuration with the current state and remote infrastructure, then proposes and applies the required changes.

When you have finished the demonstration, remove the queue managed by this Terraform project:

```bash
terraform destroy
```

Review the destruction plan and approve it only if this is the disposable demo resource.

## 4. Compare scripted CLI automation and Terraform

| Area | Scripted cloud CLI | Terraform |
|---|---|---|
| Style | Usually imperative: commands describe steps to run | Declarative: configuration describes desired state |
| Example | `aws sqs create-queue ...` | `resource "aws_sqs_queue" "demo" { ... }` |
| State tracking | You must implement tracking or query the cloud yourself | Terraform maintains state |
| Change detection | Your script must decide what to create, update or delete | Terraform compares configuration, state and remote objects |
| Reuse | Scripts can be parameterised and version-controlled | Modules and variables support reuse |
| Dependencies | Often handled by script order and logic | Terraform builds a dependency graph |
| Review | Script review and execution logs | `terraform plan` previews proposed changes |

Both approaches can use code to automate infrastructure operations. Terraform adds declarative configuration, dependency management, state tracking and a plan/apply workflow.

## 5. Exam points to remember

- IaC means defining or managing infrastructure through code rather than relying on manual console operations.
- A script containing cloud CLI commands is a clear example of code-based infrastructure provisioning.
- A manually entered console command is not a repeatable IaC workflow.
- Terraform is an IaC tool, but not all IaC tools need to be declarative. Scripts can automate provisioning imperatively.
- For Terraform, the configuration is the desired state; Terraform determines which provider API actions are needed.

**Exam answer: C — A script that contains a series of public cloud CLI commands.**

## Official documentation

- [What is Terraform?](https://developer.hashicorp.com/terraform/intro)
- [AWS CLI — create-queue](https://docs.aws.amazon.com/cli/latest/reference/sqs/create-queue.html)
- [AWS CLI — get-queue-attributes](https://docs.aws.amazon.com/cli/latest/reference/sqs/get-queue-attributes.html)
- [AWS CLI — delete-queue](https://docs.aws.amazon.com/cli/latest/reference/sqs/delete-queue.html)
- [AWS CLI SQS code examples](https://docs.aws.amazon.com/cli/latest/userguide/cli_sqs_code_examples.html)
