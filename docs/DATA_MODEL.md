# Data model

Nine Postgres tables and one materialized view replace the two Firestore collections. Every
review points at one user and one title, and the database enforces it.

```mermaid
erDiagram
  users ||--o{ reviews : writes
  users ||--o{ comments : writes
  users ||--o{ review_votes : casts
  users ||--o{ watchlist : keeps
  titles ||--o{ reviews : has
  titles ||--o{ title_tags : tagged
  tags ||--o{ title_tags : labels
  titles ||--o{ watchlist : listed
  reviews ||--o{ comments : has
  reviews ||--o{ review_votes : receives
```

## Tables

| Table | Columns | Constraints and indexes |
| --- | --- | --- |
| `users` | `id`, `username`, `email`, `password_hash`, `role`, `created_at` | `username`, `email` unique and case-insensitive (`citext`); `role` in (`member`, `admin`) |
| `titles` | `id`, `slug`, `kind`, `name`, `year`, `synopsis`, `poster_path`, `runtime_min`, `created_at`, `search_doc` | `slug` unique; `kind` in (`movie`, `series`); GIN on `search_doc`; trigram GIN on `name` |
| `tags` | `id`, `slug`, `label` | `slug` unique |
| `title_tags` | `title_id`, `tag_id` | primary key on both; index on `tag_id` |
| `reviews` | `id`, `user_id`, `title_id`, `rating`, `body`, `has_spoilers`, `created_at`, `updated_at` | unique (`user_id`, `title_id`); `rating` between 1 and 5; index (`title_id`, `created_at desc`) |
| `review_votes` | `review_id`, `user_id`, `helpful`, `created_at` | primary key on both |
| `comments` | `id`, `review_id`, `user_id`, `body`, `created_at`, `deleted_at` | index (`review_id`, `created_at`) |
| `watchlist` | `user_id`, `title_id`, `status`, `added_at`, `updated_at` | primary key on both; `status` in (`plan`, `watched`) |
| `session` | `sid`, `sess`, `expire` | the table `connect-pg-simple` expects; index on `expire` |

Foreign keys cascade on delete from `users` and `titles`, except that deleting a user keeps their
comments with `user_id` set to null and the text replaced by "comment removed", so threads stay
readable.

## First migration (sketch)

```sql
CREATE EXTENSION IF NOT EXISTS citext;
CREATE EXTENSION IF NOT EXISTS pg_trgm;

CREATE TABLE users (
  id            bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  username      citext NOT NULL UNIQUE CHECK (length(username) BETWEEN 3 AND 30),
  email         citext NOT NULL UNIQUE,
  password_hash text   NOT NULL,
  role          text   NOT NULL DEFAULT 'member' CHECK (role IN ('member', 'admin')),
  created_at    timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE titles (
  id          bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  slug        text NOT NULL UNIQUE,
  kind        text NOT NULL CHECK (kind IN ('movie', 'series')),
  name        text NOT NULL,
  year        int  CHECK (year BETWEEN 1890 AND 2100),
  synopsis    text NOT NULL DEFAULT '',
  poster_path text,
  runtime_min int,
  created_at  timestamptz NOT NULL DEFAULT now(),
  search_doc  tsvector GENERATED ALWAYS AS (
    setweight(to_tsvector('english', name), 'A') ||
    setweight(to_tsvector('english', synopsis), 'B')
  ) STORED
);
CREATE INDEX titles_search_idx ON titles USING gin (search_doc);
CREATE INDEX titles_name_trgm_idx ON titles USING gin (name gin_trgm_ops);

CREATE TABLE reviews (
  id           bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  user_id      bigint NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  title_id     bigint NOT NULL REFERENCES titles(id) ON DELETE CASCADE,
  rating       smallint NOT NULL CHECK (rating BETWEEN 1 AND 5),
  body         text NOT NULL DEFAULT '' CHECK (length(body) <= 5000),
  has_spoilers boolean NOT NULL DEFAULT false,
  created_at   timestamptz NOT NULL DEFAULT now(),
  updated_at   timestamptz NOT NULL DEFAULT now(),
  UNIQUE (user_id, title_id)
);
CREATE INDEX reviews_title_recent_idx ON reviews (title_id, created_at DESC);
```

The remaining tables follow the same pattern and land in the milestone that first needs them:
`tags` and `title_tags` in M2, `review_votes` and `comments` in M3, `watchlist` in M4.

## title_stats (M3, extended in M5)

A materialized view with one row per title, so catalog pages never compute averages per request.

| Column | Meaning |
| --- | --- |
| `title_id` | The title |
| `review_count` | Number of reviews |
| `avg_rating` | Plain mean rating |
| `bayes_rating` | Fair "Top rated" score, see [SMART_FEATURES.md](SMART_FEATURES.md) |
| `trend_score` | Recent activity score (M5) |

It has a unique index on `title_id`, so it can be refreshed with `REFRESH MATERIALIZED VIEW
CONCURRENTLY` without blocking reads.

## Migrations and seed data

- Migrations are numbered SQL files in `db/migrations/`, run in order by `npm run db:migrate`
  and recorded in a `schema_migrations` table. A merged migration is never edited; a fix is a new
  file.
- `npm run db:seed` loads the 14 titles from 1.0, their synopses, and the existing poster images.
  It is safe to run twice (`ON CONFLICT (slug) DO NOTHING`).
- Firestore reviews are not migrated by default, because they have no owner. See
  [OPEN_QUESTIONS.md](OPEN_QUESTIONS.md).
