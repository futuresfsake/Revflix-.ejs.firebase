# Architecture

RevFlix 2.0 is one Express app that renders EJS, split into four layers with one job each. All
state lives in Postgres, so the app can run as several copies.

```mermaid
flowchart TD
  B[Browser<br/>server-rendered EJS pages] -->|HTTPS| MW
  subgraph APP[App instance, stateless: run N copies]
    MW[Middleware<br/>headers, session, CSRF, rate limits, request id] --> R
    R[Routes and views<br/>validate input, call one service, render or redirect] --> S
    S[Services<br/>ownership, one review per title, scoring, spoiler check] --> D
    D[Data access<br/>parameterised SQL, keyset pagination, one pg pool]
    J[Stats refresher<br/>rebuilds title_stats every 10 min under an advisory lock]
  end
  D -->|SQL| PG[(Postgres<br/>tables, session store, title_stats, search indexes)]
  J --> PG
  S -->|poster upload| FS[Poster storage<br/>WebP via sharp, UPLOAD_DIR]
```

## Layers

| Layer | Owns | Never does |
| --- | --- | --- |
| Middleware | Security headers, session load, CSRF check, rate limits, request id, error handler | Business rules |
| Routes | Parse and validate input, pick the service call, choose the view or redirect | SQL, ownership checks |
| Services | Every business rule: ownership, one review per user per title, scoring, spoiler check | Read `req` or `res` |
| Data access | SQL, transactions, pagination helpers | Decide what a user may do |

Rules live only in services, so they are tested without HTTP, and routes stay a few lines each.

## Folder layout

```
src/
  app.js            builds the Express app (no listen, so tests can import it)
  server.js         reads config, starts listening, starts the stats refresher
  config/
    env.js          parses and checks environment variables
    scoring.js      weights and thresholds for smart features
  middleware/       auth, csrf, rate-limit, errors, request-id
  routes/           auth, titles, reviews, comments, watchlist, search, admin
  services/         one file per feature
  db/
    pool.js         one pg.Pool per process
    migrate.js      runs db/migrations in order
    seed.js         loads db/seed
views/
  layouts/          base layout
  partials/         nav, footer, review card, pagination, flash messages
  pages/            one template per page
public/
  css/  js/  img/
db/
  migrations/       001_init.sql, 002_..., run in order, never edited once merged
  seed/             titles.sql, tags.sql
test/
  unit/  routes/  helpers/
docs/
```

## Request flow: posting a review

1. `POST /titles/:slug/reviews` arrives with a form body and a CSRF token.
2. Middleware loads the session, checks the token and the write rate limit.
3. `requireAuth` sends a signed-out visitor to `/login?next=...`.
4. The route validates `rating` (1 to 5) and `body` (up to 5,000 characters) and calls
   `reviews.upsert(userId, titleSlug, input)`.
5. The service looks up the title, runs the spoiler check, and inserts or updates the review in
   one statement (`ON CONFLICT (user_id, title_id) DO UPDATE`). It also marks the title as
   watched on the user's watchlist, in the same transaction.
6. The route redirects to `/titles/:slug#review-<id>` with a flash message.

## Configuration

Configuration comes only from environment variables, listed in `.env.example`.

| Variable | Required | Default | Notes |
| --- | --- | --- | --- |
| `DATABASE_URL` | yes | none | Postgres connection string |
| `SESSION_SECRET` | yes | none | At least 32 characters in production, or the app refuses to start |
| `PORT` | no | `3000` | |
| `NODE_ENV` | no | `development` | `production` turns on secure cookies and caching headers |
| `UPLOAD_DIR` | no | `./uploads` | Where resized posters are written |
| `DB_POOL_MAX` | no | `10` | Connections per app instance |
| `TRUST_PROXY` | no | `0` | Set to `1` behind a load balancer so client IPs and HTTPS are read correctly |

## Dependencies

All free and open source. New dependencies need a line in [DECISIONS.md](DECISIONS.md).

| Package | Why |
| --- | --- |
| `express`, `ejs` | Kept from 1.0 |
| `pg` | Postgres client and pool |
| `express-session`, `connect-pg-simple` | Sessions stored in Postgres |
| `bcryptjs` | Password hashing, pure JavaScript, no native build on Windows |
| `helmet` | Security headers and Content-Security-Policy |
| `express-rate-limit` | Sign-in and write limits |
| `zod` | Input validation |
| `sharp` | Poster resizing (M2) |
| `pino`, `pino-http` | Structured logs |
| dev: `supertest`, `eslint`, `prettier` | Tests and lint |

CSRF protection is a small in-house middleware (a token stored in the session), because the
common `csurf` package is deprecated.
