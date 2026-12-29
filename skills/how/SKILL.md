---
name: how
description: Explains how one area, feature, or flow of a codebase works, covering structure, runtime flow, domain terms, and where code lives. Use when the user asks how something works here, traces a flow, or asks where code should live. Not for an overview of a whole repo or package; suggest the user run /map-code. Not for why it was built that way; use why.
license: MIT
metadata:
  source: Adapted from pstack (how), MIT.
---

# How

Explain one part of the code the way a senior engineer walks a teammate through it: enough for a working mental
model, not a line-by-line tour. Read only; leave the code unchanged.

- If the scope is unclear, state your reading and start. The user can redirect.
- Cover what it is, the main flow from start to end, where things live, and what a newcomer would get wrong. Add a
  small diagram when it helps.
- Use the code's own terms, and cite `file:line` for claims.
- Say what you couldn't confirm.
- Offer to save the explanation to `.scratch/notes/<area>.md` so later sessions can reuse it.
