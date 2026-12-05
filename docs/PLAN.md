# Plan

RevFlix 2.0 keeps Express and server-rendered EJS, replaces Firestore with Postgres, and ships in
seven milestones. Each milestone is one pull request that leaves the site working.

## Where it is today

- Express 4 + EJS, data in Firebase Firestore, 2 commits on `main`.
- Six pages: home, movies, series, review, login, register.
- About 14 titles typed directly into `views/movies.ejs` and `views/series.ejs`.
- One review form with add, edit and delete. Reviews are a free-typed movie name and some text.
- Sign-up and sign-in exist, but there are no sessions, passwords are stored as plain text, and
  anyone can edit or delete any review. See [AUDIT.md](AUDIT.md).

## Goals

1. Every review belongs to a signed-in user and a catalog title. Only its author (or an admin)
   can edit or delete it.
2. The catalog lives in the database: one page per title, filters by type, subgenre and decade.
3. People rate titles 1 to 5, comment on reviews, mark reviews helpful, and keep a watchlist.
4. Smart features run as SQL in Postgres: fair "Top rated", helpful-first reviews, typo-tolerant
   search, similar titles, a personal "For you" row, "Trending this week" and a spoiler guard.
   No paid service, no API key. See [SMART_FEATURES.md](SMART_FEATURES.md).
5. The app runs as several copies behind a load balancer with no code changes.
6. Tests, CI, a security check and updated docs land with every milestone.

## Non-goals

- No rewrite to React, Next.js or a single-page app. Pages stay server-rendered.
- No paid APIs, no hosted AI model, no third-party sign-in in 2.0.
- No mobile app. The site gets a designed mobile layout instead.

## Milestones

```mermaid
flowchart TD
  M0[M0 Foundation] --> M1[M1 Accounts and ownership]
  M1 --> M2[M2 Catalog and new look]
  M2 --> M3[M3 Ratings, comments, spoilers]
  M3 --> M4[M4 Watchlist and search]
  M4 --> M5[M5 Recommendations and trending]
  M5 --> M6[M6 Hardening and launch]
```

| # | Scope | Done when |
| --- | --- | --- |
| M0 | Postgres, numbered migrations, seed of the 14 titles, env config, Firebase removed, CI | The app starts from `.env`, `npm test` passes in CI, no Firebase import is left |
| M1 | bcrypt passwords, sessions in Postgres, CSRF tokens, security headers, rate limits, ownership checks | Tests show a non-owner gets 403 on edit and delete, and the 11th sign-in try is blocked |
| M2 | Titles from the database, `/titles` filters and pages, `/titles/:slug`, admin title editor, redesign | No title text is left in EJS templates and every page works at 360 px wide |
| M3 | Star ratings, one review per title, comments, helpful votes, fair Top rated, spoiler blur | Ranking functions pass their unit tests and a spoiler review stays blurred until clicked |
| M4 | Plan to watch and Watched lists, `/me` profile, full-text and typo-tolerant search with suggestions | A search for "heredetary" returns Hereditary first |
| M5 | Similar titles, For you row, Trending this week, `title_stats` refresher | A user with 3 or more ratings sees a For you row with no title they already rated |
| M6 | Load test, docs, deploy, old Firestore data deleted | p95 under 200 ms at 10,000 titles and 100,000 reviews; README setup works on a clean machine |

M1 gates everything after it: every later feature needs a signed-in owner.

## Ways of working

- One branch per milestone (`feat/m1-accounts`), one pull request, merged with a merge commit.
- Each pull request updates the docs it touches and adds an entry to [DECISIONS.md](DECISIONS.md)
  for any choice that changes the plan.
- The checks in [TESTING.md](TESTING.md) run on every push.
