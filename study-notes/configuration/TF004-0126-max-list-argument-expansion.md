# TF004-0126 — Find the largest value in a list with max()

## Correct expression

Given:

```hcl
numcpus = [18, 3, 7, 11, 2]
```

Use:

```hcl
max(numcpus...)
```

**Result:** `18`

## Why this works

Terraform's `max()` function takes one or more numeric arguments and returns the greatest number. The list `numcpus` is a single collection value, so the three-dot argument expansion symbol (`...`) is needed to pass its elements as separate function arguments.

Conceptually, Terraform evaluates:

```hcl
max(numcpus...)
```

as:

```hcl
max(18, 3, 7, 11, 2)
```

The largest value is `18`.

## Try it in Terraform

Start the expression console:

```shell
terraform console
```

Then evaluate:

```hcl
numcpus = [18, 3, 7, 11, 2]
max(numcpus...)
```

The expression returns:

```text
18
```

You can also test the function directly:

```hcl
max([18, 3, 7, 11, 2]...)
```

## Exam tip

Remember the distinction:

- `max(18, 3, 7, 11, 2)` — passes separate numeric arguments.
- `max(numcpus...)` — expands a list into separate arguments.
- `max(numcpus)` — does not expand the list; `max` expects numeric arguments.

Use three literal periods (`...`), not the single Unicode ellipsis character (`…`).

## Official HashiCorp documentation

- [max function](https://developer.hashicorp.com/terraform/language/functions/max)
- [Function calls — expanding function arguments](https://developer.hashicorp.com/terraform/language/expressions/function-calls)
