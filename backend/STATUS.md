# Backend status

Updated 2026-12-05 14:35 WIB. Owner: backend.

## Live environment

| Item | Value |
|---|---|
| API (Railway, Singapore) | `https://nalarbackend-production-aa33a5aa.up.railway.app` (used by `vercel.json`); `https://nalarbackend-production-563aa7f5.up.railway.app` is the same service |
| API base path | `/api/v1` |
| Health | `GET /health` (liveness), `GET /health/ready` (database and AI) |
| Worker | `Nalar_Worker` on Railway, consuming the minute scheduler tick |
| Database | Supabase `ap-southeast-1`, 30 migrations applied |
| AI service | `NalarAI`, same Railway project, private network; `/health/ready` reports `ai: true` |
| CORS and CSRF origins | `https://nalar-gamma.vercel.app`, `http://localhost:5173` |
| Supabase Auth redirects | `https://nalar-gamma.vercel.app/activate`, `https://nalar-gamma.vercel.app/reset-password` |

## Phase progress

| Phase | State |
|---|---|
| Scaffold, database, domain, application, infrastructure, presentation | Done |
| Local suite: ruff, mypy, import contracts, 823 tests | Green |
| CI on `main` | Green |
| Deploy API and worker | Done |
| Hosted seed (demo school, accounts, Jejak trail) | Done |
| Misconception library (14 entries) | Done |
| Feature coverage on hosted | Done except the items under "Open issues" |
| 5-student load check | Passed (table below) |

## Load check on hosted (5 students)

| Metric | p50 | p95 | Budget |
|---|---|---|---|
| Probe (S3 turn) | 1.71 s | 4.29 s | 3 s / 5 s |
| Evaluation (S4) | 19.1 s | 33.7 s | 60 s |
| Answer acknowledgement | 0.07 s | 0.09 s | 0.3 s |
| Monitor poll | 0.08 s | 0.17 s | 1 s |

## Feature coverage on hosted

| Area | State |
|---|---|
| Auth: login, session, refresh, logout, change password, `/me`, `/config` | ok |
| Through Vercel (`https://nalar-gamma.vercel.app/api/v1`): login sets `__Host-nalar_session`, the session survives a reload, `/me` and logout work, deep links serve the app | ok |
| Platform admin: schools, curriculum versions, national references, AI usage, audit log | ok |
| School admin: people, classes, subjects, teacher assignments, roster CSV import, audit log, academic years | ok |
| Teacher knowledge base: upload, S1 build, review queue, approve/edit/add, archive, restore, delete | ok |
| Teacher missions: create, archive, restore | ok |
| Teacher missions: generate (S2), versions, review, publish | ok, but intermittent: 1 of 3 generations since critic v6 passed (86 s). The others are rejected for genuine answer leaks (questions state the outcome as a premise). |
| Teacher missions: revise (S2) | ok: version 2 created in 25 s from a rewording request on one selected question |
| Teacher missions: follow-up generate from a publication | intermittent, the same generator answer-leak issue (job `c34b43ee`) |
| Publications: publish, edit, cancel, attempt grants | ok |
| Live run: lobby, start, remove participant, close, monitor, attention queue | ok |
| Results: class map with strategy cards, citations and insight, teaching plan, Jejak Perbaikan, MGMP CSV, publication CSV | ok |
| Session report, export, score override, flag review, end session | ok |
| Student: missions, join by code, lobby, warm-up, S3 turns, reflections, leave | ok |
| Student responses contain no score, flag, rubric or answer-state fields | verified |
| Account invitation and password reset emails | **pending**, see open issues |

## Open issues

| Issue | Owner | Effect |
|---|---|---|
| S2 generate passes about 1 in 3 runs. The generator writes questions that state the experiment's outcome as a premise ("kelereng berhenti", "tangan terasa hangat"), critic v6 correctly blocks them, and repair doesn't remove them all in 3 rounds. Fix: a hard rule in `generate_bank` and the repair prompt, "never state the outcome in a question; ask the student to predict it". | AI | Generate and follow-up sometimes end `ai_output_invalid`. Retry, or pre-generate a mission before the demo. |
| No custom SMTP on Supabase Auth; the built-in mailer sends 2 emails per hour | Backend owner | Activation and reset emails are rate-limited until SMTP is set |

## Frontend note: mission revise

- Revise rewords the bank questions the teacher selects. It cannot add questions.
- Always send `question_ids` with at least one id. An empty list means every question, which fails.
- Don't ask revise to name the concept or the answer (for example "gaya gesek"). The question guard bans answer-bearing terms, and the revision critic rejects such drafts. The job ends `failed` with `ai_output_invalid`.
- Offer teachers "perjelas / sederhanakan kalimat" on selected questions. Don't offer "tambah pertanyaan".
- A published version is `locked`. Revise creates a new version from it.

## Demo accounts

| Role | Email |
|---|---|
| Platform admin | `platform@demo.nalar.id` |
| School admin | `admin@demo.nalar.id` |
| Teacher | `guru@demo.nalar.id` |
| Students | `siswa01@demo.nalar.id` to `siswa32@demo.nalar.id` |

The password for every demo account is shared privately, never in a repo.

## Demo preparation

- AI-generated demo mission: "Gaya dan Gerak: Gaya Gesek" (mission `f88091aa-5dcc-40b5-b75c-3c482926de5f`, version `08a16519-d5b7-4b19-bc6c-f867ef2e8cb2`). It is generated on the demo KB in 2 attempts, reviewed, and published to 8A in window mode (publication `3fcebfdc-1e19-447d-b0ba-587ba0ead75e`), open until 2026-12-06 23:59 WIB. Show it as "generated by AI". Don't generate live.
- Revise demo: pick one question and ask "Sederhanakan kalimat pertanyaan ini". Don't name the concept.

- Close every run of the publication you will show at least a few minutes before the demo, so the class insight has time to generate. The insight runs only after all runs of a publication are closed and every session is evaluated.
- Test data from coverage runs is named `UAT-`, or is attached to the demo school as closed or cancelled publications.
