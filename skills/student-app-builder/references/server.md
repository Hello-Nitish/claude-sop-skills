# Server target: components and rules

Keep: TypeScript, Bun, HTML, Tailwind CSS. The page is built exactly as for the HTML target and served as static files by the Bun server; it talks to `/api/...`. No Neutralino or Capacitor.

## Always add
| Component | Choice | Notes |
|---|---|---|
| HTTP server | `Bun.serve` (built in); Hono only if routing gets messy | one process serves static files and the API |
| Validation | zod (required here, not optional) | every request body, query and model reply is parsed at the edge; reject with a clear 400 |
| Accounts | cookie sessions (`HttpOnly`, `Secure`, `SameSite=Lax`) | passwords with `Bun.password` (argon2); or Google/OIDC sign-in if the institute has it; roles in the users table |
| Secrets | environment variables only | provider keys live on the server; users never paste keys; `.env` never committed |
| Limits | per-user rate limit, daily quota, spend cap | stops one user or one runaway agent loop from draining the budget |
| Streaming | Server-Sent Events (or WebSocket) | tokens and tool progress to the page |
| Container | Docker, Bun's official image, non-root user | `docker compose` for app + proxy |
| TLS / proxy | Caddy (automatic HTTPS) or the platform's proxy | CORS closed by default; same-origin page and API |
| Health and logs | `/health` endpoint, JSON logs, request ids | never log keys, passwords or full prompts with personal data |
| Backups | Litestream (SQLite to S3-compatible storage) or `pg_dump` | **practise a restore**; an untested backup is not a backup |

## Database
- Default: SQLite through `bun:sqlite`, WAL mode, one writer process, numbered migrations. Add sqlite-vec only for "find similar" requirements. Note: on macOS the system SQLite may refuse loadable extensions; verify on the deploy OS.
- Move to Postgres (`Bun.sql`, pgvector for embeddings) when you need more than one app instance or heavy concurrent writes. Decide early; migrating later costs a phase.

## Add only if needed
Background jobs (a `jobs` table first; Redis + a queue only when that is outgrown), file storage (disk or S3-compatible), error tracking, Playwright end-to-end tests, CI/CD (GitHub Actions), vis-network for graph views.

## Server-specific risks (must appear in SPEC.md section 10)
- **Tools on a shared host:** shell, file-delete and network tools need a sandbox (a container per run, a per-user workspace, no outbound network by default) or must be left out. Confirmation prompts alone are not enough.
- **Prompt injection:** content the agent reads (web pages, files, emails) can try to steer it; the server holds the keys, so tool permissions must be minimal and logged.
- **Privacy:** conversations belong to real people. Write down what is stored, how long, who can read it, how a user deletes it, and where the server is located.
- **Auth mistakes:** every API route checks the session and that the record belongs to that user; test this explicitly (user A cannot read user B).
- **Cost:** model spend is now yours. Cap it per user and in total, and alert on spikes.
- **Abuse:** rate-limit sign-up, login and model endpoints.

## Phase skeleton for the server target
- **P0 Bun server skeleton:** `Bun.serve` serves the built page and `/health`; `bun test` green; Dockerfile builds and runs locally. Gate: `docker run`, open the page, `/health` answers.
- **P1 Data and API contract:** SQLite schema + migrations; zod-validated endpoints; API tests. Gate: the API tests pass against a temp database.
- **P2 Accounts and sessions:** sign-up/login/logout, roles, rate limiting, ownership checks. Gate: the "user A cannot see user B" test passes.
- **P3 Vertical slice with a fake AI:** the magic moment over the API with a scripted model and SSE streaming. Gate: click path works in a browser.
- **P4 Real model on the server:** keys from env, per-user quota and spend cap, readable provider errors. Gate: a real answer streams; quota exhaustion shows a clear message.
- **P5 Tools and agent loop:** the spec's tools with sandbox/permissions; long runs through the jobs table. Gate: tool acceptance tests plus an attempted escape fails.
- **P5b (if needed):** sqlite-vec/pgvector search and/or vis-network views.
- **P6 Polish, safety, privacy:** error and empty states, retention and delete-my-data, log review. Gate: risk-table walkthrough.
- **P7 Deploy:** Caddy HTTPS, Litestream/backups, CI, runbook. Gate: deploy to a clean server and complete a restore-from-backup drill.
