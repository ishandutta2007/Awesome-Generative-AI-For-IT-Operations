# Awesome-Generative-AI-For-IT-Operations

## Top Generative AI for IT Operations Ecosystem



**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  

*Focused on AIOps Incident Root-Cause Analysis & Runbook Co-Pilots, Self-Hosted LLM Serving & Inference Gateways, LLM Observability & Tracing, AI Evaluation & Guardrails, Autonomous SRE Agents & Knowledge-Base RAG*  

**Last updated: December 2026**



This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Generative AI for IT Operations (GenAIOps)**. These LLM gateways, observability tracers, evaluation suites, AIOps alert correlators, and autonomous remediation agents enable SREs, DevOps engineers, and IT operations teams to summarize noisy alert storms, query logs/metrics/traces in natural language, generate incident postmortems, retrieve runbooks via permission-aware RAG, and safely execute guarded remediation workflows.



**Examples** include Dynatrace Davis AI (Causal, Predictive & Generative AI), OpenAI Enterprise, Anthropic Claude for Enterprise, Google Gemini for Google Cloud (Cloud Assist), Databricks Mosaic AI, Snowflake Cortex AI, Langfuse Cloud, Braintrust, Arize Phoenix Cloud, and Galileo (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, flagship LLM observability & evaluation platforms (Langfuse, Arize Phoenix, Opik, Helicone, OpenLLMetry), high-throughput local LLM inference & AI gateways (vLLM, Ollama, LiteLLM, Portkey AI Gateway), AIOps alert correlation & autonomous SRE agents (Keep, HolmesGPT, K8sGPT), and runbook RAG & safety guardrails (Onyx, NeMo Guardrails, Qdrant, n8n) — ideal for SREs, AIOps architects, platform engineers, and ML/LLMOps leads.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

| Product | Description | Starting Tier Pricing | Free Tier / Trial Limits | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| **[Google Gemini for Google Cloud (Gemini Cloud Assist)](https://google.com)** | AI-powered cloud operations assistant integrated across Google Cloud Observability, GKE, and security operations for natural-language log investigation, troubleshooting, and IaC generation. | **$30/user/month** (Gemini Enterprise / Cloud Assist seat licensing with pooled org quotas) | **90-day free trial** with **$300 in Google Cloud credits** (no standalone permanent free tier) | **~$2T+ market cap** (~$350B+ annual revenue, Alphabet) |
| **[OpenAI Enterprise](https://openai.com)** | Enterprise-grade frontier LLM platform offering SOC 2 compliance, zero data retention, admin controls, and deep reasoning models for incident triage, log analysis, and code/infrastructure automation. | **$20/month** (Plus); **$20/seat/mo** annual ($25/mo monthly) for Business; **~$60/seat/mo** est. for Enterprise (min. ~150 seats) | **Free-forever tier ($0/mo):** capped message volumes per rolling few-hour window on baseline models; limited file uploads/tools | **~$300B valuation** |
| **[Databricks Mosaic AI](https://databricks.com)** | Unified enterprise platform for building, governing, and deploying production RAG and agentic AI systems directly over lakehouse observability logs, tickets, and operational telemetry. | **$0.07 per DBU** (Databricks Unit) for Model Serving & Mosaic AI features | **28-day free trial** with standard cloud sandbox limits (restricted concurrent cluster nodes & GPU slots) | **~$62B valuation** |
| **[Anthropic Claude for Enterprise](https://anthropic.com)** | High-context enterprise AI platform renowned for agentic coding, complex log/trace reasoning, Model Context Protocol (MCP) tool integrations, and strict enterprise data governance. | **$17/mo** annual ($20/mo monthly) for Pro; **$20/seat/mo** annual for Team; **$20/seat/mo** annual + API token usage for Enterprise (min. 20 seats) | **Free-forever tier ($0/mo):** dynamic message cap resetting on a rolling 5-hour window plus a weekly cap | **~$61.5B valuation** |
| **[Snowflake Cortex AI](https://snowflake.com)** | Fully managed serverless AI and LLM inference layer running SQL/Python functions, Cortex Search, and Analyst agents directly inside Snowflake over IT telemetry and security data. | **$2.00 per AI Credit** (Global Routing; $2.20 Regional) + **$2.00/credit** Standard Edition | **30-day free trial** with up to **$400 in free usage credits** (ends at 30 days or $400 depletion) | **~$50B+ market cap** (~$3.6B+ annual revenue) |
| **[Dynatrace Davis AI (Causal, Predictive & Generative AI)](https://dynatrace.com)** | Hypermodal AIOps engine combining deterministic causal topology root-cause analysis with Davis CoPilot generative AI to summarize incidents, generate DQL queries, and suggest remediation workflows. | **$0.01/host-hr** (~$7/mo/host) Foundation; **$0.04/host-hr** (~$29/mo/host) Infrastructure; **$0.01/GiB-hr** (~$58/mo for 8 GiB) Full-Stack APM | **15-day full-access free trial** (no permanent free tier; 30-day post-trial data retention) | **~$15B+ market cap** (~$1.7B+ annual revenue) |
| **[Arize Phoenix Cloud](https://arize.com)** | Managed OpenTelemetry-based AI observability and evaluation platform offering trace diagnostics, RAG retrieval relevance scoring, hallucination detection, and dataset curation. | **$50/month** (AX Pro: 50,000 spans/mo, 10 GB storage, 30-day retention) | **Free-forever tier (AX Free, $0/mo):** 25,000 spans/mo, 1 GB storage/mo, 15-day retention, unlimited users | **$915M acquisition valuation** (acquired by Dynatrace, Aug 2026) |
| **[Braintrust](https://braintrust.dev)** | Enterprise AI evaluation, prompt playground, and observability platform enabling engineering teams to benchmark model upgrades, score production traces, and prevent regressions. | **$249/month** (Pro Plan; unlimited users, projects, and datasets) | **Free-forever tier (Starter, $0/mo):** 1 GB processed data/mo (~1M spans), 10,000 scores/mo, 14-day retention, 10 credits/mo | **$800M valuation** (Series B, Feb 2026) |
| **[Galileo](https://rungalileo.io)** | AI reliability and evaluation platform delivering real-time hallucination guardrails, RAG attribution metrics, and agentic workflow diagnostics for enterprise AI deployments. | **$100/month** billed annually (~$150/mo monthly) for Pro (50,000 traces/mo) | **Free-forever tier ($0/mo):** 5,000 traces/mo, unlimited users & custom evaluations | **$68M raised** (acquired by Cisco/Splunk, May 2026; terms undisclosed) |
| **[Langfuse Cloud](https://langfuse.com)** | Managed cloud platform for the open-source Langfuse LLM engineering suite providing distributed prompt tracing, latency/cost analytics, prompt management, and online LLM-as-a-Judge evaluations. | **$59/month** (Core Plan) / usage-based units (traces + observations + scores + facets) | **Free-forever tier (Hobby, $0/mo):** 50,000 units/mo, 30-day data retention, up to 2 users | **$4.5M raised** (acquired by ClickHouse; terms undisclosed) |



## Open-Source GitHub Projects



- **[Langfuse (`langfuse/langfuse`)](https://github.com)**  

  Flagship open-source LLM observability, tracing, prompt management, and evaluation platform written in TypeScript/ClickHouse—enabling SRE and AI teams to trace multi-step AIOps agents, token spend, and latency self-hosted.



- **[Arize Phoenix (`Arize-ai/phoenix`)](https://github.com)**  

  Leading open-source OpenTelemetry-native AI observability and evaluation suite featuring span tracing, RAG retrieval inspection, embedding drift visualization, and automated LLM-as-a-Judge evals.



- **[Keep (`keephq/keep`)](https://github.com)**  

  Modern open-source AIOps and alert management platform ingesting, deduplicating, enriching, and correlating alerts across Prometheus, Datadog, Dynatrace, Sentry, and Kubernetes with AI-assisted root-cause summaries.



- **[HolmesGPT (`robusta-dev/holmesgpt`)](https://github.com)**  

  CNCF sandbox open-source AI agent built specifically for SREs and on-call troubleshooting—automatically investigating Prometheus/Alertmanager alerts by querying live Kubernetes pods, logs, and runbooks.



- **[K8sGPT (`k8sgpt-ai/k8sgpt`)](https://github.com)**  

  CNCF sandbox open-source Kubernetes diagnostic CLI and operator scanning clusters for misconfigurations, CrashLoopBackOffs, and network issues and explaining root causes in plain English using local or cloud LLMs.



- **[vLLM (`vllm-project/vllm`)](https://github.com)**  

  Industry-standard, ultra-high-throughput open-source LLM inference engine featuring PagedAttention, continuous batching, speculative decoding, and an OpenAI-compatible API for private air-gapped IT operations.



- **[Ollama (`ollama/ollama`) & llama.cpp (`ggml-org/llama.cpp`)](https://github.com)**  

  Ubiquitous, zero-dependency open-source local LLM runtimes enabling DevOps and SRE teams to run quantized models (`Llama`, `Qwen`, `DeepSeek`, `Mistral`) directly on bastion hosts, laptops, and edge servers.



- **[LiteLLM (`BerriAI/litellm`) & Portkey AI Gateway (`Portkey-AI/gateway`)](https://github.com)**  

  High-performance open-source AI gateways and proxies unifying 100+ LLM providers behind a single OpenAI-compatible API with automatic fallbacks, rate-limiting, virtual budget keys, and telemetry logging.



- **[Opik (`comet-ml/opik`) & Helicone (`Helicone/helicone`)](https://github.com)**  

  Fast, open-source LLM observability, caching, and evaluation platforms built on ClickHouse providing real-time request/response logging, semantic caching, prompt versioning, and regression test suites.



- **[OpenLLMetry (`traceloop/openllmetry`)](https://github.com)**  

  Open-source set of OpenTelemetry extensions instrumenting LLM calls, vector database queries (`Qdrant`, `Milvus`, `pgvector`), and agent frameworks (`LangGraph`, `CrewAI`) into standard Grafana/Jaeger/SigNoz backends.



- **[NVIDIA NeMo Guardrails (`NVIDIA/NeMo-Guardrails`) & LLM Guard (`protectai/llm-guard`)](https://github.com)**  

  Essential open-source programmable guardrail toolkits preventing prompt injection, blocking destructive shell/kubectl commands, and redacting secrets/PII before LLM prompts leave internal networks.



- **[Onyx (`onyx-dot-app/onyx`)](https://github.com)**  

  Premier open-source Enterprise AI Search and RAG platform indexing Confluence, Jira, GitHub, Slack, Notion, and Google Drive runbooks with hybrid BM25 + vector search and ACL permission trimming.



- **[Model Context Protocol (`modelcontextprotocol/servers`)](https://github.com)**  

  Open-source standard and reference server ecosystem connecting AI assistants safely to live Git repositories, PostgreSQL databases, Kubernetes clusters, Prometheus metrics, and incident trackers.



- **[n8n (`n8n-io/n8n`)](https://github.com)**  

  Self-hostable workflow and AI agent automation engine connecting PagerDuty/Prometheus/Keep alert webhooks to LLM root-cause summarization, Slack interactive remediation approvals, and Jira postmortem creation.



- **[Qdrant (`qdrant/qdrant`) & pgvector (`pgvector/pgvector`)](https://github.com)**  

  High-performance open-source vector search engines storing historical incident postmortems, runbooks, and known-error catalogs for instant semantic similarity matching during live outages.



- **[DeepEval (`confident-ai/deepeval`) & Ragas (`explodinggradients/ragas`)](https://github.com)**  

  Leading open-source LLM and RAG evaluation frameworks providing Pytest-style CI/CD metrics for faithfulness, context precision, hallucination rate, and tool-call accuracy.



- **[Open WebUI (`open-webui/open-webui`) & LibreChat (`danny-avila/LibreChat`)](https://github.com)**  

  Feature-rich, self-hosted ChatGPT/Claude Enterprise workspace interfaces supporting RBAC, SSO (`OIDC`/`SAML`), MCP tool calling, RAG runbook collections, and multi-model routing (`Ollama`/`vLLM`/`LiteLLM`).



- **[Wren AI (`Canner/WrenAI`)](https://github.com)**
