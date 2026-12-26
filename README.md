<p align="center">
  <img src="assets/banner.svg" alt="Awesome Generative AI for IT Operations Banner" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Generative-AI-For-IT-Operations/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Generative-AI-For-IT-Operations?style=flat-square&color=gold" alt="GitHub_Stars" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Generative-AI-For-IT-Operations/pulls"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🤖 Awesome Generative AI for IT Operations (GenAIOps)

**Curated List of Enterprise SaaS Platforms & Open-Source GitHub Projects for Generative AI in IT Operations, AIOps, SRE, and LLMOps**

*Focused on AIOps Incident Root-Cause Analysis & Runbook Co-Pilots, Self-Hosted LLM Serving & Inference Gateways, LLM Observability & Tracing, AI Evaluation & Guardrails, Autonomous SRE Agents & Knowledge-Base RAG.*

**Last updated: December 2026**

This repository tracks the leading **SaaS/commercial platforms** and **open-source projects** for **Generative AI for IT Operations (GenAIOps)**. These LLM gateways, OpenTelemetry-native observability tracers, evaluation suites, AIOps alert correlators, and autonomous remediation agents enable SREs, DevOps engineers, and IT operations teams to summarize noisy alert storms, query logs/metrics/traces in natural language, generate incident postmortems, retrieve runbooks via permission-aware RAG, and safely execute guarded remediation workflows.

Contributions are welcome! Open a PR to add or update entries.

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)
- [⚠️ Disclaimer](#️-disclaimer)

---

## 📊 Sector Overview & Market Dynamics

The global **AIOps and Generative AI for IT Operations (GenAIOps)** market is estimated at **$15 billion to $21 billion** in 2025–2026, expanding at a **14%–20% CAGR** as enterprises shift from basic anomaly detection to autonomous, agentic remediation. Structurally, the market exhibits a **hybrid dynamic**: it is **concentrated at the top** among established observability and ITSM giants (such as Datadog, Dynatrace, Cisco/Splunk, and ServiceNow), while remaining **highly fragmented at the edges** across specialized startups and open-source tools focused on LLM observability, runbook RAG, and autonomous SRE agents.

---

## ☁️ SaaS/Hosted Platforms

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

---

## 🛠️ Open-Source GitHub Projects

*Sorted by GitHub Stars_Count (descending):*

- **[n8n (`n8n-io/n8n`)](https://github.com/n8n-io/n8n)** [![GitHub_Stars](https://img.shields.io/github/stars/n8n-io/n8n?style=social&color=white)](https://github.com/n8n-io/n8n/stargazers)  
  Self-hostable workflow and AI agent automation engine connecting PagerDuty, Prometheus, and Keep alert webhooks to LLM root-cause summarization, Slack interactive remediation approvals, and Jira postmortem creation.

- **[Ollama (`ollama/ollama`)](https://github.com/ollama/ollama)** [![GitHub_Stars](https://img.shields.io/github/stars/ollama/ollama?style=social&color=white)](https://github.com/ollama/ollama/stargazers)  
  Ubiquitous, zero-dependency open-source local LLM runtime enabling DevOps and SRE teams to run quantized models (`Llama`, `Qwen`, `DeepSeek`, `Mistral`) directly on bastion hosts, laptops, and edge servers.

- **[Dify (`langgenius/dify`)](https://github.com/langgenius/dify)** [![GitHub_Stars](https://img.shields.io/github/stars/langgenius/dify?style=social&color=white)](https://github.com/langgenius/dify/stargazers)  
  Open-source LLM app development and LLMOps platform combining visual AI agentic workflows, RAG pipelines, prompt management, and observability for internal IT operations assistants.

- **[Open WebUI (`open-webui/open-webui`)](https://github.com/open-webui/open-webui)** [![GitHub_Stars](https://img.shields.io/github/stars/open-webui/open-webui?style=social&color=white)](https://github.com/open-webui/open-webui/stargazers)  
  Feature-rich, self-hosted ChatGPT/Claude Enterprise workspace interface supporting RBAC, SSO (`OIDC`/`SAML`), MCP tool calling, RAG runbook collections, and multi-model routing (`Ollama`/`vLLM`/`LiteLLM`).

- **[llama.cpp (`ggml-org/llama.cpp`)](https://github.com/ggml-org/llama.cpp)** [![GitHub_Stars](https://img.shields.io/github/stars/ggml-org/llama.cpp?style=social&color=white)](https://github.com/ggml-org/llama.cpp/stargazers)  
  High-performance C/C++ LLM inference engine enabling CPU/GPU-accelerated local model serving with minimal dependencies for air-gapped IT operations environments.

- **[vLLM (`vllm-project/vllm`)](https://github.com/vllm-project/vllm)** [![GitHub_Stars](https://img.shields.io/github/stars/vllm-project/vllm?style=social&color=white)](https://github.com/vllm-project/vllm/stargazers)  
  Industry-standard, ultra-high-throughput open-source LLM inference engine featuring PagedAttention, continuous batching, speculative decoding, and an OpenAI-compatible API for private air-gapped IT operations.

- **[Model Context Protocol (`modelcontextprotocol/servers`)](https://github.com/modelcontextprotocol/servers)** [![GitHub_Stars](https://img.shields.io/github/stars/modelcontextprotocol/servers?style=social&color=white)](https://github.com/modelcontextprotocol/servers/stargazers)  
  Open-source standard and reference server ecosystem connecting AI assistants safely to live Git repositories, PostgreSQL databases, Kubernetes clusters, Prometheus metrics, and incident trackers.

- **[LiteLLM (`BerriAI/litellm`)](https://github.com/BerriAI/litellm)** [![GitHub_Stars](https://img.shields.io/github/stars/BerriAI/litellm?style=social&color=white)](https://github.com/BerriAI/litellm/stargazers)  
  High-performance open-source AI gateway and proxy unifying 100+ LLM providers behind a single OpenAI-compatible API with automatic fallbacks, rate-limiting, virtual budget keys, and telemetry logging.

- **[LibreChat (`danny-avila/LibreChat`)](https://github.com/danny-avila/LibreChat)** [![GitHub_Stars](https://img.shields.io/github/stars/danny-avila/LibreChat?style=social&color=white)](https://github.com/danny-avila/LibreChat/stargazers)  
  Self-hosted multi-provider AI chat workspace with enterprise authentication, code interpreter, MCP integration, and customizable agent presets for DevOps and SRE teams.

- **[Langfuse (`langfuse/langfuse`)](https://github.com/langfuse/langfuse)** [![GitHub_Stars](https://img.shields.io/github/stars/langfuse/langfuse?style=social&color=white)](https://github.com/langfuse/langfuse/stargazers)  
  Flagship open-source LLM observability, tracing, prompt management, and evaluation platform written in TypeScript/ClickHouse—enabling SRE and AI teams to trace multi-step AIOps agents, token spend, and latency self-hosted.

- **[Qdrant (`qdrant/qdrant`)](https://github.com/qdrant/qdrant)** [![GitHub_Stars](https://img.shields.io/github/stars/qdrant/qdrant?style=social&color=white)](https://github.com/qdrant/qdrant/stargazers)  
  High-performance open-source vector search engine storing historical incident postmortems, runbooks, and known-error catalogs for instant semantic similarity matching during live outages.

- **[Onyx (`onyx-dot-app/onyx`)](https://github.com/onyx-dot-app/onyx)** [![GitHub_Stars](https://img.shields.io/github/stars/onyx-dot-app/onyx?style=social&color=white)](https://github.com/onyx-dot-app/onyx/stargazers)  
  Premier open-source Enterprise AI Search and RAG platform indexing Confluence, Jira, GitHub, Slack, Notion, and Google Drive runbooks with hybrid BM25 + vector search and ACL permission trimming.

- **[SigNoz (`SigNoz/signoz`)](https://github.com/SigNoz/signoz)** [![GitHub_Stars](https://img.shields.io/github/stars/SigNoz/signoz?style=social&color=white)](https://github.com/SigNoz/signoz/stargazers)  
  Open-source OpenTelemetry-native APM, logs, metrics, and traces observability platform powered by ClickHouse—serving as a unified backend for both infrastructure telemetry and LLM/AI agent spans.

- **[pgvector (`pgvector/pgvector`)](https://github.com/pgvector/pgvector)** [![GitHub_Stars](https://img.shields.io/github/stars/pgvector/pgvector?style=social&color=white)](https://github.com/pgvector/pgvector/stargazers)  
  Open-source vector similarity search extension for PostgreSQL, enabling teams to store incident embeddings and runbook vectors directly alongside existing operational databases.

- **[Opik (`comet-ml/opik`)](https://github.com/comet-ml/opik)** [![GitHub_Stars](https://img.shields.io/github/stars/comet-ml/opik?style=social&color=white)](https://github.com/comet-ml/opik/stargazers)  
  Fast, open-source LLM observability and evaluation platform built on ClickHouse providing real-time request/response logging, prompt versioning, and automated regression test suites.

- **[DeepEval (`confident-ai/deepeval`)](https://github.com/confident-ai/deepeval)** [![GitHub_Stars](https://img.shields.io/github/stars/confident-ai/deepeval?style=social&color=white)](https://github.com/confident-ai/deepeval/stargazers)  
  Leading open-source LLM evaluation framework providing Pytest-style CI/CD metrics for faithfulness, context precision, hallucination rate, and tool-call accuracy.

- **[Wren AI (`Canner/WrenAI`)](https://github.com/Canner/WrenAI)** [![GitHub_Stars](https://img.shields.io/github/stars/Canner/WrenAI?style=social&color=white)](https://github.com/Canner/WrenAI/stargazers)  
  Open-source GenBI and text-to-SQL agent enabling operations teams to query infrastructure, billing, and telemetry databases in natural language with semantic modeling.

- **[Ragas (`explodinggradients/ragas`)](https://github.com/explodinggradients/ragas)** [![GitHub_Stars](https://img.shields.io/github/stars/explodinggradients/ragas?style=social&color=white)](https://github.com/explodinggradients/ragas/stargazers)  
  Open-source evaluation framework for Retrieval-Augmented Generation (RAG) pipelines, measuring runbook retrieval relevance, answer faithfulness, and context recall.

- **[Portkey AI Gateway (`Portkey-AI/gateway`)](https://github.com/Portkey-AI/gateway)** [![GitHub_Stars](https://img.shields.io/github/stars/Portkey-AI/gateway?style=social&color=white)](https://github.com/Portkey-AI/gateway/stargazers)  
  Blazing-fast open-source AI gateway routing across 200+ LLMs with automatic retries, semantic caching, load balancing, and virtual budget keys.

- **[Arize Phoenix (`Arize-ai/phoenix`)](https://github.com/Arize-ai/phoenix)** [![GitHub_Stars](https://img.shields.io/github/stars/Arize-ai/phoenix?style=social&color=white)](https://github.com/Arize-ai/phoenix/stargazers)  
  Leading open-source OpenTelemetry-native AI observability and evaluation suite featuring span tracing, RAG retrieval inspection, embedding drift visualization, and automated LLM-as-a-Judge evals.

- **[Keep (`keephq/keep`)](https://github.com/keephq/keep)** [![GitHub_Stars](https://img.shields.io/github/stars/keephq/keep?style=social&color=white)](https://github.com/keephq/keep/stargazers)  
  Modern open-source AIOps and alert management platform ingesting, deduplicating, enriching, and correlating alerts across Prometheus, Datadog, Dynatrace, Sentry, and Kubernetes with AI-assisted root-cause summaries.

- **[K8sGPT (`k8sgpt-ai/k8sgpt`)](https://github.com/k8sgpt-ai/k8sgpt)** [![GitHub_Stars](https://img.shields.io/github/stars/k8sgpt-ai/k8sgpt?style=social&color=white)](https://github.com/k8sgpt-ai/k8sgpt/stargazers)  
  CNCF sandbox open-source Kubernetes diagnostic CLI and operator scanning clusters for misconfigurations, CrashLoopBackOffs, and network issues and explaining root causes in plain English using local or cloud LLMs.

- **[NVIDIA NeMo Guardrails (`NVIDIA/NeMo-Guardrails`)](https://github.com/NVIDIA/NeMo-Guardrails)** [![GitHub_Stars](https://img.shields.io/github/stars/NVIDIA/NeMo-Guardrails?style=social&color=white)](https://github.com/NVIDIA/NeMo-Guardrails/stargazers)  
  Open-source programmable guardrail toolkit preventing prompt injection, blocking destructive shell/kubectl commands, and enforcing topical boundaries for enterprise AIOps chatbots.

- **[OpenLLMetry (`traceloop/openllmetry`)](https://github.com/traceloop/openllmetry)** [![GitHub_Stars](https://img.shields.io/github/stars/traceloop/openllmetry?style=social&color=white)](https://github.com/traceloop/openllmetry/stargazers)  
  Open-source set of OpenTelemetry extensions instrumenting LLM calls, vector database queries (`Qdrant`, `Milvus`, `pgvector`), and agent frameworks (`LangGraph`, `CrewAI`) into standard Grafana/Jaeger/SigNoz backends.

- **[Helicone (`Helicone/helicone`)](https://github.com/Helicone/helicone)** [![GitHub_Stars](https://img.shields.io/github/stars/Helicone/helicone?style=social&color=white)](https://github.com/Helicone/helicone/stargazers)  
  Open-source LLM observability proxy built on ClickHouse offering one-line integration for request logging, cost tracking, rate limiting, and semantic caching.

- **[HolmesGPT (`robusta-dev/holmesgpt`)](https://github.com/robusta-dev/holmesgpt)** [![GitHub_Stars](https://img.shields.io/github/stars/robusta-dev/holmesgpt?style=social&color=white)](https://github.com/robusta-dev/holmesgpt/stargazers)  
  CNCF sandbox open-source AI agent built specifically for SREs and on-call troubleshooting—automatically investigating Prometheus/Alertmanager alerts by querying live Kubernetes pods, logs, and runbooks.

- **[LLM Guard (`protectai/llm-guard`)](https://github.com/protectai/llm-guard)** [![GitHub_Stars](https://img.shields.io/github/stars/protectai/llm-guard?style=social&color=white)](https://github.com/protectai/llm-guard/stargazers)  
  Open-source security toolkit for LLMs providing PII redaction, secret scanning, prompt-injection detection, and output sanitization before prompts leave internal networks.

---

## 🤝 How to Contribute

1. Fork this repository.
2. Add or update an entry with factual descriptions and official links.
3. Submit a Pull Request!

---

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Generative-AI-For-IT-Operations&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Generative-AI-For-IT-Operations&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Generative AI for IT Operations**! 🙌 If you find this curated list helpful for your AIOps, SRE, or LLMOps workflows, please consider:
- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing new tools
- 📢 **Sharing** it with your engineering & DevOps community
- ☕ **[Buy Me a Coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)**

---

## ⚠️ Disclaimer

This repository is a community-curated directory for informational purposes. Pricing, free-tier limits, and company valuations/revenues are subject to change—always verify current terms on each vendor's official website.
