# Claude & AI Safety Learning System

**Goal:** Build the knowledge and credentials to work as a Safeguards Engineer at Anthropic or equivalent AI safety role.

**Pace:** ~5 hours/week | **Format:** Notebooks + concept docs + quizzes

---

## What is a Safeguards Engineer?

Safeguards engineers sit at the intersection of ML engineering, security, and policy. At Anthropic they:
- Design and run evaluations that test model safety properties
- Red-team models to find failure modes before deployment
- Build systems that enforce content policies at scale
- Analyze adversarial inputs: prompt injection, jailbreaks, data poisoning
- Work with the Responsible Scaling Policy (RSP) — Anthropic's framework for gating model deployment on safety evals

This curriculum is built backward from that job description.

---

## Curriculum (16 weeks @ 5 hrs/week)

| Week | Module | Focus | Est. Time |
|------|--------|-------|-----------|
| 1 | [01 — Claude Fundamentals](modules/01_claude_fundamentals/) | Architecture, API, parameters, context | 5 hrs |
| 2 | [02 — Tool Use & Agents](modules/02_tool_use_agents/) | Tool use, MCP, agentic loops, failure modes | 5 hrs |
| 3-4 | [03 — AI Safety Foundations](modules/03_ai_safety/) | RLHF, Constitutional AI, alignment theory | 5 hrs |
| 5-6 | [04 — Evals & Red-Teaming](modules/04_evals_red_teaming/) | Eval frameworks, benchmark design, red-teaming | 5 hrs |
| 7-8 | [05 — Deployment & Infra](modules/05_deployment_infra/) | CI/CD for AI, scaling, observability, cost | 5 hrs |
| 9-10 | [06 — Security](modules/06_security/) | Prompt injection, data poisoning, adversarial ML | 5 hrs |
| 11-12 | [07 — Safeguards Engineering](modules/07_safeguards_eng/) | Content moderation systems, policy enforcement | 5 hrs |
| 13-16 | Capstone | Build a mini eval suite + red-team report | 20 hrs |

---

## How Each Module Works

Each module folder contains:
- `concept.md` — Read this first (~30 min)
- `exercise.ipynb` — Hands-on notebook (~90 min)
- `quiz.py` — Run `python quiz.py` to self-assess (~20 min)

---

## Setup

```bash
pip install anthropic jupyter notebook
```

You'll need an Anthropic API key for the notebook exercises:
```bash
export ANTHROPIC_API_KEY="your-key-here"
```

Get one at: https://console.anthropic.com

---

## Key Resources

See [resources/](resources/) for curated papers, Anthropic docs, and external links.

---

## Progress Tracker

- [ ] Module 01 — Claude Fundamentals
- [ ] Module 02 — Tool Use & Agents
- [ ] Module 03 — AI Safety Foundations
- [ ] Module 04 — Evals & Red-Teaming
- [ ] Module 05 — Deployment & Infra
- [ ] Module 06 — Security
- [ ] Module 07 — Safeguards Engineering
- [ ] Capstone Project
