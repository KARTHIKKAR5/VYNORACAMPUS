# VYNORA Campus+ RC1 Deployment Readiness

**Assessment date:** 2026-12-03
**Release branch:** `development`
**Reviewed commit:** `62f1cfdc91cdc453f45fc69ab398c8206f9f31cb`
**Decision:** Not approved for production deployment or promotion to `main` until the blockers below are closed.

This assessment is based on the checked-out source and GitHub branch references. The Vercel and Render dashboards were not available for authenticated inspection, so configured project settings and deployed revisions are **unverified**. This document does not claim that either service runs this commit.

## 1. Current architecture and repository layout

The repository is a single-root application, not separate frontend and backend packages:

- Root `package.json` and `package-lock.json` manage both applications.
- React/Vite frontend source is under `src/`; production build output is `dist/`.
- Express and Socket.IO backend entry point is `server/index.mjs`; backend code is under `server/`.
- MongoDB access is through Mongoose and `server/config/db.mjs`.
- There is one tracked `package.json`; there is no `server/package.json`, Render manifest, Dockerfile, or committed Vercel project metadata.

```mermaid
flowchart LR
  B[Browser]
  V[Vercel: React/Vite static frontend]
  A[Custom API hostname]
  R[Render: Express + Socket.IO]
  M[(MongoDB Atlas)]

  B -->|HTTPS application| V
  B -->|credentialed HTTPS API| A
  B -->|authenticated Socket.IO over WSS| A
  A --> R
  R -->|Mongoose TLS connection| M
```

The custom API hostname in this proposed topology is a design requirement, not a verified existing domain. Configure it only after confirming domain ownership and the Render service.

## 2. Vercel configuration

### Source evidence

`vercel.json` sends `/api/v1/:path*` and `/api/:path*` to `https://vynoracampus-2.onrender.com`, and sends all other paths to `/index.html`.
`src/services/api.ts` requires `VITE_API_URL` in production and includes cookies on requests. `src/services/socket.ts` likewise requires `VITE_SOCKET_URL` in production and sets `withCredentials: true`.

### Required project settings to confirm in Vercel

| Setting | Source-based expectation | Dashboard verification |
|---|---|---|
| Connected GitHub repository | `KARTHIKKAR5/VYNORACAMPUS` for the new sanitized repo | **Unverified** |
| Production branch | `main`, only after the reviewed promotion PR is approved | **Unverified** |
| Root directory | Repository root (`.`) | **Unverified** |
| Install command | `npm ci` | **Unverified** |
| Build command | `npm run build` | **Unverified** |
| Output directory | `dist` | **Unverified** |
| Preview behavior | Vercel commonly creates previews for non-production branches; actual project settings and this branch’s preview are **unverified** | **Unverified** |
| Production auto-deploy | A merge to the configured production branch may trigger a deployment; actual setting is **unverified** | **Unverified** |

Set these Vercel build-time variable **names** for the relevant Preview/Production environment, after choosing and verifying the hostnames:

- `VITE_API_URL` — full API base ending in `/api/v1`.
- `VITE_SOCKET_URL` — HTTPS origin of the API host; Socket.IO upgrades to WSS.

Do not put backend secrets, MongoDB credentials, or SMTP credentials in Vercel frontend variables. `VITE_*` values are shipped to the browser.

### Rewrite target and previews

The checked-in rewrite target is the literal host `vynoracampus-2.onrender.com`. Source inspection cannot establish whether this is the intended or current RC1 Render service. **Do not change or rely on this rewrite until the Render dashboard confirms the service and host.**

`CLIENT_URL` is compared to one exact origin in production. Arbitrary Vercel preview URLs are not automatically allowed. Preview authentication will fail unless the backend is deliberately configured to allow that exact preview origin through a reviewed policy. Do not solve this with a wildcard origin when credentials are enabled.

The existing fallback rewrite does not prove that Socket.IO WebSocket upgrades are proxied successfully. Test the chosen Socket.IO hostname and upgrade path in a non-production preview before promotion.

## 3. Render configuration

### Source-based service configuration

- **Service root:** repository root (`.`); the backend has no separate package manifest.
- **Install:** `npm ci`.
- **Build:** `npm run build` is available but builds the frontend as well; it is not required for Node to start the backend. Confirm Render's build command before changing it.
- **Start:** `npm start` (`node server/index.mjs`).
- **Port:** listens on `process.env.PORT`, with `8787` as a development fallback; binds `0.0.0.0`.
- **Health:** `GET /health` responds with process/database state. It is the most suitable basic Render health-check path.
- **Readiness:** `GET /api/ready` returns 200 only while Mongoose is connected and 503 otherwise. It is database-dependent; use only if the Render service's readiness feature and DB startup behavior are configured accordingly.
- **Socket.IO:** attached to the same HTTP server; default path `/socket.io`; authenticated using the persisted session cookie.
- **CORS:** production allows the exact origin in `CLIENT_URL`, with credentials enabled.

There is no `render.yaml`; no manifest is added here. The actual Render service, repository connection, branch, runtime version, build/start commands, health-check setting, and deployed commit could not be confirmed because authenticated dashboard access was unavailable.

The lockfile contains Mongoose `9.11.4`, whose declared Node engine is `>=20.19.0`. No Node engine is pinned in the project manifest. Confirm that the Render runtime is Node `20.19.0` or newer (prefer a supported, pinned Node release) before deployment.

## 4. MongoDB configuration and data safety

The backend reads `MONGODB_URI`; without it, `server/config/db.mjs` falls back to local MongoDB. Production must explicitly configure the existing approved Atlas connection as a protected Render secret. Never copy a URI into this repository or into Vercel.

The app listens before asynchronous DB initialization. `/health` can therefore show a not-yet-connected DB while returning 200; `/api/ready` returns 503 until connected. `connectDB()` catches connection errors and returns `null`. Confirm the host's restart/readiness behavior and verify Atlas connectivity using authorized operational procedures; this review did not connect to Atlas.

Student-profile repository code uses MongoDB transactions. Before release, verify from approved Atlas administrative evidence that the deployment topology supports transactions (replica set or sharded cluster) and that required indexes are compatible. No migration, record change, or database connection was performed for this assessment. Mongoose `autoIndex` is enabled; review index effects and production startup load before enabling a new deployment.

## 5. Authentication, cookies, origin, and CSRF assessment

### Existing behavior

- Login issues a random opaque `vynora_session` cookie; only a SHA-256 token hash is stored in the `Session` collection.
- Cookie options are `HttpOnly`, `SameSite=Lax`, `Path=/`, and `Secure` when `NODE_ENV=production`.
- API requests include credentials. `authenticate` looks up the cookie-backed session in MongoDB.
- CORS allows the exact configured `CLIENT_URL` in production and enables credentials.
- There is no cookie `Domain` attribute in the code, so it is host-only.
- Logout deletes the current persisted session; logout-all and password reset delete persisted sessions.

### Recommended browser topology

Use HTTPS sibling hostnames under the same registrable domain, for example:

- Frontend: `https://campus.<owned-domain>` (Vercel).
- API and Socket.IO: `https://api.<owned-domain>` / `wss://api.<owned-domain>` (Render custom domain).

Set `CLIENT_URL` to the exact frontend **origin**. Set `VITE_API_URL` to the API host plus `/api/v1`, and `VITE_SOCKET_URL` to the API host. The browser then sends credentials to the API host, which owns its host-only cookie. Because both are HTTPS and same-site, `SameSite=Lax` can remain; do not broaden cookie scope or switch to `SameSite=None` without a demonstrated need and a separate security review. Keep cookies inaccessible to JavaScript.

The direct Render `onrender.com` hostname and a Vercel hostname are different sites. Do not assume `SameSite=Lax` cookies will work between them. Prefer the custom-domain arrangement above instead of weakening cookie policy. Confirm browser behavior in preview, including login, registration, refresh/session persistence, logout, and logout-all.

### Security blockers requiring code review/fix

1. **CSRF enforcement is not implemented in the inspected code.** `server/index.mjs` emits `X-Vynora-CSRF: required` as a response header; the source has no request-side CSRF token validation or unsafe-method Origin/Referer enforcement. Credentialed CORS is not, by itself, CSRF protection. Before production, add and test a CSRF defense for state-changing cookie-authenticated requests, including login/logout as appropriate. Keep the allowed origin exact and reject hostile origins; document any intentionally originless non-browser clients.
2. **Existing Socket.IO sessions are not visibly revoked on logout.** Socket middleware validates the MongoDB session at handshake; logout removes the DB row but no matching active socket is disconnected and the middleware does not periodically revalidate it. A socket authenticated before logout may stay connected. Before release, bind the active socket to its session and disconnect/reject it when that session is revoked (or implement an equivalent bounded revalidation strategy), with regression tests.
3. **Production environment validation is permissive.** Missing `MONGODB_URI` falls back to localhost, and missing `CLIENT_URL` causes production origins to fail closed, but startup does not explicitly reject the missing configuration. Add startup validation or otherwise verify fail-safe host configuration before exposing the service.

Socket authentication does reject a new connection without a valid, unexpired MongoDB session; it does not trust a client-supplied user ID. Keep the API and Socket.IO origin allowlists aligned.

## 6. Environment-variable names

Names below were found in source/templates; values are intentionally omitted.

### Runtime/backend

- `NODE_ENV` — set to `production` so secure cookies and HSTS are enabled.
- `PORT` — supplied by Render; code has a development fallback.
- `MONGODB_URI` — required operationally for the approved database; source currently falls back to local MongoDB if absent.
- `CLIENT_URL` — exact allowed frontend origin for production CORS and generated links.
- `GOOGLE_CLIENT_ID` — read by the Google authentication route if using Google sign-in.
- `EMAIL_PROVIDER` — defaults to `console`; set a production provider only after configuring it.
- `SMTP_HOST`, `SMTP_PORT`, `SMTP_SECURE`, `SMTP_USER`, `SMTP_PASSWORD`, `SMTP_FROM` — used only for SMTP delivery; the code requires `SMTP_HOST` and `SMTP_FROM`, and uses credentials when `SMTP_USER` is set.

### Frontend build-time

- `VITE_API_URL`
- `VITE_SOCKET_URL`

### Local development/test only

- `VYNORA_DEMO_PASSWORD` — local demo seeding guard.
- `VYNORA_TEST_PASSWORD` — integration scripts only; those scripts can access MongoDB/API and are not part of this offline validation.
- `TEST_API_URL` — integration script target only.

### Present in `.env.example` but not read by runtime source at this commit

`SESSION_SECRET`, `JWT_SECRET`, `ADMIN_BOOTSTRAP_KEY`, `GOOGLE_CLIENT_SECRET`, `PAYMENT_PROVIDER`, `RAZORPAY_KEY_ID`, `RAZORPAY_KEY_SECRET`, `RAZORPAY_WEBHOOK_SECRET`, `EMAIL_FROM`, `STORAGE_PROVIDER`, and `UPLOAD_DIR` appear in the example file but were not found as runtime reads. Do not treat these as required for this code revision without separately validating the related feature. `SESSION_SECRET` is not used by the current opaque MongoDB session implementation.

## 7. Automated validation evidence

Run against the locked dependency tree in an isolated clean worktree, without connecting to MongoDB or a production API:

| Check | Result |
|---|---|
| `npm audit` | 0 vulnerabilities |
| Notification, student-profile, origin-policy, and security-regression tests (`node --test ...`) | 28 passed, 0 failed |
| `npm run build` | Passed; Vite production bundle generated |
| `npm run lint` | Exit 0; 0 errors, 293 warnings |
| `git diff --check` | Passed for reviewed changes |

The root `package.json` does not define an `npm test` script. The offline test command must therefore be run explicitly; do not use the integration scripts for release verification.

## 8. Branch and promotion status

The new repository is `KARTHIKKAR5/VYNORACAMPUS`.

- `development` is at `62f1cfdc91cdc453f45fc69ab398c8206f9f31cb`.
- `main` is at `87f946a6b8f7dc498f50bf6781275a2082e462a3`.
- `development` contains the sanitized combined V1/V2 snapshot and the dependency remediation.
- Relative to `main`, promotion includes the combined application tree and security work: notification and student-profile service/repository changes, exact-origin policy for HTTP and Socket.IO, frontend API/socket configuration, anonymized demo/test identities, origin-policy tests, patched dependency overrides, and related tests.
- No local changes were present at the audited release commit. The original source worktree remains unchanged.
- `main` is not overwritten. The intended promotion is a reviewable PR from `development` into `main`.

The remote PR and required-check status must be inspected after the PR is created; this document does not claim a merge or deployment.

## 9. Deployment sequence (after blockers close)

1. Verify the Vercel and Render project repository connections, production branch, service names, root directories, runtime versions, deployment commits, build/start commands, health-check path, preview rules, and production auto-deploy behavior in their dashboards.
2. Confirm that the Vercel rewrite target is the intended backend, or configure the approved same-site custom API hostname. Do not edit the existing production rewrite until that confirmation.
3. Configure the custom frontend/API domains and exact origins. Set the required environment-variable **names** in the correct Vercel/Render scopes; enter secret values only in the respective provider's secret manager.
4. Implement and test CSRF enforcement and active-socket revocation. Verify MongoDB transaction support and safe index behavior from approved administrative evidence.
5. Push only reviewed changes to `development`; open a draft PR to `main`. Review the complete diff, CI results, preview deployment, authentication flows, and cookie/Socket.IO behavior.
6. Confirm in Vercel whether merging to `main` automatically deploys production. Do not merge until the release owner explicitly approves that consequence and a rollback version is recorded.
7. After explicit approval, merge through GitHub (not a direct branch push). Verify deployed commit IDs in Vercel and Render dashboards and perform non-destructive health/readiness and synthetic-user smoke tests.

No deployment was initiated as part of this assessment.

## 10. Rollback

1. Use Vercel's deployment history to restore the prior known-good frontend deployment.
2. Use Render's deploy history to restore the prior known-good backend revision.
3. Verify `/health`, `/api/ready`, API login/session behavior, and Socket.IO authentication with synthetic accounts.
4. Do not reset, restore, drop, or otherwise alter MongoDB data as a rollback step. Escalate data/schema concerns separately.
5. Preserve deployment logs and commit identifiers for incident review.

## Outstanding blockers and release decision

- **Vercel:** repository, production branch, settings, preview behavior, auto-deploy, environment scopes, and deployed commit are unverified.
- **Render:** service identity, repository/branch, Node runtime, commands, environment names/scopes, health check, deployed commit, and custom domain are unverified.
- **Rewrite:** the checked-in Render host has not been confirmed to be the intended backend.
- **Authentication:** cross-site Vercel/Render cookie behavior is not acceptable as an assumption; same-site custom domains need verification.
- **Security:** implement request-side CSRF protection and disconnect or revalidate existing sockets when sessions are revoked.
- **Database:** verify transaction-capable Atlas topology and index behavior without making production changes.
- **Promotion:** `main` is an older snapshot; open/review the PR and confirm production auto-deployment behavior before merge.

**RC1 is not production-ready on the available evidence. Do not merge to `main` or deploy until these blockers are addressed and the external project settings are verified.**
