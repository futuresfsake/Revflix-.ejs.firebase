# M5: Recommendations and trending

**Goal:** the site suggests what to watch next, both for a title and for each person, and shows
what is getting attention this week.

**Branch:** `feat/m5-recommendations`

**Done when:** a user with 3 or more ratings sees a For you row that contains no title they have
already rated.

## Tasks

### Similar titles
- [ ] `src/services/recommend.js`: `similarTo(titleId, limit)` using tag overlap and co-liked
      ratings, weights from `src/config/scoring.js`
- [ ] "If you liked this" row on each title page, 6 titles, excluding the title itself
- [ ] When the catalog passes 2,000 titles, precompute into `title_similar` in the stats job
      (decision recorded in DECISIONS.md when it happens)

### For you
- [ ] `forUser(userId, limit)`: sum of similarity to the user's 4- and 5-star titles, excluding
      rated and watched titles, small boost for Plan to watch
- [ ] Home page row for signed-in users with 3 or more ratings; Trending in that slot otherwise,
      with a prompt to rate a few titles
- [ ] Each recommendation shows one line of why: "Because you rated Hereditary 5 stars"

### Trending
- [ ] Add `trend_score` to `title_stats` (new migration recreating the view)
- [ ] Event weights and half-life from `src/config/scoring.js`
- [ ] "Trending this week" row on the home page, 12 titles

### Tests
- [ ] Unit: Jaccard on hand-made tag sets; decay weight at 0, 3 and 6 days is 1, 0.5, 0.25
- [ ] Fixture with 5 users and 10 titles where the right answer is known by hand
- [ ] For you never returns a title the user rated or marked watched
- [ ] A user with 2 ratings sees Trending, not For you
