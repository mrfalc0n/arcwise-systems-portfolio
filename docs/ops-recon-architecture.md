# Ops Recon Architecture

## TL;DR

Ops Recon is a managed diagnostic workflow for understanding operational friction inside small and mid-size businesses. It collects structured input from stakeholders, synthesizes patterns, and produces both a client-facing report and an internal strategy brief.

## Product Role

Ops Recon answers:

```text
Where are workflows, systems, ownership, and communication breaking down inside this business?
```

It is not positioned as a generic survey tool. It is a productized consulting workflow with an Arcwise review gate.

## Core Roles

| Role | Purpose |
|---|---|
| Arcwise operator | Creates the assessment, manages the workflow, reviews outputs, and owns delivery quality. |
| Client sponsor | Provides business context, invites participants, and receives reviewed results. |
| Participant | Completes guided interview prompts without needing a full app account. |

## Lifecycle

```text
draft
  -> awaiting sponsor context
  -> participant collection active
  -> ready for synthesis
  -> client report generated
  -> internal strategy brief generated
  -> Arcwise review
  -> client readout
```

## Output Model

Ops Recon produces two different artifacts:

| Artifact | Audience | Purpose |
|---|---|---|
| Client Report | Client sponsor and leadership | Clear findings, friction patterns, recommendations, and next steps. |
| Arcwise Strategy Brief | Arcwise internal use | Root causes, delivery options, implementation angles, risk notes, and engagement strategy. |

This separation matters. A client needs clarity. The operator needs a delivery plan.

## Architecture Pattern

```mermaid
flowchart LR
    A["Assessment setup"] --> B["Sponsor context"]
    B --> C["Participant interviews"]
    C --> D["Synthesis"]
    D --> E["Client report"]
    D --> F["Internal strategy brief"]
    E --> G["Arcwise review gate"]
    F --> G
    G --> H["Client readout"]
```

## Design Choices

- **Token-based participant access:** reduces friction for interviewees.
- **Role separation:** client-facing and internal outputs stay distinct.
- **Structured lifecycle states:** makes progress visible and prevents handoff ambiguity.
- **Human review before delivery:** AI assists synthesis but does not independently send conclusions to clients.
- **Managed workflow, not SaaS sprawl:** the app supports consulting delivery instead of pretending to be a self-service platform.

## What This Demonstrates

- Productizing advisory expertise.
- Designing around role boundaries and report audiences.
- Using AI synthesis in a controlled workflow.
- Keeping human judgment in the delivery loop.
- Turning an intangible consulting service into a repeatable operating process.

---
Author: ChatGPT / OpenAI  
Model: GPT-5  
Created: 2026-05-19 23:27 EDT  
Lineage: original, derived from sanitized Arcwise Ops Recon architecture
