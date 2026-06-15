# Module Boundaries

## Purpose

This document defines the target monorepo layout, module responsibilities, and dependency direction. Its job is to keep the repository understandable to both AI agents and engineers over time.

## Boundary Principles

- shared code should be shared because of stable domain value, not convenience
- applications may depend on shared packages, but shared packages must not depend on applications
- strategy logic must not directly embed exchange transport details
- frontend view models should not be shaped by raw runtime internals
- bot runtime state should not depend on UI concerns

## Recommended Repository Layout

```text
apps/
  tool-web/
  control-api/
  bot-runtime/
  scheduler/

packages/
  domain/
  strategy-sdk/
  risk-sdk/
  execution-sdk/
  polymarket-client/
  event-contracts/
  config-contracts/
  read-models/
  ui-kit/
  design-tokens/
  observability/

infra/
  docker/
  compose/
  migrations/
  seed/

docs/
```

## Application Responsibilities

### `tool-web`

Responsibilities:
- operator UI
- dashboard rendering
- strategy editing workflows
- runtime control interactions
- replay and diagnostics views

Must not contain:
- venue execution logic
- strategy evaluation logic
- direct persistent runtime mutation outside APIs

### `control-api`

Responsibilities:
- serve operator and read APIs
- own configuration workflows
- own validation and activation of config versions
- coordinate runtime commands

Must not contain:
- long-running exchange event loops
- direct UI components

### `bot-runtime`

Responsibilities:
- event ingestion
- normalization
- strategy execution
- risk evaluation
- execution and reconciliation

Must not contain:
- human workflow UI logic
- mutable spreadsheet-based control assumptions

### `scheduler`

Responsibilities:
- periodic market indexing
- statistics refresh
- replay compaction
- maintenance jobs

## Shared Package Responsibilities

### `domain`

Contains:
- core entities
- value objects
- enums
- domain invariants

Examples:
- Market
- Position
- Order
- Exposure
- StrategyConfig
- RiskDecision

### `strategy-sdk`

Contains:
- strategy interfaces
- standardized input context
- intent output models
- config schema helpers

### `risk-sdk`

Contains:
- policy interfaces
- policy result models
- policy composition helpers

### `execution-sdk`

Contains:
- execution intent types
- result types
- idempotency contracts
- retry classification

### `polymarket-client`

Contains:
- market API integration
- user and market websocket integration
- venue model translation
- merge execution adapter

This package is allowed to know Polymarket-specific details.

### `event-contracts`

Contains:
- runtime event schemas
- command schemas
- audit event models

### `config-contracts`

Contains:
- strategy config schemas
- runtime config schemas
- market group schemas

### `read-models`

Contains:
- UI-facing projections
- dashboard response types
- timeline view models

### `ui-kit`

Contains:
- shared frontend components
- layout primitives
- status badges
- tables
- timeline elements

### `design-tokens`

Contains:
- color tokens
- typography tokens
- spacing
- elevation
- motion tokens

### `observability`

Contains:
- logging conventions
- metrics helpers
- trace helpers
- health models

## Dependency Direction

Recommended dependency rule:

```text
apps -> packages
tool-web -> read-models, config-contracts, ui-kit, design-tokens
control-api -> domain, config-contracts, event-contracts, read-models, observability
bot-runtime -> domain, strategy-sdk, risk-sdk, execution-sdk, polymarket-client, event-contracts, observability
scheduler -> domain, polymarket-client, read-models, observability

shared packages -> other shared packages only when domain-stable
design-tokens -> no app dependencies
domain -> no app dependencies
strategy-sdk -> domain
risk-sdk -> domain, strategy-sdk only if justified
execution-sdk -> domain
polymarket-client -> execution-sdk, domain
read-models -> domain, config-contracts
```

## Anti-Boundaries To Avoid

Do not allow:
- `tool-web` importing bot runtime internals
- strategies calling the exchange client directly
- read models built inside React components
- venue-specific enums leaking into all packages
- configuration mutation bypassing versioning

## Shared State Rules

Durable state belongs in database-backed repositories.

Ephemeral runtime state belongs in runtime stores or Redis-backed services.

UI state belongs in the frontend.

Do not recreate the current repository pattern where all categories collapse into one mutable global module.
