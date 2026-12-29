---
name: implement
description: Builds one ticket from the local work folder, or one brief from implement-spec, end to end, test-first where it's cheap, then commits and reviews it. Use only when the user names a ticket to implement, or when implement-spec hands a brief to a subagent. Not for everyday coding requests or a whole spec; use implement-spec for a spec.
license: MIT
metadata:
  source: Adapted from mattpocock/skills (implement), MIT.
---

# Implement

Build one ticket end to end.

## Before you start

- **Under implement-spec:** the orchestrator's brief is your ticket. Don't read or write the work folder; the
  orchestrator owns it.
- **Tracker ticket:** if the user gave a tracker link or ID instead, read it with the tracker's tool. Skip the
  work-folder steps here and in Finish, and leave the tracker's status to the user. If it's too vague to build,
  grill it with the user first (`grill-me`).
- **Working alone:**
  1. Find the ticket in the work folder, `.scratch/work/`.
  2. Read the ticket in full, and the spec in the same feature folder if there is one.
  3. Check every ticket under **Blocked by** is `done`. If one isn't, stop and name it.
  4. Set the ticket's **Status** to `in-progress`.
- Stay inside the ticket's **Boundaries**. If the work needs something they rule out, stop and say so.
- Either way, follow the project's conventions over this skill.

## Build

- Work at the seams the spec or brief agreed. Say so before adding a new one.
- When the code needs something the agreed interfaces don't allow, stop and say so; don't work around it quietly.
  The design may be wrong, or the requirement missed.
- With no spec, list the seams you plan to test (the public interfaces, such as a function or an endpoint) and get
  the user's OK before writing a test. Give each seam one line on what it catches and what it misses. Testing
  effort goes where they choose, not everywhere.
- Write a test first when there's a cheap local way to test the behavior. Watch it fail for the right reason, then
  make it pass. One test at a time, not all tests first.
- Test behavior users can see, not implementation details. Fewer, meaningful tests beat many shallow ones.
- When an existing test blocks a behavior the ticket asks to change, change the test first; don't bend the code to
  pass an outdated test.
- When a test needs heavy setup or brittle mocks, use the closest real check instead (a command, a request, a
  script) and say so. A bad test costs more than no test.
- Run the typecheck and the single test file often. Run the full suite once at the end.
- Use the `principles` skill if it's available, for both the code and the tests. Its index says which ones fit the
  change; `smallest-change` and `prove-it-works` fit every ticket.

## Finish

1. Check each acceptance criterion and show evidence: a test, a command, or output. Confirm the ticket's
   **Boundaries** held. If the project has a `verify-*` skill, use it to prove user-facing behavior on the
   running app.
2. Commit your work to the current branch. If a review fix breaks something, this commit is the way back. The
   **base** below is the commit you started the ticket from.
3. Review everything since the base with the `review-code` skill if it's available, and name the base; on the main
   branch its default range would be empty. Otherwise review it yourself against the ticket and the Build rules. Skip
   steps 3 and 4 when implement-spec says to skip review; it reviews the whole branch at the end.
4. Fix what you find, then squash the fixes in:
   - Fix only what this ticket's change caused or was meant to fix. Report problems in the surrounding code instead;
     squashed in, they'd be hidden under this ticket's message.
   - Commit each fix with `git commit --fixup <the commit it corrects>`, and rerun the checks it could affect.
   - Squash with `git -c sequence.editor=true rebase -i --autosquash <base>`. Do this only when every commit since the
     base is yours and unpushed. If it conflicts (run `git rebase --abort`) or refuses to start, leave the fixes as
     separate commits and say so.
5. Working alone, set **Status** to `done`.
6. Done when it's committed and you've reported:
   - what changed, and the evidence
   - what the review led you to fix
   - every existing test you changed or deleted, and the requirement behind each, so the user can spot a test bent to
     fit the code
   - anything left open, including problems found outside this ticket
