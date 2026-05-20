# Tech Recon Architecture

## TL;DR

Tech Recon is a technology-spend diagnostic product. It reviews business expense data, normalizes vendor activity, identifies waste/risk/overlap, and produces an executive-readable action report.

## Product Role

Tech Recon answers:

```text
Where is this business wasting money, increasing risk, or losing control across its technology stack?
```

It is parallel to Ops Recon:

| Product | Primary Signal | Core Mechanism | Output |
|---|---|---|---|
| Ops Recon | Stakeholder interviews and workflow context | Guided intake plus synthesis | Operational findings and internal strategy brief |
| Tech Recon | Spend/vendor data and owner context | Data normalization plus diagnostic review | Technology spend report and action plan |

## Workflow

```mermaid
flowchart TD
    A["Client intake"] --> B["Private data staging"]
    B --> C["Source parsing"]
    C --> D["Vendor normalization"]
    D --> E["Human normalization checkpoint"]
    E --> F["Finding generation"]
    F --> G["Report assembly"]
    G --> H["Human review gate"]
    H --> I["Client readout"]
```

## Primary Inputs

- Business expense exports.
- Credit card or bank exports.
- Accounting or spend-platform exports.
- Vendor lists and owner context.
- Optional notes about known tools, pain points, or suspected waste.

Public examples use synthetic data only.

## Diagnostic Layers

| Layer | Purpose |
|---|---|
| Source parsing | Convert source files into normalized transaction rows. |
| Vendor normalization | Clean cryptic billing descriptors while preserving raw evidence. |
| Categorization | Separate technology spend from general business spend. |
| Pattern detection | Surface duplicate tools, price creep, ghost spend, unknown vendors, and overlap. |
| Review gate | Verify math, claims, confidence, and confidentiality before delivery. |
| Report layer | Present findings in a format an owner can act on. |

## Finding Categories

- Duplicate or overlapping tools.
- Overprovisioned subscriptions.
- Unknown or unclear vendors.
- Renewal and contract risk.
- Security exposure candidates.
- Price creep.
- Ghost spend or dormant tools.
- Consolidation opportunities.

## Human Review Rules

- Do not say a tool is unused unless usage data proves it.
- Use "candidate", "likely", or "requires owner verification" when a finding is inferred from spend patterns.
- Do not recommend a security migration based only on cost.
- Do not expose raw client source data in the client-facing report unless explicitly approved.
- Every material claim should connect to source rows, assumptions, or clearly marked heuristics.

## What This Demonstrates

- Data workflow design.
- Diagnostic product design.
- Review-gated AI assistance.
- Evidence-based recommendations.
- Practical SMB technology strategy.

---
Author: ChatGPT / OpenAI  
Model: GPT-5  
Created: 2026-05-19 23:27 EDT  
Lineage: original, derived from sanitized Arcwise Tech Recon architecture
