# ForgeBoard

ForgeBoard is a collaborative project management platform for organizing
workspaces, projects, issues, and team activity in one place.

It provides Kanban-based issue tracking, project and workspace management,
role-based access control, comments, labels, activity history, real-time
collaboration, and GitHub integration.

## Features

- Workspace and project management
- Role-based access control for workspaces and projects
- Kanban board for issue tracking
- Issue priorities, labels, comments, and status transitions
- Project activity history
- Real-time updates across connected clients
- Workspace member management
- GitHub repository integration
- Search and filtering
- Session-based authentication
- Health and readiness endpoints
- Production deployment with automated CI

## Tech Stack

### Frontend

- Next.js
- React
- TypeScript
- Tailwind CSS

### Backend

- Node.js
- Express
- TypeScript
- Prisma
- Zod

### Data & Infrastructure

- PostgreSQL
- Redis
- Socket.IO
- Docker
- GitHub Actions

### Deployment

- Vercel — frontend
- Render — API
- Supabase — PostgreSQL
- Upstash — Redis

## Architecture

ForgeBoard uses a monorepo structure with a separate web application,
API, shared types, validation schemas, and configuration packages.

```text
forgeboard/
├── apps/
│   ├── web/          # Next.js frontend
│   └── api/          # Express API
│
├── packages/
│   ├── types/        # Shared TypeScript types
│   ├── validation/   # Shared Zod schemas
│   └── config/       # Shared configuration
│
└── ...
```

The backend follows a layered structure:

```text
HTTP Request
     │
     ▼
Controller
     │
     ▼
Middleware
     │
     ▼
Service
     │
     ▼
Repository
     │
     ▼
PostgreSQL
```

Controllers handle HTTP concerns, services contain application logic and
authorization, and repositories are responsible for database access.

PostgreSQL is the source of truth for persistent application data. Redis is
used for session storage, rate limiting, and real-time coordination.

## Real-time Collaboration

ForgeBoard uses Socket.IO for real-time project updates.

Each project has its own Socket.IO room. Clients join a project room only
after the server verifies that the user has access to that project.

A typical mutation follows this flow:

```text
Client
  │
  │ REST request
  ▼
Express API
  │
  │ authorization + validation
  ▼
Service
  │
  │ transaction
  ▼
PostgreSQL
  │
  │ successful commit
  ▼
Socket.IO
  │
  ▼
Project room
  │
  ├── Client A
  └── Client B
```

The database remains authoritative. Real-time events are used to keep
connected clients synchronized rather than acting as the primary source
of application state.

## Authentication & Authorization

Authentication uses server-side sessions stored in Redis and signed
HTTP-only cookies.

The API performs authorization on the server for every workspace- and
project-scoped mutation. Client-side route guards are used for navigation,
but they are not treated as a security boundary.

Workspace roles and project membership determine which resources a user
can access and modify.

## GitHub Integration

ForgeBoard supports connecting a GitHub account and associating repositories
with projects.

The integration uses GitHub OAuth for account authorization and webhooks for
receiving repository events.

GitHub credentials are kept server-side and are not exposed to the client.

## Performance

The API was benchmarked against a standard development dataset covering
issue listing, issue creation, issue movement, activity retrieval, and
project search.

Search initially became the main bottleneck because of wildcard `ILIKE`
queries. PostgreSQL trigram support and GIN indexes were added for the
searchable issue fields.

After the optimization, the search endpoint reached:

| Virtual Users | RPS | p50 | p95 | p99 |
|---:|---:|---:|---:|---:|
| 10 | 204.3 | 47 ms | 84 ms | 92 ms |
| 25 | 210.2 | 116 ms | 205 ms | 231 ms |
| 50 | 194.1 | 269 ms | 440 ms | 453 ms |

No request errors were recorded during these benchmark runs.

## Testing

The repository includes unit, integration, and end-to-end tests.

```bash
# Run the complete test suite
npm test

# Typecheck
npm run typecheck

# Lint
npm run lint

# Build the API
npm run build --workspace=@forgeboard/api

# Build the web application
npm run build --workspace=@forgeboard/web
```

Production behavior was also verified using independent browser sessions,
including authentication persistence, workspace isolation, issue mutations,
and real-time synchronization.

## Local Development

### Prerequisites

- Node.js
- npm
- PostgreSQL
- Redis

### Installation

Clone the repository and install dependencies:

```bash
git clone https://github.com/raghavkhetarpal/ForgeBoard.git
cd ForgeBoard
npm install
```

Configure the environment variables required by the API and web application.

Example environment files are provided in the respective application
directories.

Generate the Prisma client and apply database migrations:

```bash
npx prisma generate
npx prisma migrate dev
```

Start the development applications:

```bash
npm run dev
```

The exact scripts and environment variables can be found in the package
and environment configuration files.

## Production

The production deployment is split across the following services:

```text
                 ┌─────────────────┐
                 │     Vercel      │
                 │   Next.js Web   │
                 └────────┬────────┘
                          │
                          │ HTTPS
                          ▼
                 ┌─────────────────┐
                 │     Render      │
                 │  Express API    │
                 └───────┬─┬───────┘
                         │ │
              ┌──────────┘ └──────────┐
              ▼                       ▼
       ┌─────────────┐         ┌─────────────┐
       │  Supabase   │         │   Upstash   │
       │ PostgreSQL  │         │    Redis    │
       └─────────────┘         └─────────────┘
```

The API exposes health endpoints for deployment and infrastructure checks:

```text
GET /health
GET /health/ready
GET /health/metrics
```

The readiness endpoint verifies connectivity to the primary database and
Redis before reporting the service as ready.

## Repository Structure

```text
apps/
  api/
    src/
      infrastructure/
      middleware/
      modules/
      routes/
  web/
    src/
      components/
      hooks/
      lib/
      modules/

packages/
  config/
  types/
  validation/
```

## License

This project is currently intended for personal, educational, and portfolio
use.