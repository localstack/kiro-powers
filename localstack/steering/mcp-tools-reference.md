# MCP Tools Reference

The LocalStack MCP server (`@localstack/localstack-mcp-server`, v0.8.0) gives this power 15 tools. Every tool needs `LOCALSTACK_AUTH_TOKEN` in the MCP config, and some need a plan tier above Hobby.

## MCP first

In Kiro, prefer an MCP tool over a shell command when one fits. For terminal work, use `lstk`.

| Goal | Prefer | Instead of |
|------|--------|------------|
| Start, stop, restart, status | `localstack-management` (or `lstk start` / `lstk status`) | Raw `docker run localstack/localstack` |
| Deploy or destroy CDK, Terraform, SAM | `localstack-deployer` (or `lstk terraform` / `lstk cdk` / `lstk sam`) | `tflocal`, `cdklocal`, `samlocal` |
| AWS API calls against LocalStack | `localstack-aws-client` (or `lstk aws`) | `awslocal`, or `aws` with a hand-set endpoint |
| Read or summarize logs | `localstack-logs-analysis` (or `lstk logs`) | Pasting the whole log |
| IAM denials and least-privilege policies | `localstack-app-inspector` | Hand-written IAM from guesses |
| Traces across services | `localstack-app-inspector` | Adding print statements |
| Faults and latency | `localstack-chaos-injector` | Ad hoc failure scripts |
| Cloud Pods | `localstack-cloud-pods` (or `lstk snapshot`) | |
| Docs and service coverage | `localstack-docs` | Generic web search |

## Tools

| Tool | What it does | Notes |
|------|--------------|-------|
| `localstack-management` | Start, stop, restart, or check status of the AWS, Snowflake or Azure emulator | Finds lstk's containers as well as `localstack-main` |
| `localstack-deployer` | Deploy or destroy CDK, Terraform or SAM projects on LocalStack | Needs the IaC tool on `PATH` |
| `localstack-aws-client` | Run an AWS CLI command against LocalStack through the official AWS CLI v2 and `lstk aws` | Needs `lstk` and `aws` v2 on `PATH`. Requests only reach LocalStack. Local file paths must be relative or inside the working directory |
| `localstack-logs-analysis` | Summaries, errors, API requests and raw logs, filtered by service or operation | |
| `localstack-app-inspector` | Traces, spans and events of a deployed app; IAM denials (`list-iam-denials`, `explain-iam`), LocalStack's suggested fix, auto-derived least-privilege policies, IAM mode (`get-iam-mode`, `set-iam-mode`) | Recommended for all IAM work |
| `localstack-iam-policy-analyzer` | Set IAM enforcement and generate missing policies from logs | Older path; prefer `localstack-app-inspector` |
| `localstack-chaos-injector` | Inject, list and clear service faults and network latency | |
| `localstack-cloud-pods` | Save, load and delete remote Cloud Pods | |
| `localstack-state-management` | Export, import, reset and inspect state as local files | |
| `localstack-extensions` | Install, uninstall, list and discover marketplace extensions | |
| `localstack-ephemeral-instances` | Create, list, read logs of and delete cloud-hosted LocalStack instances | |
| `localstack-aws-replicator` | Copy resources from a real AWS account into a running LocalStack | Needs AWS credentials for the source account |
| `localstack-azure-client` | Run `az` against the Azure emulator with its own CLI profile; your Azure login is never used | Start the emulator with `localstack-management` (service `azure`) |
| `localstack-snowflake-client` | Run SQL against the Snowflake emulator through the `snow` CLI | Needs `snow` on `PATH` |
| `localstack-docs` | Search the LocalStack documentation | Works without a running emulator; used for the onboarding connectivity check |

For a workflow, load the matching steering file (for example `app-inspector.md`, `iac-deployment.md`, `chaos-engineering.md`).
