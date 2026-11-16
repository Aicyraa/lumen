<h1 align="center">
  <img src="apps/web/public/favicon.svg" alt="Lumen logo" width="56" align="absmiddle">
  &nbsp;Lumen
</h1>

<h4 align="center">Answer from your documents. Cite every source.</h4>

<p align="center">
  A <b>multi-tenant RAG gateway</b> for <i>teams building document-grounded chat</i>. It combines an Express API, a FastAPI retrieval service and tenant-owned model providers. Users get isolated projects, source quotes, routing details and estimated provider cost.
</p>

<p align="center"><sub>Open source · MIT · Node.js 22+ · Python 3.12+</sub></p>

<p align="center">
  <img alt="TypeScript 7" src="https://img.shields.io/badge/TypeScript-7-555555?style=for-the-badge&logo=typescript&logoColor=white&labelColor=3178C6">
  <img alt="Node.js 22" src="https://img.shields.io/badge/Node.js-22-555555?style=for-the-badge&logo=nodedotjs&logoColor=white&labelColor=5FA04E">
  <img alt="React 19" src="https://img.shields.io/badge/React-19-555555?style=for-the-badge&logo=react&logoColor=black&labelColor=61DAFB">
  <img alt="Vite 8" src="https://img.shields.io/badge/Vite-8-555555?style=for-the-badge&logo=vite&logoColor=white&labelColor=646CFF">
  <img alt="Python 3.12" src="https://img.shields.io/badge/Python-3.12-555555?style=for-the-badge&logo=python&logoColor=white&labelColor=3776AB">
  <img alt="PostgreSQL 16" src="https://img.shields.io/badge/PostgreSQL-16-555555?style=for-the-badge&logo=postgresql&logoColor=white&labelColor=4169E1">
  <img alt="Docker" src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white">
</p>

<p align="center">
  <a href="#what-problem-does-it-solve">Problem</a> ·
  <a href="#features">Features</a> ·
  <a href="#architecture">Architecture</a> ·
  <a href="#getting-started">Quick start</a>
</p>

### What problem does it solve?

Teams that add document chat to a product must solve tenant isolation, ingestion, retrieval, model routing and evidence validation at the same time. Lumen gives each project its own documents, API keys and model configuration, then exposes one chat endpoint for the customer’s application. The retrieval service searches only the tenant’s data, validates evidence quotes and returns a grounded answer or explicitly says when the documents do not contain one.

### Features

- **Tenant isolation**<br>Scopes sessions, API keys, documents and retrieval by the authenticated tenant.
- **Hybrid retrieval**<br>Combines tenant-local BM25 and vector candidates with rank fusion and a local reranker.
- **Evidence citations**<br>Validates model quotes against retrieved passages and writes the answer citations.
- **Model routing**<br>Routes easy, hard and unanswered questions to the appropriate tenant model tier.
- **Bring your own models**<br>Stores encrypted tenant provider keys and checks configured endpoints before use.
- **Project dashboard**<br>Manages documents, keys, models, requests, analytics, usage meters and a Try it box.
- **Account security**<br>Supports email verification plus Google and GitHub sign-in without implicit account linking.
- **Operational limits**<br>Enforces document, request-per-minute, monthly-request and project limits from environment variables.

### Usage

Run the stack, open the dashboard, create a project and upload a PDF, text or Markdown document before sending a grounded question through the dashboard or API.

#### Run the main workflow

```bash
pnpm bootstrap
pnpm env:check
pnpm db:up
pnpm db:migrate
pnpm dev
```

Open <http://localhost:5173>, then configure a project model in the dashboard and use the Try it box. The customer-facing API accepts the same project’s API key at `POST /v1/chat`.

#### Local document workflow

```bash
cd apps/rag-service
.venv/bin/python -m app.cli ingest tenant_a samples/harbor_cafe_handbook.md
.venv/bin/python -m app.cli ask tenant_a "What are the cafe's opening hours?"
```

The CLI workflow is for local testing; endpoint ingestion requires the API to create the tenant document first.

### Environment and configuration

Each service reads its own environment file, and real environment variables override values loaded from that file. Copy the example file for the service you are configuring:

```bash
cp apps/api/.env.example apps/api/.env
cp apps/rag-service/.env.example apps/rag-service/.env
cp apps/web/.env.example apps/web/.env
```

#### Required service variables

| Service | Variables |
| --- | --- |
| API | `DATABASE_URL`, `BETTER_AUTH_SECRET`, `BETTER_AUTH_URL`, `DASHBOARD_ORIGIN`, `INTERNAL_SECRET`, `RAG_SERVICE_URL`, `MODEL_KEY_ENCRYPTION_SECRET`, `MAX_DOCUMENTS_PER_TENANT`, `RATE_LIMIT_PER_MINUTE`, `MAX_REQUESTS_PER_MONTH`, `MAX_PROJECTS_PER_USER`, `NODE_ENV` |
| RAG service | `DATABASE_URL`, `INTERNAL_SECRET`, `NODE_ENV` |
| Web production build | `VITE_API_URL` |

`INTERNAL_SECRET` must match between the API and RAG service. In production, the API also requires `SMTP_URL` and `MAIL_FROM`. Optional social sign-in variables are `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, `GITHUB_CLIENT_ID` and `GITHUB_CLIENT_SECRET`.

#### Configuration files

- `apps/api/config.json` contains API tunables and accepts upper-snake-case environment overrides.
- `apps/rag-service/app/config.yaml` contains models, router thresholds, limits and messages.
- `apps/web/.env` exposes only variables prefixed with `VITE_` to the browser.
- `infra/sql/` contains numbered migrations applied by `pnpm db:migrate`.

### API reference

The API listens on `http://localhost:3000` by default. Public `/v1/*` routes require a valid project API key. Dashboard routes under `/api/dashboard` require the Better Auth session cookie and use the session’s active project as the tenant.

#### `POST /v1/chat`

Send a tenant-scoped question to the RAG pipeline.

```json
{
  "query": "When does enrollment close?",
  "session_id": "optional-conversation-id"
}
```

The response includes the grounded answer, source citations, route information and usage. The request body accepts a required `query` and an optional `session_id`; both are bounded by API configuration.

#### `POST /v1/documents`

Upload one PDF, `.txt` or `.md` file as multipart form data with the field name `file`. The API creates a processing document and the RAG service extracts, chunks, embeds and stores it for the authenticated tenant.

#### `GET /api/dashboard/usage`

Return document, per-minute request and monthly request usage for the session’s active project.

#### `POST /api/dashboard/try`

Run the same chat pipeline as `POST /v1/chat` with the dashboard session instead of an API key. The shared request limiter applies to both routes.

#### Errors and internal routes

Errors use `{ "error": { "code": "...", "message": "..." } }`. The RAG service’s `/internal/*` routes are not public; calls require the `X-Internal-Secret` header. Only `GET /internal/health` is public for liveness checks.

### Architecture

```mermaid
flowchart LR
  owner([Business owner]) --> web["apps/web<br/>React dashboard"]
  client([Customer chatbot]) --> api["apps/api<br/>Express + Better Auth"]
  web -->|"/api and /v1"| api
  api -->|"internal HTTPS"| rag["apps/rag-service<br/>FastAPI RAG service"]
  api --> db[("Postgres + pgvector")]
  rag --> db
  rag -->|"tenant model keys"| models["Model providers"]
  api -->|"API key, limits, logs"| rag
```

<sub>The API owns identity and tenant boundaries; the internal RAG service handles ingestion, retrieval and grounded generation.</sub>

### Project structure

```text
lumen/  # multi-service RAG gateway workspace
├── .agents/                       # vendored agent skills
│   └── skills/                    # project files and modules
├── .claude/                       # agent configuration and skills
│   ├── agents/                    # project files and modules
│   └── skills/                    # project files and modules
├── .codex/                        # coding agent hooks
├── .github/                       # continuous integration workflows
│   └── workflows/                 # project files and modules
├── .serena/                       # project navigation configuration
│   └── memories/                  # project files and modules
├── apps/                          # deployable services
│   ├── api/                       # Express API and auth modules
│   ├── rag-service/               # FastAPI retrieval service
│   └── web/                       # React dashboard and public site
├── docs/                          # product and engineering documentation
│   └── lumen-website-ui-mockups/  # project files and modules
├── infra/                         # database and deployment configuration
│   └── sql/                       # versioned SQL migrations
├── scripts/                       # repository automation helpers
├── tools/                         # evaluation and developer tools
│   └── eval/                      # tenant isolation evaluations
├── LICENSE
├── README.md
├── docker-compose.yml
└── package.json
```

### Getting started

#### Prerequisites

- Node.js 22 or newer and pnpm 12 or newer
- Python 3.12 or newer
- Podman or Docker for the local PostgreSQL 16 and pgvector database

Each app has its own environment file: `apps/api/.env`, `apps/rag-service/.env`, `apps/web/.env` and `infra/.env`. Start by copying the corresponding `.env.example` files with the bootstrap command, then fill in the required values.

#### Clone and run

```bash
git clone https://github.com/Aicyraa/lumen.git
cd lumen
pnpm bootstrap
```

```bash
pnpm env:check
pnpm db:up
pnpm db:migrate
pnpm dev
```

Open <http://localhost:5173>. The dashboard uses `VITE_API_URL`; the API’s `DASHBOARD_ORIGIN` must match the dashboard origin for cookies and CORS.

#### Useful commands

| Command | Purpose |
| --- | --- |
| `pnpm dev:api` | Start the API only. |
| `pnpm dev:web` | Start the web app only. |
| `pnpm dev:rag` | Start the RAG service only. |
| `pnpm build` | Build the web app and fetch pinned RAG model files. |
| `pnpm check` | Run typechecking, linting and tests. |
| `pnpm db:down` | Stop the local database container. |
| `pnpm db:status` | Show applied and pending migrations. |
| `pnpm eval:isolation` | Run the tenant isolation evaluation. |

#### Run the tests

Create the test database once with `pnpm db:psql`, then run:

```bash
pnpm test
```

The repository also includes focused checks:

```bash
pnpm --filter @lumen/web test
pnpm --filter @lumen/api test
pnpm --filter @lumen/rag-service test
apps/rag-service/.venv/bin/python -m pytest tools/eval/tests -q
pnpm eval:isolation
```

No test calls a real model provider. GitHub Actions runs typechecking, linting, app tests, evaluation tests, tenant isolation and the web build.

### Contributors

<a href="https://github.com/Aicyraa/lumen/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=Aicyraa/lumen" alt="Lumen contributors">
</a>

### License

Distributed under the MIT License. See [`LICENSE`](LICENSE) for details.
