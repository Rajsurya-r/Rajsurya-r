# Rajsurya Rajavijayan

**Final-Year B.Tech AI & Data Science · Offline RAG, Bounded Agent Workflows & Testable AI Prototypes**

[![B.Tech AI & DS — SASTRA '27](https://img.shields.io/badge/B.Tech_AI_%26_DS-SASTRA_'27-0284C7?style=flat-square)](https://github.com/Rajsurya-r)
[![Open to AI / ML Internships](https://img.shields.io/badge/Open_to-AI_%2F_ML_Internships-0D9488?style=flat-square)](mailto:rajsurya.r.dev@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0284C7?style=flat-square)](https://www.linkedin.com/in/raj-surya-r-4723a3386)
[![Email rajsurya.r.dev@gmail.com](https://img.shields.io/badge/Email-rajsurya.r.dev%40gmail.com-0D9488?style=flat-square&logo=gmail&logoColor=white)](mailto:rajsurya.r.dev@gmail.com)

I design and evaluate reliable, privacy-first AI prototypes — focusing on **on-device RAG**, **multi-agent workflows with guardrails**, and **reproducible testing**. Graduating **May 2027** from SASTRA Deemed University, Thanjavur; open to **AI/ML, Agentic AI / Automation, AI Builder, and Data Science internships** (Remote, Chennai, or Thanjavur).

| At a Glance | Details |
| :--- | :--- |
| **Education** | B.Tech in Artificial Intelligence & Data Science, SASTRA Deemed University (Expected May 2027) |
| **Current Focus** | Local/offline LLM systems, agent evaluation & failure testing, fail-closed policy design |
| **Experience** | Agentic AI Development Intern (simulated project-based), SWYNEX Technologies *(21 Dec 2026 – 20 Jan 2027)* |
| **Location** | Chennai / Thanjavur, India · Remote-friendly |

---

## Featured Projects

| Project | What It Does | Stack & Key Results | Links |
| :--- | :--- | :--- | :--- |
| **Reducate.ai — On-Device Campus RAG Assistant** | 100% offline curriculum Q&A over a 157-page AICTE PDF with hybrid BM25 + dense RRF retrieval, cross-encoder reranking, abstention/citation gates, and a 25-university AI scorecard *(internship assignment, under review)*. | Python, Ollama (`qwen2.5:1.5b`), FastAPI, PyMuPDF, `rank-bm25`, `sentence-transformers`, Docker · 25Q eval: **72% accuracy**, **100% abstention (5/5 NID)**, **92% citation precision**, 5/6 adversarial checks passed. | [Repo](https://github.com/Rajsurya-r/Reducate-AI-Assignment) |
| **AgentForge — Trust-Aware Multi-Agent Builder** | Offline browser prototype where a 6-agent pipeline retrieves components via SVG GraphRAG, generates single-file web apps, runs 3-pass syntax/security/UX checks with bounded auto-repair, and gates low-confidence outputs behind a Human Review Queue *(OpenVerse ’26 solo — Round 1: 82/100, Finalist; Round 2 submitted)*. | Vanilla HTML/CSS/JS, SVG GraphRAG (26 nodes, 53 edges) · **35/35 automated tests**, **12/12 eval prompts passed**. | [Repo](https://github.com/Rajsurya-r/AgentForge-OpenVerse-Round2) · [Live Demo](https://rajsurya-r.github.io/AgentForge-OpenVerse-Round2/) |
| **SWYNEX Support Triage Agent Series (Tasks 1–4)** | Progressive 4-repo simulated internship series: bounded tool contract & fail-closed policy (**T1**), 5-stage deterministic routing workflow (**T2**), RBAC/fault/circuit-breaker testing (**T3**), and reproducible evaluation report (**T4**). | Python 3.12 stdlib, `pytest`/`unittest`, MIT license · **T1:** 24/24 cases, 16 tests · **T2:** 24/24 cases, 18 tests · **T3:** 56/56 matrix cases, 23 unit tests · **T4:** n=50 suites, **0/50 over-permissions**, 4/6 OOD false denials honestly reported. | [T4 Report](https://github.com/Rajsurya-r/SWYNEX-Deliver-evaluation-report) · [T3 Testing](https://github.com/Rajsurya-r/SWYNEX-Test-permissions-and-failures) · [T2 Workflow](https://github.com/Rajsurya-r/SWYNEX-Build-agent-workflow) · [T1 Contract](https://github.com/Rajsurya-r/SWYNEX-Define-bounded-tools) |
| **FileSure Company Search** | Static zero-dependency search app over 600 fictional Indian company records with Damerau-Levenshtein fuzzy matching, former-name & CIN lookup, URL-synced filters, and XSS-safe highlighting *(take-home, under review)*. | Vanilla HTML/CSS/JS, Python CSV→JSON script · **34/34 browser tests** + documented debugging log (`AI-MISTAKES.md`). | [Repo](https://github.com/Rajsurya-r/filesure-company-search) · [Live Demo](https://rajsurya-r.github.io/filesure-company-search/) |
| **AetherKernel *(Experimental Prototype)*** | Research prototype exploring in-process KùzuDB code-property graphs, deterministic CAG prefixing, Tree-sitter AST checks, DoRA fine-tuning scripts, and a FastAPI serving wrapper. *(Experimental project; not production claims.)* | Python, KùzuDB, Tree-sitter, PyTorch/PEFT, FastAPI, Docker Compose, GitHub Actions CI. | [Repo](https://github.com/Rajsurya-r/Atherkernel) |

---

## How I Build

I work transparently as an **AI-assisted builder**. My core strength is owning the engineering loop around the code:

- **Problem framing & system design** — scoped architectures, bounded tool contracts, and explicit failure modes.
- **Agent & RAG workflow design** — hybrid retrieval, abstention gates, human-in-the-loop review thresholds, and fail-closed policies.
- **Prompting, testing & iteration** — automated test suites, adversarial probes, ablation checks, and honest error/limitation reports (including what breaks and why).

I do not claim expert hand-coding or production-scale deployment experience where I have only built prototypes. Every public project above documents its synthetic data, assumptions, limitations, and verification evidence.

---

## Experience

**Agentic AI Development Intern** *(Simulated, project-based)* — SWYNEX Technologies  
*21 Dec 2026 – 20 Jan 2027*
- Completed Tasks 1–4 for a simulated support triage agent: JSON-backed tool contract (`ALLOW_READ` / `REQUIRE_APPROVAL` / `DENY`), 5-stage deterministic routing workflow, RBAC/retry/circuit-breaker/idempotency fault testing, and a reproducible evaluation report comparing a naive baseline against a policy-gated agent.
- Tagged GitHub releases (`v1.0.0`) with validation CSVs, test logs, PDF/Markdown reports, and walkthrough videos for [Task 3](https://github.com/Rajsurya-r/SWYNEX-Test-permissions-and-failures/releases/tag/v1.0.0) and [Task 4](https://github.com/Rajsurya-r/SWYNEX-Deliver-evaluation-report/releases/tag/v1.0.0).

---

## Technical Stack

Separated intentionally by real usage — no inflated skill walls.

| Category | Actively Using | Previously Used / Learning / Conceptual |
| :--- | :--- | :--- |
| **Languages & Web** | Python (basics), HTML, CSS, vanilla JavaScript, SQL (basics) | React, Next.js |
| **AI / LLM & RAG** | Ollama / local LLMs, RAG pipelines, BM25 (`rank-bm25`), `sentence-transformers`, cross-encoders, PyMuPDF, LangGraph | PyTorch, PEFT / LoRA / DoRA |
| **Backend & Graphs** | FastAPI, Neo4j / KùzuDB (concepts) | Tree-sitter |
| **Testing & Tooling** | `pytest` / `unittest`, Docker, Git, GitHub Actions | Prometheus, Grafana, AWS (basics), ReportLab, openpyxl, Matplotlib |

---

## Certifications & Recognition

- **OpenVerse ’26 Hackathon** — Solo Finalist (*AgentForge*, Round 1 score: 82/100; Round 2 submitted)
- **Hugging Face** — Fundamentals of LLMs
- **MathWorks** — Deep Learning Onramp
- **Deloitte** — Data Analytics
- **Tata** — GenAI Data Analytics

---

## Current Focus

- Building reproducible evaluation harnesses and guardrail patterns for small local LLMs and multi-agent workflows.
- Deepening hands-on fundamentals in Python, SQL, PyTorch, and backend API deployment.
- Seeking **2027 AI/ML, Agentic AI / Automation, AI Builder, or Data Science internships** (Remote, Chennai, or Thanjavur).

---

## Connect

- **GitHub:** [github.com/Rajsurya-r](https://github.com/Rajsurya-r)
- **LinkedIn:** [linkedin.com/in/raj-surya-r-4723a3386](https://www.linkedin.com/in/raj-surya-r-4723a3386)
- **Email:** [rajsurya.r.dev@gmail.com](mailto:rajsurya.r.dev@gmail.com)

---

*Built to be verifiable, lightweight, and honest — every project above shows its tests, limitations, and exact scope.*
