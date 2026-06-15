# Product Overview

## Purpose

The goal is to evolve the lessons in this repository into one monorepo containing two coordinated but distinct software products:
- a Polymarket market-making tool for humans
- a Polymarket market-making bot runtime for automated execution

The current repository proves a few important behaviors:
- real-time market and user event ingestion
- parameter-driven quoting
- order and position reconciliation
- merge handling for opposing outcome positions

The target product suite keeps those useful ideas but replaces the current script-first implementation style with a modular, operator-friendly, production-grade system.

## Product Definition

### Software 1: Market-Making Tool

This is the operator-facing application.

Its responsibilities:
- market discovery and curation
- strategy and parameter management
- account and risk visibility
- replay, diagnostics, and audit
- live control of bot runtime behavior

This software is not a thin monitoring page. It is the control plane and analysis surface for the trading system.

### Software 2: Market-Making Bot

This is the automated execution runtime.

Its responsibilities:
- subscribing to live market data and user events
- maintaining normalized trading state
- running strategies against standardized context
- enforcing risk policies before execution
- managing orders, cancellation, throttling, retries, and state recovery
- handling merge flows for offsetting positions when appropriate

This software is not a collection of scripts. It is a long-running, stateful, event-driven trading service.

## Monorepo Position

The monorepo should contain both products because they share:
- domain models
- exchange integration
- order and position semantics
- replay and audit formats
- risk concepts
- UI contracts

They should still remain separate deployable applications with clear module boundaries.

## Primary Users

### Primary User: Builder-Operator

The first real user is a technical operator who designs strategies, configures market groups, inspects risk, and operates one trading account.

This first version should optimize for:
- deep capability
- correctness
- observability
- fast iteration

### Future User: Team Operator

The architecture must preserve a path to:
- multiple operators
- multiple accounts
- permissions
- audit trails
- environment separation

The first version should not fully implement that collaboration layer, but it must not block it.

## Product Goals

### Goal 1: Build A Professional Polymarket Operations Surface

The tool must let a human:
- see which markets are worth quoting
- understand why the bot is or is not active
- tune parameters safely
- inspect exposure and reward performance
- trace execution behavior

### Goal 2: Build A Flexible Execution Runtime

The bot must support:
- configurable strategy parameters
- multiple market groups
- reusable risk rules
- standardized execution intents
- restart-safe reconciliation

### Goal 3: Build For AI-Assisted Delivery

The system must be documented and partitioned so an AI agent can:
- implement one vertical slice at a time
- understand module boundaries without conversational memory
- avoid inventing parallel abstractions
- add features without collapsing architecture

## First-Version Scope

The first version should assume:
- one operator
- one trading account
- one primary deployment environment
- one Polymarket venue

But it must be designed to later support:
- multiple operators
- multiple trading accounts
- multiple strategy instances
- stronger role-based access and audit controls

## Non-Goals For Version 1

The first version should not try to become:
- a general multi-exchange trading platform
- a quant research notebook environment
- a social strategy marketplace
- a high-frequency low-latency colocated trading engine
- a fully governed enterprise permissions platform

These can be future evolutions, but they should not distort the core design.

## Core Product Principles

### Control Plane And Execution Plane Must Be Separate

Humans should configure and inspect. The runtime should execute. Shared models are acceptable; shared responsibility is not.

### Standardized Events Before Strategy Logic

Every strategy should receive normalized data and emit normalized intents. Exchange-specific details should live below that layer.

### Risk Is A First-Class Runtime

Risk cannot be embedded only as scattered strategy conditions. It needs dedicated policy evaluation and globally visible outcomes.

### Frontend Must Feel Serious But Not Generic

The frontend should feel:
- precise
- modern
- professional
- young
- intentional

It should avoid:
- loud exchange-casino styling
- generic SaaS blandness
- dense, fatiguing dashboards without hierarchy

### Observability Is A Product Feature

PnL, exposure, order lifecycle, rejection reasons, cooldown state, and strategy decisions are not internal-only details. They are part of the product itself.

## Success Criteria

This product suite is successful when:
- a technical operator can safely run a market-making workflow end to end
- a developer can add a new strategy without editing unrelated execution internals
- a risk rule can be changed without rewriting strategy code
- the UI makes bot state understandable within minutes, not hours
- an AI agent can implement features from the docs without relying on hidden context
