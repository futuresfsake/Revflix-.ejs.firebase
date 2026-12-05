# Decisions

One entry per decision, newest first. A decision is only changed by a new entry that replaces it.

## 2026-12-05: Smart features run in Postgres, not an AI service

**Decision:** recommendations, search, ranking, trending and the spoiler check are SQL and small
pure functions.
**Why:** no API keys, no cost, no outside service to fail, and every result can be explained and
tested. The catalog is small enough that simple scoring works well.
**Revisit if:** the catalog passes about 50,000 titles or recommendations stop feeling relevant.

## 2026-12-05: Postgres replaces Firestore

**Decision:** move all data to Postgres with numbered SQL migrations.
**Why:** reviews, votes, comments and watchlists are relational. Postgres gives foreign keys,
unique constraints (one review per user per title), full-text and trigram search, and
materialized views. Free hosted options exist (for example Neon), and it runs locally.
**Cost:** existing Firestore reviews have no owner and are not carried over by default.

## 2026-12-05: Keep Express and server-rendered EJS

**Decision:** no rewrite to a front-end framework.
**Why:** the 1.0 code is Express and EJS, server rendering keeps pages fast and simple, and the
goals are about data, security and features, not a new UI stack.
**Cost:** richer interactions (live suggestions, voting without reload) use small page scripts.

## 2026-12-05: Same repository, one pull request per milestone

**Decision:** 2.0 is built in this repository on milestone branches.
**Why:** keeps the project's full history, from first-year version to 2.0, in one place.
