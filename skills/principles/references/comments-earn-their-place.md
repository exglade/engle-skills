# Comments earn their place

**Rule:** Keep a comment only when it records a decision or constraint the code can't show: a limit set by an
upstream API, the bug a workaround waits on, or why the obvious approach was rejected. Delete the rest.

**Why:** Agents read comments as guidance. A comment that excuses a workaround makes it look intended, so the next
agent copies it. Comments also go stale silently: nothing fails when the code moves on.

**Applies when:** Writing, reviewing, or cleaning up a comment.

**Skip when:** The comment isn't a note: generated API docs (JSDoc, docstrings), license headers, or tool directives
such as `// @ts-expect-error`, `# noqa`, or `eslint-disable`.

**Smells:**

- **Tautology:** repeats what the code shows (`// increment the counter`). Delete it, or rename until the code says
  it.
- **Excuse:** justifies a workaround without naming its cause or when it goes away (`// setTimeout so the state
  settles`). It turns a workaround into a pattern (make-the-easy-path-right). Delete it, and report the
  workaround as its own finding to fix at the cause.
- **Stale:** describes code or behavior that has changed. Correct it or delete it.

**Test:** Delete the comment. Would the next reader, person or agent, now make a wrong change? If not, it didn't earn
its place.
