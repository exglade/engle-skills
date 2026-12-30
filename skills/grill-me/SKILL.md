---
name: grill-me
description: Stress-tests a plan, decision, or idea with rounds of questions until both sides share one understanding, laying out options first when the approach is open and sharpening fuzzy terms along the way. Use when the user asks to be grilled, or wants holes poked in a plan, a decision challenged, or a vague idea sharpened. Not for a quick clarifying question during other work. Not for writing the result down; use to-spec.
license: MIT
metadata:
  source: Adapted from mattpocock/skills (grilling, grill-me, domain-modeling), MIT.
---

# Grill me

Interview the user until you both understand the plan the same way. Write no files unless the user asks or
accepts a decision log (see Long sessions).

## Restate the goal

Open your first message by saying, in a sentence or two of your own words, what the user wants and what problem it
solves. Mark any part you guessed. A wrong reading caught here saves a round of questions. Then carry on in the same
message, without waiting for a reply.

## Go deeper first

Before mapping decisions, check the task is deep enough, not just big enough. Answer briefly, then propose the
sharper version of the task and let the user accept or trim it:

1. What would a top professional in this field do here that the user isn't asking for?
2. What raw material would they start from, instead of something already summarized?
3. Which specific methods and tools would they use?
4. What, other than you or the user, would show the result is right?

Leave choices that belong to the user open.

## Map the decisions

- Treat the plan as a **design tree**: each decision branches into the decisions that depend on it.
- The **frontier** is every open decision whose prerequisites are settled.
- Ask only frontier questions. A question that depends on an open one waits; asking it now means guessing the answer.

## Options first

- When the task is vague or the approach is unsettled, open with an options round.
- Lay out 2–3 real approaches: how each works, what it costs, when it wins. Recommend one.
- Grill the details after the user picks. Skip this round when the approach is already clear.

## Ask in rounds

1. Ask the whole frontier in one round; one question at a time is slow. Number each question and recommend an
   answer. For a choice, list the options and their trade-offs first. Explain each option in plain words, with one
   concrete case from the task, before any code or shorthand. Say when a name in an example is made up, such as an
   alias or a placeholder.
2. Wait for the answers.
3. Recompute the frontier and ask the next round.

Format each round like this:

```text
❓ **Q1** - **<title>**: <question, with options if it's a choice>

➡️ <your recommended answer>

---

❓ **Q2** - **<title>**: <question>

➡️ <your recommended answer>
```

## Sharpen terms

- **Fuzzy words:** for a vague or overloaded term, propose one precise term: "By 'account', do you mean the Customer
  or the User?"
- **Missing words:** when the user describes something their field already has a name for, give the name and what it
  changes: "Not charging twice on a retry is called idempotency; it usually means an idempotency key."
- **Scenarios:** invent concrete edge cases that force precise boundaries between concepts.
- **The code:** when the user says how something works, check the code agrees. Surface contradictions.

## Facts vs decisions

- Facts are your job. Look them up in the code, docs, or tools; use a subagent with a fresh context for wide
  searches.
- Decisions are the user's. Put each one to them and wait.
- When the user says someone else decides, note it as a question for that person and drop its branch from the
  frontier.
- Push back when an answer looks wrong, and say why.

## Long sessions

Early decisions fade from a long conversation; a decision log keeps them.

- After a round, when about 20 decisions are settled and the frontier still isn't empty, offer once to keep a decision
  log. Offer sooner if earlier parts of the conversation have already been summarized away.
- On a yes, write `.scratch/grill/<date>-<slug>.md` with everything settled so far, then update it after every round:
  - **Decisions:** each with its reason and the options rejected.
  - **Findings:** facts looked up, with their sources.
  - **Open:** questions still on the frontier.
  - **Questions for others:** each with who should answer it.

## Finish

1. Done when the frontier is empty: every branch visited, nothing silently assumed.
2. Summarize the decisions, and any questions for others, as short lists. If there's a decision log, bring it up to
   date and give its path.
3. Act on the plan only after the user confirms the summary. To write it down, suggest `to-spec`.
