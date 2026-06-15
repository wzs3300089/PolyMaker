# Market-Making Bot

## Purpose

The market-making bot is the automated execution product in the monorepo. It consumes market and account events, maintains normalized state, evaluates strategy logic, applies risk policy, and executes or suppresses intents.

## Runtime Role

The bot is responsible for turning operator-approved configuration into live behavior. It must be deterministic enough to inspect, safe enough to pause, and modular enough to evolve.

## Runtime Layers

### 1. Connectors

Responsibilities:
- connect to Polymarket market websocket
- connect to Polymarket user websocket
- fetch periodic snapshots from APIs
- ingest on-chain merge-related information if needed

Output:
- normalized external events

### 2. State Normalization

Responsibilities:
- transform external events into internal models
- maintain current market state
- maintain position and order state
- track pending and confirmed execution transitions

Output:
- standardized runtime context

### 3. Strategy Engine

Responsibilities:
- evaluate the current market context
- generate target actions
- remain exchange-agnostic above the execution layer

Output:
- execution intents such as quote, cancel, reduce, merge, or cooldown request

### 4. Risk Engine

Responsibilities:
- validate strategy intents
- apply limits and clamps
- enforce cooldowns and kill switches
- emit human-readable reasons for blocked actions

Output:
- approved or rejected intents

### 5. Execution Engine

Responsibilities:
- map intents to venue-specific commands
- manage order placement and cancellation
- maintain idempotent semantics
- handle retries and error classes

### 6. Reconciliation Engine

Responsibilities:
- compare local state with venue state
- repair drift
- recover after restarts or transient failures

### 7. Merge Engine

Responsibilities:
- detect merge opportunities
- validate whether merge should be attempted
- execute merge through a dedicated integration path
- publish merge lifecycle events

## Bot Runtime Flow

The bot should operate on three recurrent stimuli:
- market data events
- user account events
- scheduled reconciliation cycles

This matches the useful behavior in the current repository, but the target runtime should execute it through explicit services rather than free-form global state mutation.

## Strategy Model

Every strategy should:
- declare a typed configuration schema
- receive normalized market, portfolio, and risk context
- return intents rather than directly calling the exchange

Recommended first strategy families:
- symmetric market making
- inventory-biased quoting
- reward-aware spread quoting

## Risk Model

Risk policies should be modular, composable, and explainable.

Required first-version risk controls:
- max position per market
- max gross exposure
- max group exposure
- volatility-based suppression
- stop-loss and cooldown
- merge safety checks
- global kill switch

Each policy should emit:
- policy id
- severity
- target scope
- allow or reject result
- explanation

## Execution Intent Model

Examples of normalized intents:
- `place_bid`
- `place_ask`
- `cancel_order`
- `cancel_market_orders`
- `reduce_position`
- `merge_positions`
- `pause_market`

This layer is critical. It prevents strategy code from absorbing exchange protocol details.

## Runtime Recovery Requirements

The bot must recover from:
- websocket disconnects
- partial order update loss
- restart with open orders still live
- drift between local and venue positions
- merge success or failure after local state changed

Recovery is a mandatory design feature, not a later enhancement.

## Bot Configuration Model

The bot runtime should accept configuration in these categories:
- runtime instance settings
- market group bindings
- strategy template parameters
- risk policy parameters
- execution throttles and retry policy

Configuration should be versioned and immutable once activated, with explicit rollout of new versions.

## Bot Observability

The runtime must publish:
- health status
- heartbeat
- market activity counters
- order events
- strategy decisions
- risk blocks
- reconciliation results
- merge activity

Without this, a professional operations surface cannot exist.

## Bot Product Boundaries

The bot should not own:
- manual market curation UX
- configuration editing UX
- long-lived human workflow management

Those belong to the tool. The bot executes.
