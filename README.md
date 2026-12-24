# JobBot — Your Personal AI Career Assistant

JobBot is a local-first job-search workspace for discovering public job listings, organizing opportunities, tracking applications and managing resume documents. It is designed to keep personal data on your computer by default. It is an actively scoped foundation rather than a claim that every capability in the original product vision has been implemented.

## What works today

- **Local dashboard** using real SQLite application/job records (empty state until you add records).
- **Live job discovery** through public Remote OK and Remotive endpoints, with source attribution, deduplication and local persistence. Source availability depends on network access and their public endpoints.
- **Job search and saved jobs**, with keyword filtering and bookmark persistence.
- **Application tracker** with manual creation, inline status updates, follow-up date storage, removal and status-history records.
- **Resume uploads** (PDF and DOCX, maximum 5 MB) with local text extraction and local file storage.
- **Preferences**, analytics summaries, notifications and a local API health endpoint.
- **Optional OpenAI-compatible writing endpoint** for cover letters/career advice. It is disabled until you configure a key. Sending content to an external AI provider is an explicit configuration choice.
- Responsive, accessible-minded light dashboard UI with local-first privacy framing.

The dashboard does not seed fake metrics or fictitious jobs. Job discovery only displays listings received from the configured public sources. This first functional release does **not** implement automatic application submission, browser form filling, authentication/CAPTCHA handling, ATS scoring, resume tailoring/export, interview history, recruiter integrations, company research or a complete conversational database copilot. Use the official employer application page to apply manually. Never treat match or eligibility estimates from a future feature as hiring decisions.

## Stack and architecture

- Node.js 20+, Express 4, SQLite via `better-sqlite3`
- Vanilla browser JavaScript and CSS served by Express (small local interface, no frontend build step)
- Multer with 5 MB limit; `pdf-parse` and `mammoth` extract resume text
- Optional OpenAI SDK; Helmet and API rate limiting
- SQLite schema is initialized idempotently by the backend on startup; foreign keys and WAL mode are enabled

```text
backend/src/app.js      API, schema initialization, source adapters, static hosting
backend/storage/        Local SQLite database (ignored by git)
backend/uploads/        Uploaded resume documents (ignored by git)
frontend/               Browser UI, styles and client-side API integration
```

### Data tables

The startup schema currently creates `preferences`, `resumes`, `jobs`, `saved_jobs`, `applications`, `application_history`, and `notifications`, with indexes on application status and job discovery time. SQLite database files and uploads are intentionally excluded from version control. This initial schema uses idempotent initialization rather than a versioned migration runner; a migration framework is a next-step improvement before schema evolution.

## Requirements and local setup

1. Install Node.js 20 or newer.
2. From the repository root:

```bash
npm install
cp .env.example .env
npm start
```

3. Open `http://localhost:5000`.

Environment options (`.env`):

```dotenv
NODE_ENV=development
BACKEND_PORT=5000
DATABASE_PATH=./backend/storage/jobbot.sqlite
UPLOAD_DIR=./backend/uploads/resumes
OPENAI_API_KEY=
OPENAI_MODEL=gpt-4o-mini
LOCAL_ENCRYPTION_KEY=
TIMEZONE=Asia/Kolkata
```

The server binds to `0.0.0.0` for local preview environments. For a machine exposed to an untrusted network, add an authenticated reverse proxy/firewall and bind to loopback; do not expose this personal-data application publicly. Do not commit `.env`, API keys, resume files, databases or logs.

## Using JobBot

- **Discover jobs:** open Discover jobs and choose Discover jobs. Listings come from the public Remote OK and Remotive feeds; network/source errors are reported without fabricating results. Search the loaded records by title, company, location or description.
- **Save a role:** use the heart beside any listing, then review Saved jobs.
- **Track an application:** add an application manually or update a saved role's status in Applications. Status edits are timestamped in the history table. JobBot does not submit applications.
- **Add a resume:** upload a PDF or DOCX under 5 MB. Text extraction is local; files and extracted text live in the local database/upload folder. Do not upload files to a machine you do not control.
- **Preferences/analytics:** save profile and job-search preferences. Analytics reflect stored records and remain empty when there is no history.
- **AI writing:** set `OPENAI_API_KEY` in `.env`, restart the service, and use the Career copilot writing endpoint. Only send information you are comfortable sharing with the configured provider. The API key is read from the server environment and is never returned to the browser.

## API overview

All endpoints return `{ "ok": true, "data": ... }` on success and `{ "ok": false, "error": ... }` on expected errors.

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/health` | Server/database status and whether AI is configured |
| GET | `/api/dashboard` | Real-record summary, recent applications and jobs |
| GET | `/api/jobs` | Locally persisted jobs; optional `?q=...` or `?saved=1` |
| POST | `/api/jobs/discover` | Fetch public Remote OK and Remotive listings |
| POST | `/api/jobs/:id/save` | Bookmark a listing |
| GET/POST | `/api/applications` | List/create application records |
| PATCH/DELETE | `/api/applications/:id` | Update status/follow-up/notes or remove record |
| GET | `/api/applications/:id/history` | Status history |
| GET/PUT | `/api/preferences` | Read/write allowed personal preference fields |
| GET | `/api/analytics` | Application status, source and 30-day trend counts |
| GET | `/api/notifications` | Recent local notifications |
| PATCH | `/api/notifications/:id/read` | Mark notification read |
| GET/POST | `/api/resumes`, `/api/resumes/upload` | List and upload/parse local PDF/DOCX resumes |
| POST | `/api/ai/cover-letter` | Optional AI writing request (requires server key) |

Job discovery is subject to third-party availability, network and rate limiting. The application does not bypass access controls or scrape authenticated/blocked job boards.

## Tests and quality checks

```bash
npm test
npm run lint
```

The test suite exercises core API/database workflows using a temporary database and mocked network responses. Run `npm start` for a manual end-to-end check. There is no separate frontend production compilation step.

## Privacy and security notes

- No telemetry is included. Data is stored locally in SQLite and `backend/uploads`.
- API key values are environment configuration and are not persisted or returned by preferences APIs. `LOCAL_ENCRYPTION_KEY` is reserved for future encrypted secret storage; current release does not persist API secrets.
- Helmet security headers and a per-IP API rate limit are enabled. The frontend is served from the same origin.
- Upload size and extension are constrained; parsers validate actual content and reject unsupported/corrupt files.
- Back up or delete the local database/upload directory yourself. No cloud backup is performed.
- This single-user initial release does not implement login/authentication. Keep it on a trusted local machine.

## Troubleshooting

- **Port in use:** change `BACKEND_PORT` in `.env`.
- **Native SQLite install issue:** use a supported Node.js 20+ environment and follow the `better-sqlite3` install instructions for your OS.
- **No jobs returned:** confirm outbound access to the public source endpoints; source availability varies. Retry later.
- **Resume parse error:** confirm the file is a valid, text-readable PDF/DOCX under 5 MB; scanned image PDFs may need OCR, which is not included.
- **AI unavailable:** configure `OPENAI_API_KEY` in `.env` and restart. Provider/model access and usage costs are controlled by your account.

## Roadmap

Versioned migrations, resume ATS analysis and supported-fact tailoring, configurable multi-provider AI adapters, matching/eligibility explanations, richer filters, job verification, interview practice, learning plans, secure local authentication and carefully permissioned browser-assisted workflows are planned. Any future application automation must default to review-before-submit, respect website rules, pause at CAPTCHA/unknown questions, and never claim a submission without confirmation.
