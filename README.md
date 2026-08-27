# Sangiya

**Senior Software / Solution Architect | AI & GenAI | Cloud & DevSecOps | Distributed Systems | FinTech & Telecom**

Independent, non-proprietary engineering work spanning agentic AI, RAG, AI security/guardrails, and cloud platforms — building toward broader coverage of DevSecOps, QA automation, observability, FinTech, Telecom, cybersecurity, blockchain, full-stack, and IoT. Company work stays in my CV as professional experience; everything here is built independently, with original names, code, schemas, and architecture — no employer code, data, or confidential material.

---

## Architecture

Two recurring patterns across this portfolio:

- **Library + hosted product pairs.** A focused library/CLI repo (e.g. `ai-rag-engine`) pairs with a `-cloud` repo that wraps it as a multi-tenant hosted API — same core logic, no product code mixed into the library.
- **From-scratch depth alongside real integrations.** Some repos implement the underlying mechanics by hand (backprop, hybrid retrieval, tokenizers) to keep the arithmetic inspectable; others compose the standard industry stack (LangChain, Ollama, Chroma) to demonstrate that integration skill too.

Broader distributed-systems reference architecture (API gateways, OAuth2/OIDC, Kafka, Sagas, circuit breakers) is on the roadmap — see **Flagship Projects** below.

## AI / GenAI / Agentic AI

**RAG & Knowledge Systems**
- [ai-rag-engine](https://github.com/sangiya/ai-rag-engine) — Hybrid retrieval-augmented generation with reranking and retrieval evaluation
- [ai-rag-cloud](https://github.com/sangiya/ai-rag-cloud) — Multi-tenant hosted chat-with-your-documents service, wrapping `ai-rag-engine`
- [ai-rag-demo](https://github.com/sangiya/ai-rag-demo) — A practical LangChain + Ollama + Chroma retrieval-augmented generation demo

**Agentic & Copilot Systems**
- [ai-agent-toolkit](https://github.com/sangiya/ai-agent-toolkit) — Tool-calling agents and multi-agent coordination with a bounded reasoning loop
- [ai-agent-cloud](https://github.com/sangiya/ai-agent-cloud) — Multi-tenant hosted service wrapping `ai-agent-toolkit`: supervisor-routed multi-agent crews as an API
- [ai-enterprise-copilot](https://github.com/sangiya/ai-enterprise-copilot) — A RAG-grounded, tool-using enterprise copilot with guardrails, memory, and citations
- [ai-copilot-agents](https://github.com/sangiya/ai-copilot-agents) — Real Power Automate flows and Copilot Studio topics with structural validators

**Automation & Workflow**
- [ai-workflow-orchestrator](https://github.com/sangiya/ai-workflow-orchestrator) — Graph-based workflow orchestration with a Model Context Protocol server
- [ai-workflow-cloud](https://github.com/sangiya/ai-workflow-cloud) — Multi-tenant hosted service wrapping `ai-workflow-orchestrator`: JSON-defined graph workflows as an API
- [ai-automation-studio](https://github.com/sangiya/ai-automation-studio) — Workflow engineering, app builders, document generation, and engineering automation
- [ai-n8n-starter](https://github.com/sangiya/ai-n8n-starter) — Real n8n workflow exports with a structural validator and linter
- [ai-n8n-advanced](https://github.com/sangiya/ai-n8n-advanced) — Real ETL/RAG/CRM n8n workflow exports with a structural validator

**AI E-commerce**
- [ai-ecommerce-copilot](https://github.com/sangiya/ai-ecommerce-copilot) — A LangChain + LangGraph ecommerce shopping assistant with RAG catalog search, cart tools, LangSmith tracing, and a LangFlow export
- [ai-ecommerce-cloud](https://github.com/sangiya/ai-ecommerce-cloud) — Multi-tenant hosted shopping-assistant service, wrapping `ai-ecommerce-copilot`

**Business / Lead Operations**
- [ai-lead-ops-core](https://github.com/sangiya/ai-lead-ops-core) — Explainable lead scoring, routing, and PII-safe export
- [ai-lead-ops-cloud](https://github.com/sangiya/ai-lead-ops-cloud) — Multi-tenant hosted service wrapping `ai-lead-ops-core` as an API

**AI Toolkits / Developer Platforms**
- [ai-genai-toolkit](https://github.com/sangiya/ai-genai-toolkit) — Prompt patterns, structured-output schemas, and local LLM evaluation utilities
- [ai-foundation-kit](https://github.com/sangiya/ai-foundation-kit) — From-scratch Python, machine learning, deep learning, and NLP fundamentals

## AI Security / Guardrails / Responsible AI

- [ai-shield](https://github.com/sangiya/ai-shield) — A security detection engine for LLM apps: prompt injection, jailbreak, and PII/secrets detection with explainable, multi-signal scoring
- [ai-shield-cloud](https://github.com/sangiya/ai-shield-cloud) — Multi-tenant hosted API, OpenAI-compatible proxy, and usage tracking for AI Shield
- [ai-guardrails-service](https://github.com/sangiya/ai-guardrails-service) — Guardrails, evaluation and serving for LLM applications
- [ai-guardrails-cloud](https://github.com/sangiya/ai-guardrails-cloud) — Multi-tenant hosted guardrails-and-chat service, wrapping `ai-guardrails-service`
- [ai-prompt-guard](https://github.com/sangiya/ai-prompt-guard) — Schema-enforced LLM outputs and prompt-injection defence
- [ai-token-analyzer](https://github.com/sangiya/ai-token-analyzer) — Tokenization, context-window and decoding-parameter analysis for large language models

## AI / ML / Data Science / NLP

- [ai-ml-studio](https://github.com/sangiya/ai-ml-studio) — Model training, a registry, HTTP serving and CV primitives with zero dependencies
- [ai-nlp-toolkit](https://github.com/sangiya/ai-nlp-toolkit) — Classical NLP, PPMI word embeddings, and a BPE tokenizer trainer

## Cloud & Enterprise Platforms

- [ai-enterprise-cloud](https://github.com/sangiya/ai-enterprise-cloud) — Multi-tenant hosted service wrapping `ai-enterprise-copilot`: RAG, tool-using agents, guardrails, and memory as one API
- [ai-cloud-deployment](https://github.com/sangiya/ai-cloud-deployment) — Generates real Dockerfiles, compose stacks and CI workflows from deployment blueprints
- [ai-workspace-systems](https://github.com/sangiya/ai-workspace-systems) — Skills, plugins, dashboards, memory systems, and cowork-style workflows

## DevOps / DevSecOps

Planned: a reusable enterprise CI/CD pipeline (build, tests, coverage, SAST/SCA, secrets, SBOM, container/IaC scanning, DAST, quality gates) and a GitOps deployment platform.

## QA / Test Automation

Planned: a layered QA platform (JUnit, Mockito, Testcontainers, REST Assured/Karate, Pact, Playwright, k6, Allure, regression orchestration).

## FinTech

Planned: an independent intelligent-finance product covering transaction anomaly detection, risk scoring, fraud investigation, explainability, RAG, and human-in-the-loop controls.

## Telecom

Planned: an independent fictional telecom/self-care platform covering customer services, usage, plans, tickets, analytics, RAG, and AI support tools.

## Data Analytics / Data Analysis / BI

- [ai-analytics-stack](https://github.com/sangiya/ai-analytics-stack) — A real SQLite-backed analytics engine with KPI reporting and CSV export

More dashboards, exploratory-analysis labs, and BI work planned.

## Cybersecurity

Planned: OAuth2/OIDC, API security, threat modelling, and secure-coding labs distinct from the AI-specific security work above.

## Blockchain / Web3

Planned: smart contracts, payment/identity concepts, and blockchain security labs.

## Full-Stack Development

Planned: Spring Boot/Java backends, a React enterprise UI, and a Flutter mobile app.

## IoT / Edge / Intelligent Devices

Planned: device management, edge analytics, and IoT security/monitoring labs.

## Research / Publications / Technical Evidence

- [ai-project-portfolio](https://github.com/sangiya/ai-project-portfolio) — Polished end-to-end capstones for agentic AI portfolio work

More benchmarks (RAG, embeddings, chunking, LLM cost/security) planned as reproducible experiments.

## Flagship Projects

Currently production-style:
- **[ai-rag-cloud](https://github.com/sangiya/ai-rag-cloud)** — Enterprise RAG platform: ingestion, chunking, embeddings, vector search, retrieval, evaluation, tenant isolation, observability.
- **[ai-shield-cloud](https://github.com/sangiya/ai-shield-cloud)** — AI security gateway: authentication, rate limiting, prompt-injection detection, PII/secret protection, policy enforcement, output filtering, audit.
- **[ai-agent-cloud](https://github.com/sangiya/ai-agent-cloud)** — Agentic AI platform: planning, controlled tools, authorization, memory, evaluation, tracing.

Planned to round out the 12-flagship set: a fintech intelligent-finance platform, a fictional telecom self-care platform, an AWS/EKS reference platform, a DevSecOps pipeline, a QA automation platform, an OpenTelemetry observability platform, a performance-engineering lab, a distributed-systems microservices reference, and a biometric AI-security research extension.

## Technical Writing

Planned: technical articles and reproducible experiments drawn from the strongest work above.
