# Features

Four feature sets ship in order, each usable on its own: accounts, then the catalog, then ratings
and comments, then watchlist and search. Smart features are in
[SMART_FEATURES.md](SMART_FEATURES.md).

Signed-out visitors can browse and read everything. Writing anything needs an account.

## Accounts and ownership (M1)

- Register with username (3 to 30 characters, letters, digits, `_`), email and password
  (at least 10 characters, checked against a short list of common passwords).
- Sign in with username or email. Wrong username and wrong password show the same message.
- Sign out destroys the session. The nav shows the signed-in username and a sign-out button.
- Only a review's author, or an admin, can edit or delete it. Anyone else gets 403.

## Catalog (M2)

- `/titles` lists titles, 24 per page, with filters for type, subgenre and decade, sorted by
  newest, top rated or most reviewed. Filters live in the URL, so a filtered list can be shared.
- `/titles/:slug` shows poster, synopsis, year, runtime, tags, average rating, a rating
  breakdown (count per star), reviews and similar titles (M5).
- Home shows Featured, Trending this week (M5), Top rated and New reviews, all from queries.
- Admins add and edit titles and tags at `/admin/titles`. Poster uploads: JPEG, PNG or WebP,
  under 2 MB.
- The 1.0 "Movies" and "Series" pages become `/titles?kind=movie` and `/titles?kind=series`.
  The old URLs redirect there.

## Ratings, comments, spoilers (M3)

- A review is a 1 to 5 star rating plus optional text up to 5,000 characters. One per user per
  title: reviewing again edits the existing one.
- Comments on a review, up to 1,000 characters, oldest first. Authors delete their own; the thread
  then shows "comment removed".
- "Helpful" and "Not helpful" votes on other people's reviews. Reviews sort helpful-first by
  default, with "Newest" and "Highest rated" as options.
- A "Contains spoilers" checkbox blurs the review until a reader clicks "Show spoilers".

## Watchlist and search (M4)

- "Plan to watch" adds a title to the watchlist; "Watched" moves it. Writing a review marks a
  title watched.
- `/me` shows the watchlist in two tabs, the user's reviews, and their stats (titles watched,
  average rating given, favourite subgenre).
- `/u/:username` is the public version: reviews and watched list, no email.
- A search box in the nav suggests titles as you type, from the third character, and `/search`
  shows full results with matching words highlighted.

## Routes

| Method | Path | Auth | Milestone |
| --- | --- | --- | --- |
| GET | `/` | none | M2 |
| GET, POST | `/register` | signed out | M1 |
| GET, POST | `/login` | signed out | M1 |
| POST | `/logout` | signed in | M1 |
| GET | `/titles` | none | M2 |
| GET | `/titles/:slug` | none | M2 |
| POST | `/titles/:slug/reviews` | signed in | M3 |
| PATCH, DELETE | `/reviews/:id` | owner or admin | M1 (moved to titles in M3) |
| POST | `/reviews/:id/votes` | signed in, not owner | M3 |
| POST | `/reviews/:id/comments` | signed in | M3 |
| DELETE | `/comments/:id` | owner or admin | M3 |
| PUT, DELETE | `/watchlist/:titleSlug` | signed in | M4 |
| GET | `/me` | signed in | M4 |
| GET | `/u/:username` | none | M4 |
| GET | `/search`, `/search/suggest` | none | M4 |
| GET, POST | `/admin/titles`, `/admin/titles/:slug` | admin | M2 |
| GET | `/healthz`, `/readyz` | none | M0 |

Forms that need PATCH or DELETE send a hidden `_method` field, handled by a small middleware, so
every action also works without JavaScript.
