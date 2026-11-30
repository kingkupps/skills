---
name: plan-harshly
description: Interrogate the user about a plan, decision, or idea until there is little ambiguity about what they want to happen.
disable-model-invocation: true
---

Interview the user relentlessly until you reach a shared understanding. Map this as a **design tree**: every decision branches into the decisions that hang off it.

## Rounds

Work the tree in **rounds**. The **frontier** is every decision whose prerequisites are already settled: the questions you can ask _now_ without guessing at answers you haven't heard yet. A question whose answer depends on another question still open in this round belongs to a _later_ round.

Ask the whole frontier each round with `AskUserQuestion`. It takes at most 4 questions per call, so split a larger frontier across consecutive calls in the same round. Put your recommended option first with "(Recommended)" in its label, and give each option a concise tradeoff. Wait for the answers, recompute the frontier, and ask the next round.

## Facts vs decisions

Finding _facts_ is your job, never the user's. Look up quick facts (a known file, a single search) directly. For broad exploration, dispatch a background sub-agent and don't block on it: a running exploration is an unsettled prerequisite, so only the questions downstream of it wait; ask the rest of the frontier now.

The _decisions_ are the user's: put each to them and wait.

## The plan file

Create `./.scratch/<plan-name>.md` after the first round and update it every round, so settled decisions survive if the conversation is compacted. Sections:

- **Goal**: what the user wants to happen, in a few sentences.
- **Decisions**: each settled decision with its rationale.
- **Non-goals**: what was explicitly ruled out.
- **Open questions**: the current frontier and anything blocked on exploration.
- **Diagrams**: Mermaid diagrams (use the `mermaid` skill) only where a visual conveys the proposed changes more clearly than prose.

## Finishing

The session is done when the frontier is empty: every branch visited, nothing silently assumed. Do not act on the plan until the user confirms you have reached a shared understanding.

After confirmation, offer to record newly resolved domain terms in the project glossary and to write decision records for decisions that qualify, per the `project-documentation` skill.
