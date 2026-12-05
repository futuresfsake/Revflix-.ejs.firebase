# Scalability and performance

The app keeps no state in memory, so it scales by running more copies. Postgres carries the
load, and indexes plus the `title_stats` view keep every page to a handful of indexed queries.

## Target

p95 under 200 ms for the catalog and title pages with 10,000 titles, 100,000 reviews and 50
concurrent users, on one small app instance and one small Postgres. Checked in M6 with a seeded
load test.

## How

| Concern | Approach |
| --- | --- |
| Several app copies | Sessions in Postgres, uploads in `UPLOAD_DIR` (a mounted disk now, an S3-compatible bucket later). Any copy can serve any request |
| Database connections | One `pg.Pool` per copy, size `DB_POOL_MAX` (default 10). On a hosted database, `DATABASE_URL` points at its connection pooler |
| Long lists | Keyset pagination (`WHERE (created_at, id) < ($1, $2) ORDER BY created_at DESC, id DESC LIMIT 24`) instead of `OFFSET`, so page 200 costs the same as page 1 |
| Averages and scores | Read from `title_stats`, never computed per request |
| Refreshing stats | An in-process timer every 10 minutes takes `pg_try_advisory_lock`, runs `REFRESH MATERIALIZED VIEW CONCURRENTLY title_stats`, then releases the lock. Only one copy refreshes at a time; no queue or Redis needed |
| Static files | Hashed file names and `Cache-Control: public, max-age=31536000, immutable` |
| Public pages | Signed-out catalog and title pages send `Cache-Control: public, max-age=60`, so a CDN can absorb spikes. Signed-in pages send `private, no-store` |
| Images | Posters resized on upload to 300 and 600 px WebP, served with `srcset` and `loading="lazy"` |
| N+1 queries | Each page runs a fixed number of queries, whatever the list length. A test counts queries per page |
| Slow queries | `log_min_duration_statement = 200ms` locally and in staging; `EXPLAIN ANALYZE` output goes into the pull request for any new list query |

## Rate limits

| What | Limit | Key |
| --- | --- | --- |
| Sign-in attempts | 10 per 15 minutes | IP and username, separately |
| Registrations | 5 per hour | IP |
| Writes (reviews, comments, votes, watchlist) | 30 per minute | user |
| Search suggestions | 60 per minute | IP |

With one copy the counters live in memory. With several, they move to a Postgres-backed store
(an `UNLOGGED` table), so limits hold across copies.

## Health and logs

- `GET /healthz` returns 200 while the process runs. `GET /readyz` returns 200 only if a
  `SELECT 1` succeeds within 1 second.
- JSON logs with `pino`: one line per request with method, path, status, duration and a request
  id that is also sent back as `X-Request-Id`. Passwords, cookies and tokens are redacted.
- The app shuts down cleanly on `SIGTERM`: stops accepting connections, finishes in-flight
  requests for up to 10 seconds, closes the pool.
