# Fix root causes

**Rule:** Reproduce the bug, then trace past what triggers the symptom to the missing responsibility or broken design
behind it. Fix it there.

**Why:** A fix aimed at the trigger leaves the cause in place, and it shows up again somewhere else.

**Applies when:** Fixing any bug.

**Skip when:**

- It's an emergency mitigation. Ship it, label it as a mitigation, and keep the bug open.
- The real fix is far bigger than the task. Call it a workaround, say what still breaks and what the real fix costs,
  and let the user choose.

**Smells:**

- The cause names the part that misbehaved ("the watcher keeps running"), not the gap that let it ("nothing stops
  background work").
- The fix stops the problem from showing instead of removing it.
- A guard at the crash site, without knowing why the value was bad.
- Checked only in the easy state (idle, empty, first run) when the bug can strike mid-work.
- The user doubts the fix or suggests a deeper one, and you defend yours. Re-check the diagnosis first, and test your
  fix against theirs.
- A second fix that keeps the first one's assumption (attack-the-premise).
- "Works now" with no reproduction before the fix.
- Only the reported case is fixed. Search for the same cause elsewhere; fix what's in scope and report the rest.

**Test:** Point to the line that removes the cause. If you can't, it's a workaround; say so. Then show a check that
failed before the fix and passes after, in the hardest realistic state.
