# Backend audit

**Date:** 2026-12-29
**Commit:** `eee881c` (`main`)
**Scope:** `semakazi-backend`, plus the frontend and deployment docs where they affect backend security

## Summary

The README's claim holds for core features: auth, profiles, reviews, badges, proof of work and job requests all work, and **every endpoint that needs authorisation enforces it on the server**. No way to bypass authorisation was found.

The backend is **not ready for public launch**. Six high-priority issues need fixing first:

| ID | Issue |
| --- | --- |
| H1 | Login has no rate limit, and password hashing blocks the whole server |
| H2 | Production accepts a weak or placeholder `JWT_SECRET` |
| H3 | Any user can hide any review, including a fundi hiding their own bad ones |
| H4 | One client can post unlimited reviews of the same fundi |
| H5 | There is no migration system, and an older database breaks |
| H6 | A dependency that parses every JSON request has a known denial-of-service flaw |

## Method

All backend source and tests were read. The API was then run on Node 20.20.2 in an isolated copy with throwaway databases, and probed over HTTP. Findings marked **Reproduced** were observed at runtime; **Source** means established by reading code or configuration only.

Not covered: the live Render deployment and its settings, real S3 backups, the Docker image build, and load testing beyond a small local probe.

## What works

- **Structure:** Express app with six route modules, a JSON 404 handler and a central error handler that does not leak stack traces.
- **Passwords:** bcrypt with cost 10. Hashes are never returned by the API.
- **Tokens:** Expired, malformed and unsigned (`alg: none`) tokens are all rejected.
- **SQL injection:** Every query binds user input as parameters. An injection attempt through search returned no rows.
- **Database:** Foreign keys and WAL mode are on. `CHECK` constraints cover roles, ratings and request status, and duplicate endorsements are blocked by a `UNIQUE` constraint.
- **Admin token:** Production requires at least 32 characters, rejects the development value, and compares in constant time.
- **Demo data:** Seeding known passwords is refused in production.
- **Backups:** Snapshots are integrity-checked, and the restore round trip passes its tests.
- **Stored XSS:** The frontend escapes API values and only renders `https:` image URLs.
- **Secrets:** `.env` and database files are ignored by git. A pattern search of the history found only placeholder values.

## Endpoint authorisation

Results are HTTP status codes from live requests. "Wrong user" means the wrong role or someone other than the owner.

| Endpoint | Rule | No token | Bad token | Wrong user |
| --- | --- | --- | --- | --- |
| `PUT /api/profiles/:id` | Owner | 401 | 401 | 403 |
| `POST /api/proof-of-work` | Fundi | 401 | 401 | 403 |
| `DELETE /api/proof-of-work/:id` | Owner | 401 | 401 | 403 |
| `POST /api/reviews/:fundiId` | Client | 401 | 401 | 403 |
| `POST /api/reviews/:id/flag` | Any user | 401 | 401 | n/a (see H3) |
| `POST /api/badges/:userId` | Any user except the recipient | 401 | 401 | n/a |
| `POST /api/requests` | Client | 401 | 401 | 403 |
| `GET /api/requests/incoming` | Fundi, own only | 401 | 401 | 403 |
| `GET /api/requests/outgoing` | Client, own only | 401 | 401 | 403 |
| `PUT /api/requests/:id/status` | Fundi who received it | 401 | 401 | 403 |
| `GET /api/reviews/moderation/flagged` | Admin token | 403 | 403 | 403 |
| `DELETE /api/reviews/:id` | Admin token | 403 | 403 | 403 |

Public by design: `GET /api/health`, `POST /api/auth/register`, `POST /api/auth/login`, `GET /api/profiles`, `GET /api/profiles/:id`, `GET /api/proof-of-work/:userId`, `GET /api/reviews/:fundiId` and `GET /api/badges/:userId`.

## High priority: fix before launch

### H1. No rate limiting, and password hashing blocks the server

**Reproduced.** 60 wrong passwords in a row for one account were all processed, with no lockout or `429`. Registration, reviews, flags and requests are also unlimited.

Login and registration use synchronous bcrypt (`src/routes/auth.js:32`, `:52`), which stops the server handling anything else. With 20 logins in flight, `/api/health` took about 2.5 seconds on the test machine. A small flood of logins could make the API unusable.

**Fix:** Add per-IP and per-account limits on login, a per-IP limit on registration, and looser limits on other writes. Configure Express `trust proxy` for Render so limits see real client IPs. Switch to the async `bcrypt.hash` and `bcrypt.compare`.

### H2. Production accepts a weak `JWT_SECRET`

**Reproduced.** Production checks only that the secret is present (`src/config.js:11`). It started with `your-long-random-secret`, the value published in `.env.example`. Anyone who knows or guesses the secret can forge a token for any user.

**Fix:** Apply the `ADMIN_TOKEN` rules: at least 32 characters, and reject the development and example values. Confirm the deployed secret is strong, and rotate it if not. Rotation logs everyone out.

### H3. Any user can hide any review

**Reproduced.** A fundi flagged their own 1-star review, and it disappeared from public view immediately (`src/routes/reviews.js:62`). One flag is enough, no reporter is recorded, and no endpoint restores a review. An admin can only delete it.

This undermines the ratings that SemaKazi is built on.

**Fix:** Record each report with its reporter and reason. Keep the review visible until an admin acts, or until several separate users report it. Do not let a fundi's own report hide a review. Add an admin restore endpoint.

### H4. Unlimited reviews per client

**Reproduced.** One client posted three 5-star reviews for the same fundi without any job request. All three count towards the average. Emails are not verified either, so creating extra accounts is easy.

The PRD accepts not verifying that a hire took place, but not repeat reviews by one person.

**Fix:** Add `UNIQUE(fundi_id, reviewer_id)` after cleaning up existing duplicates, and return `409` or allow editing. Consider requiring an accepted job request.

### H5. No database migrations

**Reproduced.** The schema is applied with `CREATE TABLE IF NOT EXISTS` on startup (`src/db/index.js:17`), which never alters existing tables. A database created with the original schema (`b06d211`) still opens without error, but review queries then fail with `no such column: flagged`.

Any future schema change, including the fix for H4, would silently not reach production.

**Fix:** Add numbered migrations tracked with `PRAGMA user_version`, each run in a transaction at startup, with a test that upgrades an old database. Do this before H3 and H4.

### H6. Vulnerable dependencies

**Reproduced with `npm audit`.** The exploits themselves were not attempted.

| Package | Severity | Issue |
| --- | --- | --- |
| `body-parser` 1.20.8 | High | Denial of service through compressed request bodies ([GHSA-27r3-jxmh-p828](https://github.com/advisories/GHSA-27r3-jxmh-p828)) |
| `semver` | Moderate | Slow regular expression in range parsing ([GHSA-rfgr-cjwv-66j6](https://github.com/advisories/GHSA-rfgr-cjwv-66j6)) |

`body-parser` handles every JSON request, so this one matters.

**Fix:** Run `npm audit fix`, then the tests. npm reports that no breaking upgrade is needed.

## Medium priority

| ID | Finding | Evidence | Fix |
| --- | --- | --- | --- |
| M1 | **Little input validation.** Accepted: a 1-character password, `notanemail` as an email, a 90 KB bio, a rating of 4.5, a `javascript:` media URL and `never` as a preferred date. The frontend blocks the unsafe URL, but other API consumers may not. | Reproduced | Validate type, length and format on every write. Allow only `https:` media URLs. |
| M2 | **Bad input returns 500 instead of 4xx.** Affects malformed JSON, bodies over 100 KB, a non-string email or password, a rating of `abc`, and an object as a bio. It also fills the logs with false errors. | Reproduced | Fix with M1, and make the error handler respect 4xx statuses from Express. |
| M3 | **Emails are case-sensitive.** `f@t.com` and `F@T.com` became separate accounts, and users may fail to log in because of capitalisation. | Reproduced | Trim and lowercase emails, and add a case-insensitive unique index after checking for duplicates. |
| M4 | **Client phone numbers are public.** `GET /api/profiles/:id` returns them without login, and IDs are sequential, so they can be harvested. The frontend hides them, but the API does not. | Reproduced | Return a phone number only for fundi profiles. Consider requiring login for those too. |
| M5 | **CORS allows every origin.** The impact is limited because auth uses headers, not cookies, but the deployment guide itself recommends restricting it. | Reproduced | Restrict to the frontend origin through an environment variable. |
| M6 | **Node versions conflict.** The backend README says to use Node 20 and that `better-sqlite3` 11 does not support Node 24. `DEPLOY_RENDER.md` says "Latest LTS", and `package.json` has no `engines` field. A deploy could pick an unsupported version. Node 20 itself is past end of life. | Source | Pin the version now, then upgrade `better-sqlite3` and move to a supported Node LTS. |
| M7 | **The Docker image can include secrets.** There is no `.dockerignore`, so `COPY . .` copies a local `.env`, database and `node_modules`. The container also runs as root and does not use `npm ci`. | Source | Add `.dockerignore`, run as the `node` user, and use `npm ci --omit=dev`. |
| M8 | **`npm run seed` ignores `DB_PATH` in `.env`.** The database opens before `.env` is loaded (`src/db/seed.js:2`, `:92`), so it seeds the default file. | Reproduced | Load dotenv before requiring the database. |
| M9 | **No automated checks.** There is no CI workflow, so nothing runs tests or dependency audits on pull requests. | Source | Add a workflow that runs `npm ci`, `npm test` and `npm audit`. |

## Low priority

- **Badge counts are blank on profiles.** The page expects `endorsement_count`, but `GET /api/profiles/:id` returns individual endorsements. This is a visible bug.
- **Login timing reveals registered emails.** Known emails took about 114 ms and unknown ones about 3 ms. Registration's `409` also reveals them.
- **Tokens cannot be revoked.** They last 7 days, are stored in `localStorage`, and logout only removes the local copy. There is no password change or reset.
- **Answered requests can be changed.** An accepted request was later switched to declined. Confirm whether this is intended.
- **No security headers.** Consider `helmet`, which also removes `X-Powered-By`.
- **Search will slow down as data grows.** There is no pagination, one rating query runs per fundi, and `LIKE '%…%'` cannot use the trade and location index. Flagged reviews also need a full table scan.
- **The health check does not query the database.**
- **Admin access is one shared token.** Actions cannot be traced to a person.

## Test coverage

All 33 tests pass: 18 API, 6 backup and 9 startup. On Windows with Node 20 there are two problems with running them:

- `npm test` finds no files, because `tests/*.test.js` is not expanded. The files were run individually for this audit.
- `api.test.js` still reports a failure after its 18 tests pass, because cleanup deletes the database while it is open (`EBUSY`).

Line coverage from the API tests alone, for the files with the largest gaps:

| File | Lines | Not tested |
| --- | --- | --- |
| `routes/proofOfWork.js` | 74% | Listing and deleting, including the ownership check |
| `routes/profiles.js` | 77% | Successful profile update, location filter |
| `routes/badges.js` | 78% | Listing, self-endorsement |
| `routes/reviews.js` | 81% | Rating limits, public listing, admin deletion |

Also missing: invalid, expired and tampered tokens, malformed input, schema upgrades, S3 storage and scheduled backups.

## Documentation corrections

- The root README lists media storage as Cloudinary/S3 and describes proof-of-work "uploads". The API only stores a URL; there is no file upload.
- The backend README says a missing `JWT_SECRET` causes server errors. In fact, development uses a fallback and production refuses to start.
- The PRD lists job requests as out of scope, but they are built.
- `semakazi-backend/src/.env.example` is an outdated duplicate of the main example file and can be removed.
- The restore drill in `DATABASE_BACKUPS.md` is required before launch but recorded as not yet run.

## Recommended order

1. **Quick fixes:** H6, H2, M5, M6 and M8.
2. **Safety net:** make tests run on Windows, then add CI (M9).
3. **Login protection:** H1.
4. **Validation and errors:** M1, M2 and M3.
5. **Migrations, then trust rules:** H5, followed by H4 and H3.
6. **Privacy and container:** M4 and M7.
7. **Before launch:** confirm production secrets and complete the restore drill.
