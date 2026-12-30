---
name: enforce-rules
description: Turns a project's written agent rules, or a mistake the user names, into lints, types, tests, hooks, or CI steps that stop it every time, then deletes the rule text each one replaces. Use when agents keep breaking a rule or repeating a mistake, when AGENTS.md or CLAUDE.md has grown long, or when the user wants a rule enforced instead of written down. Not for finding lessons in a session; use reflect. Not for finding missing tooling; use audit-tooling.
disable-model-invocation: true
license: MIT
metadata:
  source: Adapted from pstack (no-prose, principle-encode-lessons-in-structure), MIT.
---

# Enforce rules

Replace rules an agent has to remember with checks that fail when the rule is broken. Propose first; change only what
the user picks.

## 1. Collect the rules

- **The user names a mistake or a rule:** work on that alone. Find where it happened, or could happen, in the code, and
  any rule text that already covers it.
- **Otherwise:** read the project's agent instructions: AGENTS.md, CLAUDE.md, nested copies, files they import, and
  agent rule folders such as `.cursor/rules/`. Include skills, docs, and user-level files only when the user names them.
- Read the checks that exist: lint, type, and test config, hooks, and CI.
- Done when you have a list of single rules, each with its `file:line`. Split a line that holds two rules.

## 2. Sort each rule

| Kind        | What it is                                                        | Do                                     |
| ----------- | ----------------------------------------------------------------- | -------------------------------------- |
| Covered     | A running check already fails on it, or the code makes it plain   | Delete the text                        |
| Enforceable | A tool can tell right from wrong with few false alarms            | Add a check, then delete the text      |
| Judgment    | Depends on context, taste, or intent                              | Keep the text; shorten it if it's long |

- Before calling a rule covered, find the check or code that covers it and cite its `file:line`.
- A check that exists but is off, only warns, or never runs in CI or a hook makes the rule enforceable, not covered. Turn
  that check on instead of building a second one.
- A mistake the user named that turns out to be judgment may have no text yet. Offer one short rule line for it.
- Keep the commands for build, test, and run. They look covered, but agents need them up front.
- Keep safety and operational rules (secrets, deploys, production data, destructive commands) until a working check
  covers the whole rule. A check that covers half of one doesn't replace it.
- When a check would often misfire, call the rule judgment. False alarms teach agents to disable checks.
- When only part of a rule is enforceable, split it: check that part, keep the rest as text.
- Done when every rule has one kind and a one-line reason.

## 3. Pick the check

Use the highest level that works:

1. **Structure:** remove the wrong path, such as deleting the old helper or making an internal module unimportable.
2. **Types:** make the bad state fail to compile.
3. **Lint, script, or hook:** a built-in rule of a tool the project already uses, then a custom rule, then a small
   script. Use an agent hook or deny rule for what an agent does rather than what it writes, such as running a command.
4. **Test:** for behavior only running the code can show.

- The error says what to do instead: "Import `db` from `src/db/client`, not `pg`". The agent that trips it may never
  have seen the rule. Put the reason there too when it isn't obvious.
- Run it where it can't be skipped: CI when the project has it, plus a local command so the agent finds out early. A
  local hook alone can be bypassed.
- If the project lacks the tool, propose the smallest one that fits. When most rules need tools it doesn't have, suggest
  the user runs `audit-tooling` first.
- Done when every enforceable rule has a check, its error message, and where it runs.

## 4. Propose

1. Count each enforceable rule's existing violations, by searching or with a read-only run of an existing tool.
   Read what a command does before running it.
2. Show one table, most useful first: rule and `file:line`, kind, check and where it runs, existing violations.
   List judgment rules below it, with shorter wording where it helps.
3. For a rule with existing violations, recommend one: fix them now, or allow the current ones by name so only new code
   fails.
4. Mark what needs its own yes: a new dependency, and on a team repo any change to CI or shared config.
5. Wait for the user to pick. If nothing is worth enforcing or cutting, say so and stop.

## 5. Apply the picks

For a covered rule, delete the text. For a judgment rule, shorten or add the text. For an enforceable one, in this order:

1. Add the check, and fix or allow the existing violations as the user chose.
2. Prove it: add a realistic violation, see the check fail with the message you wrote, then remove only that violation
   and see it pass. Use the command CI or the hook runs, so you test the wiring too. For a rule about a dangerous
   action, test the check's logic on sample input; never perform the action.
3. Delete the text it replaces, in every file that repeats it. If the check can't be proven, keep the text and say why.
4. Done when the check fails on the violation, passes without it, and no copy of the replaced text is left.

Leave the changes uncommitted unless the user asks for a commit.

## 6. Report

- Each check: what it stops, where it runs, and the failure output that proved it.
- Rule text deleted and kept, with the rules files' line counts before and after.
- Anything not proven, such as a CI step that hasn't run on the host yet.
- Done when every picked rule is enforced and proven, or listed with what's missing.
