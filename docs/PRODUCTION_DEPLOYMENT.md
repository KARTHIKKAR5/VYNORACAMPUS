# VYNORA Campus+ Production Deployment

> **Release gate:** This file is general operational guidance, not proof of configured
> production settings. See [RC1 deployment readiness](./RC1_DEPLOYMENT_READINESS.md)
> for the evidence-based assessment, unverified provider settings, and current blockers.

## Repository layout and build

- One root `package.json` manages the React/Vite frontend and Express/Socket.IO backend.
- Frontend source is in `src/`; build output is `dist/`.
- Backend entry point is `server/index.mjs`.
- Vercel build command: `npm run build`; output: `dist`.
- Render start command: `npm start`; service root: repository root.
- The project has no Render manifest. Confirm actual Vercel and Render dashboard settings
  before changing production configuration.

## Vercel

Production frontend code requires the build-time variable names `VITE_API_URL` and
`VITE_SOCKET_URL`. Confirm the correct API/Socket.IO hosts and variable scopes before
setting them. These values are public in the browser bundle; never put secrets in `VITE_*`.

The checked-in `vercel.json` currently rewrites `/api/v1/*` and `/api/*` to
`https://vynoracampus-2.onrender.com`. Verify that host is the intended backend before
relying on or changing the rewrite. The API client requires `VITE_API_URL` in production.

## Render and backend environment

The code reads these operational variable names:

- `NODE_ENV` (set to `production` for secure cookies and HSTS)
- `PORT` (provided by the host)
- `CLIENT_URL` (one exact frontend origin allowed in production)
- `MONGODB_URI` (must point to the approved database; source otherwise falls back to local MongoDB)
- `GOOGLE_CLIENT_ID` (if Google authentication is enabled)
- `EMAIL_PROVIDER`; for SMTP, `SMTP_HOST`, `SMTP_FROM`, and optionally `SMTP_PORT`,
  `SMTP_SECURE`, `SMTP_USER`, `SMTP_PASSWORD`

Set secret values only in the hosting provider's secret manager. Names shown in
`.env.example` but not read by runtime source must not be treated as required without
independent verification.

## Cookies, origins, and Socket.IO

- Production CORS compares against the exact `CLIENT_URL`; credentialed wildcard CORS is
  not appropriate.
- The `vynora_session` cookie is host-only, `HttpOnly`, `SameSite=Lax`, and `Secure` in
  production.
- Prefer HTTPS frontend and API hostnames under the same registrable domain. Do not assume
  cookies work across unrelated Vercel and `onrender.com` sites or change `SameSite`
  without security review.
- Socket.IO authenticates the cookie-backed MongoDB session at connection handshake.
- A response header saying CSRF is required is not request-side CSRF validation. Do not
  consider the app production-ready until CSRF enforcement and active-socket revocation
  behavior are reviewed and tested.

## Health and readiness

- Health endpoint: `/health`.
- Database readiness endpoint: `/api/ready` (returns 503 until MongoDB is connected).
- Socket.IO path: `/socket.io`.

The service listens before database initialization. Choose health/readiness behavior based
on the hosting platform's configuration and verify it in a preview.

## MongoDB and release safety

- Use only the approved existing database and secret-managed connection string.
- Verify that the MongoDB topology supports the application's transaction use.
- Review Mongoose auto-index behavior before rollout.
- Do not drop collections, reset data, or perform destructive migrations as a deployment
  or rollback step.

## Build and rollback

```powershell
npm ci
npm run build
```

For rollback, restore the previous known-good Vercel deployment and Render revision, then
verify health, readiness, authentication, and Socket.IO behavior with synthetic accounts.
Do not roll back by resetting MongoDB records.
