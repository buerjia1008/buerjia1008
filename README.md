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
[Repository](https://github.com/buerjia1008/agentic-retail-analyst) · Python · smolagents · SQLite · Qwen2.5-7B

Natural-language → read-only SQL → grounded answer, with schema-semantic tools, an SQLite security sandbox, a final-answer guardrail, and a self-built 41-question benchmark.

| metric | before | after |
|---|---|---|
| dev execution accuracy | 71.4% | **96.4%–100% (27–28/28)** † |
| held-out test execution accuracy | — | **92.3% (12/13)** (stable across two runs) |
| cases with SQL errors | 6 | 0 (test) |
| mean latency (dev) | 3.36 s | 2.96–3.23 s |

- 41 questions (28 dev / 13 test, 8 categories); relaxed + strict execution accuracy, P95 latency, per-category breakdown, per-case SQL trace.
- Safety: read-only URI, authorizer allowlist, single SELECT/WITH, 100-row cap, 8 s timeout, prompt-injection boundary.
- 23 unit tests; local Gradio demo; FastAPI service, Dockerfile and MCP server.
- Optional BM25 business-definition retrieval layer: hit@1 93.3%, hit@3 100%, MRR 0.967 (kept off by default after a 24/28 ablation).

### English Feedback Agent — rule-grounded writing feedback
[Repository](https://github.com/buerjia1008/english-agent-eval) · Python · LangGraph · GEC-T5

A correction model proposes edits; a LangGraph workflow attributes each edit to a curated grammar rule, explains it with a fixed template, and **interrupts for human review** when no rule confidently applies — never fabricating explanations.

| metric | value |
|---|---|
| rule-attribution coverage (model edits, JFLEG test 747 sentences / 2,488 edits) | **2.2% → 63.5%** |
| sentences with every edit explained | **0 → 40.0% (299/747)** |
| coverage on all human references (6,004 pairs / 16,862 edits) | 36.6% |
| attribution accuracy on 98-edit stratified audit | **97.8% (88/90)** |
| JFLEG test corpus GLEU (beam 5) | **43.12** (source-copy 40.47) |

- 13 rule families, LangGraph `StateGraph` + `interrupt`/resume, human-in-the-loop review.
- 14 unit tests; local Gradio demo with approve/reject flow; 141-edit double-annotation sheets + Cohen's Kappa scorer ready.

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

† Same greedy config rerun: 27/28 (96.4%) then 28/28 (100%); dev-25 is borderline.
