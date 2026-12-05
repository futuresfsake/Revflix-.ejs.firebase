# Security

Every route that changes data checks four things in order: signed in, CSRF token valid, input
valid, caller owns the row. A route test covers each check on each write route.

## Threats and controls

| Threat | Control |
| --- | --- |
| Stolen password database | bcrypt, cost 12. No plain-text or reversible storage. The old Firestore `users` collection is deleted |
| Session theft | Cookies are `httpOnly`, `sameSite=lax`, and `secure` in production. Session id regenerated at sign-in and sign-out. 7-day idle expiry |
| Brute-force sign-in | Rate limits per IP and per username; the same message for unknown user and wrong password; bcrypt runs even for unknown users so timing does not reveal which accounts exist |
| Editing someone else's data | Ownership enforced in the service query (`WHERE id = $1 AND user_id = $2`), not only by hiding buttons |
| CSRF | A random token per session, sent as a hidden form field or `X-CSRF-Token` header, checked on every `POST`, `PUT`, `PATCH` and `DELETE` with a constant-time compare |
| SQL injection | Parameterised queries only. A semgrep rule fails CI on SQL built with string concatenation or template literals |
| Cross-site scripting | User text is rendered only with EJS `<%= %>`. `<%- %>` is allowed for partials only. Content-Security-Policy via `helmet` with no inline scripts |
| Open redirects | `?next=` after sign-in accepts only paths that start with a single `/` |
| Malicious uploads | Type checked from the file bytes, not the extension; re-encoded by `sharp`; random file names; 2 MB cap; served from a path that never executes code |
| Secrets in the repo | All config from environment variables; `.env` ignored; gitleaks in a pre-commit hook and in CI |
| Vulnerable packages | `npm audit --omit=dev` in CI fails on high or critical; Dependabot opens weekly updates |
| Admin abuse | `/admin` behind a role check. The first admin is made by `npm run make-admin -- <username>` on the server, never by a form |

## Headers

`helmet` defaults, plus:

```
Content-Security-Policy: default-src 'self'; img-src 'self' data:; style-src 'self' https://fonts.googleapis.com; font-src 'self' https://fonts.gstatic.com; script-src 'self'; form-action 'self'; frame-ancestors 'none'
Referrer-Policy: strict-origin-when-cross-origin
```

Fonts move to self-hosted files in M2, after which the Google Fonts entries are removed.

## Before every commit and pull request

1. gitleaks on staged files (pre-commit hook) and the full branch (CI).
2. `npm run lint` with `eslint-plugin-security`, and semgrep with `p/nodejs` plus the local rules.
3. `npm audit --omit=dev`, reported separately from dev dependencies.
4. Read the diff for auth, injection and data-exposure problems, not only the tool output.
5. Check that no `.env`, key, real personal data or local path is tracked.

## Reporting a problem

Open a private security advisory on the GitHub repository rather than a public issue.
