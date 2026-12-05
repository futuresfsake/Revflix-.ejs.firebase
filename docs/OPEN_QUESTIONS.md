# Open questions

Each answer becomes an entry in [DECISIONS.md](DECISIONS.md).

| # | Question | Options | Needed by |
| --- | --- | --- | --- |
| 1 | Are the Firestore security rules open today? | If yes, delete the `users` collection now | Before M0 |
| 2 | Where does the live demo run? | Render free web service + Neon free Postgres; or local only | M6 (M0 if a demo is wanted early) |
| 3 | Keep the old Firestore reviews? | Drop them; or import them under a read-only "legacy" account | M3 |
| 4 | How does the catalog grow? | Hand-entered titles only; or an optional import from TMDB's free API (needs a free key and their attribution notice) | M2 |
| 5 | Visual direction for the redesign | Keep the red-and-black Creepster look; or a new identity agreed before M2 | M2 |
| 6 | Repository name | Keep `Revflix-.ejs.firebase`; or rename to `revflix` once Firebase is gone (GitHub redirects the old URL) | M6 |
