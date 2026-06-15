# Poly-Maker Documentation Pack

This documentation pack is written for AI agents and engineers who need to design and build a complete Polymarket market-making software suite from this repository's lessons rather than deploy this repository as-is.

## Reader And Intended Outcome

Primary readers:
- AI coding agents that need durable product and architecture context
- Engineers designing and implementing a production-grade Polymarket toolset

After reading this pack, the reader should be able to:
- understand the target monorepo shape
- distinguish the two software products inside the same repository
- implement the system in slices without relying on implicit session context
- design a professional, distinctive, and usable frontend instead of a generic admin console

## Document Index

1. [01 Product Overview](./01-product-overview.md)
2. [02 System Architecture](./02-system-architecture.md)
3. [03 Market-Making Tool](./03-market-making-tool.md)
4. [04 Market-Making Bot](./04-market-making-bot.md)
5. [05 Frontend Design System](./05-frontend-design-system.md)
6. [06 Sequence And Graphs](./06-sequence-and-graphs.md)
7. [07 Module Boundaries](./07-module-boundaries.md)
8. [08 Delivery Roadmap](./08-delivery-roadmap.md)

## How To Use This Pack

- Start with the product overview to understand what is being built and what is intentionally excluded from the first version.
- Read the system architecture before writing code. It defines the technical stack, deployment assumptions, and runtime boundaries.
- Use the tool and bot documents separately. They describe two different products inside one repository.
- Use the frontend design system before generating dashboards, control panels, strategy pages, or monitoring views.
- Use the module boundaries document as the source of truth for dependency direction and repository layout.
- Use the delivery roadmap to stage implementation from MVP to an extensible operating platform.

## Source Position

This pack is based on code-level analysis of the current repository, especially the following runtime patterns:
- event-driven market making through market websocket, user websocket, and periodic reconciliation
- control-plane behavior driven by external configuration
- local in-memory state updates for positions, orders, and pending trades
- a separate merge path for offsetting YES and NO positions

It does not assume the current repository is production-ready. It treats the repository as a reference artifact from which durable product and architecture decisions can be extracted.
