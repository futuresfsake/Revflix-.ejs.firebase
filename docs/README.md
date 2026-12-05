# RevFlix 2.0 docs

RevFlix started as my first web project: a horror movie review site on Express, EJS and Firebase.
RevFlix 2.0 turns it into a multi-user review platform on Express, EJS and Postgres, with real
accounts, a catalog stored in the database, and recommendations computed inside Postgres.

These docs are the plan. Code follows them milestone by milestone.

## Start here

| Doc | What it answers |
| --- | --- |
| [PLAN.md](PLAN.md) | What 2.0 is, the goals, the non-goals, and the milestone order |
| [AUDIT.md](AUDIT.md) | What is wrong with the current code, ranked by severity |
| [ARCHITECTURE.md](ARCHITECTURE.md) | How the app is layered, the folder layout, configuration |
| [DATA_MODEL.md](DATA_MODEL.md) | Every table, key, constraint and index |
| [FEATURES.md](FEATURES.md) | What users can do, page by page and route by route |
| [SMART_FEATURES.md](SMART_FEATURES.md) | Ranking, search, recommendations, trending, spoiler guard, with the formulas and SQL |
| [SCALABILITY.md](SCALABILITY.md) | How it runs as several copies and stays fast as data grows |
| [SECURITY.md](SECURITY.md) | Threats and the control for each one |
| [TESTING.md](TESTING.md) | Tests, CI, hooks, branching and the pull request checklist |
| [DECISIONS.md](DECISIONS.md) | Decisions made so far, dated, with the reason |
| [OPEN_QUESTIONS.md](OPEN_QUESTIONS.md) | Questions still to settle |

## Milestone plans

Each milestone is one branch and one pull request that leaves the site working.

| Milestone | Plan | Done when |
| --- | --- | --- |
| M0 Foundation | [milestones/M0-foundation.md](milestones/M0-foundation.md) | The app starts from `.env`, `npm test` passes in CI, no Firebase import is left |
| M1 Accounts and ownership | [milestones/M1-accounts.md](milestones/M1-accounts.md) | A non-owner gets 403 on edit and delete; the 11th sign-in try in 15 minutes is blocked |
| M2 Catalog and new look | [milestones/M2-catalog.md](milestones/M2-catalog.md) | No title text is left in EJS templates; every page works at 360 px wide |
| M3 Ratings, comments, spoilers | [milestones/M3-reviews.md](milestones/M3-reviews.md) | Ranking functions pass their unit tests; a spoiler review stays blurred until clicked |
| M4 Watchlist and search | [milestones/M4-watchlist-search.md](milestones/M4-watchlist-search.md) | A search for "heredetary" returns Hereditary first |
| M5 Recommendations and trending | [milestones/M5-recommendations.md](milestones/M5-recommendations.md) | A user with 3+ ratings sees a For you row with nothing they already rated |
| M6 Hardening and launch | [milestones/M6-launch.md](milestones/M6-launch.md) | p95 under 200 ms at 10,000 titles and 100,000 reviews; setup works on a clean machine |
