# AI Toolchain

## TL;DR

This portfolio is backed by a practical AI toolchain: LLM-assisted architecture, repo-backed documentation, runtime agent planning, and human-reviewed outputs. The tools are not the point. The system boundaries are.

## Toolchain Map

| Layer | Tools / Patterns | Role |
|---|---|---|
| Architecture and implementation | Codex, Claude Cowork | Repo inspection, documentation, refactoring, workflow design, validation. |
| System configuration | Claude Code, local development tools | Runtime config, repo operations, code edits, and implementation support. |
| Runtime orchestration | Hermes as current runtime target | Agent profiles, task boards, domain routing, scheduled or delegated work. |
| Earlier runtime evidence | OpenClaw | Prior experimentation with always-on assistant behavior, capture, and scheduled checks. |
| Knowledge and operating state | Notion, GitHub repos, local status files | Durable state, documentation, schemas, runbooks, and workflow contracts. |
| Delivery surfaces | Telegram, dashboards, GitHub handoffs | Human-facing updates, review prompts, task visibility, and work summaries. |
| LLM integration patterns | OpenAI API, model routing, MCP-style tool boundaries | Structured generation, synthesis, tool access, and controlled automation. |

## How The Tools Are Used

### Codex

Used as a repo-scoped implementation partner: inspect existing files, make focused edits, write docs, run checks, and keep changes tied to the source-of-truth repo.

### Claude Cowork

Used as a second architecture/review voice for critique, alternate framing, and document feedback. In this repo, Claude's feedback drove the additions of this toolchain doc and the agentic OS architecture doc.

### Claude Code

Used for local/system-level engineering workflows where direct project and runtime configuration work is needed.

### Hermes

Used as the current runtime target for profile/board-based orchestration. The useful pattern is not the product name; it is the structure: explicit profiles, domain boards, task state, handoffs, and permission boundaries.

### OpenClaw

Used as earlier runtime evidence. It informed the architecture, but the current direction favors a cleaner orchestration layer with stronger domain separation.

### Notion

Used as an operating state and knowledge layer for structured records, dashboards, pipelines, and review surfaces. GitHub remains the durable source for code, docs, schemas, and workflow contracts.

## Design Bias

This toolchain is built around a few opinions:

- Agents need job descriptions, not vibes.
- Public outputs need review gates.
- Risky domains need narrower permissions.
- Durable repos beat scattered prompt archaeology.
- A useful agent system should explain what it did after it does it.

## What This Demonstrates

- LLM fluency beyond prompt demos.
- Agent architecture and tool-boundary design.
- Human-in-the-loop production thinking.
- Multi-tool orchestration without collapsing everything into one oversized assistant.
