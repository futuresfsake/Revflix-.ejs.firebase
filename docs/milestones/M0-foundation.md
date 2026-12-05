# M0: Foundation

**Goal:** the 1.0 site runs on Postgres with the same pages and behaviour, configured from `.env`,
with tests and CI in place. No new features yet.

**Branch:** `feat/m0-foundation`

**Done when:** the app starts from `.env`, `npm test` passes in CI, and no Firebase import is left.

## Tasks

### Project setup
- [ ] Rename the package to `revflix`, set `"engines": { "node": ">=22" }`, add `private: true`
- [ ] Add scripts: `dev`, `start`, `test`, `lint`, `db:migrate`, `db:seed`
- [ ] Add `.env.example` listing every variable from [ARCHITECTURE.md](../ARCHITECTURE.md), no values
- [ ] Extend `.gitignore`: `.env`, `.env.*` (except `.env.example`), `uploads/`, `coverage/`
- [ ] Add ESLint (with `eslint-plugin-security`) and Prettier configs
- [ ] Add `.editorconfig`

### Structure
- [ ] Move code into `src/`: `app.js` builds the app, `server.js` listens
- [ ] `src/config/env.js`: parse variables, fail fast with a clear message if `DATABASE_URL` or
      `SESSION_SECRET` is missing
- [ ] Error handler middleware: logs the error with a request id, shows a plain 500 page
- [ ] 404 page
- [ ] `GET /healthz` and `GET /readyz`

### Database
- [ ] `src/db/pool.js` with one `pg.Pool`
- [ ] `src/db/migrate.js`: applies `db/migrations/*.sql` in order inside a transaction each,
      records them in `schema_migrations`
- [ ] `001_init.sql`: `users`, `titles`, `reviews` (see [DATA_MODEL.md](../DATA_MODEL.md)).
      `reviews.user_id` is nullable in M0 only, and becomes `NOT NULL` in M1
- [ ] `db/seed/titles.sql`: the 14 titles from `movies.ejs` and `series.ejs`, with synopses and
      poster paths; idempotent
- [ ] `src/db/seed.js` runs the seed files

### Replace Firebase
- [ ] Rewrite `services/movrev.js` as `src/services/reviews.js` on Postgres, same behaviour
- [ ] Remove `database/database.js`, the `firebase` dependency, and the commented-out code
- [ ] Add the missing `body-parser` dependency, or switch to `express.urlencoded` and
      `express.json`, which are built in
- [ ] Fix the broken `image/chains.jpg` background path

### Tests and CI
- [ ] `test/helpers/db.js`: connects to `revflix_test`, runs migrations, wraps each test in a
      rolled-back transaction
- [ ] Route tests: `GET /healthz`, `GET /review` lists seeded reviews, `POST /review` adds one
- [ ] `.github/workflows/ci.yml` with the steps in [TESTING.md](../TESTING.md)
- [ ] `.githooks/pre-commit` running gitleaks on staged files

### Docs
- [ ] Root `README.md`: what RevFlix is, setup in 5 commands, link to `docs/`
- [ ] `CHANGELOG.md` with an `Unreleased` section

## Out of scope

Sessions, password hashing and ownership are M1. The pages keep their 1.0 look until M2.

## Risks

- The Firebase project may still hold exposed data. Answer open question 1 first.
- Windows and Linux path differences in the migration runner: use `path.join` and sort file names.
