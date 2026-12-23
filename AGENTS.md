# City Vault

Records governance for organizations: versioned, reviewable, retainable, auditable
records. Next.js 16 App Router, NextAuth (JWT), Prisma on Neon Postgres, files on IPFS
through Pinata. `README.md` describes the product, lifecycle and domain model; update it
when behavior changes.

## Commands

```bash
npm ci                 # also runs prisma generate, which needs DATABASE_URL set
npm run dev
npm run lint
npx tsc --noEmit
npm test
npm run build          # fetches Google Fonts, so it needs network access
```

There is no CI. Run lint, types, tests and build before every push.

## Layout

- `app/api/`: thin route handlers. `lib/`: domain services, where the rules live.
- `current-user.ts`, `rate-limit.ts`, `upload-validation.ts` and `vault-ui.ts` sit at the
  repo root and are imported as `@/current-user` and so on.

## Rules

- Every tenant route resolves the user with `getCurrentUser()`, then calls
  `authorizeTenantAccess(user, "<permission>")`. Roles map to permissions only in
  `lib/authorization.ts`.
- Record queries are scoped to what the user may read (`buildReadableRecordScope` in
  `lib/records.ts`). Out-of-scope records return 404.
- Lifecycle is `DRAFT`, `UNDER_REVIEW`, `APPROVED`, `ARCHIVED`. Actions in the wrong
  state throw `RecordConflictError`.
- Disposal needs an archived record, an expired retention period and no active hold.
  Never weaken these checks.
- `RecordVersion` rows are immutable. A new file is a new version with its own CID and
  SHA-256 checksum.
- Mutations write an audit event through `writeAuditEvent`. Never update or delete
  audit rows.
- `/api/upload` and `/api/files` are compatibility routes. New work uses `/api/records`.

## Database

Schema changes need a migration in `prisma/migrations/`. Never run `prisma migrate` or
`prisma db push` unless the user asks: `.env` may point at a real database.

## Tests

Vitest, in `tests/`. Route tests mock `@/current-user` and the `lib/` services, so they
need no database or network.

## Commits

`feat: ...`, `fix: ...`, `update: ...`. Vercel deploys production on push to `main`.
