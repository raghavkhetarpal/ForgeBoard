# ForgeBoard

**A collaborative engineering workspace for projects, issues, teams, and real-time coordination.**

ForgeBoard is a full-stack, multi-tenant project management and issue-tracking platform combining workspace isolation, server-side role-based access control (RBAC), Kanban workflows, PostgreSQL trigram search, GitHub OAuth and webhook integration, and real-time WebSocket synchronization via Socket.IO and Redis.

[Live App](https://forge-board-web.vercel.app) · [Repository](https://github.com/raghavkhetarpal/ForgeBoard) · [Architecture](docs/ARCHITECTURE.md) · [Deployment Guide](docs/DEPLOYMENT.md)

<p align="center">
  <img src="forgeboard-demo/screenshots/06-kanban/issue-kanban-board.png" width="100%" alt="ForgeBoard Kanban board showing populated UPI Payment Gateway Modernization project" />
</p>

---

## Feature Highlights

### Project Management
- **Multi-Tenant Workspaces:** Isolated organizational workspaces with slug routing and member management.
- **Projects & Milestones:** Project lifecycle states (`PLANNING`, `ACTIVE`, `ON_HOLD`, `COMPLETED`, `ARCHIVED`) and sprint milestones with completion tracking.
- **Kanban & Issue Tracking:** Six-column Kanban board (`BACKLOG`, `TODO`, `IN_PROGRESS`, `IN_REVIEW`, `DONE`, `CANCELLED`) with fractional floating-point card positioning.
- **Search & Filtering:** PostgreSQL `pg_trgm` GIN-indexed case-insensitive search paired with priority, status, label, assignee, and milestone filters.

### Collaboration
- **Comments & `@mentions`:** Markdown issue discussions with automatic email-based `@mention` extraction and user notifications.
- **Activity Audit Feed:** Reverse-chronological log of issue creation, status transitions, comments, and PR links.
- **In-App Notifications:** Header notification bell with unread counter and one-click mark-as-read actions.
- **Real-Time Synchronization:** Room-scoped Socket.IO broadcasts (`project:<projectId>`) over WebSocket-first transports backed by Redis pub/sub.

### Engineering Integrations
- **GitHub OAuth App:** Project-level GitHub account authorization with AES-256-GCM encrypted token storage at rest.
- **Repository & PR Linking:** Connect repositories to projects and link pull requests directly to issues.
- **Signed Webhooks:** `POST /api/webhooks/github` verifies `X-Hub-Signature-256` using constant-time HMAC-SHA256 comparison and deduplicates deliveries.

### Platform & Reliability
- **Server-Side RBAC:** Two-tier permission enforcement across Workspace (`OWNER`, `ADMIN`, `MEMBER`, `VIEWER`) and Project (`ADMIN`, `MEMBER`, `VIEWER`) roles.
- **Redis Coordination:** Stateful 7-day sessions, atomic IP-based auth rate limiting, password reset tokens, and Socket.IO adapter pub/sub.
- **Observability:** Liveness (`/health`), PostgreSQL + Redis readiness (`/health/ready`), and Prometheus-compatible metrics (`/health/metrics`).

---

## Screenshots & Product Walkthrough

> The screenshots below were captured at `1440×900` against a locally running instance populated with a fictional Indian corporate engineering dataset (**Aster Digital Technologies Pvt. Ltd.**). See [`forgeboard-demo/screenshots/`](forgeboard-demo/screenshots/) for all 24 showcase captures.

### 1. Workspace & Dashboard

<p align="center">
  <img src="forgeboard-demo/screenshots/02-dashboard/dashboard-overview.png" width="100%" alt="ForgeBoard workspace selector dashboard" />
</p>
<p align="center"><em>Workspace selector dashboard showing user role and joined workspace metadata.</em></p>

<p align="center">
  <img src="forgeboard-demo/screenshots/03-workspaces/workspace-overview-projects.png" width="100%" alt="Workspace overview listing 5 active and planning projects" />
</p>
<p align="center"><em>Workspace overview displaying project cards, statuses, member count, and workspace role.</em></p>

<details>
<summary>View Workspace Members & Settings screenshots</summary>
<br />
<p align="center">
  <img src="forgeboard-demo/screenshots/03-workspaces/workspace-members.png" width="100%" alt="Workspace members roster and RBAC roles" />
</p>
<p align="center"><em>Workspace members directory showing OWNER, ADMIN, MEMBER, and VIEWER assignments.</em></p>
<p align="center">
  <img src="forgeboard-demo/screenshots/03-workspaces/workspace-settings.png" width="100%" alt="Workspace settings page" />
</p>
<p align="center"><em>Workspace configuration and administrative controls.</em></p>
</details>

### 2. Project Management

<p align="center">
  <img src="forgeboard-demo/screenshots/04-projects/project-overview.png" width="100%" alt="Project overview analytics and summary" />
</p>
<p align="center"><em>Project overview summarizing issue breakdown, status metrics, and timeline.</em></p>

<p align="center">
  <img src="forgeboard-demo/screenshots/04-projects/project-milestones.png" width="100%" alt="Project milestones and sprint progress" />
</p>
<p align="center"><em>Sprint milestones with open/closed states and issue completion progress.</em></p>

<details>
<summary>View Project List View & Project Members screenshots</summary>
<br />
<p align="center">
  <img src="forgeboard-demo/screenshots/04-projects/project-list-view.png" width="100%" alt="Project issue list view" />
</p>
<p align="center"><em>Tabular issue list view with sorting and quick filtering.</em></p>
<p align="center">
  <img src="forgeboard-demo/screenshots/04-projects/project-members.png" width="100%" alt="Project members management" />
</p>
<p align="center"><em>Project-level member roster and role access controls.</em></p>
</details>

### 3. Issue Tracking & Search

<p align="center">
  <img src="forgeboard-demo/screenshots/05-issues/issue-detail-comments.png" width="100%" alt="Issue detail modal with labels, milestone, and linked pull request" />
</p>
<p align="center"><em>Issue detail modal displaying status, priority, due date, milestone, labels, and linked pull request <code>#142</code>.</em></p>

<details>
<summary>View Comments Thread & Trigram Search screenshots</summary>
<br />
<p align="center">
  <img src="forgeboard-demo/screenshots/05-issues/issue-detail-comments-thread.png" width="100%" alt="Issue comments thread with @mentions" />
</p>
<p align="center"><em>Issue comment thread supporting Markdown and <code>@mention</code> notifications.</em></p>
<p align="center">
  <img src="forgeboard-demo/screenshots/05-issues/issue-search-results.png" width="100%" alt="Issue search results filtered by query" />
</p>
<p align="center"><em>Issue search backed by PostgreSQL <code>pg_trgm</code> GIN indexes.</em></p>
</details>

### 4. Collaboration & Real-Time Synchronization

<p align="center">
  <img src="forgeboard-demo/screenshots/07-collaboration/activity-feed.png" width="100%" alt="Project activity audit feed" />
</p>
<p align="center"><em>Project activity feed recording issue creation, status changes, comments, and PR links.</em></p>

<p align="center">
  <img src="forgeboard-demo/screenshots/07-collaboration/notifications-dropdown.png" width="100%" alt="Unread notifications dropdown" />
</p>
<p align="center"><em>In-app notification dropdown triggered by <code>@mentions</code> and issue comments.</em></p>

<p align="center">
  <img src="forgeboard-demo/screenshots/10-realtime/realtime-session-b-synced-card.png" width="100%" alt="Real-time Socket.IO issue synchronization in second browser session" />
</p>
<p align="center"><em>Two-browser real-time verification: an issue created by Aarav Mehta appears immediately in Ananya Iyer's session without refreshing.</em></p>

### 5. GitHub Integration

<p align="center">
  <img src="forgeboard-demo/screenshots/08-integrations/github-integration-connected.png" width="100%" alt="Project GitHub integration settings showing connected repository" />
</p>
<p align="center"><em>Project GitHub integration view (locally simulated demo integration with placeholder credentials and repository <code>asterdigital-eng/upi-orchestrator</code>).</em></p>

---

## Architecture

ForgeBoard is structured as an npm workspaces monorepo with separated frontend (`apps/web`), backend (`apps/api`), and shared packages (`packages/types`, `packages/validation`, `packages/config`).

```mermaid
flowchart TD
    Browser["Browser Clients (Next.js 14 App Router)"]
    API["Express 4 REST API (apps/api)"]
    Middleware["Auth, RBAC & Validation Middleware"]
    Services["Domain Services"]
    Repos["Repositories (Prisma ORM)"]
    PG[("PostgreSQL 16\n(16 Models + pg_trgm GIN)")]
    Redis[("Redis 7\n(Sessions, Rate Limit, Socket.IO Adapter)")]
    Socket["Socket.IO Server (WebSocket + Polling)"]
    GitHub["GitHub OAuth & Webhooks"]

    Browser -->|"HTTPS REST (credentials: include)"| API
    Browser <-->|"WSS / Socket.IO"| Socket
    API --> Middleware --> Services --> Repos --> PG
    Services -->|"Session / Rate Limit"| Redis
    Services -->|"Post-Persistence Emit"| Socket
    Socket <-->|"Pub/Sub Sync"| Redis
    Services <-->|"OAuth & Repo API"| GitHub
    GitHub -->|"POST /api/webhooks/github (HMAC-SHA256)"| API
```

### Request & Real-Time Flow
1. The Next.js frontend issues credentialed HTTP requests (`credentials: 'include'`) to the Express API.
2. Express validates signed session cookies against Redis and enforces workspace/project RBAC on the server.
3. Controllers unpack Zod-validated payloads and delegate to Services; Services coordinate Repositories and Prisma ORM writes against PostgreSQL.
4. PostgreSQL remains the authoritative source of truth. After database persistence succeeds, Services emit Socket.IO events to `project:<projectId>` rooms.
5. `@socket.io/redis-adapter` distributes room broadcasts across server instances to update connected clients in real time.

---

## Technology Stack

| Layer | Technologies |
|---|---|
| **Frontend** | Next.js 14 (App Router), React 18, TypeScript, Tailwind CSS |
| **Backend** | Node.js 20, Express 4, TypeScript, Zod |
| **Database** | PostgreSQL 16, Prisma ORM 5 (`pg_trgm` GIN indexes) |
| **Cache & Coordination** | Redis 7 (`ioredis`, sessions, atomic rate limiting, Socket.IO adapter) |
| **Real-Time** | Socket.IO 4.8 (WebSocket-first with HTTP polling fallback) |
| **Authentication & Security** | Signed `HttpOnly` cookies, Bcrypt (12 rounds), AES-256-GCM, GitHub OAuth & HMAC-SHA256 webhooks |
| **DevOps & Testing** | Docker (multi-stage builds), GitHub Actions, Vitest, Playwright, Autocannon |
| **Production Hosting** | Vercel (Web), Render (API & Sockets), Supabase (PostgreSQL), Upstash (Redis) |

---

## Engineering Highlights

- **Multi-Tenant Isolation & Server-Side RBAC:** Every workspace and project route enforces server-side membership checks (`requireWorkspaceRole`, `requireProjectRole`) across `OWNER`, `ADMIN`, `MEMBER`, and `VIEWER` hierarchies. Workspace owners inherit administrative access to workspace projects; frontend guards are UX-only.
- **Fractional Kanban Reordering:** Issue `position` uses floating-point values (`(prev + next) / 2` on insertion, `1024` increments at bounds), allowing $O(1)$ card moves without renumbering entire columns.
- **Stateful Redis Sessions:** Sessions (`session:<id>`, 7-day TTL) and per-user session sets (`user_sessions:<userId>`) allow immediate session revocation upon password reset or workspace member removal. Production cookies configure `SameSite=None`, `Secure=true`, and `trust proxy = 1` for cross-origin Vercel-to-Render requests.
- **Authoritative State + Real-Time Sync:** Clients never mutate state directly over WebSockets. All writes go through validated REST endpoints and PostgreSQL; Socket.IO only synchronizes subscribed room members after persistence succeeds.
- **GitHub Secret Protection:** GitHub OAuth access tokens are encrypted at rest with AES-256-GCM (`iv:encrypted:authTag`), and incoming webhooks validate raw request buffers against `X-Hub-Signature-256` with `crypto.timingSafeEqual`.

---

## Performance & Benchmarking

The issue search endpoint (`GET /api/projects/:projectId/issues?q=benchmark&status=TODO`) was benchmarked using **Autocannon** (`scripts/run-benchmark.ts`) against a synthetic dataset of **10,000 issues** seeded via `scripts/seed-benchmark.ts` on local PostgreSQL 16 with `pg_trgm` GIN indexes on `issues(title)` and `issues(description)` (10-second runs after 2-second warmup).

| Concurrent Requests | Throughput | p50 Latency | p95 Latency | p99 Latency | Errors |
|---:|---:|---:|---:|---:|---:|
| 10 | 204.3 req/s | 47 ms | 84 ms | 92 ms | 0 |
| 25 | 210.2 req/s | 116 ms | 205 ms | 231 ms | 0 |
| 50 | 194.1 req/s | 269 ms | 440 ms | 453 ms | 0 |

*Disclosure: Results are from a controlled local benchmark (`benchmark-results.json`) using synthetic data and do not represent production SLA guarantees; hardware, network latency, and database pool sizing affect real-world throughput.*

---

## Local Development

### Prerequisites
- Node.js 20+ and npm 10+
- Docker Desktop (or local PostgreSQL 16 and Redis 7 instances)

### Setup
```bash
# 1. Clone and install workspace dependencies
git clone https://github.com/raghavkhetarpal/ForgeBoard.git
cd ForgeBoard
npm install

# 2. Configure environment variables
cp .env.example .env
# Ensure apps/web/.env defines NEXT_PUBLIC_API_URL and NEXT_PUBLIC_SOCKET_URL

# 3. Start PostgreSQL and Redis containers
docker compose up -d

# 4. Generate Prisma client and apply migrations
npx prisma generate
npx prisma migrate deploy

# 5. Start API (port 4000) and Web (port 3000)
npm run dev
```

For detailed deployment and environment configuration, see [`docs/DEPLOYMENT.md`](docs/DEPLOYMENT.md).

---

## Demo Environment

The repository includes screenshots and reports from a locally seeded demonstration environment modeled after a fictional Indian technology company (**Aster Digital Technologies Pvt. Ltd.**, Bengaluru):
- **1 Workspace:** `Aster Digital Technologies — Engineering`
- **10 Fictional Team Members** across engineering, design, QA, AI, data, and DevOps roles
- **5 Projects:** `PAY`, `DATA`, `WEB`, `OPS`, `AI`
- **46 Issues** across all 6 workflow statuses and 4 priorities, with milestones, labels, `@mention` comments, notifications, activity history, and real-time multi-session sync

*All demo data is strictly fictional and intended for local demonstration only. Do not run demo seed scripts against production databases.*

---

## Project Structure

```text
ForgeBoard/
├── .github/workflows/ci.yml        # Automated CI: lint, typecheck, unit/int tests, build, E2E
├── apps/
│   ├── api/                        # Express REST API, Socket.IO server, Prisma repositories
│   └── web/                        # Next.js 14 App Router frontend, Kanban UI, socket hooks
├── packages/
│   ├── config/                     # Shared ESLint, Prettier, and TypeScript configs
│   ├── types/                      # Shared domain DTOs and Socket.IO event interfaces
│   └── validation/                 # Shared Zod validation schemas
├── prisma/                         # Canonical schema (16 models, 7 enums) and SQL migrations
├── scripts/                        # Benchmark seeding and Autocannon load test scripts
├── tests/                          # Foundation integration test and Playwright E2E specs
├── docs/                           # Architecture, Deployment, and Engineering Handbook
└── forgeboard-demo/screenshots/    # Curated 24-screenshot visual showcase
```

---

## Testing

The repository includes **30 Vitest unit/integration suites** in `apps/api`, **1 root foundation integration test**, and **5 Playwright E2E specs** in `tests/e2e/`, automated in GitHub Actions (`.github/workflows/ci.yml`) across `lint-and-typecheck`, `test`, `build`, and `e2e` jobs.

```bash
# Run unit and integration tests
npm test

# Run Playwright E2E tests (requires local API + Web running)
npm run test:e2e

# Typecheck and lint all workspaces
npm run typecheck
npm run lint
```

---

## Documentation

- [Architecture Overview](docs/ARCHITECTURE.md) — Core architectural decisions, Redis usage, and non-goals
- [Deployment Guide](docs/DEPLOYMENT.md) — Production setup for Vercel, Render, Supabase, and Upstash

---

## License

Intended for personal, educational, and portfolio use.
