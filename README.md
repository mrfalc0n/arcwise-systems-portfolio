# Arcwise Systems Portfolio

## TL;DR

This repository is a public, sanitized portfolio of Arcwise systems work: product architecture, diagnostic workflows, operating models, and examples of AI-assisted business systems built for small and mid-size business technology clarity.

It is not a mirror of Arcwise's private working repositories. It is the museum exhibit: cleaned, contextualized, and safe to inspect.

## What This Demonstrates

- Product thinking for service businesses: turning consulting expertise into repeatable diagnostic workflows.
- Systems architecture: separating website, product apps, delivery workflows, and business operations.
- Practical AI use: structured intake, synthesis, review gates, and human-approved outputs.
- Agentic systems design: multi-domain routing, runtime orchestration, and toolchain boundaries.
- Security and discretion: public examples use synthetic or generalized data only.
- Operator mindset: every artifact exists to reduce ambiguity, improve decisions, or support client delivery.

## Arcwise System Map

```mermaid
flowchart TD
    A["Arcwise<br/>AI Solutions Architect / systems strategy"] --> B["Arcwise Web<br/>public positioning and intake"]
    A --> C["Ops Recon<br/>stakeholder interview diagnostic"]
    A --> D["Tech Recon<br/>technology spend diagnostic"]
    A --> E["Arcwise OS<br/>business operations and content system"]

    B --> B1["Offer pages"]
    B --> B2["Founder proof of work"]
    B --> B3["Intake routes"]

    C --> C1["Participant interviews"]
    C --> C2["Client report"]
    C --> C3["Internal strategy brief"]

    D --> D1["Spend data normalization"]
    D --> D2["Finding generation"]
    D --> D3["Human review gate"]

    E --> E1["Offer ladder"]
    E --> E2["Content repurposing"]
    E --> E3["Delivery workflows"]
```

## Featured Artifacts

- [Portfolio Map](docs/portfolio-map.md) - how the private Arcwise repos map into this public portfolio.
- [About The Operator](ABOUT.md) - the operator context behind the repo.
- [Ops Recon Architecture](docs/ops-recon-architecture.md) - a managed assessment workflow using interviews, synthesis, reports, and internal strategy briefs.
- [Tech Recon Architecture](docs/tech-recon-architecture.md) - a technology-spend diagnostic pipeline with normalization, findings, review gates, and report delivery.
- [Website And Content System](docs/website-and-content-system.md) - how public positioning, proof assets, and reusable content are structured.
- [Agentic OS Architecture](docs/agentic-os-architecture.md) - a sanitized view of the multi-domain personal/business agent system.
- [AI Toolchain](docs/ai-toolchain.md) - the tools and layers used to design, build, and operate the system.
- [Public Sanitization Standard](docs/public-sanitization.md) - the rules used to keep this repo safe for public inspection.
- [Arcwise Systems Diagram](diagrams/arcwise-systems.mmd) - standalone Mermaid source for the system map.

## Example Packets

- [Ops Recon Session Lifecycle](examples/ops-recon-session-lifecycle.md)
- [Tech Recon Synthetic Input](examples/tech-recon-synthetic-input.json)
- [Tech Recon Finding Packet](examples/tech-recon-finding-packet.md)
- [Content Repurposing Workflow](examples/content-repurposing-workflow.md)

## Private Source Repos Represented

This portfolio is derived from sanitized concepts and documentation patterns across private Arcwise repos:

- `arcwise-web` - public website, offer pages, proof-of-work content, intake flow.
- `arcwise-clarity-engine` - Ops Recon product application and synthesis workflow.
- `arcwise-tech-recon` - Tech Recon diagnostic pipeline and report workflow.
- `arcwise-os` - Arcwise business operations, offers, content workflows, and delivery patterns.

No private source repo is published here wholesale.

## Why It Exists

Most GitHub portfolios over-index on code snippets. This one is meant to show something different: how a technical operator thinks, structures ambiguity, builds workflow boundaries, and turns messy business problems into repeatable systems.

Arcwise is built around a simple premise:

> Most businesses do not have a technology problem. They have a clarity problem.

This repository shows the system behind that idea.
