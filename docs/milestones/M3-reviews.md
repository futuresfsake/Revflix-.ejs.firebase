# M3: Ratings, comments, spoilers

**Goal:** reviews become ratings with optional text, people discuss them, and the best reviews
rise to the top.

**Branch:** `feat/m3-reviews`

**Done when:** the ranking functions pass their unit tests, and a spoiler review stays blurred
until clicked.

## Tasks

### Data
- [ ] Migration `005_ratings.sql`: `rating` and `has_spoilers` on `reviews`, unique
      (`user_id`, `title_id`), `title_id NOT NULL`
- [ ] Migration `006_social.sql`: `review_votes`, `comments`
- [ ] Migration `007_title_stats.sql`: materialized view with `review_count`, `avg_rating`,
      `bayes_rating`; unique index on `title_id`

### Reviews
- [ ] `POST /titles/:slug/reviews` upserts the user's review for that title
- [ ] Star input that works without JavaScript (radio buttons styled as stars) and by keyboard
- [ ] Title page: average, count, a bar per star level, the user's own review pinned first
- [ ] Sort options: Most helpful (default), Newest, Highest rated, Lowest rated

### Smart ranking (see [SMART_FEATURES.md](../SMART_FEATURES.md))
- [ ] `src/services/scoring.js`: `bayesian(v, R, C, m)`, `wilsonLower(up, n, z)`
- [ ] Top rated sort uses `bayes_rating` and a minimum of 3 reviews
- [ ] Reviews query orders by the Wilson bound

### Votes and comments
- [ ] `POST /reviews/:id/votes` with `helpful=true|false`; voting again changes the vote; no
      votes on your own review
- [ ] `POST /reviews/:id/comments`, `DELETE /comments/:id` (soft delete)
- [ ] Small script so votes update without a page reload; plain form post still works

### Spoiler guard
- [ ] "Contains spoilers" checkbox; blurred body with a "Show spoilers" button
- [ ] Phrase check on unmarked reviews returns the form once with a prompt
- [ ] Spoiler text is hidden from the page's meta description and from search snippets

### Stats refresher
- [ ] `src/jobs/refreshStats.js`: every 10 minutes, under `pg_try_advisory_lock`
- [ ] Refreshes after a write only through the timer, never inside a request

### Tests
- [ ] Unit: Bayesian and Wilson against hand-worked values (see the examples in SMART_FEATURES)
- [ ] Unit: spoiler phrases, 10 true and 10 false examples
- [ ] Route: one review per user per title; vote on own review is 403; deleted comment shows
      "comment removed"
- [ ] Two app instances running the refresher at once: only one refreshes
