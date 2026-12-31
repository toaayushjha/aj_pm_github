# Clean-Room & Anti-Signal Pre-Push Checklist

Run this gate before creating a new public repository or pushing a milestone commit.

## 1. Strict IP & Confidentiality Gate
- [ ] **Clean-room build:** Written from scratch for this public repo—zero copied employer code, prompts, configs, or scripts.
- [ ] **Zero employer identifiers:** No employer names, internal product codenames, Jira/ticket IDs, internal URLs, or org terminology in code, docs, diagrams, or commit messages.
- [ ] **Public or synthetic data only:** All datasets, API schemas, and sample records come strictly from open public standards/docs or freshly generated synthetic data.
- [ ] **No confidential metrics:** Quantitative claims are either reproducible measurements from your own public eval harness or generalized industry framing—never proprietary internal KPIs.
- [ ] **Personal git identity:** Commit author uses personal identity (`Aayush Jha <toaayushjha@users.noreply.github.com>`) and never a work email.
- [ ] **Zero secrets:** No API keys, tokens, `.env` files, or local machine artifacts (`.DS_Store`, scratch zips, screenshots with sensitive tabs).

## 2. Senior AI PM Signal Gate
- [ ] **Real problem solved:** The repo clearly states who it helps, what problem it solves, and what is explicitly out of scope.
- [ ] **Reasoning paired with code:** No unexamined AI-generated code dumps—every major design choice has written rationale.
- [ ] **Tradeoffs documented:** At least one explicit section covering alternatives considered, tradeoffs accepted, and what broke.
- [ ] **Reproducible:** Someone cloning the repo can understand and run it quickly from the README.
- [ ] **Meaningful commit:** Commit represents a real milestone (PRD, working tool, eval batch, experiment result, or ADR)—no filler commits.
