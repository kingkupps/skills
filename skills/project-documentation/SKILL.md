---
name: project-documentation
description: Maintains agent-facing project docs in docs/agents/ (glossary, project structure, testing approach, decision records). Use when starting work in a repo that has docs/agents/, when orienting in an unfamiliar codebase, when a domain term is ambiguous or conflicts with existing usage, when discussing feature requirements or domain concepts, or when a hard-to-reverse architectural or technology decision is made.
user-invocable: false
---
# Project Documentation

These docs are read at the start of work and kept current as you go, so later sessions inherit what this one learned.

```
docs/agents/
├── GLOSSARY.md            # or GLOSSARY-MAP.md + glossary/<context>.md
├── project-structure.md
├── testing.md
└── decisions/
    └── 20261104-event-sourced-orders.md
```

| File | Holds | Format |
|---|---|---|
| `GLOSSARY.md` | Canonical domain terms. No implementation details. | [GLOSSARY-FORMAT.md](./GLOSSARY-FORMAT.md) |
| `project-structure.md` | Key directories and what they own | [PROJECT-STRUCTURE-FORMAT.md](./PROJECT-STRUCTURE-FORMAT.md) |
| `testing.md` | Which test approach each part of the project uses | [TESTING-FORMAT.md](./TESTING-FORMAT.md) |
| `decisions/` | Notable, hard-to-reverse decisions and why | [DECISION-RECORD-FORMAT.md](./DECISION-RECORD-FORMAT.md) |

Read a format file only when writing to the corresponding doc. Create each doc lazily, the first time there is something to put in it. Never create empty placeholder docs.

## Reading

When orienting, read `project-structure.md` and the glossary (or `GLOSSARY-MAP.md`) first. Read `testing.md` before writing tests. Skim `decisions/` filenames and open only the records relevant to the area you are touching.

## Keeping docs current

- **Glossary**: when a term is resolved, update the glossary immediately rather than batching.
- **Project structure**: update when you add, remove, or repurpose a key directory.
- **Testing**: update when a new area of the project needs a test approach, or an existing one changes.
- **Decisions**: offer (don't write unprompted) a record only when the decision meets the criteria in [DECISION-RECORD-FORMAT.md](./DECISION-RECORD-FORMAT.md).

When existing docs contradict the code, surface it to the user rather than silently fixing either side.

## Sharpening language

Always: when the user uses a term that conflicts with the glossary, call it out. "The glossary defines 'cancellation' as X, but you seem to mean Y. Which is it?"

During design or domain discussions only (features, requirements, domain concepts; not routine implementation):

- **Sharpen fuzzy terms.** Propose a precise canonical term for vague or overloaded ones. "By 'account', do you mean the Customer or the User?"
- **Stress-test with scenarios.** Invent concrete edge cases that force precision about the boundaries between concepts.
- **Cross-check with code.** When the user states how something works, verify it. "The code cancels entire Orders, but you said partial cancellation is possible. Which is right?"
