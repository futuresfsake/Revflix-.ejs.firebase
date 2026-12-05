# M1: Accounts and ownership

**Goal:** real accounts. Every review has an owner, and only the owner or an admin can change it.

**Branch:** `feat/m1-accounts`

**Done when:** tests show a non-owner gets 403 on edit and delete, and the 11th sign-in attempt
within 15 minutes is blocked.

## Tasks

### Sessions and middleware
- [ ] `express-session` with `connect-pg-simple`; migration `002_session.sql`
- [ ] Cookie settings from [SECURITY.md](../SECURITY.md); `secure` when `NODE_ENV=production`
- [ ] `trust proxy` from `TRUST_PROXY`
- [ ] `helmet` with the Content-Security-Policy in [SECURITY.md](../SECURITY.md)
- [ ] CSRF middleware: token per session, checked on unsafe methods, `res.locals.csrfToken` for views
- [ ] `_method` override middleware for forms (PATCH and DELETE)
- [ ] Flash messages stored in the session
- [ ] `res.locals.currentUser` for every view

### Accounts
- [ ] `src/services/users.js`: `register`, `authenticate`, `findById`
- [ ] Passwords hashed with `bcryptjs` cost 12; at least 10 characters; reject the 1,000 most
      common passwords (list kept in `src/config/`)
- [ ] `zod` schemas for register and sign-in
- [ ] `POST /register` signs the user in and redirects home
- [ ] `POST /login` regenerates the session id; supports a safe `?next=`
- [ ] `POST /logout` destroys the session
- [ ] `requireAuth` and `requireRole('admin')` middleware
- [ ] `npm run make-admin -- <username>`

### Ownership
- [ ] Migration `003_review_owner.sql`: `reviews.user_id NOT NULL` (reviews without an owner are
      removed or moved to the legacy account, per open question 3)
- [ ] Review create sets `user_id` from the session, never from the form
- [ ] Edit and delete queries include `AND user_id = $2` unless the caller is an admin; zero rows
      changed returns 403 or 404
- [ ] Edit and Delete buttons render only for the owner

### Rate limits
- [ ] Sign-in: 10 per 15 minutes per IP and per username
- [ ] Register: 5 per hour per IP
- [ ] Writes: 30 per minute per user

### Views
- [ ] Nav shows the username and a sign-out button, or Sign in and Register
- [ ] Remove `target="_blank"` from nav links
- [ ] Forms show validation errors next to the field and keep what the user typed (except passwords)

### Tests
- [ ] Register: success, duplicate username, duplicate email in other case, weak password
- [ ] Sign-in: success, wrong password and unknown user give the same message, 11th attempt is 429
- [ ] For each write route: signed out, bad CSRF, invalid input, non-owner (403), owner, admin
- [ ] Session id changes after sign-in

## Out of scope

Password reset by email needs a mail provider; it is listed for after 2.0.
