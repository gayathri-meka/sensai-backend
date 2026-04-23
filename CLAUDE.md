# sensai-backend

FastAPI backend for an AI-coaching LMS. Async SQLite for app state, BigQuery for analytics/read-only public API, OpenAI for LLM calls, S3 for file storage.

## Tech stack

- Python `>=3.11` (Dockerfile uses 3.13.7-slim), managed with `uv`
- FastAPI + Uvicorn (async), APScheduler for cron
- `aiosqlite` — raw SQL, no ORM
- `openai` + `instructor` + `langfuse` (LLM + observability)
- `boto3` (S3), `google-cloud-bigquery`, `google-auth` (Google OAuth)
- `sentry-sdk` with FastAPI integration
- Media: `ffmpeg`, `poppler-utils`, `wkhtmltopdf` as system deps; `pydub`, `pdf2image`, `pypdf`, `imgkit` in Python
- Tests: `pytest` + `pytest-asyncio` + `pytest-cov`

## Running locally

```bash
uv sync --all-extras
cp src/api/.env.example src/api/.env
cp src/api/.env.aws.example src/api/.env.aws
# install ffmpeg + poppler-utils on host
cd src && uv run python startup.py && uv run uvicorn api.main:app --reload --port 8001
```

Main API: port 8001. Public (BigQuery-backed) API: port 8002. Docs at `/docs` and `/redoc`. Healthcheck at `GET /health`.

## Layout

```
src/
  startup.py               # init_db + create uploads dir — run before first boot
  api/
    main.py                # FastAPI app, CORS, Sentry, scheduler, route registration
    public.py              # Separate FastAPI app for the public read-only API
    config.py              # Table names + hardcoded OpenAI model names + path detection
    settings.py            # Pydantic settings, lru_cache'd; loads .env AND .env.aws
    models.py              # Pydantic request/response models (large, shared across routes)
    llm.py                 # OpenAI/Langfuse wrappers with backoff retry
    slack.py               # Outbound Slack webhook helpers
    scheduler.py           # APScheduler (IST timezone)
    cron.py                # Scheduled jobs: usage stats, disk alerts
    websockets.py          # WebSocket manager for course-generation progress
    routes/                # 14 route modules (auth, org, user, cohort, course, task, chat, ai, batch, code, file, milestone, scorecard, integration, hva)
    db/                    # aiosqlite query layer, one module per domain
      __init__.py          # Table creation
      migration.py         # Manual migrations + triggers for created_at/updated_at
    bq/                    # BigQuery read path + SQLite→BQ sync cron
    utils/                 # db connection ctxmgr, s3, audio, file_analysis, concurrency, logging
tests/                     # mirrors src/api/ layout
```

`ai.py` is the heaviest route module — the core LLM coaching logic.

## Data model

SQLite at `/appdata/db.sqlite` (Docker) or `<repo>/db/db.sqlite` (local). Path detection is by `exists("/appdata")` in `src/api/config.py:5`.

Core tables (see `src/api/db/__init__.py` and `config.py` for canonical names): `organizations`, `org_api_keys`, `users`, `user_organizations`, `cohorts`, `user_cohorts`, `batches`, `user_batches`, `courses`, `course_cohorts`, `course_tasks`, `course_milestones`, `milestones`, `tasks`, `questions`, `blocks`, `tests`, `task_completions`, `chat_history`, `scorecards`, `question_scorecards`, `code_drafts`, `integrations`, `assignment`, `bq_sync`, `course_generation_jobs`, `task_generation_jobs`, `cv_review_usage`, `badges`, `tags`, `task_tags`.

- **Soft deletes** are pervasive via `deleted_at` — every query must filter `WHERE deleted_at IS NULL`.
- `created_at` / `updated_at` are maintained by SQLite triggers set up in `db/migration.py`.
- No ORM; use the helpers in `api/utils/db.py` (`get_new_db_connection` async context manager) and write parameterized SQL.

## External integrations

| Integration | Where | Env vars |
|---|---|---|
| OpenAI | `api/llm.py`, `api/routes/ai.py` | `OPENAI_API_KEY` |
| Langfuse (LLM tracing) | `api/settings.py:50-60`, `@observe()` in `routes/ai.py` | `LANGFUSE_SECRET_KEY`, `LANGFUSE_PUBLIC_KEY`, `LANGFUSE_HOST`, `LANGFUSE_TRACING_ENVIRONMENT` |
| Google OAuth | `api/routes/auth.py` | `GOOGLE_CLIENT_ID` |
| AWS S3 | `api/utils/s3.py` | `S3_BUCKET_NAME`, `S3_FOLDER_NAME` + standard AWS creds |
| BigQuery | `api/bq/*`, `api/public.py` | `GOOGLE_APPLICATION_CREDENTIALS`, `BQ_PROJECT_NAME`, `BQ_DATASET_NAME` |
| Slack webhooks | `api/slack.py` | `SLACK_USER_SIGNUP_WEBHOOK_URL`, `SLACK_COURSE_CREATED_WEBHOOK_URL`, `SLACK_USAGE_STATS_WEBHOOK_URL`, `SLACK_ALERT_WEBHOOK_URL` |
| Sentry | `api/main.py:61-67` | `SENTRY_DSN`, `SENTRY_ENVIRONMENT` |

Optional: `ENV` (staging/production label used in Slack messages).

OpenAI model names are pinned with date suffixes in `config.py:69-75` (`openai_plan_to_model_name`). If a pinned model is deprecated, calls fail — update this dict.

## Deployment

Docker-based. `docker-compose.yml` defines:

- `backend` — main API on 8001
- `public-api` — public/BQ API on 8002
- `cron` — scheduler; only runs under `--profile production`

Volume `/appdata` holds the SQLite DB, logs, and uploads. Healthcheck hits `/health`.

CI in `.github/workflows/`: `codecov.yml` runs pytest on push/PR; `deploy-staging.yml` and `deploy-prod.yml` build and push the image.

## Tests

```bash
./run_tests.sh
```

Runs pytest with coverage; writes `coverage_html/index.html` and `coverage.xml`. `pytest.ini` omits `websockets.py`, `startup.py`, `migration.py`, `routes/ai.py`, `main.py`, `config.py`, `bq/cron.py` from coverage. Async tests use `pytest-asyncio` in auto mode.

## Known-fragile / non-obvious

- **CORS is `allow_origins=["*"]`** in `api/main.py:106` with a comment to fix it. Tighten before exposing publicly.
- **Two FastAPI apps, two ports.** `main.py` (app) and `public.py` (public-api) are separate — code reuse is by import, not shared router. Changes that touch shared models or DB helpers need to be re-verified against both.
- **Settings are cached** via `@lru_cache` on `get_settings()` and bound at module load (`settings = get_settings()` in `settings.py:49`). Reconfiguring env mid-process won't take effect.
- **`.env.aws` is loaded unconditionally** in `settings.py:8-10`, even in local dev.
- **Scheduler uses IST.** Usage-stats Slack job runs Sun 23:55 IST; BQ sync runs 07:00 IST daily (`api/scheduler.py`, `api/bq/cron.py`). Expect off-by-timezone surprises.
- **Disk-space alert parses `df -h`** looking for the `overlay` mount, threshold hardcoded to 50 GB (`api/cron.py:60`). Fragile outside the expected Docker/EC2 layout.
- **Commented-out recovery logic** in `api/main.py:51-53` (`resume_pending_task_generation_jobs`, `resume_pending_course_structure_generation_jobs`). Interrupted generation jobs are not currently resumed on boot.
- **LLM calls use `@backoff.on_exception`** with up to 5 exponential retries (`api/llm.py:28,70`). A flaky upstream can tie up a request for a while.
- **`api/utils/concurrency.py:async_batch_gather`** sleeps 1s between batches — baked in, not configurable.
- **Soft deletes are easy to forget.** New queries without `deleted_at IS NULL` will silently return deleted rows.
- **`models.py` is large and shared.** Editing a model here can break routes you didn't touch — grep before changing fields.
- **Raw SQL everywhere.** All user input must be passed as parameters; no ORM safety net.

## What to check before a change

- **New SQL query?** Filter `WHERE deleted_at IS NULL` on every soft-deleted table (nearly all of them). Pass user input only as bound parameters.
- **Touching `models.py` or anything in `db/`?** Grep the routes — Pydantic models and DB helpers are shared across the whole API and across `main.py` / `public.py`.
- **Adding or editing a route?** Confirm whether it belongs on the **main API** (`api/main.py`) or the **public API** (`api/public.py`), or both. They are separate FastAPI apps.
- **New LLM call?** Route it through `api/llm.py` so backoff + Langfuse tracing apply. Pick a plan from `openai_plan_to_model_name` in `config.py:69-75`; don't hardcode a model name.
- **Env-var change?** Add it to `settings.py` and update `.env.example` (and `.env.aws.example` if it's AWS-scoped). Settings are `@lru_cache`'d — restart the process to pick it up.
- **Scheduled job?** `scheduler.py` runs in IST. Write the cron in IST and note it in the job.
- **External side effects** (S3 writes, Slack posts, BQ inserts) — gate on `settings.env` so local dev doesn't spam real channels.
- **Run tests:** `./run_tests.sh`. If you edit something in the coverage-omit list in `pytest.ini`, add targeted tests manually.

## Domain glossary

Core hierarchy: **Organization → Cohort → User** (with role) and **Organization → Course → Milestone → Task → (Question | Assignment)**.

- **Organization** (`organizations`) — the top-level tenant. Owns courses, cohorts, users, milestones, scorecards. The frontend calls this a **School** in routes and UI; same concept.
- **Cohort** (`cohorts`) — a group of users inside an org who take courses together. Membership + role lives in `user_cohorts`. Courses are attached to cohorts via `course_cohorts` (optional drip-feed schedule).
- **Batch** (`batches`) — a subdivision of a cohort for finer-grained grouping/analytics. FK is `cohort_id`, not `org_id`. Membership in `user_batches`. Courses don't attach to batches.
- **Role** (`learner` / `mentor`) — assigned **per cohort** in `user_cohorts.role` (constants in `config.py:54-55`). The same user can be a learner in one cohort and a mentor in another. Org-level roles (`owner`/`admin`) are separate and live in `user_organizations`.
- **Course** (`courses`) — owned by an org. Contains milestones (ordered via `course_milestones`) and tasks (ordered within a milestone via `course_tasks`).
- **Milestone** (`milestones`) — a grouping of tasks inside a course. Has an optional color and optional `unlock_at`. The sentinel `[UNASSIGNED]` milestone (`config.py:66-67`, color `#808080`) is used for tasks without an explicit milestone.
- **Task** (`tasks`) — the unit of learning work. `TaskType` is one of `QUIZ`, `LEARNING_MATERIAL`, `ASSIGNMENT` (`models.py:189-203`). A quiz task has child **Questions**; an assignment task has a 1:1 row in `assignment`; a learning-material task has neither.
- **Question** (`questions`) — a single item inside a quiz task (`task_id` FK). Can reference a scorecard via `question_scorecards`. Not a standalone entity.
- **Assignment** (`assignment`) — 1:1 with a task of type `ASSIGNMENT`. Holds the prompt `blocks`, `input_type` (code/text/audio), `response_type`, evaluation criteria, `max_attempts`. No child questions.
- **Block** — rich-content node authored in BlockNote. Stored as JSON in `tasks.blocks` / `questions.blocks` / `assignment.blocks`. **No `blocks` table** despite the `blocks_table_name` constant.
- **Scorecard** (`scorecards`) — an org-level rubric (list of `ScorecardCriterion` with min/max/pass scores) used for AI-assisted grading of quiz questions and assignments.
- **Chat history** (`chat_history`) — per-user conversation with the AI coach, tied to **either** a `task_id` **or** a `question_id` (one of the two, enforced in `db/chat.py:23-25`). Marking a session complete inserts a row in `task_completions`.
- **Task completion** (`task_completions`) — records a user finishing a task or answering a question. References `task_id` or `question_id`, never both.
- **Code draft** (`code_drafts`) — in-progress code for a user+question. Upsert semantics via `POST /code/`. Keyed by `question_id` (not `task_id`).
- **Integration** (`integrations`) — per-user OAuth connection to a third-party service. **Notion** is the only integration type wired up end-to-end (`routes/integration.py` + frontend `/api/integrations/*`).
- **Course / task generation job** (`course_generation_jobs`, `task_generation_jobs`) — async AI-driven generation. Status (`started`/`pending`/`completed`/`failed`) is polled/streamed to the frontend via the WebSocket manager in `websockets.py`.
- **HVA** — **HyperVerge Academy**, a specific org hardcoded by name in `db/org.py:193`. The `/hva` routes (`routes/hva.py`) expose helpers like "is this user an HVA learner?" and "what's the HVA org id?". Not a general concept.
- **Groups** (`groups`, `user_groups`) — **legacy, unused.** Tables are dropped in migrations (`db/__init__.py:739-740`). Ignore unless you're cleaning them up.
