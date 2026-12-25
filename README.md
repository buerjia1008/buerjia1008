# Xinjia Shi (史新嘉)

**M.S. student in Computer Science · China Agricultural University**  
AI Agent · LLM Applications · Evaluation

[GitHub](https://github.com/buerjia1008) · [Gitee](https://gitee.com/bu-er-jia--2004) · [Email](mailto:18671931208@163.com)

---

I build **evaluated, auditable LLM agents** — not just demos. My work focuses on the
engineering loop that makes agents trustworthy: tool calling, explicit workflows,
guardrails, binding evaluation, and failure-driven iteration.

## Featured projects

### 🧮 Agentic Retail Analyst — tool-calling data analysis agent
[Repository](https://github.com/buerjia1008/agentic-retail-analyst) · Python · smolagents · SQLite · Qwen2.5-7B

Natural-language → read-only SQL → grounded answer, with schema-semantic tools, an
SQLite security sandbox, a final-answer guardrail, and a self-built 41-question benchmark.

| metric | before | after |
|---|---|---|
| dev execution accuracy | 71.4% | **96.4% (27/28)** |
| held-out test execution accuracy | — | **92.3% (12/13)** |
| cases with SQL errors | 6 | 0 (test) |
| mean latency (dev) | 3.36 s | 2.96 s |

- 41 questions (28 dev / 13 test, 8 categories); relaxed + strict execution accuracy, P95 latency, per-category breakdown, per-case SQL trace.
- Safety: read-only URI, authorizer allowlist, single SELECT/WITH, 100-row cap, 8 s timeout, prompt-injection boundary.
- 14 unit tests; local Gradio demo with replay / remote / local backends.

### ✍️ English Feedback Agent — rule-grounded writing feedback
[Repository](https://github.com/buerjia1008/english-agent-eval) · Python · LangGraph · GEC-T5

A correction model proposes edits; a LangGraph workflow attributes each edit to a curated
grammar rule, explains it with a fixed template, and **interrupts for human review** when
no rule confidently applies — never fabricating explanations.

| metric | value |
|---|---|
| rule-attribution coverage (model edits, JFLEG test 747 sentences / 2,488 edits) | **2.2% → 63.5%** |
| sentences with every edit explained | **0 → 40.0% (299/747)** |
| coverage on all human references (6,004 pairs / 16,862 edits) | 36.6% |
| attribution accuracy on 98-edit stratified audit | **97.8% (88/90)** |
| JFLEG test corpus GLEU (beam 5) | **43.12** (source-copy 40.47) |

- 13 rule families, LangGraph `StateGraph` + `interrupt`/resume, human-in-the-loop review.
- 10 unit tests; local Gradio demo with approve/reject flow.

## Tech I use
Python · PyTorch · Transformers · LangGraph · smolagents · SQLite · Gradio · Git

## Background
- M.S. in Computer Science, China Agricultural University (2026–present)
- B.Eng. in Computer Science, Shenyang Aerospace University (2022–2026); GPA rank 3/151 (top 2%)
- National-level awards in AI / robotics and computer design competitions; patents and software copyrights
