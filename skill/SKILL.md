---
name: op-reason-cred
description: >-
  Use op-reason-cred to obtain short-lived credentials (currently AWS and GCP,
  designed to expand to other CLI credentials such as gh and ntn) backed by
  1Password and op-reason without leaving plaintext refresh tokens on disk.
---

# op-reason-cred (Agent Guide)

`op-reason-cred` is a short-lived credential broker backed by 1Password and
`op-reason`. It currently supports AWS and GCP, and is designed to expand to
other CLI credentials (such as `gh` and `ntn`). Long-lived refresh tokens and
keys live only in 1Password and are unlocked per call through `op-reason`.

## Passing a Reason

Always set `OPREASON_CRED_REASON` (and optionally `OPREASON_CRED_REASON_SOURCE`)
when running commands that require brokered credentials, or let `op-reason`'s
`PreToolUse` hook inject them automatically:

- `OPREASON_CRED_REASON`: One sentence explaining why credential access is
  needed. Values starting with `pct:` are decoded as percent-encoded UTF-8.
- `OPREASON_CRED_REASON_SOURCE`: Origin of the reason (for example,
  `bash-description` or `powershell-description`).

## Common Commands

- AWS (configured via `credential_process` in `~/.aws/config`):
  ```sh
  aws --profile aws-dev sts get-caller-identity
  ```
- Direct AWS credential_process invocation:
  ```sh
  op-reason-cred aws-credential-process --profile aws-dev
  ```
- GCP (`gcloud` or `terraform` with injected short-lived access token):
  ```sh
  op-reason-cred gcp-env --profile gcp-dev -- gcloud storage ls
  op-reason-cred gcp-env --profile gcp-dev -- terraform plan
  ```
- Check configured profiles and daemon state (never prints secret values):
  ```sh
  op-reason-cred status
  ```
- Import a temporary login cache into 1Password and shred the local file:
  ```sh
  op-reason-cred login aws-sso --profile aws-dev
  op-reason-cred login aws --profile aws-root
  op-reason-cred login gcp --profile gcp-dev
  ```
- Start the local broker daemon (recommended for `aws login` refresh-token rotation
  in memory and per-call caching):
  ```sh
  op-reason-cred daemon
  ```

## Rules for Agents

- Never read or print raw 1Password items or brokered credentials directly.
- Never put plaintext secrets in `config.toml`; only `op://vault/item/field`
  references are accepted.
- If an `op-reason` approval prompt is denied or times out, stop and ask the user
  instead of retrying in a loop.
