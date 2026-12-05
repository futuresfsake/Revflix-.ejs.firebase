# M4: Watchlist and search

**Goal:** people track what they have seen and want to see, and find any title even when they
misspell it.

**Branch:** `feat/m4-watchlist-search`

**Done when:** a search for "heredetary" returns Hereditary first.

## Tasks

### Watchlist
- [ ] Migration `008_watchlist.sql`
- [ ] `PUT /watchlist/:titleSlug` with `status=plan|watched`; `DELETE` removes it
- [ ] Writing a review sets the status to `watched` in the same transaction
- [ ] Buttons on title cards and title pages show the current state

### Profiles
- [ ] `GET /me`: Plan to watch and Watched tabs, own reviews, stats (titles watched, average rating
      given, most-watched subgenre)
- [ ] `GET /u/:username`: public reviews and watched list; never shows email
- [ ] Usernames link to profiles everywhere they appear

### Search (see [SMART_FEATURES.md](../SMART_FEATURES.md))
- [ ] Migration `009_search.sql`: `search_doc` column and GIN index if not already present,
      trigram index on `titles.name` and `tags.label`
- [ ] `src/services/search.js`: `search(q, cursor)` and `suggest(q)`
- [ ] `GET /search?q=`: results with the matched words highlighted (`ts_headline`), escaped
      before rendering
- [ ] `GET /search/suggest?q=`: JSON, up to 6 titles, from the third character, rate limited
- [ ] Search box in the nav: a plain form, enhanced with suggestions by a small script with
      keyboard support (arrow keys, Enter, Escape)

### Tests
- [ ] "heredetary" returns Hereditary first; "shinning" returns The Shining; "cult" matches
      synopsis text; "slasher" matches the tag
- [ ] Queries with quotes, `%`, `_` and SQL keywords are handled safely
- [ ] `/u/:username` response contains no email address
- [ ] Watchlist routes: signed out redirects to sign-in; status changes are idempotent
