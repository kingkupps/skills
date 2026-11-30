# Project Structure Format

```md
# Project Structure

{One or two sentences on the overall layout, e.g. "pnpm monorepo; deployable apps in apps/, shared code in packages/."}

| Path | Owns |
|---|---|
| `apps/api/` | HTTP API for **Orders** and **Billing** |
| `apps/web/` | Customer-facing React app |
| `packages/db/` | Schema, migrations, and query helpers shared by all apps |
| `scripts/` | One-off maintenance and data backfill scripts |
```

## Rules

- **Key directories only.** List what someone needs to find their way around, usually 5-20 rows. Skip directories whose purpose is obvious from convention (`node_modules/`, `.github/`, `dist/`).
- **Describe ownership, not contents.** "Schema and migrations shared by all apps", not "contains .sql files".
- **Use glossary terms** (bolded) when a directory maps to a domain concept.
- **Note non-obvious boundaries** in a short line below the table, e.g. "`packages/db` must not import from `apps/`."
