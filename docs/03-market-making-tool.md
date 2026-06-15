# Market-Making Tool

## Purpose

The market-making tool is the human-facing product in the monorepo. It is the place where an operator researches markets, configures strategies, manages runtime behavior, reviews execution, and understands risk.

It is not a passive dashboard. It is an operations console and trading workbench.

## Product Position

The tool should answer five operator questions quickly:
- which markets are worth quoting
- what strategy configuration is currently active
- what the bot is doing right now
- where current risk and capital are concentrated
- why the system did or did not take an action

## Main Capabilities

### 1. Market Discovery

The operator needs a curated surface for:
- market rewards
- liquidity shape
- spread profile
- volatility profile
- recent fills
- merge opportunities

This should evolve beyond spreadsheet-driven market selection.

### 2. Strategy Configuration

The operator must be able to manage:
- strategy templates
- market group bindings
- quoting parameters
- inventory preferences
- spread behavior
- cooldown and stop rules

The system should support draft and active configurations rather than raw in-place editing.

### 3. Runtime Operations

The operator must be able to:
- start or stop a bot instance
- pause a market group
- disable a strategy
- trigger reconciliation
- view current health and heartbeats

### 4. Risk And Exposure Visibility

The operator should see:
- position exposure by market
- aggregate exposure by market group
- balance and collateral utilization
- realized and unrealized PnL
- active cooldowns
- triggered risk rules

### 5. Replay And Diagnostics

The tool must support:
- event timeline review
- order lifecycle inspection
- market-by-market decision replay
- failure diagnostics
- audit history of configuration changes

## Core Screens

### Home Dashboard

Purpose:
- show high-level system health and capital posture

Must include:
- bot runtime status
- active market count
- gross and net exposure
- active risk events
- recent fills
- recent errors

### Market Explorer

Purpose:
- help operators select or review target markets

Must include:
- searchable market list
- ranking presets
- reward and volatility indicators
- status tags
- market detail drawer

### Strategy Studio

Purpose:
- create and tune strategy definitions

Must include:
- strategy type selector
- parameter form with schema awareness
- validation feedback
- preview of effective configuration
- diff between draft and active config

### Bot Control Center

Purpose:
- operate and inspect runtime instances

Must include:
- runtime status
- instance controls
- market group controls
- heartbeats
- sync status
- command history

### Portfolio And Risk

Purpose:
- inspect positions, orders, exposure, and risk

Must include:
- exposure table
- grouped views
- open orders
- account utilization
- risk-off and cooldown state
- alerts

### Replay And Audit

Purpose:
- explain what happened and why

Must include:
- event timeline
- decision trace
- order and trade history
- configuration change log

## UX Priorities

The tool should optimize for:
- fast scanning
- strong information hierarchy
- low operator fatigue
- clear state transitions
- explainability over spectacle

The operator should not need to open five panels to answer a single operational question.

## Tool-Side Data Contracts

The tool should consume read models such as:
- market summary
- market detail
- bot instance status
- strategy template summary
- strategy config detail
- exposure summary
- order timeline
- risk event feed
- replay session

These read models should be shaped for UI use, not leaked directly from runtime internals.

## Tool-Side Security Model

Version 1:
- one operator identity
- one execution account
- authenticated access
- audit of all mutating actions

Future:
- operator roles
- read-only users
- staged approval for sensitive actions

## What The Tool Must Not Become

Avoid turning the tool into:
- a thin wrapper around raw database tables
- a spreadsheet clone
- a wall of charts without operational meaning
- a generic admin panel with trading labels

The value of the tool is operational clarity.
