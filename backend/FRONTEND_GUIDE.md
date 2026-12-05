# Consuming the backend from the frontend

## Base URL

The browser always calls the API on its own origin, `/api/v1/...`. Vercel rewrites that path to the Railway API, which keeps the session cookie first-party.

`vercel.json`:

```json
{
  "rewrites": [
    { "source": "/api/v1/:path*", "destination": "https://nalarbackend-production-aa33a5aa.up.railway.app/api/v1/:path*" }
  ]
}
```

`VITE_API_BASE_URL=/api/v1`. For local development against the hosted API, proxy `/api/v1` in Vite the same way and run on `http://localhost:5173`, which is an allowed origin.

## Session

- `POST /api/v1/auth/login` sets the cookie `__Host-nalar_session` (HttpOnly, Secure, SameSite=Lax, Path=/). Send requests with `credentials: "include"`.
- `GET /api/v1/auth/session` tells whether the session is alive. `POST /api/v1/auth/refresh` extends it. `POST /api/v1/auth/logout` ends it.
- A user logging in again can revoke that user's earlier session. On `401`, send the user to login.
- `GET /api/v1/me` returns the profile and the school memberships with roles. Use it to pick the dashboard: platform admin, school admin, teacher or student.
- `GET /api/v1/config` returns public flags, such as whether password reset and account email are enabled.

## Required headers on every non-GET request

| Header | Value |
|---|---|
| `Origin` | Set by the browser. It must be `https://nalar-gamma.vercel.app` or `http://localhost:5173`. |
| `X-Nalar-CSRF` | `1` |
| `Content-Type` | `application/json`; uploads use `multipart/form-data` |
| `Idempotency-Key` | A fresh UUID v4 per user action, reused on retry of that same action. Required where the contract lists `h:Idempotency-Key`, optional where it lists `h:Idempotency-Key?`. |

A missing `X-Nalar-CSRF` header or a foreign origin returns `403 CSRF_REJECTED`.

## Errors

Every error has the same body:

```json
{ "error": { "code": "ITEM_NOT_PENDING", "message": "Pesan untuk pengguna.", "details": {} }, "request_id": "..." }
```

- Show `error.message` to the user. It is already in Indonesian.
- Branch on `error.code`, never on `message`.
- `404` also means "outside your scope": the API never reveals other schools' data.
- `409` means a state conflict (for example `ATTEMPT_NOT_GRANTABLE`, `KNOWLEDGE_BASE_BUSY`, `SESSION_NOT_PAUSED`); refresh the view.
- `422` is request validation, with field details.

## Long-running jobs

Knowledge-base builds (S1), mission generation and revision (S2), teaching plans and national reference drafts return `202` with a job id. Poll `GET /api/v1/jobs/{job_id}` every 2 to 3 seconds until the status is `succeeded` or `failed`. Mission revisions poll their own route, `GET /api/v1/missions/{mission_id}/revisions/{job_id}`.

| Started by | Poll | Never poll |
|---|---|---|
| `POST /missions/{id}/generate` (kind `mission_generate`, also follow-up) | `GET /api/v1/jobs/{job_id}` | `/missions/{id}/revisions/{job_id}`, which returns 404 for generate jobs by design |
| `POST /missions/{id}/revise` (kind `mission_revise`) | `GET /api/v1/missions/{mission_id}/revisions/{job_id}`, or `GET /api/v1/jobs/{job_id}` | |

Job records are never deleted. A failed job stays `failed` with `error_code` (for example `ai_output_invalid`, `model_call_rejected`), so show a reason per code instead of a generic failure.

## Student safety

Student endpoints never return scores, flags, rubric or answer states. Don't build student UI that expects them.

## Role scoping notes

- `GET /api/v1/schools/{school_id}/national-references` is a teacher route; school admins get 404.
- `GET /api/v1/schools/{school_id}/classes` is a school-admin route; teachers use their own lists under `/teacher/...`.
- Teacher dashboard and attention routes need `?school_id=`.

## Contract

- `API_CONTRACT.md`: every endpoint, grouped by area, with params, bodies, success responses and schemas.
- `openapi.json`: the exact machine-readable contract. You can generate a typed client from it.
