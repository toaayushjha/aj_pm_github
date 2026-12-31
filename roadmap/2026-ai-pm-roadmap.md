# 2026 AI PM Living Roadmap & Deep-Dive Log

> A living tracker for **me 6 months from now**—mapping proven capabilities, active builds, and upcoming technical frontiers from concept to public, reproducible proof.

---

## Capability & Exhibit Matrix

### 1. Done (Proven Patterns — Translating to Clean-Room Public Exhibits)
| Theme | Core PM & Technical Skill | Public Repo / Artifact | Status |
| :--- | :--- | :--- | :--- |
| **Local vs. Frontier Model Evals** | Structured multi-domain model evaluation, cost/privacy tradeoffs | [`gemma4-12b-pm-workbench`](https://github.com/toaayushjha/gemma4-12b-pm-workbench) | Live |
| **Product Taste & Agent Evals** | Encoding product judgment into repeatable agent evaluation loops | [`ProductTasteAgent_LearningEvals`](https://github.com/toaayushjha/ProductTasteAgent_LearningEvals) | Live |
| **Dev Portal MCP + RAG Evals** | MCP tool scoping, retrieval architecture, golden eval datasets, baseline→v2 iteration | `dev-portal-mcp-rag-evals` | Up Next (Flagship) |
| **Product-Data MCP & PM Skills** | Synthetic SaaS/API SQLite analytics MCP + product-data workflows (pairs with [`my_pm_os`](https://github.com/toaayushjha/my_pm_os) skills) | `pm-product-data-mcp-skills` | Planned (Phase 3) |
| **AI Strategy Beyond API Marketplaces** | Evolving REST API catalogs into agent-ready/MCP ecosystems, governance & monetization | `strategy/beyond-api-marketplaces.md` *(in `aj_pm_github`)* | Planned (Phase 1) |

### 2. In-Flight (Active Exploration — Build-in-Public Candidates)
| Theme | Problem Space | Target Clean-Room Exhibit | Status |
| :--- | :--- | :--- | :--- |
| **PMOS (AI PM Operating System)** | Codifying reusable PM AI skills, workflows, and daily AI operating patterns distilled clean-room from real PM work | [`my_pm_os`](https://github.com/toaayushjha/my_pm_os) *(separate Antigravity project)* | In-Flight (Living System) |
| **Partner Integration Orchestrator Agent** | Automating multi-step B2B API partner onboarding, validation, and handoffs | `partner-integration-orchestrator` | Spec & Architecture |
| **Marketplace App Recommendation Engine** | Matching customer profile + workflow gaps to relevant marketplace apps | `marketplace-app-recommender` | Concept |
| **Account Health & Knowledge Synthesis Agent** | Combining usage/support signals with docs to surface churn risks and next actions | `account-health-knowledge-agent` | Concept |

### 3. Next (6-Month Learning Frontier)
| Frontier | Key Questions to Answer Through Hands-On Builds | Planned Deep-Dive / Repo | Status |
| :--- | :--- | :--- | :--- |
| **Fine-Tuning** | When does LoRA/SFT actually beat prompt + RAG on domain accuracy, latency, and unit economics? How do you build a clean training/eval split? | `finetuning-vs-rag-lab` | Queued |
| **Multi-Agent Architectures** | When does multi-agent delegation beat a single well-tooled agent? How do you evaluate handoff reliability, loop failures, and token blowups? | `multi-agent-eval-patterns` | Queued |

---

## Monthly Progress & Deep-Dive Log

### December 2026 — Foundation Kickoff
- **Shipped:** Created [`aj_pm_github`](https://github.com/toaayushjha/aj_pm_github) as the central portfolio hub with the origin story, multi-repo portfolio plan, living roadmap, and standardized README/ADR/clean-room templates.
- **Key Decision:** Chose a **Hub + Separate Project Repos** layout over a single monorepo so each working build (`dev-portal-mcp-rag-evals`, `pm-product-data-mcp-skills`, etc.) stays clean, independently runnable, and naturally joins existing repos (`gemma4-12b-pm-workbench`, `ProductTasteAgent_LearningEvals`).
- **Plan Update (PMOS Integration):** Connected **[`toaayushjha/my_pm_os`](https://github.com/toaayushjha/my_pm_os)**—a separate Antigravity project and companion repository—into the portfolio architecture, 6-pin lineup, and roadmap so reusable AI PM skills and workflows developed through real work can be distilled clean-room and cross-linked directly from `aj_pm_github`.
- **Next Milestone:** Finalize public API docs corpus (HL7 FHIR R4 vs. Stripe/OpenAPI), ship Phase 1 strategy memo + existing repo README polish, and kick off Phase 2 Flagship `dev-portal-mcp-rag-evals` alongside ongoing builds in [`my_pm_os`](https://github.com/toaayushjha/my_pm_os).
