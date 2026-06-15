# Delivery Roadmap

## Purpose

This roadmap defines a practical path from the current reference repository to a complete one-monorepo, two-software system.

## Delivery Strategy

Build in vertical slices, not horizontal technology piles.

Each milestone should produce something demonstrably usable:
- visible UI
- real runtime behavior
- inspectable state
- meaningful logs

## Milestone 0: Foundation And Shape

Goals:
- create monorepo structure
- establish shared packages
- establish docs and coding rules
- set up local development environment

Deliverables:
- repository skeleton
- workspace tooling
- backend service bootstrap
- frontend shell bootstrap
- shared contracts and domain package

Exit criteria:
- apps can start locally
- packages build successfully
- CI baseline exists

## Milestone 1: Tool MVP

Goals:
- make the human-facing product useful before full bot sophistication

Deliverables:
- app shell
- overview dashboard
- market explorer backed by indexed market data
- strategy config CRUD
- bot instance list and basic controls

Exit criteria:
- operator can inspect markets
- operator can define configuration
- operator can start a stubbed runtime flow through real APIs

## Milestone 2: Runtime MVP

Goals:
- run a real event-driven bot with minimal but safe strategy behavior

Deliverables:
- websocket ingestion
- snapshot reconciliation
- normalized runtime state
- one production-worthy baseline strategy
- risk engine with core guards
- execution engine with place and cancel support

Exit criteria:
- bot can quote a controlled market set
- state survives reconnect and reconciliation
- operator can inspect actions through the tool

## Milestone 3: Merge, Replay, And Diagnostics

Goals:
- add the advanced operational features that make the system truly useful

Deliverables:
- merge engine
- replay event timeline
- order lifecycle tracing
- risk event feed
- diagnostics and explanation views

Exit criteria:
- merge behavior is visible and auditable
- failed or blocked actions can be explained from the UI

## Milestone 4: Frontend Excellence Pass

Goals:
- transform the tool from merely functional into a strong operational product

Deliverables:
- refined navigation
- denser and cleaner table systems
- command surfaces
- polished inspector patterns
- improved chart and timeline language
- motion and status feedback pass

Exit criteria:
- operators can answer core questions with fewer interactions
- interface feels productized rather than assembled

## Milestone 5: Multi-Instance And Evolution Guardrails

Goals:
- preserve the path to future multi-account and multi-operator support

Deliverables:
- bot instance abstraction
- account-aware schemas
- stronger audit and config activation workflow
- role-ready auth model

Exit criteria:
- no single-account assumption is hard-coded into domain boundaries
- adding operator roles later does not require major rewrites

## Suggested Implementation Order

1. Monorepo scaffolding and shared contracts
2. Frontend shell and control API baseline
3. Market indexing and read models
4. Strategy config management
5. Runtime event ingestion and normalized state
6. Baseline strategy and risk engine
7. Execution engine and reconciliation
8. Replay, audit, and merge support
9. Frontend refinement and operational polish

## Verification Standard

Each milestone should include:
- architecture review
- integration verification
- real or replay-based runtime exercise
- UI validation for operator usability
- documentation updates

## Frontend Quality Gate

Before calling the tool complete, verify:
- information hierarchy is clear on wide desktop layouts
- dense views remain readable
- action areas are visually distinct from analysis areas
- no page feels like a generic dashboard template
- navigation and inspector behavior reduce operator load

## What Not To Do

Do not:
- start with a huge permissions system
- overbuild multi-tenant concerns before single-operator depth exists
- ship runtime behavior without replay and diagnostics
- treat frontend polish as optional decoration

For this product, frontend clarity is part of operational correctness.
