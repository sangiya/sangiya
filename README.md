# Sangiya

**Associate Software Architect | AI & GenAI | Cloud & DevSecOps | Distributed Systems | FinTech & Telecom**

Production-grade engineering across agentic AI, RAG, AI security/guardrails, cloud & Kubernetes, DevOps/DevSecOps, QA automation, observability, FinTech, Telecom, cybersecurity, blockchain, Java/Spring, Kafka, and data analytics.

---

## Architecture Patterns

Two recurring patterns across this portfolio:

- **Library + hosted product pairs.** A focused library/CLI repo (e.g. `ai-rag-engine`) pairs with a `-cloud` repo that wraps it as a multi-tenant hosted API — same core logic, no product code mixed into the library.
- **From-scratch depth alongside real integrations.** Some repos implement the underlying mechanics by hand (backprop, hybrid retrieval, tokenizers) to keep the arithmetic inspectable; others compose the standard industry stack (LangChain, Ollama, Chroma) to demonstrate integration skill.

---

## AI / GenAI / Agentic AI

**RAG & Knowledge Systems**
- [ai-rag-engine](https://github.com/sangiya/ai-rag-engine) — Hybrid retrieval-augmented generation with reranking and retrieval evaluation
- [ai-rag-cloud](https://github.com/sangiya/ai-rag-cloud) — Multi-tenant hosted chat-with-your-documents service, wrapping `ai-rag-engine`
- [ai-rag-demo](https://github.com/sangiya/ai-rag-demo) — A practical LangChain + Ollama + Chroma retrieval-augmented generation demo

**Agentic & Copilot Systems**
- [ai-agent-toolkit](https://github.com/sangiya/ai-agent-toolkit) — Tool-calling agents and multi-agent coordination with a bounded reasoning loop
- [ai-agent-cloud](https://github.com/sangiya/ai-agent-cloud) — Multi-tenant hosted service wrapping `ai-agent-toolkit`: supervisor-routed multi-agent crews as an API
- [ai-enterprise-copilot](https://github.com/sangiya/ai-enterprise-copilot) — A RAG-grounded, tool-using enterprise copilot with guardrails, memory, and citations
- [ai-enterprise-cloud](https://github.com/sangiya/ai-enterprise-cloud) — Multi-tenant hosted service wrapping `ai-enterprise-copilot` as one API
- [ai-copilot-agents](https://github.com/sangiya/ai-copilot-agents) — Real Power Automate flows and Copilot Studio topics with structural validators

**Automation & Workflow**
- [ai-workflow-orchestrator](https://github.com/sangiya/ai-workflow-orchestrator) — Graph-based workflow orchestration with a Model Context Protocol server
- [ai-workflow-cloud](https://github.com/sangiya/ai-workflow-cloud) — Multi-tenant hosted service wrapping `ai-workflow-orchestrator`: JSON-defined graph workflows as an API
- [ai-automation-studio](https://github.com/sangiya/ai-automation-studio) — Workflow engineering, app builders, document generation, and engineering automation
- [ai-n8n-starter](https://github.com/sangiya/ai-n8n-starter) — Real n8n workflow exports with a structural validator and linter
- [ai-n8n-advanced](https://github.com/sangiya/ai-n8n-advanced) — Real ETL/RAG/CRM n8n workflow exports with a structural validator

**AI E-commerce**
- [ai-ecommerce-copilot](https://github.com/sangiya/ai-ecommerce-copilot) — A LangChain + LangGraph ecommerce shopping assistant with RAG catalog search, cart tools, and LangSmith tracing
- [ai-ecommerce-cloud](https://github.com/sangiya/ai-ecommerce-cloud) — Multi-tenant hosted shopping-assistant service, wrapping `ai-ecommerce-copilot`

**Business / Lead Operations**
- [ai-lead-ops-core](https://github.com/sangiya/ai-lead-ops-core) — Explainable lead scoring, routing, and PII-safe export
- [ai-lead-ops-cloud](https://github.com/sangiya/ai-lead-ops-cloud) — Multi-tenant hosted service wrapping `ai-lead-ops-core` as an API

**AI Toolkits / Developer Platforms**
- [ai-genai-toolkit](https://github.com/sangiya/ai-genai-toolkit) — Prompt patterns, structured-output schemas, and local LLM evaluation utilities
- [ai-foundation-kit](https://github.com/sangiya/ai-foundation-kit) — From-scratch Python, machine learning, deep learning, and NLP fundamentals
- [ai-ml-studio](https://github.com/sangiya/ai-ml-studio) — Model training, a registry, HTTP serving and CV primitives with zero dependencies
- [ai-nlp-toolkit](https://github.com/sangiya/ai-nlp-toolkit) — Classical NLP, PPMI word embeddings, and a BPE tokenizer trainer
- [ai-cloud-deployment](https://github.com/sangiya/ai-cloud-deployment) — Generates real Dockerfiles, compose stacks and CI workflows from deployment blueprints
- [ai-workspace-systems](https://github.com/sangiya/ai-workspace-systems) — Skills, plugins, dashboards, memory systems, and cowork-style workflows

## AI Security / Guardrails / Responsible AI

- [ai-shield](https://github.com/sangiya/ai-shield) — A security detection engine for LLM apps: prompt injection, jailbreak, and PII/secrets detection with explainable, multi-signal scoring
- [ai-shield-cloud](https://github.com/sangiya/ai-shield-cloud) — Multi-tenant hosted API, OpenAI-compatible proxy, and usage tracking for AI Shield
- [ai-guardrails-service](https://github.com/sangiya/ai-guardrails-service) — Guardrails, evaluation and serving for LLM applications
- [ai-guardrails-cloud](https://github.com/sangiya/ai-guardrails-cloud) — Multi-tenant hosted guardrails-and-chat service, wrapping `ai-guardrails-service`
- [ai-prompt-guard](https://github.com/sangiya/ai-prompt-guard) — Schema-enforced LLM outputs and prompt-injection defence
- [ai-token-analyzer](https://github.com/sangiya/ai-token-analyzer) — Tokenization, context-window and decoding-parameter analysis for large language models

## AI Evaluation & Benchmarks

- [ai-evaluation-platform](https://github.com/sangiya/ai-evaluation-platform) — Unified AI evaluation: RAG metrics, embedding retrieval scoring, LLM cost estimation
- [rag-benchmark](https://github.com/sangiya/rag-benchmark) — RAGAS-inspired RAG evaluation: context precision, recall, faithfulness, answer relevance
- [embedding-benchmark](https://github.com/sangiya/embedding-benchmark) — Embedding model evaluation: cosine similarity, Recall@k, MRR, MAP
- [chunking-benchmark](https://github.com/sangiya/chunking-benchmark) — Fixed vs recursive vs semantic text chunking comparison
- [llm-cost-analyzer](https://github.com/sangiya/llm-cost-analyzer) — Token counting and cost estimation for GPT, Claude, and Gemini
- [llm-security-benchmark](https://github.com/sangiya/llm-security-benchmark) — Prompt injection detection, jailbreak scoring, and sensitive data scanning
- [ai-analytics-stack](https://github.com/sangiya/ai-analytics-stack) — A real SQLite-backed analytics engine with KPI reporting and CSV export
- [ai-project-portfolio](https://github.com/sangiya/ai-project-portfolio) — Polished end-to-end capstones for agentic AI portfolio work

## Cloud & Kubernetes

- [eks-reference-architecture](https://github.com/sangiya/eks-reference-architecture) — Production-grade Amazon EKS cluster with Terraform
- [terraform-aws-platform](https://github.com/sangiya/terraform-aws-platform) — AWS reference platform in Terraform
- [aws-serverless-platform](https://github.com/sangiya/aws-serverless-platform) — Serverless platform: Lambda + API Gateway + DynamoDB
- [multi-region-platform](https://github.com/sangiya/multi-region-platform) — Route53 latency routing + regional ALB/ECS stacks
- [disaster-recovery-platform](https://github.com/sangiya/disaster-recovery-platform) — RTO/RPO targets with Route53 failover, RDS replica, S3 CRR
- [ai-cloud-platform](https://github.com/sangiya/ai-cloud-platform) — AWS/EKS reference platform: Terraform, Kubernetes, GitOps, autoscaling, DR
- [kubernetes-production-lab](https://github.com/sangiya/kubernetes-production-lab) — Helm chart with HPA, PDB, NetworkPolicy, namespace hardening
- [kubernetes-autoscaling-lab](https://github.com/sangiya/kubernetes-autoscaling-lab) — HPA v2, VPA, KEDA event-driven scaling
- [kubernetes-blue-green](https://github.com/sangiya/kubernetes-blue-green) — Blue/green Rollouts with pre/post-promotion analysis
- [kubernetes-canary](https://github.com/sangiya/kubernetes-canary) — Canary delivery with traffic splitting and Prometheus analysis
- [cloud-cost-optimizer](https://github.com/sangiya/cloud-cost-optimizer) — AWS Cost Explorer analysis and savings recommendations

## DevOps / DevSecOps

- [github-actions-enterprise](https://github.com/sangiya/github-actions-enterprise) — Reusable composite actions library: Java/Python CI, Terraform, Docker, release
- [devsecops-pipeline](https://github.com/sangiya/devsecops-pipeline) — Build/test/coverage, SAST, SCA, secrets, SBOM, container/IaC scanning, DAST, quality gate
- [gitops-deployment-platform](https://github.com/sangiya/gitops-deployment-platform) — ArgoCD app-of-apps with multi-environment promotion
- [automated-release-platform](https://github.com/sangiya/automated-release-platform) — Changelog generation, GitHub releases, version tagging
- [semantic-versioning-release](https://github.com/sangiya/semantic-versioning-release) — Conventional commits + automated semantic versioning
- [container-security-pipeline](https://github.com/sangiya/container-security-pipeline) — Trivy + Grype image scanning in CI with SARIF upload
- [sbom-pipeline](https://github.com/sangiya/sbom-pipeline) — Syft SBOM generation + Grype vulnerability scan + license check
- [secret-scanning-pipeline](https://github.com/sangiya/secret-scanning-pipeline) — Gitleaks + TruffleHog in CI and pre-commit hooks
- [iac-security-pipeline](https://github.com/sangiya/iac-security-pipeline) — Checkov + tfsec for Terraform with SARIF
- [dast-security-pipeline](https://github.com/sangiya/dast-security-pipeline) — OWASP ZAP baseline and full scan

## QA / Test Automation

- [qa-automation-platform](https://github.com/sangiya/qa-automation-platform) — JUnit + Mockito, REST Assured, Testcontainers, WireMock across microservices
- [testcontainers-microservices-lab](https://github.com/sangiya/testcontainers-microservices-lab) — Real PostgreSQL/Redis/Kafka containers in integration tests
- [junit-architecture-testing](https://github.com/sangiya/junit-architecture-testing) — ArchUnit layer/dependency/cycle rules
- [mockito-testing-patterns](https://github.com/sangiya/mockito-testing-patterns) — ArgumentCaptor, spy, inOrder, BDD, Answer, verification modes
- [rest-assured-api-automation](https://github.com/sangiya/rest-assured-api-automation) — REST API automation with JSON path and schema assertions
- [pact-contract-testing](https://github.com/sangiya/pact-contract-testing) — Consumer-driven contract testing with Pact JVM
- [playwright-e2e-framework](https://github.com/sangiya/playwright-e2e-framework) — Playwright Java E2E with Page Object Model
- [k6-performance-testing](https://github.com/sangiya/k6-performance-testing) — Load/performance testing: scenarios, thresholds, soak/stress/spike

## Observability & Performance

- [observability-platform](https://github.com/sangiya/observability-platform) — OpenTelemetry tracing to Jaeger, Micrometer to Prometheus/Grafana, structured JSON logging
- [performance-engineering-lab](https://github.com/sangiya/performance-engineering-lab) — JMH microbenchmarks, profiling, GC tuning, latency/throughput analysis

## Java / Spring / Distributed Systems

- [enterprise-microservices-platform](https://github.com/sangiya/enterprise-microservices-platform) — Order/payment saga over Kafka, outbox, idempotency, Resilience4j, OAuth2 gateway
- [spring-boot-microservices-reference](https://github.com/sangiya/spring-boot-microservices-reference) — Eureka, Config Server, API Gateway, Feign, Resilience4j
- [spring-cloud-reference](https://github.com/sangiya/spring-cloud-reference) — Feign client with resilience patterns
- [api-gateway](https://github.com/sangiya/api-gateway) — Spring Cloud Gateway: JWT, token-bucket rate limiting, circuit breaker, correlation IDs
- [oauth2-oidc-platform](https://github.com/sangiya/oauth2-oidc-platform) — Spring Authorization Server: PKCE, OIDC, client credentials, refresh tokens
- [spring-security-reference](https://github.com/sangiya/spring-security-reference) — Spring Security authentication and authorization patterns
- [event-driven-platform](https://github.com/sangiya/event-driven-platform) — Kafka order processing with choreography saga, DLQ, idempotent producer
- [multi-tenant-platform](https://github.com/sangiya/multi-tenant-platform) — X-Tenant-ID routing with per-tenant data isolation
- [distributed-configuration](https://github.com/sangiya/distributed-configuration) — Spring Cloud Config: externalized properties, profiles, refresh, encryption
- [distributed-rate-limiter](https://github.com/sangiya/distributed-rate-limiter) — Pluggable Memory/Redis store rate limiter in Go with Lua EVAL
- [circuit-breaker-lab](https://github.com/sangiya/circuit-breaker-lab) — Circuit breaker in Go: state machine, half-open probing, metrics
- [idempotency-service](https://github.com/sangiya/idempotency-service) — Idempotency keys and replay protection
- [distributed-lock-service](https://github.com/sangiya/distributed-lock-service) — Redis-based mutual exclusion with TTL, fencing tokens, lease renewal
- [outbox-pattern](https://github.com/sangiya/outbox-pattern) — Transactional outbox for reliable message dispatch
- [saga-pattern](https://github.com/sangiya/saga-pattern) — Saga orchestration/choreography patterns
- [service-discovery](https://github.com/sangiya/service-discovery) — Service registry and discovery patterns
- [api-versioning](https://github.com/sangiya/api-versioning) — URI/query/header/media-type versioning with deprecation handling
- [retry-timeout-bulkhead-lab](https://github.com/sangiya/retry-timeout-bulkhead-lab) — Resilience patterns for failure isolation

## Kafka & Data Pipelines

- [kafka-stream-processing](https://github.com/sangiya/kafka-stream-processing) — Kafka Streams: joins, tumbling windows, aggregates, TopologyTestDriver
- [data-pipeline-lab](https://github.com/sangiya/data-pipeline-lab) — End-to-end: REST ingest → Kafka → consumer → PostgreSQL
- [kafka-event-platform](https://github.com/sangiya/kafka-event-platform) — Kafka event platform in TypeScript with DLQ and idempotent processing

## Redis & Caching

- [redis-distributed-cache](https://github.com/sangiya/redis-distributed-cache) — Cache-aside with thundering-herd prevention, distributed sessions, HTTP response caching
- [redis-session-platform](https://github.com/sangiya/redis-session-platform) — Redis-backed sessions: secure cookies, sliding expiry, revocation

## FinTech

- [fintech-ai-platform](https://github.com/sangiya/fintech-ai-platform) — Explainable anomaly detection, risk scoring, fraud case management, compliance Q&A
- [smart-finance-ai](https://github.com/sangiya/smart-finance-ai) — Transaction classification, anomaly detection, budget forecasting
- [fraud-ai-platform](https://github.com/sangiya/fraud-ai-platform) — Random Forest fraud scoring, feature engineering, FastAPI inference
- [financial-rag-agent](https://github.com/sangiya/financial-rag-agent) — RAG over financial documents with ChromaDB and cited answers

## Telecom

- [enterprise-selfcare-platform](https://github.com/sangiya/enterprise-selfcare-platform) — Telecom customer selfcare portal (account, billing, usage, tickets)
- [novatel-ai-platform](https://github.com/sangiya/novatel-ai-platform) — AI network operations: fault classification, correlation, RCA, runbook matching
- [telecom-ai-agent](https://github.com/sangiya/telecom-ai-agent) — Telecom troubleshooting agent: classification, diagnostics, incident reports
- [telecom-ai-platform](https://github.com/sangiya/telecom-ai-platform) — Telecom self-care platform with plan recommendations and AI support

## Data Analytics

- [data-analytics-platform](https://github.com/sangiya/data-analytics-platform) — DuckDB + Parquet pipeline with aggregation reports
- [data-analysis-lab](https://github.com/sangiya/data-analysis-lab) — EDA toolkit: summaries, correlations, distributions, outliers

## Cybersecurity

- [cybersecurity-lab](https://github.com/sangiya/cybersecurity-lab) — OWASP Top 10 mitigations: SQLi, XSS, auth, IDOR, rate limiting, headers
- [api-security-lab](https://github.com/sangiya/api-security-lab) — JWT, OAuth2 client-credentials, per-IP rate limiting, input validation
- [secure-coding-lab](https://github.com/sangiya/secure-coding-lab) — Injection prevention, secret redaction, SpotBugs SAST gate

## Blockchain / Web3

- [blockchain-platform](https://github.com/sangiya/blockchain-platform) — SHA-256 PoW chain, validation, tamper detection, REST API
- [blockchain-payment-lab](https://github.com/sangiya/blockchain-payment-lab) — Tamper-evident payment ledger with PoW and transaction pool

---

## Flagship Projects

- **[ai-rag-cloud](https://github.com/sangiya/ai-rag-cloud)** — Enterprise RAG platform: ingestion, chunking, embeddings, vector search, retrieval, evaluation, tenant isolation, observability.
- **[ai-shield-cloud](https://github.com/sangiya/ai-shield-cloud)** — AI security gateway: authentication, rate limiting, prompt-injection detection, PII/secret protection, policy enforcement, output filtering, audit.
- **[ai-agent-cloud](https://github.com/sangiya/ai-agent-cloud)** — Agentic AI platform: planning, controlled tools, authorization, memory, evaluation, tracing.
- **[enterprise-microservices-platform](https://github.com/sangiya/enterprise-microservices-platform)** — Distributed-systems reference: sagas, outbox, idempotency, Resilience4j, OAuth2 gateway.
- **[eks-reference-architecture](https://github.com/sangiya/eks-reference-architecture)** — Production-grade EKS with Terraform and GitOps.
- **[observability-platform](https://github.com/sangiya/observability-platform)** — OpenTelemetry tracing, Micrometer metrics, structured logging.

---

## Research / Publications

- [disguise-spoofing-detection-thesis](https://github.com/sangiya/disguise-spoofing-detection-thesis) — Combined feature-based framework for disguise and spoofing detection in face recognition (MSc thesis).
