---
name: to-spec
description: Turns an engineering plan agreed in the conversation into a spec in the local work folder, without interviewing again. Use when the user asks for a spec, or wants an agreed engineering discussion or grilling session written up as one. Not for a plan still being discussed, or for other notes and documents. Not for splitting work into tickets; use to-tickets.
license: MIT
metadata:
  source: Adapted from mattpocock/skills (to-spec), MIT.
---

# To spec

Write down what you and the user already agreed, so agents that never saw the conversation can build from it. If an
open question would change the plan itself, name it and suggest `grill-me` first; a spec built on a guess sends the
build the wrong way.

## Work folder

- The work folder is `.scratch/work/`. Specs are working files; `.scratch/` keeps them out of the team's repo.
- Keep work local. Publish to a team tracker or the project's docs only when the user asks.
- The spec goes in `<work folder>/<feature>/spec.md`. Pick a short kebab-case `<feature>` slug. If the
  feature already has a spec, update it instead of starting over.

## Steps

1. Gather every decision, reason, rejected option, and finding from the conversation. If the grilling kept a decision
   log in `.scratch/grill/`, read it in full; early decisions may have left your context.
2. Explore the codebase if you haven't. Use the project's own terms and follow its conventions.
3. Pick the test seams, with one line per seam on what it catches and what it misses. Prefer existing seams and the
   highest one that works; fewer seams mean fewer, sturdier tests. Use the `principles` skill if it's available:
   `test-behavior` and `deep-modules`.
4. Write `spec.md` from [assets/spec.md](assets/spec.md) without stopping for approval; the user reviews the built
   result.
5. Done when every decision from step 1 is in the spec, and you've told the user its path and any assumptions, one
   line each.

## Rules

- The spec is a working document for this piece of work, not the long-term record.
- Describe modules and behavior, not file paths or code; both go stale.
- Exception: a prototype snippet that pins a decision better than prose (a schema, a type, a state machine). Keep
  only the decision-rich part and say it came from a prototype.
- For a small detail nobody settled, pick the likely answer and list it under Assumptions.
- User stories cover every behavior, with no padding.
