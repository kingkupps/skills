# Testing Format

`testing.md` records project-specific testing choices. General methodology (what a good test is, the red-green loop) belongs to the `tdd` skill, not here.

```md
# Testing

| Area | Approach | Run with |
|---|---|---|
| `apps/api/` routes | Integration tests against a real Postgres via testcontainers | `pnpm test --filter api` |
| `packages/pricing/` | Pure unit tests, table-driven | `pnpm test --filter pricing` |
| `apps/web/` | Component tests with Testing Library; no snapshot tests | `pnpm test --filter web` |

## Notes

- External payment provider is always faked with `test/fakes/payments.ts`; never hit the sandbox from CI.
```

## Rules

- **One row per area that is tested differently.** Don't repeat a row for areas that share an approach; widen the path instead.
- **Say what to reach for, not how to write a test.** The approach, the tooling, and the command.
- **Notes are for non-obvious constraints**: shared fakes, fixtures, flaky areas, things never to do in tests.
