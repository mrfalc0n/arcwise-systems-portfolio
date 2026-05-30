# Agentic OS Architecture

## TL;DR

The Arcwise work sits inside a broader agentic operating-system architecture: multiple domains, each with its own source-of-truth repo, workflows, guardrails, and runtime-ready agent roles. The goal is not a single giant assistant. The goal is a coordinated system where each agent knows what it owns, what it can touch, and when it must stop for human review.

## System Purpose

The agentic OS is designed to reduce cognitive load across three operating domains:

| Domain | Purpose | Example Work |
|---|---|---|
| Arcwise business development | Build and operate the business engine. | Prospect research, offer positioning, content repurposing, diagnostic delivery support. |
| Personal operations | Keep personal admin, routines, and recurring obligations visible. | Reminders, status review, lightweight planning, household/admin workflows. |
| Investment intelligence | Support research and portfolio awareness without autonomous trading. | Research synthesis, holdings review, watchlist context, risk review, status summaries. |

Each domain has different risk. The architecture treats those differences as first-class design constraints.

## Layer Model

```mermaid
flowchart TD
    H["Human operator"] --> I["Delivery surfaces<br/>Telegram, dashboards, repo handoffs"]
    I --> O["Orchestration layer<br/>active runtime target: Hermes"]
    O --> A["Arcwise domain"]
    O --> P["Personal ops domain"]
    O --> V["Investment intelligence domain"]

    A --> AR["Arcwise repos<br/>offers, diagnostics, content, delivery"]
    P --> PR["Personal ops repo/docs<br/>private routines and admin"]
    V --> IR["Investment repo/docs<br/>research, status, risk, review"]

    O --> K["Knowledge layer<br/>Notion, repo docs, status files"]
    O --> C["Build/architecture layer<br/>Codex, Claude Cowork, Claude Code"]
```

## Core Layers

| Layer | Role |
|---|---|
| Delivery layer | Human-facing surfaces such as Telegram, dashboards, and GitHub handoffs. |
| Knowledge layer | Structured state, operating docs, status files, and Notion-backed records. |
| Orchestration layer | Runtime profiles, boards, task routing, handoffs, and scheduled checks. Hermes is the current target, but the architecture is intentionally portable. |
| Intelligence layer | Codex and Claude Cowork help design, write, review, and refactor the repo-backed system. |
| Configuration layer | Claude Code and local development tools support system-level configuration, repo work, and implementation hygiene. |

## Agent Design Principles

- **Domain-qualified identities:** avoid generic names like `scanner`, `researcher`, or `admin` without domain context.
- **Repo-backed source of truth:** workflows and permissions live in durable docs, not only in chat memory.
- **Human approval gates:** external messages, production changes, financial actions, and client-facing outputs require explicit review paths.
- **Read-only first:** high-risk domains start with observe, summarize, and draft behavior before write-capable automation.
- **Handoffs over mystery:** material work should produce a clear handoff explaining what changed, what was tested, what is blocked, and what should happen next.

## OpenClaw To Hermes Migration Rationale

The earlier runtime experimentation proved the value of always-on capture, scheduled checks, and skill-based workflows. It also exposed a limitation: one broad runtime surface can become too ambiguous when domains, permissions, and risk levels differ.

Hermes became the cleaner current target because it supports a board/profile model:

- Work can be grouped by domain.
- Agent roles can be named explicitly.
- Tasks can move through visible states.
- Profiles can be limited by permissions and source repos.
- Handoffs can be attached to the work instead of buried in chat history.

The important architectural decision is not "Hermes forever." The important decision is to use a runtime that supports domain isolation, clear agent identity, review gates, and durable handoffs.

## Example Agent Map

| Area | Example Agent Role | Public-Safe Purpose |
|---|---|---|
| Arcwise | Revenue scout | Researches public business signals and prepares human-reviewed prospect notes. |
| Arcwise | Content strategist | Turns source ideas into LinkedIn, website, and outreach-ready drafts. |
| Tech Recon | Diagnostic reviewer | Checks spend findings, confidence, and client-facing claim safety. |
| Personal ops | Admin reviewer | Summarizes open loops and recurring obligations. |
| Investment intelligence | Research reviewer | Synthesizes investment context and flags review items without placing trades. |

## What This Demonstrates

- Multi-domain agent architecture.
- Permission and risk modeling.
- AI-assisted workflow design.
- Practical orchestration rather than demo-only chatbots.
- A bias toward reviewable systems instead of magic-agent theater.
