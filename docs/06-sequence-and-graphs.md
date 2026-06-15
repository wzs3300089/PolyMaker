# Sequence And Graphs

## Purpose

This document provides the key sequence diagrams and design graphs required to understand and build the two-software monorepo.

## Sequence 1: Market-Making Tool Workflow

```mermaid
sequenceDiagram
    autonumber
    actor Operator as "Operator"
    participant UI as "Tool UI"
    participant API as "Control API"
    participant MarketSvc as "Market Service"
    participant StrategySvc as "Strategy Service"
    participant RuntimeSvc as "Runtime Control Service"
    participant ReadModel as "Read Model Store"
    participant Bot as "Bot Runtime"

    Operator->>UI: Open operations console
    UI->>API: Request dashboard data
    API->>ReadModel: Read summaries and latest state
    ReadModel-->>API: Dashboard view models
    API-->>UI: Render overview

    Operator->>UI: Review markets and select group
    UI->>API: Query markets with filters
    API->>MarketSvc: Fetch ranked market data
    MarketSvc-->>API: Market summaries
    API-->>UI: Render explorer and detail views

    Operator->>UI: Edit strategy config
    UI->>API: Save draft config
    API->>StrategySvc: Validate schema and semantics
    StrategySvc-->>API: Validated draft
    API-->>UI: Show diff and readiness

    Operator->>UI: Activate config and start bot instance
    UI->>API: Activate config version
    API->>RuntimeSvc: Publish runtime command
    RuntimeSvc->>Bot: Deliver command and config version
    Bot-->>RuntimeSvc: Ack
    RuntimeSvc-->>API: Command accepted
    API-->>UI: Show runtime state transition

    Bot->>ReadModel: Publish status, decisions, and metrics
    UI->>API: Poll or subscribe for updates
    API->>ReadModel: Read current runtime projections
    ReadModel-->>API: Runtime views
    API-->>UI: Update operator-facing state
```

## Sequence 2: Market-Making Bot Workflow

```mermaid
sequenceDiagram
    autonumber
    participant WS as "Polymarket WS"
    participant Sync as "Snapshot Sync"
    participant Normalize as "State Normalizer"
    participant State as "Runtime State Store"
    participant Strategy as "Strategy Engine"
    participant Risk as "Risk Engine"
    participant Exec as "Execution Engine"
    participant Venue as "Polymarket Venue"
    participant Merge as "Merge Engine"
    participant Audit as "Audit And Metrics"

    par Live market and user events
        WS-->>Normalize: book / price_change / order / trade events
    and Scheduled reconciliation
        Sync-->>Normalize: positions / orders / balances snapshots
    end

    Normalize->>State: Update normalized market and account state
    State->>Strategy: Trigger market evaluation with standardized context
    Strategy-->>Risk: Emit candidate intents
    Risk-->>Exec: Approved and clamped intents

    alt Merge opportunity detected
        Exec->>Merge: Request merge evaluation
        Merge->>Venue: Execute merge flow
        Venue-->>Merge: Merge result
        Merge->>State: Update merge-related state
        Merge->>Audit: Record merge event
    else Quote or cancel actions
        Exec->>Venue: Place or cancel orders
        Venue-->>Exec: Ack / reject / fill updates
        Exec->>State: Update order state
        Exec->>Audit: Record execution and result
    end

    Risk->>Audit: Record blocked actions and reasons
    State->>Audit: Publish health, exposure, and reconciliation outcome
```

## Graph 1: One Monorepo, Two Software Products

```mermaid
flowchart TD
    Root["Monorepo"] --> Tool["Software A: Market-Making Tool"]
    Root --> Bot["Software B: Market-Making Bot"]
    Root --> Shared["Shared Packages"]

    Shared --> Domain["Domain Models"]
    Shared --> Integrations["Polymarket Integrations"]
    Shared --> Contracts["API And Event Contracts"]
    Shared --> DesignTokens["Design Tokens"]

    Tool --> ToolUI["Frontend UI"]
    Tool --> ToolAPI["Control And Read APIs"]
    Tool --> Ops["Operator Workflows"]

    Bot --> Runtime["Runtime Orchestrator"]
    Bot --> Strategy["Strategy Engine"]
    Bot --> Risk["Risk Engine"]
    Bot --> Exec["Execution Engine"]
    Bot --> Recon["Reconciliation Engine"]
```

## Graph 2: Runtime Decision Path

```mermaid
flowchart LR
    Event["External Event"] --> Normalize["Normalize Event"]
    Normalize --> Context["Build Standardized Context"]
    Context --> Strategy["Run Strategy"]
    Strategy --> Intent["Emit Intent"]
    Intent --> Risk["Apply Risk Policies"]
    Risk -->|Allow| Execute["Execute Intent"]
    Risk -->|Reject| Explain["Record Rejection"]
    Execute --> State["Update Runtime State"]
    State --> Observe["Metrics / Audit / Replay"]
    Explain --> Observe
```

## Graph 3: Frontend Structure

```mermaid
flowchart LR
    Shell["App Shell"] --> Nav["Primary Navigation"]
    Shell --> Status["Runtime Status Bar"]
    Shell --> Main["Main Workspace"]
    Main --> Summary["Primary Summary Layer"]
    Main --> Work["Primary Work Pane"]
    Main --> Inspect["Context Inspector"]
    Work --> Table["Dense Tables"]
    Work --> Forms["Strategy Forms"]
    Work --> Timeline["Timelines"]
    Work --> Charts["Focused Charts"]
```

## Graph 4: Capability Evolution

```mermaid
flowchart TD
    V1["Version 1: Single Operator / Single Account"] --> V2["Version 2: Multi Bot Instances"]
    V2 --> V3["Version 3: Multi Operator / Multi Account"]
    V3 --> V4["Version 4: Governance And Advanced Controls"]

    V1 --> C1["Core market making, risk, replay, control UI"]
    V2 --> C2["Market groups, strategy families, scheduling"]
    V3 --> C3["RBAC, shared audit, account partitioning"]
    V4 --> C4["Approval flows, stronger controls, environment policy"]
```
