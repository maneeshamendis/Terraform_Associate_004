# TF004-0015 — Enable Terraform TRACE Logging

**Exam area:** Maintain infrastructure  
**Focus:** Terraform CLI logging and troubleshooting  
**Question IDs:** `TF004-0015`, `TF004-0062`

## Summary

Set the `TF_LOG` environment variable to `TRACE` to enable Terraform's most verbose log level.

`TF_LOG_PATH` controls where the logs are written. It does not enable logging by itself; `TF_LOG` must also be set.

## Linux and macOS example

Enable TRACE logging and save the output to a file:

```bash
export TF_LOG=TRACE
export TF_LOG_PATH="$PWD/terraform-trace.log"

terraform init
terraform plan
```

When troubleshooting provider loading or plugin behaviour, run the Terraform command that reproduces the issue while logging is enabled.

Disable logging when finished:

```bash
unset TF_LOG
unset TF_LOG_PATH
```

## Single-command example

You can also set the variables for one command:

```bash
TF_LOG=TRACE TF_LOG_PATH=./terraform-trace.log terraform init
```

## Windows PowerShell example

```powershell
$env:TF_LOG = "TRACE"
$env:TF_LOG_PATH = "$PWD/terraform-trace.log"

terraform init
terraform plan

Remove-Item Env:TF_LOG
Remove-Item Env:TF_LOG_PATH
```

## Logging levels

Terraform supports these verbosity levels, from most detailed to least detailed:

| Level | Description |
|---|---|
| `TRACE` | Most detailed diagnostic logging |
| `DEBUG` | Debugging information |
| `INFO` | Informational messages |
| `WARN` | Warnings |
| `ERROR` | Error messages |

Terraform sends enabled logs to standard error by default. When `TF_LOG_PATH` is set, Terraform also persists log output to the specified file.

## Important security note

TRACE logs can contain sensitive operational details, request metadata, resource information, or values useful to an attacker. Treat the log file as sensitive:

- Do not commit raw TRACE logs to a public Git repository.
- Review and redact sensitive information before sharing logs.
- Remove temporary log files when they are no longer required.

## Common exam traps

- `TF_LOG_TRACE` is not the environment variable used to enable TRACE logging.
- `TF_LOG=TRACE` enables the logging level.
- `TF_LOG_PATH` specifies the log file destination; by itself it does not enable logging.

## Q62 — Choose the most verbose logging level

When `TF_LOG_PATH` is already set and the requirement is to capture all debug-level messages and very detailed process logs, set:

```bash
export TF_LOG=TRACE
```

`TF_LOG_PATH` only selects the destination file. `TF_LOG=TRACE` selects the verbosity. TRACE is more detailed than DEBUG.

Example:

```bash
export TF_LOG=TRACE
export TF_LOG_PATH="$PWD/terraform.log"
terraform plan
```

To stop logging in the current shell:

```bash
unset TF_LOG TF_LOG_PATH
```

**Exam answer: A — Set `TF_LOG` to `TRACE`.**

## Official documentation

- [Terraform CLI environment variables](https://developer.hashicorp.com/terraform/cli/config/environment-variables)
- [Enable logs to debug Terraform](https://developer.hashicorp.com/terraform/internals/debugging)
