# TF004-0031 — Export a Child Module's EC2 Public IP

**Exam area:** Terraform modules  
**Focus:** Child-module outputs  
**Question ID:** `TF004-0031`

## Short explanation

A parent module cannot directly reference a resource declared inside a child module. The child module must expose the required resource attribute with an `output` block.

The parent module then reads that value using:

```hcl
module.<module_call_name>.<output_name>
```

The correct approach for exposing an EC2 instance's public IP is to create an output in the child module.

## Example directory layout

```text
.
├── main.tf
├── outputs.tf
└── modules
    └── web
        ├── main.tf
        └── outputs.tf
```

### Child module — modules/web/main.tf

```hcl
resource "aws_instance" "example" {
  ami                         = "ami-0123456789abcdef0"
  instance_type               = "t3.micro"
  associate_public_ip_address = true

  tags = {
    Name = "web-example"
  }
}
```

### Child module — modules/web/outputs.tf

Expose the resource attribute:

```hcl
output "public_ip" {
  description = "Public IPv4 address of the web instance"
  value       = aws_instance.example.public_ip
}
```

### Root module — main.tf

Call the child module:

```hcl
module "web_server" {
  source = "./modules/web"
}
```

### Root module — outputs.tf

Read and display the value returned by the child module:

```hcl
output "web_server_public_ip" {
  description = "Public IP returned by the web module"
  value       = module.web_server.public_ip
}
```

After a successful apply, Terraform displays the root output, for example:

```text
web_server_public_ip = "203.0.113.10"
```

The IP shown above is illustrative; Terraform returns the address assigned by AWS.

## Why can't the parent reference the resource directly?

This is not valid from the root module:

```hcl
# Not valid from outside the child module:
value = aws_instance.example.public_ip
```

The resource address is scoped to the child module. The root module can access only values that the child module exposes through outputs.

## Important note

An EC2 instance must actually receive a public IP for `aws_instance.example.public_ip` to contain one. In this example, `associate_public_ip_address = true` requests a public address, but subnet settings and account/network configuration also affect connectivity.

## Related study note

For the general pattern of exposing child-module values, see [TF004-0011 — Child Module Outputs](TF004-0011-child-module-outputs.md).

## Official documentation

- [Output values](https://developer.hashicorp.com/terraform/language/values/outputs)
- [Module composition](https://developer.hashicorp.com/terraform/language/modules/develop/composition)
- [AWS instance resource](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/instance)
