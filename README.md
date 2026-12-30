# Xinjia Shi

**M.S. student in Computer Science · China Agricultural University**  
AI Agent · LLM Applications · Evaluation · Backend / Full-stack

[GitHub](https://github.com/buerjia1008) · [Gitee](https://gitee.com/bu-er-jia--2004) · [Email](mailto:shixinjia1008@gmail.com)

---

I build **evaluated, auditable LLM agents** — and a full-stack background lets me ship them end to end (SpringBoot · Vue · WeChat Mini Program · cloud deployment). The work I care about is the engineering loop behind a usable agent: tool calling, explicit routing, retrieval with citations, failure fallback, and a regression set that can be rerun.

## Featured projects

### Study Agent — campus learning work agent
[Repository](https://github.com/buerjia1008/study-agent) · Next.js · TypeScript · SQLite · BM25 · MCP

A work agent for students and teachers. It answers homework and score questions from classroom data, retrieves course notes with citations, asks for missing quiz parameters, and lets teachers inspect a class or draft an assessment.

| check | result |
|---|---|
| public regression tasks | **7/7** |
| structured facts | routed to tools, not free-form generation |
| missing quiz slots | follow-up form before generation |
| tool failure | timeout, retry, degrade, then refuse to invent |

- Student path: unfinished homework, quiz scores, material search, practice quiz.
- Teacher path: class roster, missing work, average scores, assessment draft and publish.
- Traditional pages stay available beside the agent, so the same data can be checked by hand.
- Public repo contains agent code and demo data only. Course originals, keys, and the live campus system are not published.

### Agentic Retail Analyst — tool-calling data analysis agent
[Repository](https://github.com/buerjia1008/agentic-retail-analyst) · Python · smolagents · SQLite · FastAPI

Natural-language → read-only SQL → grounded answer, with a supervisor routing to specialist sub-agents, a deterministic verifier with escalation fallback, an SQLite security sandbox, and a self-built 53-question benchmark.

| metric | before | after |
|---|---|---|
| dev execution accuracy | 71.4% | **28/28 (100%)** † |
| held-out test execution accuracy | — | **13/13 (100%)** |
| hard challenge set (12 hand-written questions) | 10/12 (83.3%) | **12/12 (100%)** |
| multi-agent supervisor + verifier + escalation | — | **53/53 (100%)** across dev / test / hard |
| cases with SQL errors | 6 | 0 (test) |
| mean latency (dev) | 3.36 s | 3.18 s |

- 53 questions (28 dev / 13 test / 12 hard, 8 categories); relaxed + strict execution accuracy, P95 latency, per-category breakdown, per-case SQL trace.
- Safety: read-only URI, authorizer allowlist, single SELECT/WITH, 100-row cap, 8 s timeout, prompt-injection boundary.
- Multi-agent pipeline: deterministic keyword supervisor → 5 specialist sub-agents → deterministic verifier (SQL evidence, lint, numeric sanity) → Senior Analyst escalation on failure.
- 54 unit tests; interactive web UI with live execution-path, reasoning/tool trace, route + verifier chips; FastAPI service with bounded admission control (4 concurrent / 16 queued), 503 + `Retry-After` overload fallback, Dockerfile (end-to-end `/ask` via gateway verified) and MCP server.
- Security/retrieval/service ablations: SQL red-team 20/20 blocked; hard retrieval hit@1 87.5%, hit@3 100%, MRR 0.938; off-topic routing 6/6 abstained; QueryCache 821×; bounded concurrency 15.64 → **60.95 req/s (3.9×)**, P95 −72%; overload burst 20×200 + 40×503 with recovery; agent exception returns structured 200 error (no 500).
- Optional BM25 business-definition retrieval layer: hit@1 93.3%, hit@3 100%, MRR 0.967 (kept off by default after a 24/28 ablation).

### English Feedback Agent — rule-grounded writing feedback
[Repository](https://github.com/buerjia1008/english-agent-eval) · Python · LangGraph · GEC-T5

A correction model proposes edits; a LangGraph workflow attributes each edit to a curated grammar rule, explains it with a fixed template, and **interrupts for human review** when no rule confidently applies — never fabricating explanations.

| metric | value |
|---|---|
| rule-attribution coverage (model edits, JFLEG test 2,504 edits) | **2.2% → 67.7%** raw / **46.3%** content-only † |
| sentences with every edit explained | **0 → 46.1% (344/747)** |
| coverage on all human references (6,004 pairs / 16,859 edits) | **38.2%** (independent reference check) |
| attribution accuracy, 7-annotator × 150-item consensus audit | **97.1% (134/138)**; Fleiss κ **0.9555**, pairwise Cohen κ median **0.9196** |
| JFLEG test corpus GLEU (beam 5) | **43.12** (source-copy 40.47) |

- 13 rule families, LangGraph `StateGraph` + `interrupt`/resume, human-in-the-loop review.
- 25 unit tests; 150-edit 7-annotator audit (Fleiss κ 0.9555; consensus attribution 134/138 = 97.1%) drove 7 rule fixes; restart-durable SQLite-WAL checkpointer for human review; FastAPI HITL queue + SSE; per-client rate limit (429), bounded admission (4 concurrent / 16 queued → 503), workflow timeout (504) and degraded-model-error fallback with SQLite audit; bounded concurrency 11.93 → **29.33 req/s (2.46×)**.

## Other experience

**Glaucoma intelligent diagnosis system** — graduation project, team lead
- Optic cup / optic disc segmentation under cross-device domain shift (Drishti-GS Dice **84.09% / 95.63%**); DeepSeek-powered 7×24 report interpretation "AI physician".
- SpringBoot + WeChat Mini Program deployed end to end (cloud server / Nginx / SSL) — full backend + full-stack shipping experience.

## How I work
1. Define the task and the ground truth.
2. Give the agent only the tools it needs.
3. Keep structured facts out of free-form generation.
4. Record traces, failures, and a rerunnable eval.
5. Change one thing, then measure again.

## Tech I use
Python · TypeScript · Next.js · LangGraph · smolagents · SQLite · BM25 · MCP · FastAPI · Gradio · PyTorch · Transformers · Docker (basics)

Java · SpringBoot · MyBatis · MySQL · Redis · Vue · WeChat Mini Program · Nginx

## Background
- M.S. in Computer Science, China Agricultural University (2026–present)
- B.Eng. in Computer Science, Shenyang Aerospace University (2022–2026); rank 3/161 (top 2%)
- Internship: Agent application development intern (English writing feedback), 2025.10–2026.04
- National-level awards in AI / robotics and computer design competitions; patents and software copyrights

† Primary numbers measured with the gateway model `fast/sn`, deterministic routed retrieval and a tightened prompt; single-agent and multi-agent both score 53/53. Earlier local Qwen2.5-7B comparison: dev 26/28, test 10/13, hard 3/12.

‡ English coverage metrics are post-audit rule fixes; the JFLEG test correction file was used for audit-driven rule remediation, so post-fix test coverage is not a strictly held-out estimate (human-reference coverage 38.2% is the independent reference check). The 150-item audit is stratified by rule.
