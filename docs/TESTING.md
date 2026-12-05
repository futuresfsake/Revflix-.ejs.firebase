# Testing, quality and workflow

Nothing merges unless lint, tests, the secrets scan and the dependency audit pass in GitHub
Actions.

## Tests

| Kind | Tool | Covers |
| --- | --- | --- |
| Unit | `node:test` | Services and pure functions: Bayesian average, Wilson bound, trending decay, spoiler phrases, input schemas |
| Route | `node:test` + `supertest` | Every route, against a real Postgres |
| Query count | helper around the pool | Each list page runs a fixed number of queries |
| Load (M6) | `autocannon` | p95 for catalog and title pages on seeded data |

Every write route gets five route tests: signed out, bad CSRF token, invalid input, signed in as
someone else, and the happy path as the owner.

Route tests run against a real Postgres, not a mock, because the smart features depend on
Postgres extensions (`pg_trgm`, full-text search). Locally that is the developer's Postgres with a
separate `revflix_test` database; in CI it is a `postgres:17` service container. Each test file
starts in a transaction that is rolled back at the end, so tests do not see each other's data.

Coverage target: 80% of lines in `src/services` and `src/routes`.

## Scripts

| Script | Does |
| --- | --- |
| `npm run dev` | Starts the app with `node --watch` and `.env` |
| `npm start` | Starts the app for production |
| `npm test` | Unit and route tests |
| `npm run lint` | ESLint and Prettier check |
| `npm run db:migrate` | Applies new migrations |
| `npm run db:seed` | Loads seed titles and tags |
| `npm run make-admin -- <username>` | Gives a user the admin role |

## CI (GitHub Actions)

On every push and pull request:

1. `npm ci`
2. `npm run lint`
3. Start `postgres:17`, run migrations and seed against it
4. `npm test` with coverage
5. gitleaks on the full branch
6. semgrep with `p/nodejs` and `.semgrep/` local rules
7. `npm audit --omit=dev --audit-level=high`

## Git workflow

- `main` is protected: pull requests only, CI must pass.
- One branch per milestone: `feat/m0-foundation`, `feat/m1-accounts`, and so on. Docs-only work
  uses `docs/...`.
- Small commits, one change each, with messages in the imperative ("Add review ownership check").
- Pull requests merge with a merge commit, so each commit stays in `main`'s history.
- Hooks live in `.githooks/` and are turned on with `git config core.hooksPath .githooks`
  (run automatically by `npm install` through a `prepare` script).

## Pull request checklist

- [ ] Tests added or updated, and `npm test` passes
- [ ] Security check done (see [SECURITY.md](SECURITY.md)), result written in the PR
- [ ] Docs updated for any changed behaviour, route, table or variable
- [ ] New migration added rather than an old one edited
- [ ] Screenshots at 1280 px and 360 px for UI changes
- [ ] Entry added to [DECISIONS.md](DECISIONS.md) for any choice that changes the plan
