# Data Scientist → ML / AI Engineer Roadmap

A combined roadmap for **ML Engineer** and **AI Engineer** roles, built from current job postings — a 95-ad AI Engineer analysis (Oct 2026), a 1,886-role skills survey (May 2026), Stanford HAI / Lightcast posting data, and a current enterprise ML Engineer posting. Organized the way I learn: **projects first, resources as scaffolding**, staged Beginner → Intermediate → Advanced.

Each project has a full step-by-step deep-dive in [`projects/`](projects/), and each project lives in its own repo, linked from here — this repo is the hub.

## Project repos

| Stage | Project | Repository | Status |
|---|---|---|---|
| Beginner → Intermediate | P1+P2 — Fraud scorer: production API + MLOps pipeline | [end_to_end_fraud_ml_project](https://github.com/NanaAkwasiAbayieBoateng/end_to_end_fraud_ml_project) | Complete |
| Intermediate | P3 — RAG over fraud/AML guidance documents | [fraud-docs-rag](https://github.com/NanaAkwasiAbayieBoateng/fraud-docs-rag) | Complete |
| Advanced | P4 — Fraud alert investigator agent | [fraud-alert-agent](https://github.com/NanaAkwasiAbayieBoateng/fraud-alert-agent) | Scaffold built + production-hardened (FastAPI service, audit tables, Docker, CI) |
| Advanced | P5 — LLM evaluation & observability harness | [llm-eval-harness](https://github.com/NanaAkwasiAbayieBoateng/llm-eval-harness) | Scaffold built + production-hardened (FastAPI service, shared CLI/API gate, Docker, CI) |
| Advanced | P6 — Streaming real-time fraud capstone | [streaming-fraud-capstone](https://github.com/NanaAkwasiAbayieBoateng/streaming-fraud-capstone) | Scaffold built + production-hardened (FastAPI scoring service, event/decision audit logs, Docker, CI) |

## The two roles, and where they meet

- **AI Engineer:** builds products on existing/foundation models — LLM APIs, RAG, agents, prompting, evaluation.
- **ML Engineer:** trains, fine-tunes and serves models — pipelines, feature stores, MLOps, inference optimisation.
- **Shared core (both titles, near-universal):** production Python, Git, SQL, Linux/CLI, REST APIs, testing, Docker, CI/CD, one cloud platform in depth, monitoring.

In the AI Engineer ads: agents 84%, evaluation 77%, Python 72%, prompting 45%, RAG 41%, fine-tuning 23%. In the ML Engineer posting: production ML pipelines, ML APIs/microservices, feature stores, Docker/Kubernetes, MLflow CI/CD, drift monitoring, AWS, PyTorch/scikit-learn, Airflow/Prefect/BentoML/Kubeflow, Spark/dbt — with LLMs listed only as a plus.

**Evaluation separates juniors from seniors in both tracks.** Employers name a specific vector database in only ~13% of ads — they want the retrieval skill, not a product. TypeScript appears in 54% of product AI Engineer ads; ML Engineer ads barely ask for it.

Time estimate for a data scientist making this switch with focused projects: roughly **3–6 months**.

---

## Stage 1 — Beginning: production-ise what you know

**Skills:** production Python (packaging, typing, logging), pytest, GitHub Actions, FastAPI in depth, Docker in depth, one cloud deployment, LLM API basics + prompting.

**Resources:**
- [Made With ML](https://github.com/GokuMohandas/Made-With-ML/blob/main/README.md) — free course + repo; testing, MLflow, serving, CI/CD
- [Roadmap.sh AI Engineer checklist](https://roadmap.sh/ai-engineer)

**Project:** [P1 — Classical ML model as a production API](projects/p1-p2-fraud-scorer.md)
Refactor a notebook model into a package, serve with FastAPI, add pytest, Docker, CI, deploy. My [end_to_end_fraud_ml_project](https://github.com/NanaAkwasiAbayieBoateng/end_to_end_fraud_ml_project) already covers most of P1 — it deploys to my local machine via a self-hosted runner, brought up from time to time for learning rather than hosted permanently. A reliably green CI and a recorded demo with real latency numbers are the Stage 1 exit.

## Stage 2 — Intermediate: production ML + LLM apps

**Skills:** MLflow model registry, orchestration (Prefect/Airflow), drift monitoring; training pipelines and feature stores (the ML Engineer core); embeddings and RAG (chunking, hybrid search, reranking); LLM eval basics; one framework deeply (LangGraph or LlamaIndex).

**Resources:**
- [MLOps Zoomcamp](https://github.com/DataTalksClub/mlops-zoomcamp/blob/main/README.md) — free, self-paced
- [LLM Zoomcamp](https://datatalks.club/blog/llm-zoomcamp.html) — free; agentic RAG, evals, monitoring
- [Eugene Yan — Patterns for Building LLM-based Systems](https://eugeneyan.com/writing/llm-patterns/)
- [Hamel Husain — Your AI Product Needs Evals](https://hamel.dev/blog/posts/evals/)

**Projects:**
- [P2 — End-to-end MLOps pipeline](projects/p1-p2-fraud-scorer.md) — MLflow registry, orchestrated training, feature store, drift monitoring, automated retraining
- [P3 — RAG application over real documents](projects/p3-rag-application.md) — chunking comparison, hybrid search + reranking, cited answers, offline eval report

## Stage 3 — Advanced: scale, agents, system design

**Skills:** agents/tool use and MCP; eval frameworks + LLM-as-a-judge + tracing; streaming (Kafka/Bytewax); inference optimisation (vLLM, quantisation) and serving at scale; fine-tuning judgment (LoRA/QLoRA); distributed-training basics; cost/latency optimisation and system-design communication.

**Resources:**
- [Anthropic — Building Effective Agents](https://www.anthropic.com/research/building-effective-agents?s=09)
- [Hugging Face AI Agents Course](https://huggingface.co/learn/agents-course/en/unit0/introduction) — free
- [LangGraph Academy — Intro to LangGraph](https://academy.langchain.com/courses/intro-to-langgraph) — free
- [Applied LLMs](https://applied-llms.org/) — free long-form guide
- [LLM Twin Course](https://github.com/decodingai-magazine/llm-twin-course/blob/HEAD/README.md) — free; production LLM system + capstone template
- [mlabonne LLM Course](https://github.com/mlabonne/llm-course/blob/main/README.md) — free; fine-tuning track
- [Data Engineering Zoomcamp](https://datatalks.club/blog/data-engineering-zoomcamp.html) — Spark and Kafka modules only, free
- Chip Huyen, *AI Engineering* (2025) and *Designing Machine Learning Systems* (2022) — paid books, the standard texts for the two tracks

**Projects:**
- [P4 — LLM agent with tool use](projects/p4-llm-agent.md) — real tools, guardrails, human-in-the-loop, full traces
- [P5 — LLM evaluation & observability harness](projects/p5-eval-observability-harness.md) — golden datasets, calibrated LLM-as-a-judge, CI regression gate
- [P6 — Capstone: streaming real-time inference on cloud](projects/p6-streaming-capstone.md) — Kafka/Bytewax → feature store → cloud-served model, with a cost/latency trade-off write-up

## System design — ML and AI

System design is where senior ML/AI interviews are won, and it is the skill that turns the six projects above into one coherent story. There are two flavors, and this roadmap needs both:

- **ML system design** — design a system that trains and serves a model: data ingestion, feature computation (batch vs streaming, training/serving skew), training pipeline, model registry and gated promotion, serving (latency budget, throughput, fallback), monitoring (drift, data quality, alerting), retraining triggers, and the cost of each choice.
- **AI/LLM system design** — design a product on foundation models: retrieval architecture (chunking, hybrid search, reranking), context and prompt management, tool use and agent loops, guardrails and human-in-the-loop points, evaluation gates before release, tracing/observability, caching, and cost/latency trade-offs per query.

**The framework to practice until it is automatic:**
1. Clarify requirements — functional (what decisions, for whom), non-functional (scale, latency, availability, cost), and constraints (data, compliance, team).
2. Frame the ML/AI problem — prediction target, label definition and delay, metric that matches the business decision (not just AUC), baseline first.
3. Design the data path — sources, features, leakage risks, offline/online consistency.
4. Design the serving path — request flow, caching, batching, fallbacks when the model or LLM is down or unconfident.
5. Design the feedback loop — logging, labels, monitoring, drift, retraining/re-evaluation cadence.
6. Name the trade-offs out loud — accuracy vs latency vs cost vs complexity, and what you would cut first under pressure.

**Practice prompts (fraud-flavored, matching this portfolio):**
- Design a real-time card fraud scoring system at 10k transactions/second with a 100ms p99 budget. (P1+P2 + P6 are the seed.)
- Design an LLM agent that investigates fraud alerts and drafts dispositions for human approval. (P4, plus P5 as its release gate.)
- Design a RAG system over AML guidance that must cite sources and refuse when unsure. (P3.)
- Design the evaluation and rollout system for a new model version: shadow mode, canary, champion–challenger, rollback criteria. (P5 + the MLflow gate.)
- Redesign any of the above at 100× scale, or at 1/10 the budget — what breaks first?

**Resources:**
- Chip Huyen, *Designing Machine Learning Systems* (2022) — the ML system design text; *AI Engineering* (2025) for the LLM side
- [Eugene Yan — Patterns for Building LLM-based Systems](https://eugeneyan.com/writing/llm-patterns/)
- [Applied LLMs](https://applied-llms.org/) — production LLM system trade-offs
- ByteByteGo / Alex Xu, *System Design Interview* — general distributed-systems vocabulary (queues, caching, load balancing, idempotency) that ML design interviews assume

**Exit criteria:** for each practice prompt, a one-page design doc with an architecture diagram, capacity/latency/cost estimates, failure modes, and the monitoring plan — reviewed against what the corresponding project actually built.

## Beyond the stages — cross-cutting skills

These do not need new projects. Each one is practiced inside P1–P6 and named here so the skill is deliberate, not incidental:

| Skill | Why it matters | Where it is practiced here | Evidence to show |
|---|---|---|---|
| Experimentation & causal inference | Staff-level roles ask whether a change *caused* the improvement, with delayed and biased labels | Champion–challenger gate (P1+P2), shadow/canary rollout design, eval gates (P5) | A rollout plan that names the estimand, label delay, and guardrail metrics — not just offline AUC |
| ML/LLM security & privacy | Prompt injection, PII in retrieval, access control, and data leakage are release blockers in finance and healthcare | Citation-and-refusal RAG (P3), human-approval agent (P4), cybersecurity textbook repo | A threat model per project: what an attacker controls, what must never leak, what fails closed |
| Model governance & risk | Validation docs, audit trails, and release approval are explicit in regulated-industry postings | MLflow champion gate, drift checks, P4 audit tables, P5 release gate | One validation write-up per model/agent version, with limitations stated plainly |
| Distributed-systems fundamentals | Queues, caching, idempotency, and backpressure are assumed vocabulary in system design interviews | Streaming capstone (P6), scoring API (P1) | Design docs that state delivery semantics and what happens on retry, overload, and partial failure |
| Kubernetes depth | ML Engineer postings ask for it; Docker alone does not close the gap | Containerized services across P1–P6 | One service deployed with health checks, resource limits, and a rollback — even if only locally |
| Cost engineering | Senior interviews probe inference cost per decision and when a smaller model wins | Local/Ollama-first LLM work (P3–P5), latency budgets (P6) | Cost-per-1k-decisions next to every latency/accuracy number |
| TypeScript / frontend basics | 54% of product AI Engineer ads in the analysis above ask for it | Thin UIs over the project APIs (e.g. the P3 upload-and-ask UI) | "Can ship a thin UI over my own API" — demonstrated, not claimed |
| Data engineering depth | Feature stores sit on data modeling, quality checks, and lakehouse patterns | Training/serving feature path (P1+P2, P6) | Data contracts and quality checks upstream of the feature store, with skew tests |
| Technical communication | Design docs and trade-off write-ups are how senior scope is judged | Blog walkthroughs in every project repo, textbook repo | One decision record per project: options considered, choice made, what would change the call |

---

## The full sequence

**Beginner:** P1 fraud scorer as production API → **Intermediate:** P2 MLOps pipeline → P3 RAG with eval report → **Advanced:** P4 agent with tools and guardrails → P5 eval & observability harness → P6 streaming capstone.

Each project hands its artifacts to the next: the scorer's registry feeds P6, P3's search becomes P4's tool, P5 gates them all.

The finished portfolio demonstrates, in postings language: production Python/APIs, Docker, CI/CD, model registry, RAG architecture, agents and tool use, evaluation frameworks, streaming and feature stores, cloud deployment, and system design with real cost/latency numbers.

## Caveats on the data

The 95-ad AI Engineer analysis skews toward frontier labs (OpenAI alone was a quarter of the ads), while enterprise postings weight RAG, frameworks and cloud more heavily — the roadmap covers both weightings. Some posting data is from May–October 2026, so treat percentages as direction, not gospel.
