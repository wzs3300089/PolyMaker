# System Architecture

## Purpose

This document defines the target technical architecture for one repository containing two software products:
- the operator-facing market-making tool
- the automated market-making bot runtime

It is intentionally more structured than the current repository. The current code demonstrates useful flows, but it mixes runtime concerns too aggressively for a production-quality system.

## Architecture Summary

The target system should be organized as:
- one monorepo
- shared domain and infrastructure packages
- two deployable applications
- one unified event and state model
- one frontend system for operator workflows

## Target Topology

```mermaid
flowchart LR
    A["Frontend Applications"] --> B["Application APIs"]
    B --> C["Control Services"]
    B --> D["Read Models"]
    C --> E["Bot Runtime Orchestrator"]
    E --> F["Strategy Engine"]
    E --> G["Risk Engine"]
    E --> H["Execution Engine"]
    H --> I["Polymarket Integrations"]
    I --> J["CLOB API / WS / Polygon"]
    E --> K["State Store"]
    C --> K
    D --> K
    E --> L["Metrics / Audit / Replay Store"]
    D --> L
```

## Recommended Technology Stack

### Monorepo

- `pnpm` workspace for repository orchestration
- `turbo` for task execution, caching, and pipeline coordination

Reasoning:
- one lockfile and predictable dependency topology
- straightforward frontend and backend coexistence
- good support for shared packages and app-specific pipelines

### Frontend

- `Next.js 15` with App Router
- `React 19`
- `TypeScript`
- `Tailwind CSS 4`
- `shadcn/ui` primitives as a baseline, heavily customized
- `TanStack Query` for server state
- `Zustand` for local UI state where needed
- `Recharts` or `visx` for charts, chosen per complexity

Reasoning:
- excellent fit for authenticated operator dashboards and server-backed control surfaces
- mature ecosystem for complex internal tools
- supports deliberate visual design rather than locking the product into a commodity admin look

### Backend API Layer

- `FastAPI`
- `Pydantic v2`
- `SQLAlchemy 2`
- `PostgreSQL`
- `Redis`

Reasoning:
- Python is already the domain language in the current repository
- FastAPI is fast to implement, strongly typed, and AI-friendly
- PostgreSQL should be the source of truth for persistent product state
- Redis supports short-lived caches, pub/sub, throttling, and runtime coordination

### Bot Runtime

- Python 3.12
- `asyncio`
- `websockets`
- internal event bus abstraction
- worker processes or runtime instances managed separately from the web API

Reasoning:
- preserves the useful event-driven model from the current repository
- allows reuse of Polymarket client logic and domain math
- keeps strategy iteration friction low

### Background Jobs

- `Arq` or `RQ` for lighter background tasks if needed
- scheduled jobs for market indexing, statistics refresh, replay compaction, and reporting

### Data And Persistence

- `PostgreSQL` for durable state
- `Redis` for ephemeral runtime state and coordination
- object storage or local blob storage for replay artifacts and snapshots

### Auth

Version 1:
- operator auth via secure application login
- service auth for internal runtime calls

Future:
- role-based access control
- account-to-operator mapping
- environment-aware permissions

### Infrastructure

- Dockerized services
- one `docker-compose` path for local development
- deployable to a single VM first
- future-ready for container scheduler deployment if scale justifies it

## Architectural Planes

### 1. Control Plane

Responsibilities:
- strategy definitions
- parameter templates
- market groups
- runtime start and stop actions
- operator overrides
- review and audit

Primary interfaces:
- frontend console
- application API

### 2. Execution Plane

Responsibilities:
- event ingestion
- state normalization
- strategy evaluation
- risk evaluation
- order execution
- reconciliation
- merge workflows

Primary interfaces:
- venue APIs
- runtime coordination channels

### 3. Data Plane

Responsibilities:
- persistent configuration
- runtime snapshots
- market metadata
- account statistics
- audit log
- replay storage

### 4. Observability Plane

Responsibilities:
- health checks
- order lifecycle traces
- strategy decision explanations
- error telemetry
- exposure and PnL tracking

## Core Runtime Model

The bot runtime should process three major event classes:
- market events
- user account events
- scheduled reconciliation events

The current repository already proves the importance of these three flows. The target architecture keeps them, but replaces direct global-state mutation with explicit services and state repositories.

## Domain Services

The architecture should formalize the following services:
- Market Data Service
- Portfolio State Service
- Strategy Service
- Risk Policy Service
- Execution Service
- Merge Service
- Reconciliation Service
- Replay Service
- Metrics Service

Each service should expose well-defined input and output models.

## Persistence Model

### Durable State

Store in PostgreSQL:
- accounts
- market groups
- strategy definitions
- parameter templates
- bot instances
- order lifecycle records
- risk events
- replay metadata
- audit logs

### Ephemeral State

Store in Redis:
- hot order book fragments if needed
- runtime locks
- cooldown flags
- throttling counters
- runtime heartbeats

### Snapshot State

Store as structured snapshots:
- normalized positions
- active orders
- strategy context snapshots
- replay event windows

## API Surface

The backend should expose three API categories:

### Operator APIs

Used by the frontend:
- market discovery
- strategy configuration
- bot runtime control
- dashboards
- logs and replays

### Runtime APIs

Used by internal services:
- configuration fetch
- state persistence
- command publishing
- health reporting

### Read APIs

Optimized for visualization:
- dashboards
- historical summaries
- execution timelines
- market scoring views

## Deployment Shape

Version 1 recommended deployables:
- `web-app`
- `api-server`
- `bot-runtime`
- `scheduler`
- `postgres`
- `redis`

This is enough to support one operator and one account with strong internal separation.

## Evolution Strategy

Start with one operator and one account, but protect the future by designing:
- account identifiers in every relevant trading record
- operator identity in every control-plane mutation
- environment separation across development, paper, and production
- bot instance abstraction instead of a single hard-coded runtime

## Engineering Risks To Avoid

Do not carry forward these current-repository patterns:
- mutable global dictionaries as the core state model
- direct strategy-to-exchange calls without standardized intents
- naked exception swallowing
- configuration stored only in external spreadsheets
- merge execution as an opaque shell call

Each of these should be replaced with typed services, repositories, and explicit error semantics.
