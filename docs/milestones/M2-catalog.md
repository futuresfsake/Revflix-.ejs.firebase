# M2: Catalog and new look

**Goal:** titles come from the database, each has its own page, admins manage them, and the site
gets a designed look that works on a phone.

**Branch:** `feat/m2-catalog`

**Done when:** no title text is left in EJS templates, and every page works at 360 px wide.

## Tasks

### Data
- [ ] Migration `004_tags.sql`: `tags`, `title_tags`
- [ ] Seed subgenre tags (slasher, supernatural, psychological, folk horror, found footage,
      zombie, creature, survival) and tag the 14 seed titles

### Catalog pages
- [ ] `src/services/titles.js`: `list(filters, cursor)`, `getBySlug`, `create`, `update`
- [ ] `GET /titles`: filters `kind`, `tag`, `decade`; sort `new`, `top`, `reviews`; 24 per page,
      keyset pagination; filters kept in the query string
- [ ] `GET /titles/:slug`: poster, synopsis, year, runtime, tags, reviews; 404 for unknown slugs
- [ ] Home page sections from queries: Featured (admin-picked), Top rated, New reviews
- [ ] `/movies` and `/series` redirect (301) to `/titles?kind=movie` and `/titles?kind=series`
- [ ] `/review` redirects to `/titles`; reviews are now written from a title page

### Admin
- [ ] `/admin/titles`: list, create, edit, set tags, set Featured
- [ ] Poster upload: `multer` in memory, 2 MB cap, type sniffed from bytes, `sharp` to 300 and
      600 px WebP, random file name in `UPLOAD_DIR`

### Redesign
- [ ] Agree the visual direction before building (open question 5): fonts, palette with hex
      values, one signature detail
- [ ] Shared layout and partials: nav, footer, title card, review card, pagination, flash
- [ ] Self-host fonts; drop the Google Fonts and boxicons CDN links
- [ ] Designed states: hover, focus, disabled, empty lists, no search results, 404, 500
- [ ] Mobile layout at 360 px: nav collapses, title grid goes to 2 columns
- [ ] Alt text from the title name on every poster

### Tests
- [ ] Filters and sort return the right titles in the right order
- [ ] Pagination: no duplicates or gaps across pages
- [ ] Admin routes return 403 for members; upload rejects a renamed text file
- [ ] Query count for `/titles` stays fixed for 24 or 1 results

## Out of scope

Ratings and the rating breakdown arrive in M3; Similar titles in M5.
