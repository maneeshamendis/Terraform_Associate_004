# TF004-0067 — Understand and Use Dynamic Blocks

**Exam area:** Read, generate and modify Terraform configurations  
**Focus:** Generate repeatable nested configuration blocks from a collection  
**Question ID:** `TF004-0067` (topic supplied for this study note)

## What is a dynamic block?

A `dynamic` block allows Terraform to generate multiple nested blocks inside a resource, data source, provider or provisioner configuration.

Use it when the number of nested blocks depends on input data and you do not want to write each nested block manually.

For example, a security group may need:

- One ingress rule in development
- Three ingress rules in production
- A different set of rules in another environment

Instead of hard-coding every `ingress` block, store the rules in a variable and use a dynamic block to generate them.

## 1. Without a dynamic block

You could manually write repeated ingress blocks:

```hcl
resource "aws_security_group" "web_sg" {
  name        = "web-server-sg"
  description = "Managed by Terraform"

  ingress {
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["10.0.0.0/16"]
  }

  ingress {
    from_port   = 443
    to_port     = 443
    protocol    = "tcp"
    cidr_blocks = ["192.168.1.0/24"]
  }
}
```

This works, but becomes difficult to maintain when many rules or environments are involved.

## 2. Define the rules as input data

**variables.tf**

```hcl
variable "ingress_rules" {
  description = "Inbound security group rules"
  type = list(object({
    port        = number
    protocol    = string
    cidr_blocks = list(string)
    description = string
  }))
}
```

**terraform.tfvars**

```hcl
ingress_rules = [
  {
    port        = 80
    protocol    = "tcp"
    cidr_blocks = ["10.0.0.0/16"]
    description = "Allow HTTP from internal network"
  },
  {
    port        = 443
    protocol    = "tcp"
    cidr_blocks = ["192.168.1.0/24"]
    description = "Allow HTTPS from office network"
  }
]
```

The list contains two objects. Each object describes one ingress rule.

## 3. Generate the nested blocks dynamically

**main.tf**

```hcl
resource "aws_security_group" "web_sg" {
  name        = "web-server-sg"
  description = "Managed by Terraform"

  dynamic "ingress" {
    for_each = var.ingress_rules

    content {
      from_port   = ingress.value.port
      to_port     = ingress.value.port
      protocol    = ingress.value.protocol
      cidr_blocks = ingress.value.cidr_blocks
      description = ingress.value.description
    }
  }
}
```

Terraform iterates over `var.ingress_rules` and generates one nested `ingress` block for each object.

With the two example objects, Terraform generates the equivalent of two ingress blocks.

## 4. Understand each part

| Syntax | Meaning |
|---|---|
| `dynamic "ingress"` | Names the nested block Terraform should generate |
| `for_each = var.ingress_rules` | Iterates over every item in the input collection |
| `content { ... }` | Defines the contents of each generated ingress block |
| `ingress.value` | Refers to the current object in the iteration |
| `ingress.value.port` | Reads the `port` attribute from the current object |

The iterator name defaults to the dynamic block's label. Here the label is `ingress`, so the current item is accessed through `ingress.value`.

You can choose a clearer iterator name:

```hcl
dynamic "ingress" {
  for_each = var.ingress_rules
  iterator = rule

  content {
    from_port   = rule.value.port
    to_port     = rule.value.port
    protocol    = rule.value.protocol
    cidr_blocks = rule.value.cidr_blocks
    description = rule.value.description
  }
}
```

## 5. A simpler example — multiple EBS volumes

A dynamic block is not limited to security groups. It can generate nested `ebs_block_device` blocks too.

**variables.tf**

```hcl
variable "ebs_volumes" {
  type = list(object({
    device_name = string
    volume_size = number
    volume_type = string
  }))
  default = [
    {
      device_name = "/dev/sdb"
      volume_size = 20
      volume_type = "gp3"
    },
    {
      device_name = "/dev/sdc"
      volume_size = 50
      volume_type = "gp3"
    }
  ]
}
```

**main.tf**

```hcl
resource "aws_instance" "example" {
  ami           = "ami-0123456789abcdef0"
  instance_type = "t3.micro"

  dynamic "ebs_block_device" {
    for_each = var.ebs_volumes

    content {
      device_name = ebs_block_device.value.device_name
      volume_size = ebs_block_device.value.volume_size
      volume_type = ebs_block_device.value.volume_type
    }
  }
}
```

The two objects generate two EBS block-device configuration blocks.

## 6. What if the collection is empty?

If `var.ingress_rules` is an empty list:

```hcl
ingress_rules = []
```

Terraform generates zero ingress blocks from that dynamic block.

## 7. Dynamic block vs for_each

| Feature | Dynamic block | `for_each` meta-argument |
|---|---|---|
| Used on | A nested block inside a resource or other supported block | A resource or module block |
| Creates | Repeated nested configuration blocks | Multiple resource or module instances |
| Example | Multiple `ingress` blocks inside one security group | Multiple security group resources |
| Addressable separately in state? | No — nested blocks are part of their parent resource | Yes — each resource/module instance has its own address |

Example resource-level `for_each`:

```hcl
resource "aws_s3_bucket" "example" {
  for_each = toset(["dev", "test", "prod"])

  bucket = "my-company-${each.key}-bucket"
}
```

This creates three separate bucket resource instances. A dynamic block instead creates repeated nested blocks within one parent resource.

## Important points to remember

- Dynamic blocks generate nested blocks, not separate Terraform resources.
- `for_each` supplies the collection to iterate over.
- `content` defines each generated nested block.
- The default iterator is the dynamic block label; an explicit `iterator` can make the code easier to read.
- Dynamic blocks can make complex configurations harder to understand. Use ordinary nested blocks when the structure is small and fixed.

**Exam tip:** If asked which block constructs a collection of nested configuration blocks, the answer is a **dynamic block**.

## Official documentation

- [Dynamic blocks](https://developer.hashicorp.com/terraform/language/expressions/dynamic-blocks)
- [The for_each meta-argument](https://developer.hashicorp.com/terraform/language/meta-arguments/for_each)
