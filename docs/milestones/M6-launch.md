# M6: Hardening and launch

**Goal:** prove the app holds up at 10,000 titles, finish the docs, and put it online.

**Branch:** `feat/m6-launch`

**Done when:** p95 is under 200 ms at 10,000 titles and 100,000 reviews, and the README setup
works on a clean machine.

## Tasks

### Performance
- [ ] `scripts/seed-large.js`: 10,000 titles, 5,000 users, 100,000 reviews, 300,000 votes, with
      realistic skew (a few titles get most reviews)
- [ ] `autocannon` runs against `/`, `/titles`, `/titles/:slug`, `/search?q=` with 50 connections
      for 30 seconds; results saved in `docs/perf/`
- [ ] `EXPLAIN ANALYZE` for each list query; add indexes where a sequential scan appears
- [ ] Precompute `title_similar` if similar titles exceed 20 ms

### Hardening
- [ ] Rate-limit store moved to Postgres if more than one instance will run
- [ ] Graceful shutdown on `SIGTERM`
- [ ] Log redaction checked: no passwords, cookies or CSRF tokens in logs
- [ ] Full-history gitleaks scan before the deploy
- [ ] Review every route against [SECURITY.md](../SECURITY.md)

### Launch
- [ ] Deploy target chosen (open question 2) and its setup written in `docs/DEPLOY.md`
- [ ] Production env variables set; `SESSION_SECRET` generated, at least 32 characters
- [ ] Migrations and seed run against production
- [ ] First admin created with `npm run make-admin`
- [ ] Old Firestore data deleted and the Firebase project closed
- [ ] Repository rename decided (open question 6)

### Docs
- [ ] README: screenshots, feature list, setup, link to the live site
- [ ] Every doc in `docs/` matches what was built
- [ ] `CHANGELOG.md`: 2.0.0 entry
- [ ] Tag `v2.0.0`

## After 2.0

Password reset by email, optional TMDB import, review reports and moderation queue, user
following and an activity feed.
