---
name: audit-tooling
description: Checks whether a project has the tooling agents need to work safely, from typecheck, lint, and tests to agent hooks, permissions, and secret scanning, skips what would be overkill, and suggests what fits each gap. Use when starting on a project, when agents keep missing errors or breaking things a check would stop, or when the user asks what tooling or agent settings are missing. Not for proving a change works; use a verify-* skill or create-verify-skill. Not for writing AGENTS.md or CLAUDE.md; use write-for-agents. Not for turning written rules into checks; use enforce-rules. Not for whether a mistake could reach production or be undone; use audit-guardrails.
disable-model-invocation: true
license: MIT
---

# Audit tooling

Find what tooling exists, what's missing or weak, and what fits this project. Report and suggest;
change no project files. Each fix is the user's call, and on a team repo the team's.

## 1. Learn the project

1. Read the repo first: README, package manifest, CI files, AGENTS.md or CLAUDE.md, and the agents' settings
   files, such as Claude Code's `.claude/settings.json`.
2. Ask only what the repo can't answer, in one batch of up to five short questions. Pick from:
   - What is it, and who uses it: a CLI, a library, a web app, a service?
   - Solo or team?
   - Which agents work here, and how much do they run unattended?
   - What must an agent never touch or run?
   - Any area you already know is weak?
3. Mark each check in the step 2 table needed, optional, or not needed, with a one-line reason. A small CLI needs a
   test that runs the binary, not a Playwright suite.
4. Done when every check has a mark and the user has confirmed or changed the marks.

## 2. Find what exists

Run the checks marked needed or optional. Settings differ per agent: check the agents the project uses, and don't
assume which.

| Area      | Check          | What good looks like                                                                                                          |
| --------- | -------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| Code      | Typecheck      | One command, runs on the whole project, strict settings                                                                       |
| Code      | Lint           | One command, runs in CI, few disabled rules                                                                                   |
| Code      | Format         | One command, enforced in CI or a hook                                                                                         |
| Tests     | Single test    | Runs one file or one test in seconds                                                                                          |
| Tests     | Full suite     | One command, passes on main, no network, same result every run                                                                |
| Tests     | Integration    | Covers the project's own boundaries (database, queue, HTTP) against real or local deps                                        |
| Tests     | End-to-end     | One command drives the app the way users do: runs the CLI, calls the API, or clicks the UI                                    |
| Tests     | Failure output | Short, names the file and line; a quiet or fail-fast flag exists                                                              |
| Run       | Run the app    | One command from a fresh clone; tool versions pinned; env vars documented in an example file                                  |
| Run       | Worktree       | Runs from a second git worktree: no hardcoded ports, no setup that lives only in the main checkout                            |
| CI        | CI             | Runs typecheck, lint, and tests on every PR; main requires it to pass                                                         |
| CI        | Git hooks      | Fast checks before commit, if the team wants them                                                                             |
| Agent     | Instructions   | AGENTS.md or CLAUDE.md exists, every agent in use loads it, and it lists the commands                                         |
| Agent     | Agent hooks    | Format or lint runs after each agent edit                                                                                     |
| Agent     | Permissions    | Deny rules or a sandbox block destructive commands (force-push, `rm -rf`, deploys) and edits to lockfiles and generated files |
| Protected | Secrets        | Ignored by git, scanned in CI or a hook, unreadable by the agent where it doesn't need them                                   |
| Protected | Generated code | Marked by a header, folder, or `linguist-generated`, so agents edit the source instead                                        |

- Instructions: each agent loads its own file. Claude Code reads CLAUDE.md, Codex reads AGENTS.md; check the
  agent's docs if unsure. Keep one copy: a CLAUDE.md that imports `@AGENTS.md`, since two full copies drift. Flag a
  file over about 150 lines; agents read every line on every task.
- Main's protection needs the host's API, such as `gh api`. Skip it with a note if that isn't available.
- Done when each check has a finding, with the command or file where it's defined, or "missing".

## 3. Run the commands

1. Run each command found, starting with the fastest. Ask before anything slow, destructive, or needing network
   access or secrets.
2. Run format and lint in check mode (`--check`, no `--fix`); fixing modes rewrite project files. A formatter with
   no check mode is weak. Mark any command that only writes as not run, with that reason.
3. Record pass, fail, or doesn't start, and how long it took.
4. Compare with the instructions file: a command it lists that fails or doesn't exist is broken, and so is a path
   it names that's gone.
5. Done when every found command has a result, or a reason it wasn't run.

## 4. Suggest

- Prefer a check over a rule. A hook, deny rule, CI step, or lint rule fails every time; a line in AGENTS.md works
  only when the agent remembers it. Instructions should mostly point to commands. If the instructions file holds many
  rules a check could enforce, suggest the user runs `enforce-rules` instead of listing them here.
- For each gap or weak spot: one default that fits the stack and what the project already uses, plus one line on
  why. "Add `tsc --noEmit` as `typecheck`; the project has TypeScript but no typecheck script."
- Name the realistic mistake each suggestion stops, and what already stops it. When what's left is unlikely or
  already covered, say so and stop.
- Rank: protection first (secrets, destructive commands), then fast feedback (typecheck, single test),
  then wider tests, then polish (git hooks).
- Flag undocumented commands: a command that works but isn't in the instructions file or README is one agents
  won't find.
- For instructions file changes, give the lines to add or cut, and say to use the `write-for-agents` skill to write
  them if it's available; otherwise match the file's existing style and keep each line short and imperative.

## 5. Report

- One table: area, check, need (needed, optional), status (ok, weak, missing, broken), where it's defined, and
  suggestion. List the not-needed checks below it with their reasons.
- Done when the user has the table. Stop there; the user picks which fixes to make, outside this audit.

## Gotchas

- A command that exists but fails on main is broken, not ok.
- Match the end-to-end test to how users touch the project. A browser suite fits a web UI; a CLI or library needs
  far less.
- Blocking the agent from reading `.env` also stops it from running the app. Suggest an example env file, or local
  test values, alongside the deny rule.
