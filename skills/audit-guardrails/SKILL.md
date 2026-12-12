---
name: audit-guardrails
description: Checks whether a mistake by an agent, or a person moving fast, could do damage that can't be undone, such as leaked keys, a wiped database, or deleted infrastructure, and whether each risk is prevented, detected, and recoverable. Reads the repo, asks about what lives outside it, and checks this machine read-only for production access. Use when the user worries about agents breaking production, leaking secrets, or deleting data, or asks what guardrails are missing. Not for whether tools are installed and working; use audit-tooling. Not for vulnerabilities in the app's code; use a security review.
disable-model-invocation: true
license: MIT
---

# Audit guardrails

For each thing a mistake could destroy, find what stops it, what notices it, and what undoes it. Report and
suggest; change nothing.

## Rules

- Read only. Never trip a guardrail to test it, such as running a denied command; read its config instead.
- Report a secret by name and location, never its value; the transcript and report would leak it. Strip values
  before output reaches the transcript: never open `.env*` or MCP config whole or run a bare `env` or `printenv`.
  Print `cut -d= -f1 .env` in a POSIX shell, `(Get-ChildItem Env:).Name` in PowerShell, only the key names under
  each MCP server's `env` and `headers`, and only the host of a URL, including URLs in `args`. A key's type
  prefix, such as `sk_test` or `AKIA`, is safe to print; it shows how bad a leak would be.
- Mark what you can't see as unverified, never ok. Cloud settings and backups usually live outside the repo. A
  user's answer counts as unverified unless the repo or this machine shows it.
- If audit-tooling ran in this session, reuse its findings and ask what that setup still misses; otherwise read the
  config yourself.

## 1. Learn what's at stake

1. Read the repo: README, infrastructure as code (Terraform, Pulumi, CDK, compose), migrations, deploy config, CI
   workflows, MCP config such as `.mcp.json` (names only, as in Rules), agent settings, and the variable names in
   `.env*` files.
2. Ask only what the repo can't answer, in one batch of up to five short questions. Pick from:
   - What holds data or money you can't lose: databases, storage, payments, published packages?
   - Where does production run, and who or what can deploy to it?
   - Where are backups kept, and when was a restore last tested?
   - Do agents run unattended, and in which permission mode?
   - Has anything already gone wrong?
3. List the assets. Always include secrets, `main` and its history, CI and dependencies, and the agent's own
   environment. Add what the repo and answers show: production data, infrastructure, published releases, and spend.
4. Done when the user has confirmed or changed the list.

## 2. Check this machine

Answer one question: can this shell reach production? Run what's installed; skip a CLI that isn't.

| Look at                                                                                                             | Report                                                                                                             |
| ------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| Environment variables in the agent's shell                                                                          | Names containing KEY, TOKEN, SECRET, PASS, or PROD                                                                 |
| Cloud CLIs: `aws configure list-profiles`, `gcloud config get-value project`, `az account show --query name -o tsv` | Profile, project, or account names, and which look like production                                                 |
| `kubectl config current-context`                                                                                    | The context name                                                                                                   |
| `.env*` files and MCP config in the repo                                                                            | Variable names, and database hosts that look like production                                                       |
| Push rights: `gh api repos/{owner}/{repo} --jq .permissions`, or the host's equivalent                              | Whether this account can push to `main` or administer the repo; unverified if there's no remote or the API refuses |

Done when each row says what's present and whether it looks like production, or "not present", or "unverified".

## 3. Check each asset

For each asset, check three layers:

- **Prevent:** can a mistake reach it?
- **Detect:** would anyone notice, and how soon?
- **Recover:** can it be undone, and has anyone tried?

The table lists common guardrails. For an asset not in it, such as payments, apply the same three layers.

| Asset               | Prevent                                                                                                                                                | Detect                                                                 | Recover                                                                                 |
| ------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| Secrets             | None in tracked files; the agent can't read `.env*` it doesn't need                                                                                    | Scanning in CI and at the host (push protection); history scanned once | Rotation steps written down; keys scoped so one leak is small                           |
| Production data     | The agent's credentials can't reach it; database MCP is read-only and points elsewhere; destructive migrations need review                             | Alerts on mass deletes or sudden drops                                 | Backups outside the production account or host; point-in-time restore; a restore tested |
| Infrastructure      | Deploys only through CI with short-lived credentials; deletion protection on stateful resources (`prevent_destroy`)                                    | Audit log or change alerts                                             | Infrastructure as code can rebuild it; its state is backed up                           |
| `main` and history  | Branch protection, required review, no force-push; CODEOWNERS on migrations, infrastructure, and `.github/`                                            | CI on every PR                                                         | Small commits that revert cleanly; deploys that roll back                               |
| CI and dependencies | Actions pinned by SHA; minimal workflow `permissions`; no untrusted code under `pull_request_target`; lockfile frozen in CI; new dependencies reviewed | Dependency alerts                                                      | The lockfile pins back to a known good set                                              |
| Agent environment   | A sandbox or devcontainer that refuses to run unsandboxed; a network allowlist; deny rules on destructive commands                                     | Transcripts or action logs kept                                        | A disposable worktree or container                                                      |
| Spend               | Budget caps on cloud accounts and paid APIs; agent keys have spend limits                                                                              | Billing alerts                                                         | None; prevent and detect carry it                                                       |

- Deny rules are friction, not a boundary: a script run through the shell can do what a denied command does. Only
  a sandbox, scoped credentials, and backups are real boundaries. Mark a layer that rests on deny rules alone as
  weak.
- Lethal trifecta: an agent that reads untrusted input (issues, web pages, email), holds secrets, and can send data
  out can be talked into leaking them. Flag any setup with all three as its own row under agent environment;
  breaking one leg is enough, and a network allowlist is usually the cheapest.
- Done when every asset has a status per layer (ok, weak, missing, unverified, or n/a) with its evidence.

## 4. Suggest

- Rank by how hard the damage is to undo, then by how likely it is. A missing backup outranks a missing alert.
- For each gap: one fix that fits what the project already uses, plus one line on why. "Keep backups in a separate
  account; today they're deleted with the volume."
- Prefer fixes that hold whatever the agent does: scoped credentials, a sandbox, and host settings over lines in
  AGENTS.md, which an agent can skip.
- Done when every weak or missing layer has one fix, ranked.

## 5. Report

- The top three fixes first. A team moving fast fixes three, not thirty.
- Then one table: asset, layer, status, evidence, and suggestion.
- Then the machine findings, names only.
- Done when the user has the report. Stop there; the user picks which fixes to make, outside this audit.

## Gotchas

- Backups on the same volume, account, or host as production go with it. Check where they live, not only that they
  exist.
- A staging token that can touch production is a production token.
- A pre-commit hook is skipped with `--no-verify`. Secret scanning needs a CI or host-side layer too.
- Claude Code's sandbox runs on macOS, Linux, and WSL2, not native Windows, and by default falls back to running
  unsandboxed. On Windows, suggest WSL2 or a devcontainer, with `sandbox.failIfUnavailable: true`.
