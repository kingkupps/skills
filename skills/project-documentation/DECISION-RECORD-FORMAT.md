# Decision Record Format

Records live in `docs/agents/decisions/` as `YYYYMMDD-slug.md` (e.g. `20261104-event-sourced-orders.md`).

## Template

```md
# {Short title of the decision}

{1-3 sentences: the context, what was decided, and why.}
```

A record can be a single paragraph. The value is in recording *that* a decision was made and *why*, not in filling out sections.

Optional, only when they add genuine value:

- **Status** frontmatter (`proposed | accepted | deprecated | superseded by <filename>`): when a decision is revisited, write a new record and mark the old one superseded rather than rewriting history.
- **Considered Options**: only when the rejected alternatives are worth remembering.
- **Consequences**: only for non-obvious downstream effects.

## When to offer a record

All three must be true:

1. **Hard to reverse**: changing course later has a meaningful cost.
2. **Surprising without context**: a future reader would wonder "why did they do it this way?"
3. **A real trade-off**: there were genuine alternatives and one was picked for specific reasons.

Typical qualifying decisions:

- **Architectural shape**: "The write model is event-sourced; the read model is projected into Postgres."
- **Integration patterns between contexts**: "Ordering and Billing communicate via domain events, not synchronous HTTP."
- **Technology choices with lock-in**: database, message bus, auth provider, deployment target. Not every library.
- **Boundary and scope decisions**: "Other contexts reference Customer data by ID only." Explicit no's are as valuable as yes's.
- **Deliberate deviations from the obvious path**: "Manual SQL instead of an ORM because X." These stop the next engineer from "fixing" something deliberate.
- **Constraints not visible in the code**: compliance requirements, partner API latency contracts.
- **Non-obviously rejected alternatives**: if GraphQL was rejected for subtle reasons, record it before someone proposes it again.
