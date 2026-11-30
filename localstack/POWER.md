---
name: 'localstack'
displayName: 'Develop AWS apps with LocalStack'
description: 'Build, test, and debug cloud applications locally and in CI/CD using LocalStack and the lstk CLI. Manage the AWS, Snowflake and Azure emulators, deploy infrastructure with CDK/Terraform/SAM, analyze logs, enforce IAM policies, inject chaos faults, and manage state snapshots.'
keywords:
  [
    'localstack',
    'lstk',
    'aws',
    'local',
    'cloud',
    'emulation',
    'testing',
    'lambda',
    's3',
    'dynamodb',
    'terraform',
    'cdk',
    'cloudformation',
    'iam',
    'chaos',
    'snapshots',
    'snowflake',
    'azure',
    'mocking',
    'local-dev',
  ]
author: 'LocalStack'
---

# LocalStack Power

## Non-negotiable: auth token handling (read before onboarding)

Agents often try to **probe** `LOCALSTACK_AUTH_TOKEN` in the shell ("is it set?"). That leaks whether a secret exists in the environment and is not how this power configures auth.

- **Never use the shell to probe or print `LOCALSTACK_AUTH_TOKEN`** (no `echo`, `printenv`, `env | grep`, `test -n`, or similar).
- **Never ask the user to paste a token into chat**, and never run `lstk login` on their behalf: it opens a browser sign-in that only the user can complete.
- **Never call the `/v1/auth/agent-token` endpoint from CI.** CI pipelines use a CI Auth Token stored as the `LOCALSTACK_AUTH_TOKEN` secret.

---

## Overview

LocalStack emulates AWS, Snowflake and Azure on your machine and in CI. This power gives you tooling to manage the local cloud environment, deploy infrastructure, debug issues, and simulate failure conditions, using **lstk** (the LocalStack CLI) and the LocalStack MCP server.

Every developer needs a LocalStack auth token (including free Hobby accounts); the plan determines which features and MCP tools are available.

<!-- legacy -->
> The Python `localstack` CLI (`pip install localstack`, `localstack start`), `localstack auth set-token`, `LOCALSTACK_API_KEY` and the `awslocal`/`tflocal`/`cdklocal`/`samlocal` wrappers are deprecated. Use lstk: `lstk start`, `lstk login`, `lstk aws`, `lstk terraform`, `lstk cdk`, `lstk sam`.
<!-- /legacy -->

## Onboarding

**CRITICAL: complete every step below in order. Do NOT skip ahead. Mark each step done before the next.**

### Onboarding Checklist

- [ ] **Step 1 — Validate prerequisites are installed**
- [ ] **Step 2 — Validate the auth token is configured for MCP (chat only; no terminal)**
- [ ] **Step 3 — Confirm lstk is signed in (chat only)**
- [ ] **Step 4 — Confirm MCP connectivity**
- [ ] **Step 5 — Start LocalStack**

---

### Step 1: Validate prerequisites are installed

Run each check. If a tool is missing, show the install reference and STOP. Do NOT install anything automatically.

| Tool | Check command | Install reference |
|------|---------------|-------------------|
| Docker (or Podman/Colima) | `docker --version` | https://docs.docker.com/get-docker/ |
| lstk | `lstk --version` | `brew install localstack/tap/lstk` or `npm install -g @localstack/lstk` |
| Node.js 20+, 22+ recommended (for the MCP server) | `node --version` | https://nodejs.org/ |
| AWS CLI v2 (the MCP server's `localstack-aws-client` and `lstk aws` run it) | `aws --version` | https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html |

Optional, only if the project uses them (lstk proxies the real tools, so they must be on `PATH`):

- Terraform for `lstk terraform` → `terraform version`
- AWS CDK for `lstk cdk` → `npx cdk --version`
- AWS SAM CLI for `lstk sam` → `sam --version`
- Pulumi → `pulumilocal` (`pip install pulumi-local`); lstk has no Pulumi proxy

---

### Step 2: Validate the auth token is configured for MCP (**chat only — no terminal**)

The MCP server receives its token from `env.LOCALSTACK_AUTH_TOKEN` in the MCP config. The bundled `mcp.json` uses `${LOCALSTACK_AUTH_TOKEN}`; the IDE must resolve that placeholder to a real token when the server starts.

1. Ask the user:

   > "The LocalStack MCP server needs your auth token at `env.LOCALSTACK_AUTH_TOKEN` in your MCP server config. Did you configure your IDE so `${LOCALSTACK_AUTH_TOKEN}` resolves to your real token? Tokens are at https://app.localstack.cloud/workspace/auth-tokens. Please confirm yes or no."

2. If **yes** → mark Step 2 done without touching the shell. Step 4 validates it.
3. If **no / unsure** → show the intended shape (do **not** ask for the token value) and STOP until they confirm they configured it and restarted MCP:

```json
{
  "mcpServers": {
    "localstack": {
      "command": "npx",
      "args": ["-y", "@localstack/localstack-mcp-server"],
      "env": { "LOCALSTACK_AUTH_TOKEN": "<set in your IDE's secret configuration>" }
    }
  }
}
```

---

### Step 3: Confirm lstk is signed in (**chat only**)

lstk resolves its token in this order: `LOCALSTACK_AUTH_TOKEN` in the environment, then the system keyring (written by `lstk login`), then an interactive browser login.

Ask the user whether they have run `lstk login` on this machine (or deliberately set `LOCALSTACK_AUTH_TOKEN` for lstk).

- If **yes** → mark Step 3 done. Step 5 validates it.
- If **no** → ask them to run `lstk login` in their own terminal and complete the browser sign-in, then STOP until they confirm.

---

### Step 4: Confirm MCP connectivity

Call the **`localstack-docs`** MCP tool with a simple query (for example "LocalStack overview").

- Success → mark Step 4 done: the MCP server is running and the token is accepted.
- Failure → the MCP server is not connected. Ask the user to check the MCP config and restart the server, then STOP until resolved. Do not probe the shell.

Do not use `localstack-management` for this check: it needs a running emulator. `localstack-docs` does not.

---

### Step 5: Start LocalStack

```bash
lstk start
```

`lstk start` waits until the emulator is ready (use `--type snowflake` or `--type azure` for the other emulators). Then verify:

```bash
lstk status
```

- Running → mark Step 5 done. Onboarding is complete.
- Fails before the emulator comes up → run `lstk doctor` and follow its fix suggestions (container engine, DNS/HTTPS to the LocalStack API, proxies, memory, disk).
- Auth error → ask the user to run `lstk logout && lstk login` themselves.

---

## Running LocalStack in CI

When asked to add LocalStack to a CI pipeline, follow https://docs.localstack.cloud/agents.md ("Adding LocalStack to CI"):

1. Ask the human to create a **CI Auth Token** at https://app.localstack.cloud/workspace/auth-tokens and store it as the secret `LOCALSTACK_AUTH_TOKEN`.
2. Install a pinned lstk (`npm install -g @localstack/lstk@X.Y.Z`) and run `lstk start --non-interactive`.
<!-- legacy -->
3. Always upload `lstk logs --verbose` as an artifact. Never use `LocalStack/setup-localstack@v0`, `pip install localstack` or the agent-token endpoint in CI.
<!-- /legacy -->

## Available Steering Files

Load only what the current task needs; do NOT read them all upfront. Use the `readSteering` action.

| Steering file | Load when the user wants to… |
|---------------|------------------------------|
| `lstk-lifecycle.md` | start, stop, restart, reset, or check status of LocalStack (AWS, Snowflake, or Azure emulator), configure LocalStack environment variables, diagnose a machine where LocalStack will not start, or troubleshoot LocalStack container issues |
| `iac-deployment.md` | deploy Terraform, CDK, CloudFormation, SAM, or Pulumi to LocalStack, check which resources LocalStack supports before deploying, or need help with lstk deploy, the lstk proxy commands (lstk terraform, lstk cdk, lstk sam, lstk aws), or the pulumilocal wrapper |
| `state-management.md` | save, load, export, import, inspect, or reset LocalStack state (all or per service), work with Cloud Pods or S3-backed snapshots, or enable persistence across restarts |
| `logs-analysis.md` | view LocalStack logs, debug AWS API errors, troubleshoot Lambda functions, identify error patterns, or enable debug mode |
| `infrastructure-testing.md` | test or validate their infrastructure, check that a Terraform, CDK, SAM, or CloudFormation stack actually works, or generate integration tests for it |
| `iam-policy-analyzer.md` | enable or switch IAM enforcement, detect permission violations, fix an access denial, auto-generate least-privilege policies, or test IAM policies locally before deploying to AWS |
| `chaos-engineering.md` | chaos engineering, to simulate AWS outages or throttling, return errors from specific services or operations, add latency, or verify retry and fallback logic |
| `app-inspector.md` | see how a request flowed across AWS services, inspect traces, spans, events, or payloads, debug event-driven or service-to-service flows, or explain an IAM denial, get LocalStack's suggested policy fix, or derive least-privilege policies from a run |
| `aws-replicator.md` | a local stack depends on shared AWS resources that already exist (VPCs, SSM parameters, IAM roles, ECR repositories, secrets) and the user wants them replicated locally instead of re-creating them |
| `extensions.md` | install, uninstall, list, discover, or configure LocalStack extensions (from the marketplace or PyPI), preload extensions on start, check whether an extension loaded, or develop custom extensions |
| `snowflake.md` | start the Snowflake emulator, connect the Snowflake CLI (snow), a driver, or dbt to it, or run Snowflake queries, DDL, or .sql files locally |
| `azure.md` | start LocalStack for Azure, run az commands locally (resource groups, storage, blobs, Bicep/ARM deployments), or set up lstk az |
| `mcp-tools-reference.md` | know which LocalStack MCP tool to use for a task, or what each of the 15 tools does |

## Quick Start (post-onboarding)

```
"Create an S3 bucket called my-test-bucket"
"Deploy my Terraform configuration to LocalStack"
"Show me any errors in the LocalStack logs"
"Save the current state as a snapshot"
```

## Learn More

- Agent setup guide: https://docs.localstack.cloud/agents.md
- lstk docs: https://docs.localstack.cloud/aws/developer-tools/running-localstack/lstk/
- LocalStack MCP Server: https://github.com/localstack/localstack-mcp-server
- Community Slack: https://localstack.cloud/slack

---

## License & Support

This power integrates with [`@localstack/localstack-mcp-server`](https://github.com/localstack/localstack-mcp-server) (Apache-2.0). Privacy: [LocalStack Privacy Policy](https://www.localstack.cloud/legal/privacy-policy). Support: [LocalStack Help & Support](https://docs.localstack.cloud/aws/getting-started/help-support/), [Community Slack](https://localstack.cloud/slack), info@localstack.cloud.

**Package:** `@localstack/localstack-mcp-server` · **Source:** Official LocalStack · **License:** Apache 2.0 · **Connection:** local MCP server via `npx` with `LOCALSTACK_AUTH_TOKEN` authentication
