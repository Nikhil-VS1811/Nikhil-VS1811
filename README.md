# Nikhil V S

Backend Systems, Applied ML & Open Source · Bengaluru, India · B.E. ISE (VTU, 2027, 8.91 CGPA)

[Portfolio](https://nikhilvs.dev/) · [LinkedIn](https://www.linkedin.com/in/nikhil-vs/) · [LeetCode](https://leetcode.com/u/Nikhilvs1811/) · nikhilvenkatesh1811@gmail.com

Final-year Information Science & Engineering undergrad focusing on Python/TypeScript backend systems, PostgreSQL performance, testing/reliability, and applied ML pipelines.\
Formerly Data Analyst Intern at **Bluestock Fintech** (Python ETL & REST APIs, 28% PostgreSQL latency reduction via B-tree indexing, 92%+ `pytest` branch coverage).

## Open Source Contributions

- **KubeEdge ([`kubeedge/ianvs`](https://github.com/kubeedge/ianvs/issues/836#issuecomment-5386838957))** — Contributing to Kubernetes edge AI benchmarking tooling (CNCF).
- **Gammapy ([`gammapy/gammapy`](https://github.com/gammapy/gammapy/pull/7145))** — Bugfix contribution in `gammapy.stats` (`cash` / `cstat` `truncation_value` validation).
- **GirlScript Summer of Code (GSSoC '26)** — AI Agents & Open Source Contributor.

## Selected Systems

| Project | Stack | Implementation and results |
| --- | --- | --- |
| **[NodeBase](https://github.com/Nikhil-VS1811/nodebase-ai-workflow-builder)** | TypeScript, Next.js, PostgreSQL, Prisma, Inngest | 10-node visual DAG workflow engine with durable step retries, HMAC-SHA256 webhooks, AES-256-GCM credential encryption, 135 `node:test` checks. Local benchmarks measured `11.98–15.09ms p95` ingestion, `<8.5ms p95` CRUD, `0.57ms p95` Realtime SDK. [Live](https://nodebase-ai-workflow-builder.vercel.app/) |
| **[AI-Code-Reviewer](https://github.com/Nikhil-VS1811/AI-Code-Reviewer)** | Python, FastAPI, PostgreSQL, Docker, Ollama, GitHub Actions | Deterministic 14-rule comment-masking regex S&#65;ST scanner across 7 extensions (`220k–257k LOC/sec` local in-memory scan), local Ollama single-file review with Pydantic validation, `<3ms p95` CRUD, 49 tests (`43 unittest` + `6 node:test`). [Live](https://ai-code-reviewer-seven-brown.vercel.app/) |
| **[Fraud Detection API](https://github.com/Nikhil-VS1811/fraud-detection-system)** | Python, FastAPI, XGBoost, TreeSHAP, PostgreSQL, Docker | Leak-free XGBoost + training-fold SMOTE pipeline on 284,807 transactions (`97.92% ROC-AUC`, `88.78% recall` on held-out test, `87.78% recall`, `86.37% PR-AUC` deduplicated), `4.08ms p50 / 5.32ms p95` (~`228 req/s`), PostgreSQL audit logs, 15 `unittest` checks. [Live](https://fraud-frontend-vxzh.onrender.com/) |
| **[Type 2 Diabetes Glucose Digital Twin](https://github.com/AkshayAlgoX/T2D-Glucose-Digital-Twin)** | Python, PyTorch, UKF, TFT, HL7 FHIR | National Top 10 (Happiest Health 2026). 14-state physiological ODE + UKF + Temporal Fusion Transformer (`23.0 mg/dL` 60-min MAE vs `26.2` baseline on 11 held-out patients). |

## Core Toolkit

**Languages:** Python, SQL, TypeScript, C++\
**Backend & Data:** FastAPI, Next.js, Node.js, React, PostgreSQL (ACID, indexing, `EXPLAIN ANALYZE`), Prisma, Inngest, REST APIs\
**ML & LLMs:** XGBoost, LightGBM, Scikit-learn, PyTorch, TreeSHAP, Pandas, Ollama, Pydantic\
**Infra & Testing:** Docker, GitHub Actions (CI/CD), AWS, Oracle Cloud (OCI), Kubernetes (KubeEdge), `pytest`, `unittest`, `node:test`, Git

## Highlights

- **Happiest Health Digital Twin Challenge 2026:** National Top 10 (only team from Karnataka).
- **Amazon ML Challenge 2026:** AIR 1200 / 32,000+ teams (`99.54%` precision, `0.984 F0.5` on 1.73M vs ~10M entity resolution).
- **India Builds with Claude:** Shortlisted Top 150 builders (Anthropic, Razorpay, Peak XV).
- **Certifications & CP:** AWS Cloud Foundations · OCI 2025 Certified Data Science & Generative AI Professional · Amazon ML Summer School 2026 Shortlist (`31,821 / 134,421`) · 300+ DSA problems solved.
