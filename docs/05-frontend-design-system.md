# Frontend Design System

## Purpose

This document defines the frontend design direction for the operator-facing software. The target is not a decorative concept piece. It is a high-utility trading operations interface that feels professional, young, distinctive, and human-centered.

## Product Feel

The interface should feel:
- precise
- credible
- fast
- contemporary
- slightly editorial
- intentionally designed

It should not feel like:
- a crypto casino terminal
- a default dashboard template
- a bland internal admin tool
- a copy of a centralized exchange screen

## Visual Direction

Recommended direction:
- structured terminal-grade layout
- modern editorial spacing
- restrained but confident contrast
- warm-neutral base with selected electric accents

### Suggested Palette Character

Base:
- graphite
- smoke
- stone
- soft ivory for select light surfaces

Accent:
- acid lime, signal cyan, or sharp coral used sparingly

Meaning colors:
- positive: lucid green
- warning: amber
- danger: restrained red
- neutral state: slate

The palette should be memorable without becoming noisy.

## Typography

Avoid default system-dashboard typography.

Recommended families:
- display/headline: `Space Grotesk`, `Sora`, or `Neue Montreal` style alternative
- body and tables: `IBM Plex Sans`, `Inter Tight`, or `Manrope`
- numeric emphasis: `IBM Plex Mono` or `JetBrains Mono`

Usage:
- headlines should be compact and deliberate
- dense numeric views should use monospaced alignment where it improves scanning
- tables should favor legibility over stylistic flourish

## Layout Principles

### Principle 1: Strong Structural Rhythm

The interface should use a grid that makes key views instantly parseable:
- top bar for environment and account state
- left navigation for workflow areas
- main content with large primary pane and contextual secondary pane

### Principle 2: One Hero Question Per Page

Every page should answer one dominant operator question:
- which markets should I quote
- what is my current risk
- what is the bot doing
- why did the system act this way

Supporting modules must not compete equally with the primary task.

### Principle 3: Depth By Reveal, Not Clutter

Operators should see:
- high-value summary first
- detail drawers second
- raw timelines and logs on demand

Avoid permanently exposing every detail.

### Principle 4: Dense But Breathable

This is a professional operations product. Information density is correct. Visual suffocation is not.

Use:
- tight but consistent spacing
- crisp card boundaries
- sectional rhythm
- compact controls with clear hierarchy

## Recommended Information Architecture

Primary navigation:
- Overview
- Markets
- Strategies
- Bot Control
- Portfolio
- Replay
- Settings

Secondary patterns:
- right-side contextual inspector
- command palette for quick actions
- persistent environment and runtime status bar

## Screen Structure Recommendations

### Overview

Layout:
- top summary strip
- primary health and exposure grid
- recent activity timeline
- risk and alert rail

### Markets

Layout:
- filter shelf
- ranked table or card-grid hybrid
- market detail inspector
- action tray for group assignment

### Strategies

Layout:
- left template list
- center editable form
- right live preview and validation panel

### Bot Control

Layout:
- runtime cards across top
- command center in center
- event stream below
- per-instance detail drawer

### Portfolio

Layout:
- capital and exposure summary
- grouped positions table
- open orders pane
- risk annotations

### Replay

Layout:
- time selector
- event timeline spine
- decision explanation panel
- order lifecycle visualization

## Interaction Principles

- Mutating actions must feel deliberate.
- Risky actions should require contextual confirmation, not generic modal spam.
- Status changes should be visible within the same viewport region where the action originated.
- Use optimistic UI only when rollback semantics are clear.

## Component Guidance

Core components:
- metric blocks
- dense tables with pinned columns
- compact filter bars
- timeline panels
- split-pane inspectors
- strategy parameter forms
- badge systems for state and severity

Components should be styled as a cohesive system, not mixed from unrelated kits.

## Motion

Motion should be subtle and purposeful:
- page section reveals
- context panel slide-ins
- status change highlights
- hover and focus transitions

Avoid decorative motion loops and trading-screen gimmicks.

## Accessibility And Usability

The product should maintain:
- keyboard navigability
- adequate contrast
- readable dense tables
- distinguishable status states without color alone
- explicit text for risk and error conditions

Professional and beautiful interfaces fail if they exhaust the operator.

## Frontend Build Standard

Any generated frontend should satisfy:
- mobile collapse for non-primary workflows
- desktop-first density for operational workflows
- design tokens for color, spacing, radius, typography
- reusable layout primitives
- no default purple-on-dark dashboard aesthetic
