# AI PM GitHub Portfolio Plan

> **Objective:** Build a cohesive, multi-repo GitHub portfolio under [`github.com/toaayushjha`](https://github.com/toaayushjha?tab=repositories) anchored by `aj_pm_github`—demonstrating **12 years of senior product leadership + hands-on AI systems execution** through clean-room builds, quantitative evals, and explicit tradeoffs.

---

## 1. Strategic Positioning

### Core Headline
**AI Product Manager | 12 Years Product Leadership (B2B Platforms, Developer Ecosystems & API Marketplaces) | Hands-On Builder (MCP, RAG Evals, Agent Workflows)**

### Target Audiences & What They Need
| Audience | Time Budget | What Convinces Them | Primary Entry Points |
| :--- | :--- | :--- | :--- |
| **PM VPs & Leaders** | ~90 seconds | Problem framing, non-goals, product tradeoffs, business/adoption lens, honest postmortems, and real AI-native daily leverage | `aj_pm_github` README → `dev-portal-mcp-rag-evals` README & ADR → [`my_pm_os`](https://github.com/toaayushjha/my_pm_os) → AI Marketplace Strategy |
| **AI PM Recruiters** | ~30 seconds | Credible hands-on artifacts across MCP, RAG evals, model benchmarking, agents, and daily PM AI workflows | Pinned repos + eval results tables + [`my_pm_os`](https://github.com/toaayushjha/my_pm_os) |
| **PM Network & Peers** | 5–10 minutes | Practical templates, reusable PM skills & AI workflows, reproducible eval harnesses | [`my_pm_os`](https://github.com/toaayushjha/my_pm_os), `templates/`, `pm-product-data-mcp-skills`, `gemma4-12b-pm-workbench` |
| **Me in 6 Months** | Ongoing | Structured history of bets shipped, evals run, living PMOS skills codified, and deep-dives completed | `roadmap/2026-ai-pm-roadmap.md`, [`my_pm_os`](https://github.com/toaayushjha/my_pm_os), + monthly deep-dive logs |

---

## 2. Portfolio Architecture (Hub + Separate Project Repos)

Rather than stuffing unrelated codebases into a single monorepo or scattering 20 tiny repos with no narrative, this portfolio uses a **Hub-and-Spoke multi-repo structure**:

- **The Hub (`aj_pm_github`):** Holds the portfolio vision, plan, 6-month roadmap, strategy memos, deep-dive logs, and shared README/ADR/clean-room templates. Links directly to every standalone project repository and to the companion [`my_pm_os`](https://github.com/toaayushjha/my_pm_os) repository.
- **The Living Operating System ([`my_pm_os`](https://github.com/toaayushjha/my_pm_os) — Separate Antigravity Project):** A dedicated, continuously evolving repository capturing how I use AI in day-to-day PM work—reusable skills, prompt frameworks, workflow conventions, and operating playbooks—generalized in clean-room form and bidirectionally linked with `aj_pm_github` so anyone viewing the hub can explore the PMOS directly.
- **The Spokes (Separate Project Repos):** Each standalone working build gets its own clean repository with independent dependencies, tests, commit history, and a standardized 7-part Senior AI PM README.
- **GitHub Profile Front Door (`toaayushjha/toaayushjha` — optional quick add):** A concise 15-line profile README pinning `aj_pm_github` alongside the top working repos and [`my_pm_os`](https://github.com/toaayushjha/my_pm_os).

### Planned 6-Pin Lineup (GitHub Profile) & Core Spokes
1. **`aj_pm_github`** *(Hub — Live)*: Base repo, origin story, plan, strategy write-ups, roadmap, and shared templates.
2. **`dev-portal-mcp-rag-evals`** *(Flagship — Phase 2)*: Clean-room Dev Portal MCP server + RAG evaluation harness over public API documentation.
3. **[`my_pm_os`](https://github.com/toaayushjha/my_pm_os)** *(Living PMOS — Separate Antigravity Project, Ongoing)*: Personal AI PM Operating System housing generalized skills, AI workflows, and daily PM operating patterns distilled from real work.
4. **`gemma4-12b-pm-workbench`** *(Live — Polish README)*: Local Gemma 4 12B vs. Claude Opus PM evaluation workbench.
5. **`ProductTasteAgent_LearningEvals`** *(Live — Polish README)*: Product taste and agent learning evaluation project.
6. **`partner-integration-orchestrator`** *(Phase 4 — In-Flight)*: Clean-room B2B API partner onboarding orchestrator agent built incrementally in public.

- **Companion Data-MCP Spoke (`pm-product-data-mcp-skills` — Phase 3):** Synthetic SaaS/API analytics SQLite MCP server and product-data workflows; designed to plug directly into [`my_pm_os`](https://github.com/toaayushjha/my_pm_os) skills (can either stand alone as a linked spoke or rotate into the 6-pin lineup as repos mature).

### Future Separate Repos (Created Only When Ready to Ship)
- `marketplace-app-recommender` — Marketplace app discovery and ranking experiment on a synthetic catalog.
- `account-health-knowledge-agent` — Account health signal + knowledge synthesis agent on synthetic B2B SaaS data.
- `finetuning-vs-rag-lab` — Controlled benchmark comparing prompt engineering, RAG, and fine-tuning on structured domain tasks.
- `multi-agent-eval-patterns` — Multi-agent orchestration vs. single-agent tool-calling tradeoff experiments.

---

## 3. Flagship Exhibit Specification: `dev-portal-mcp-rag-evals`

This repository is designed to be the **"one project that solves a real problem"** for a VP or hiring manager scanning the portfolio.

### Problem Statement
Integration developers onboarding onto complex B2B APIs lose hours navigating nested documentation, authentication scopes, and cryptic error codes—slowing time-to-first-call (TTFC) and inflating developer support volume.

### Clean-Room Corpus Choice
- **Option A — HL7 FHIR R4 / SMART on FHIR (Public Standard):** Demonstrates B2B healthcare interoperability and complex API ecosystem depth using 100% open public specifications.
- **Option B — Stripe / Generic OpenAPI Specs:** Universally recognized across horizontal AI PM roles with zero vertical overlap.

### Four Pillars of Senior AI PM Signal
1. **1-Page PRD (`prd/prd.md`):** Target developer persona, JTBD, TTFC metric tree, and explicit v1 non-goals (e.g., read-only documentation and guidance—no mutating API calls or live credentials in v1).
2. **Focused MCP Server (`mcp_server/`):** 3–4 thoughtfully scoped tools rather than 20 raw wrappers, with explicit tool-design rationale:
   - `search_api_docs(query, category)` — grounded search with section citations
   - `explain_error_code(code)` — structured root-cause and remediation lookup
   - `get_auth_guide(flow_type)` — OAuth/auth setup checklist and common pitfalls
   - `build_integration_checklist(use_case)` — step-by-step developer integration plan
3. **RAG Evaluation Harness (`evals/`):**
   - 30–50 realistic developer queries across 4 buckets: factual lookup, multi-hop integration, error debugging, and adversarial/out-of-scope refusal traps.
   - Tracked metrics: **Retrieval Recall@K**, **Groundedness / Faithfulness**, **Citation Accuracy**, **Out-of-Scope Refusal Rate**, **Latency (p50/p95)**, and **Cost per Query**.
   - **Baseline vs. v2 Iteration Proof:** Compare naive fixed-size chunking + basic vector search against structure-aware doc chunking + hybrid retrieval/reranking, publishing the exact metrics table.
4. **Tradeoffs & Postmortem (`prd/adr-001-tradeoffs.md` + `README.md`):**
   - Why MCP inside the developer's IDE/agent workflow beats a standalone portal chat widget.
   - Why RAG + structured tools beat fine-tuning for fast-changing API specs requiring citations.
   - What broke, edge cases discovered during evals, and what v2 would prioritize next.

---

## 4. Companion Operating System: [`my_pm_os`](https://github.com/toaayushjha/my_pm_os) (Separate Antigravity Project)

Alongside standalone technical builds, real PM work regularly surfaces repeatable AI skills, agent instructions, review checklists, and ways of collaborating with AI. Those live in **[`toaayushjha/my_pm_os`](https://github.com/toaayushjha/my_pm_os)**—built and maintained as a separate Antigravity project and GitHub repository—rather than being buried inside ad-hoc chats or mixed into project codebases.

### How `my_pm_os` Connects to `aj_pm_github`
- **Bidirectional Cross-Linking:** `aj_pm_github` links prominently to [`my_pm_os`](https://github.com/toaayushjha/my_pm_os) in its architecture diagram, repository index, and roadmap so anyone visiting the hub immediately sees how I run my day-to-day AI PM workflow. `my_pm_os` links back to [`aj_pm_github`](https://github.com/toaayushjha/aj_pm_github) (and relevant project repos like `pm-product-data-mcp-skills`) so readers can jump between the operating system and concrete engineering exhibits.
- **Continuous Work-to-Public Distillation Loop:** Whenever a useful skill or AI operating pattern proves itself in real PM work, the underlying employer-agnostic workflow is rebuilt cleanly and added to `my_pm_os` as a reusable skill/playbook—driving authentic, ongoing commits over time.
- **Strict Clean-Room Boundary:** Only abstract skills, generic schemas, and synthetic examples enter `my_pm_os`. Zero employer identifiers, internal specs, customer info, or proprietary prompts ever cross into the public repo.

---

## 5. Phased Execution Plan

| Phase | Target Window | Repos Touched | Concrete Deliverables |
| :--- | :--- | :--- | :--- |
| **Phase 1: Base & Spine** | Week 1 | `aj_pm_github` (new)<br/>`my_pm_os` (cross-link)<br/>`gemma4-12b-pm-workbench` (polish)<br/>`ProductTasteAgent_LearningEvals` (polish) | Launch `aj_pm_github` with README, plan, roadmap, and templates; cross-link [`my_pm_os`](https://github.com/toaayushjha/my_pm_os) bidirectionally; add consistent PM Takeaways/Tradeoffs sections to existing repos; publish *Beyond API-Based Marketplaces* strategy memo inside `aj_pm_github` |
| **Phase 2: Flagship Launch** | Weeks 2–3 | `dev-portal-mcp-rag-evals` (new) | PRD + ADR; working 4-tool MCP server on public API docs; 30–50 query RAG eval harness; baseline vs. v2 metrics table; architecture diagram & demo |
| **Phase 3: PMOS & PM Tooling** | Week 4 | `my_pm_os` (separate Antigravity project)<br/>`pm-product-data-mcp-skills` (new)<br/>`aj_pm_github` (sync links) | Flesh out [`my_pm_os`](https://github.com/toaayushjha/my_pm_os) (reusable PM AI skills, conventions, and workflows) + ship synthetic SQLite SaaS usage MCP server in `pm-product-data-mcp-skills` |
| **Phase 4: Living Lab & PMOS Evolution** | Months 2–6 | `partner-integration-orchestrator` (new)<br/>`my_pm_os` (ongoing)<br/>`aj_pm_github` (ongoing) | Incremental real commits on clean-room B2B partner onboarding agent; ongoing clean-room skill additions to [`my_pm_os`](https://github.com/toaayushjha/my_pm_os) from daily PM work; monthly deep-dive logs covering Fine-Tuning and Multi-Agent Architectures |

---

## 6. Quality & Clean-Room Guardrails

Every repository linked from `aj_pm_github` (including [`my_pm_os`](https://github.com/toaayushjha/my_pm_os)) must satisfy [`templates/clean-room-checklist.md`](../templates/clean-room-checklist.md) and follow [`templates/repo-readme-template.md`](../templates/repo-readme-template.md) before being marked **Live**.
