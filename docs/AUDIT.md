# Audit of the current code

Three problems block any growth: passwords stored as plain text, no sessions, and anyone can
change anyone's review. This audit covers `main` at commit `76f32f5`.

| # | Severity | Finding | Where | Fixed in |
| --- | --- | --- | --- | --- |
| 1 | Critical | Passwords are stored as plain text in the Firestore `users` collection | `services/movrev.js` `registerUser` | M1 |
| 2 | Critical | Sign-in downloads every user document to find a match, then forgets the result. No session is created, so "signed in" means nothing | `services/movrev.js` `Checker`, `index.js` `POST /login` | M1 |
| 3 | Critical | `PUT /review/:id` and `DELETE /review/:id` have no auth check. Any visitor can edit or delete any review | `index.js` | M1 |
| 4 | High | The Firebase web config is committed to a public repo. The web key is meant to be public, so the real exposure depends on Firestore security rules, which are not in the repo. If the rules are open, `users` (with passwords) is readable by anyone | `database/database.js` | M0 |
| 5 | High | No input validation or length limits on any form | `index.js` | M1 |
| 6 | Medium | A review stores a free-typed `movieName` with no link to a title or a user, and no rating | `services/movrev.js` `addReview` | M2, M3 |
| 7 | Medium | The catalog is hardcoded HTML, about 14 titles | `views/movies.ejs`, `views/series.ejs` | M2 |
| 8 | Medium | Write routes have no CSRF protection, no rate limits and no security headers | `index.js` | M1 |
| 9 | Low | Every nav link sets `target="_blank"`; "Hello, User" and "Logout" are fixed text; the review page background points at a missing `image/chains.jpg` | `views/*.ejs` | M2 |
| 10 | Low | Port fixed at 5000, no `.env`, no tests, no lint; `npm test` exits 1 | `index.js`, `package.json` | M0 |
| 11 | Low | A commented-out copy of the whole service file sits above the live code | `services/movrev.js` | M0 |
| 12 | Low | `body-parser` is imported but not listed in `package.json` (it only works because Express depends on it) | `index.js` | M0 |

## Action before M0

Check the Firestore security rules in the Firebase console. If `users` is readable without
sign-in, delete the collection now. Nothing in 2.0 reads it: accounts are recreated in Postgres
with hashed passwords.
