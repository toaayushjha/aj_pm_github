# AJ PM GitHub (`aj_pm_github`)

> **12 years of product judgment + hands-on AI building—documented in the open.**

This repository is the home base for my public AI Product Management portfolio under [`github.com/toaayushjha`](https://github.com/toaayushjha?tab=repositories). It holds the origin story, portfolio plan, living 6-month roadmap, and reusable templates that tie together my standalone project repositories.

---

## Why This Project Started

After 12 years of building B2B platforms, developer ecosystems, and API marketplaces, I wanted a public artifact that proves something a resume cannot: **the ability to combine senior product judgment with hands-on AI execution**.

In enterprise product work, most real builds—MCP servers, RAG evaluation pipelines, agent workflows, internal product-data tooling—live behind private systems and proprietary data. Rather than leaving that body of work invisible (or talking about AI only in slide decks), I created this base repo and its linked project repositories to serve four audiences:

1. **PM VPs & Product Leaders (90-second scan):** Clear evidence of problem framing, scoping discipline, explicit tradeoffs, and measurable evals—not just prompts or prototypes.
2. **AI PM Recruiters:** Concrete proof of modern AI systems fluency across MCP, RAG evaluation harnesses, model benchmarking, agent orchestration, and PM tooling.
3. **PM Network & Peers:** Reusable PM skills, eval harnesses, PRD/ADR templates, and architecture write-ups you can fork or adapt.
4. **Me, 6 Months From Now:** A living engineering and learning log tracking what moved from *Next → In-Flight → Shipped*, including what broke and what I would do differently.

---

## The Inspiration

This repo was inspired by [Aakash Gupta's note on why a PM GitHub is career signal](https://substack.com/@aakashgupta/note/c-362861684):

- **What actually signals Senior AI PM strength:**
  - Real projects that solve real problems (not novelty demos or joke apps).
  - READMEs that show **product thinking**—especially **non-goals, evaluation rigor, and honest tradeoffs**.
  - Steady, authentic commits tied to meaningful milestones.
- **Anti-signals this portfolio explicitly avoids:**
  - Pasted AI-generated code with zero written reasoning or evals.
  - Empty skeleton repos created before any real work exists.
  - "Green square farming" via trivial commits.

---

## Multi-Repo Architecture

`aj_pm_github` serves as the **central hub, plan, and playbook**, while each standalone working build lives in its own dedicated repository under [`github.com/toaayushjha`](https://github.com/toaayushjha?tab=repositories) so every project stays clean, reproducible, and independently shareable.

```mermaid
flowchart TD
    Hub["aj_pm_github (This Repo)<br/>Origin, Portfolio Plan, Living Roadmap & Shared Templates"]

    Hub --> R1["gemma4-12b-pm-workbench<br/>[LIVE] Local vs Frontier Model PM Evals"]
    Hub --> R2["ProductTasteAgent_LearningEvals<br/>[LIVE] Product Taste & Agent Learning Evals"]
    Hub --> R3["dev-portal-mcp-rag-evals<br/>[NEXT FLAGSHIP] Clean-Room Dev Portal MCP + RAG Eval Harness"]
    Hub --> R4["my_pm_os (PMOS)<br/>[IN-FLIGHT / LIVING] AI PM Operating System, Skills & Daily Workflows"]
    Hub --> R5["pm-product-data-mcp-skills<br/>[PLANNED] Synthetic Product-Data SQLite MCP & Analytics Workflows"]
    Hub --> R6["partner-integration-orchestrator<br/>[IN-FLIGHT] B2B API Partner Onboarding Agent"]
```

---

## Linked Project Repositories

| Repository | Status | Focus | Signal |
| :--- | :--- | :--- | :--- |
| [`gemma4-12b-pm-workbench`](https://github.com/toaayushjha/gemma4-12b-pm-workbench) | **Live** | 100% local evaluation comparing Google Gemma 4 12B vs. Claude Opus across writing, orchestration, coding, summarizing, and multimodal tasks | Model evaluation rigor, cost/privacy tradeoffs |
| [`ProductTasteAgent_LearningEvals`](https://github.com/toaayushjha/ProductTasteAgent_LearningEvals) | **Live** | Evaluation and learning loop exploring product taste in agent workflows | Applying product judgment directly to agent evals |
| [`my_pm_os`](https://github.com/toaayushjha/my_pm_os) *(PMOS)* | **In-Flight (Living System)** | My personal AI PM Operating System (built as a separate Antigravity project): clean-room reusable skills, workflows, and AI operating patterns distilled from day-to-day PM work | How I actually operate with AI daily—practical, reusable, continuously updated |
| `dev-portal-mcp-rag-evals` | **Up Next (Flagship)** | Clean-room Dev Portal MCP server + 30–50 query RAG evaluation harness on public API docs | End-to-end AI PM: PRD, tool design, retrieval evals, v1→v2 iteration |
| `pm-product-data-mcp-skills` | **Planned** | Synthetic SaaS/API analytics SQLite MCP server + product-data workflows (pairs with [`my_pm_os`](https://github.com/toaayushjha/my_pm_os) skills) | Forkable PM data tooling and MCP workflow automation |
| `partner-integration-orchestrator` | **In-Flight** | Clean-room B2B API partner integration orchestrator agent built in public | Agentic workflow design, state handling, and real ongoing commits |

*(Future standalone repos—such as marketplace app recommendation, account-health knowledge synthesis, fine-tuning vs. RAG experiments, and multi-agent evaluation patterns—will be created and linked here only when they have real working artifacts. [`my_pm_os`](https://github.com/toaayushjha/my_pm_os) is maintained as a separate Antigravity project and cross-linked bidirectionally with `aj_pm_github`.)*

---

## The Plan

The full multi-phase blueprint and living tracker live in this repository:

- **[`plan/portfolio-plan.md`](plan/portfolio-plan.md)** — Full portfolio strategy, linked repo lineup (including [`my_pm_os`](https://github.com/toaayushjha/my_pm_os)), flagship `dev-portal-mcp-rag-evals` specification, and 4-phase rollout plan.
- **[`roadmap/2026-ai-pm-roadmap.md`](roadmap/2026-ai-pm-roadmap.md)** — Living tracker of **Done / In-Flight / Next** (including [`my_pm_os`](https://github.com/toaayushjha/my_pm_os), Fine-Tuning, and Multi-Agent Architectures) and monthly deep-dive log.
- **[`templates/repo-readme-template.md`](templates/repo-readme-template.md)** — The 7-part Senior AI PM README structure shared across every linked repository.
- **[`templates/adr-tradeoffs-template.md`](templates/adr-tradeoffs-template.md)** — Lightweight Architecture & Product Decision Record (ADR) template for documenting tradeoffs.
- **[`templates/clean-room-checklist.md`](templates/clean-room-checklist.md)** — Pre-publish IP hygiene and anti-signal checklist.

### Rollout Phases at a Glance

| Phase | Goal | Key Outputs |
| :--- | :--- | :--- |
| **Phase 1: Base & Spine** | Establish the hub and align existing repos | Launch `aj_pm_github` (this repo), add executive PM takeaways to existing live repos, cross-link [`my_pm_os`](https://github.com/toaayushjha/my_pm_os), publish AI Marketplace Strategy memo |
| **Phase 2: Flagship Build** | Ship the #1 working proof of AI PM + technical depth | `dev-portal-mcp-rag-evals`: PRD, 4-tool MCP server on public API docs, 30–50 query RAG eval harness, baseline vs. v2 results |
| **Phase 3: PMOS & PM Tooling** | Publish daily AI PM operating system & data tooling for peers | Flesh out and cross-link [`my_pm_os`](https://github.com/toaayushjha/my_pm_os) (reusable PM AI skills & workflows) + `pm-product-data-mcp-skills` (synthetic SaaS analytics MCP) |
| **Phase 4: Build-in-Public Lab** | Sustain authentic momentum over 6 months | Incremental builds on `partner-integration-orchestrator`, continuous clean-room additions to [`my_pm_os`](https://github.com/toaayushjha/my_pm_os) from real PM work, and monthly deep-dives on Fine-Tuning & Multi-Agent Architectures |

---

## Clean-Room Operating Principles

1. **100% Clean-Room Public Work:** Every repository under this portfolio is built from scratch on public APIs, open-source libraries, and synthetic datasets. Zero employer code, proprietary data, internal schemas, customer details, or confidential metrics ever enter these repositories.
2. **Product Reasoning Alongside Code:** Every technical repository pairs implementation with a PRD/problem statement, explicit non-goals, quantitative evals, and an honest tradeoffs/postmortem section.
3. **Earn Every Repo & Commit:** New repositories are created only when ready to ship real artifacts; commits represent genuine milestones rather than activity padding.
