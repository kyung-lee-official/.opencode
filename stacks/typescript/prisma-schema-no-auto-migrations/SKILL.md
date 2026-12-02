---
name: prisma-schema-no-auto-migrations
description: Use when editing `prisma/schema.prisma` or running Prisma CLI — agents may edit the schema and run `prisma generate`; migration file edits or migration SQL need explicit user confirmation for each change, never standing permission.
---

# Prisma — schema and generate by default

Run Prisma CLI from the **directory that contains `schema.prisma`**.

**Allowed:** author or edit `schema.prisma`; run `prisma generate` when the
client must match the schema.

**Forbidden by default:**

- `migrate *`, `db push`, `db pull`, `migrate diff`, `migrate status` (for
  migration workflow), or any command that applies, creates, or records
  migrations
- Create, edit, or delete under `prisma/migrations/`; migration or drift-fix
  SQL for the user to apply
- Config changes solely to enable agent migrations (`shadowDatabaseUrl`,
  migration paths, automation scripts)

**Exception:** when the user explicitly asks for a specific migration-file
change or SQL, do that change only. Confirmation is one-off; ask again for every
later migration change. Never assume standing permission.

**After `schema.prisma` changes:** run `prisma generate` if TypeScript needs
it, then **stop**. Tell the user to migrate manually (e.g.
`prisma migrate dev --name describe_your_change`).