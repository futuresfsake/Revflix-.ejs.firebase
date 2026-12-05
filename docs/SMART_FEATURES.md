# Smart features

Seven smart features run as SQL inside Postgres. None needs an AI service, an API key or a paid
plan, and each one is a pure function or a single query that can be unit tested.

| Feature | What the user sees | Milestone |
| --- | --- | --- |
| Fair Top rated | Two 5-star reviews do not outrank 200 reviews averaging 4.6 | M3 |
| Helpful-first reviews | The most useful reviews come first, not just the newest | M3 |
| Spoiler guard | Spoiler reviews are blurred; a nudge if a review looks like a spoiler but is not marked | M3 |
| Typo-tolerant search | "heredetary" finds Hereditary; "cult" finds titles whose synopsis mentions a cult | M4 |
| Similar titles | "If you liked this" row on each title page | M5 |
| For you | A personal row on the home page once a user has 3 or more ratings | M5 |
| Trending this week | Titles getting attention now, not all-time favourites | M5 |

Every weight and threshold below lives in `src/config/scoring.js`, so tuning never touches a query.

## Fair Top rated: Bayesian average

A title's score is pulled toward the site-wide mean until it has enough reviews to stand on its
own. With `v` reviews averaging `R`, site mean `C`, and `m = 5`:

```
score = (v / (v + m)) * R + (m / (v + m)) * C
```

A title with two 5-star reviews and a site mean of 3.4 scores (2/7)·5 + (5/7)·3.4 = 3.86.
A title with 200 reviews averaging 4.6 scores 4.57. The second ranks higher.

Top rated lists also require at least 3 reviews.

## Helpful-first reviews: Wilson lower bound

Sorting by "helpful minus not helpful" favours old reviews; sorting by the helpful share favours
a review with one vote. The lower bound of the Wilson score interval handles both. With `n`
votes, `p` the helpful share and `z = 1.96` (95%):

```
(p + z²/2n − z·sqrt(p(1−p)/n + z²/4n²)) / (1 + z²/n)
```

A review with 1 helpful vote out of 1 scores 0.21; one with 40 out of 50 scores 0.67.
Reviews with no votes score 0 and sort by date among themselves.

The score is computed in SQL in the reviews query, so it needs no stored column:

```sql
SELECT r.*,
  CASE WHEN v.n = 0 THEN 0 ELSE
    (v.p + 1.9208 / v.n - 1.96 * sqrt((v.p * (1 - v.p) + 0.9604 / v.n) / v.n))
    / (1 + 3.8416 / v.n)
  END AS wilson
FROM reviews r
CROSS JOIN LATERAL (
  SELECT count(*)::float AS n,
         coalesce(avg(helpful::int), 0)::float AS p
  FROM review_votes WHERE review_id = r.id
) v
WHERE r.title_id = $1
ORDER BY wilson DESC, r.created_at DESC
LIMIT 20;
```

## Spoiler guard

1. The author ticks "Contains spoilers". The review is stored with `has_spoilers = true` and shown
   blurred, with a "Show spoilers" button.
2. If the box is not ticked, the service scans the text for phrases such as "the ending",
   "turns out", "the killer is", "dies at", "twist". On a match the form comes back once with
   "This might contain spoilers. Mark it?" The author decides; nothing is blocked.
3. The phrase list is in `src/config/scoring.js` and unit tested with real-looking examples in
   both directions.

## Typo-tolerant search

Two signals are combined, so exact words rank first and near-misses still appear:

- Full-text search on `titles.search_doc` (name weighted above synopsis), ranked with `ts_rank`.
- Trigram similarity on `titles.name` from the `pg_trgm` extension, which catches typos.

```sql
SELECT t.slug, t.name,
  ts_rank(t.search_doc, websearch_to_tsquery('english', $1)) * 2
  + similarity(t.name, $1) AS score
FROM titles t
WHERE t.search_doc @@ websearch_to_tsquery('english', $1)
   OR t.name % $1
ORDER BY score DESC
LIMIT 20;
```

Suggestions while typing use only the trigram part, limited to 6 results, and start at the third
character. Tag labels are searched too, so "slasher" returns titles tagged slasher.

## Similar titles

For a title A, each candidate title B gets:

```
similar(A, B) = 0.6 · tag_overlap(A, B) + 0.4 · co_liked(A, B)
```

- `tag_overlap` is the Jaccard index of their tags: shared tags divided by all tags of either.
- `co_liked` is the share of users who rated A 4 or 5 and also rated B 4 or 5, out of everyone
  who rated A 4 or 5. With fewer than 5 such users it counts as 0, so tags decide alone.

The top 6 are shown. With a small catalog this runs per request in a few milliseconds; at
10,000 titles it moves into a `title_similar` table rebuilt by the stats refresher.

## For you

For a user with 3 or more ratings:

1. Take the titles they rated 4 or 5.
2. Score every title they have not rated and not marked watched by the sum of its similarity to
   those titles.
3. Add a small boost for titles on their "Plan to watch" list, and show the top 12.

Users with fewer than 3 ratings see Trending this week in that slot, with a line inviting them to
rate a few titles.

## Trending this week

Each event in the last 14 days adds a weight that halves every 3 days:

```
trend = Σ w · 2^(−age_in_days / 3)
```

| Event | Weight |
| --- | --- |
| Review written | 3 |
| Added to a watchlist | 2 |
| Helpful vote on one of its reviews | 1 |

The score is a column of `title_stats`, refreshed every 10 minutes
(see [SCALABILITY.md](SCALABILITY.md)).
