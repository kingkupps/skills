# Glossary Format

## Structure

```md
# {Context Name}

{One or two sentence description of what this context is and why it exists.}

## Language

**Order**:
A **Customer**'s request to purchase one or more products.
_Avoid_: Purchase, transaction

**Invoice**:
A request for payment for an **Order**, sent to its **Customer** after delivery.
_Avoid_: Bill, payment request

**Customer**:
A person or organization that places an **Order**.
_Avoid_: Client, buyer, account
```

## Rules

- **Be opinionated.** When multiple words exist for the same concept, pick the best one and list the others under `_Avoid_`.
- **Keep definitions tight.** One or two sentences. Define what it is, not what it does.
- **Bold other glossary terms inside a definition** and let the sentence say how they relate.
- **Only project-specific concepts.** General programming concepts (timeouts, error types, utility patterns) don't belong, however heavily the project uses them.
- **No implementation details.** Not a spec, scratch pad, or place for implementation decisions.
- **Group terms under subheadings** when natural clusters emerge; a flat list is fine otherwise.

## Single vs multi-context

**Single context (most repos):** `docs/agents/GLOSSARY.md`.

**Multiple contexts:** `docs/agents/GLOSSARY-MAP.md` lists the contexts and how they relate, with one glossary per context in `docs/agents/glossary/`:

```md
# Glossary Map

## Contexts

- [Ordering](./glossary/ordering.md): receives and tracks customer orders
- [Billing](./glossary/billing.md): generates invoices and processes payments

## Relationships

- **Ordering -> Billing**: Ordering emits `OrderPlaced` events; Billing consumes them to generate invoices
- **Ordering <-> Billing**: Shared types for `CustomerId` and `Money`
```

If `GLOSSARY-MAP.md` exists, use it to find the context relevant to the current topic; ask if unclear. Otherwise use `GLOSSARY.md`, creating it when the first term is resolved. Split into multiple contexts only when the same word genuinely means different things in different parts of the project.
