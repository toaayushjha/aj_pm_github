# <Project Name>

> Part of [`aj_pm_github`](https://github.com/toaayushjha/aj_pm_github) — Aayush Jha's AI PM Portfolio.

## Executive TL;DR
- **Problem:** <1 sentence describing the concrete user/business pain point.>
- **Solution:** <1 sentence describing what this system does and why this architecture.>
- **Headline Result:** <1 sentence with a real, measurable finding from your evals or benchmark.>

---

## 1. Problem, Users & Explicit Non-Goals

### Who This Is For
<Primary persona and job-to-be-done.>

### Why Existing Solutions Fall Short
<Why a naive wrapper, static doc, or manual workflow fails.>

### Explicit Non-Goals (v1)
- <Non-goal 1 — what you intentionally left out and why>
- <Non-goal 2>

---

## 2. Architecture & Design Decisions

```mermaid
flowchart LR
    User["User / Agent"] --> System["Core System"]
    System --> Data["Public Docs / Synthetic Data"]
    System --> Evals["Eval Harness"]
```

- **Why this shape:** <Explain key scoping choices—e.g., why 4 focused tools instead of 20, why local vs. hosted, why RAG vs. fine-tuning.>

---

## 3. Evals & Evidence

| Variant | Metric 1 (e.g., Recall@5) | Metric 2 (e.g., Groundedness) | Refusal Accuracy | p95 Latency | Est. Cost / Query |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Baseline (v1) | — | — | — | — | — |
| Improved (v2) | — | — | — | — | — |

- **Dataset:** <Size, query buckets, and how ground truth was created.>
- **Key Takeaway:** <What actually moved the needle vs. what did not.>

---

## 4. Key Product & Technical Tradeoffs

| Decision | Chosen Approach | Rejected Alternative | Tradeoff Accepted |
| :--- | :--- | :--- | :--- |
| <Decision 1> | <Option A> | <Option B> | <What you gave up and when you'd revisit> |

*(Link to detailed `prd/adr-001-*.md` when applicable.)*

---

## 5. What Broke & What I'd Do Differently

- **Failure Mode 1:** <Be candid about an edge case, hallucination, latency spike, or design mistake you hit.>
- **Next Iteration:** <Highest-leverage improvement for v2.>

---

## 6. Quickstart

```bash
# Clone, install, and run locally in <2 minutes
```
