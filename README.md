# Awesome AI Architect [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> Designing and operating AI systems as a solution architecture discipline.

<p align="center">
  <a href="https://github.com/Alexey-Popov/awesome-ai-architect">
    <img src="img/awesome-ai-architect-kb.png" width="749" alt="Awesome AI Architect">
  </a>
</p>

## Contents

- [Core Topics](#core-topics)
- [System Design for AI Architects](#system-design-for-ai-architects)
- [AI for Software Engineering Skills](#ai-for-software-engineering-skills)
- [Learning Resources](#learning-resources)
- [Career Development](#career-development)
- [Interview Preparation](#interview-preparation)
- [Solution Architecture](#solution-architecture)

## Core Topics

- [AI Architecture Patterns](https://github.com/Alexey-Popov/awesome-ai-architect/blob/main/ai-architecture-topics/ai-architecture-patterns.md) - RAG, agents, pipelines, and orchestration.
- [Vector Stores & Embeddings](https://github.com/Alexey-Popov/awesome-ai-architect/blob/main/ai-architecture-topics/vector-stores-and-embeddings.md) - Storage, retrieval, and similarity search.
- [Databases for AI](https://github.com/Alexey-Popov/awesome-ai-architect/blob/main/ai-architecture-topics/databases-for-ai.md) - Relational tables, vector indexes, feature stores, and metadata catalogs.
- [Serving & Scaling](https://github.com/Alexey-Popov/awesome-ai-architect/blob/main/ai-architecture-topics/serving-and-scaling.md) - Inference servers, GPUs, and autoscaling.
- [Inference Infrastructure](https://github.com/Alexey-Popov/awesome-ai-architect/blob/main/ai-architecture-topics/inference-infrastructure.md) - GPUs, TPUs, quantization, and cost-performance metrics.
- [Evaluation & Observability](https://github.com/Alexey-Popov/awesome-ai-architect/blob/main/ai-architecture-topics/evaluation-and-observability.md) - Testing, monitoring, and cost tracking.
- [Guardrails](https://github.com/Alexey-Popov/awesome-ai-architect/blob/main/ai-architecture-topics/guardrails.md) - NeMo Guardrails, Rebuff, and custom policy engines.
- [Observability](https://github.com/Alexey-Popov/awesome-ai-architect/blob/main/ai-architecture-topics/observability.md) - Prometheus, OpenTelemetry, drift detection, and alerting practices.
- [Safety & Security](https://github.com/Alexey-Popov/awesome-ai-architect/blob/main/ai-architecture-topics/safety-and-security.md) - OWASP LLM Top 10, guardrails, and best practices.
- [Red Teaming](https://github.com/Alexey-Popov/awesome-ai-architect/blob/main/ai-architecture-topics/red-teaming.md) - Scenario generation, attack simulations, and reporting workflows.
- [Security & Compliance](https://github.com/Alexey-Popov/awesome-ai-architect/blob/main/ai-architecture-topics/security-compliance.md) - Regulatory requirements, encryption, and model provenance tracking.
- [Orchestration Frameworks](https://github.com/Alexey-Popov/awesome-ai-architect/blob/main/ai-architecture-topics/orchestration-frameworks.md) - LangChain, LangGraph, and workflow tools.
- [Code Execution Sandboxes](https://e2b.dev/) - E2B micro-VMs for isolated tool execution and security.
- [Parallel Agent Swarm Sandboxes (ChronoVM)](https://chronovm.com/) - Bare-metal AMD Zen 5 Linux KVM microVMs with ~12.5 ms public TTI, 11.45 ms live CoW forks, 3-way Merkle merges, elastic 1–32 vCPU scaling, and hosted MCP.
- [Advanced RAG](https://github.com/Alexey-Popov/awesome-ai-architect/blob/main/ai-architecture-topics/advanced-rag.md) - Multi-hop retrieval, rerankers, and feedback loops.
- [Cloud for AI](https://github.com/Alexey-Popov/awesome-ai-architect/blob/main/ai-architecture-topics/cloud-for-ai.md) - AWS, Azure, and GCP services and best practices.
- [Multi-Cloud](https://github.com/Alexey-Popov/awesome-ai-architect/blob/main/ai-architecture-topics/multi-cloud.md) - Portability, data residency, failover, and cost arbitrage.
- [Model Routing](https://github.com/Alexey-Popov/awesome-ai-architect/blob/main/ai-architecture-topics/model-routing.md) - Dynamically choose the best model for a task.
- [Multi-LLM Strategies](https://github.com/Alexey-Popov/awesome-ai-architect/blob/main/ai-architecture-topics/multi-llm.md) - Voting, specialists, and cost-aware selection.
- [Data Scraping](https://github.com/Alexey-Popov/awesome-ai-architect/blob/main/ai-architecture-topics/data-scraping.md) - Robots.txt rules, throttling, and content licensing.
- [Data Lakes & Marts](https://github.com/Alexey-Popov/awesome-ai-architect/blob/main/ai-architecture-topics/data-lakes-and-marts.md) - Lakehouse concepts, ETL/ELT pipelines, and governance.
- [AI Workflow Automation](https://github.com/Alexey-Popov/awesome-ai-architect/blob/main/ai-architecture-topics/ai-workflow-automation.md) - DAG schedulers and model CI/CD.
- [Genetic Memory](https://github.com/Alexey-Popov/awesome-ai-architect/blob/main/ai-architecture-topics/genetic-memory.md) - Vector memory, knowledge graphs, and retention.
- [On-Device vs VM](https://github.com/Alexey-Popov/awesome-ai-architect/blob/main/ai-architecture-topics/on-device-vs-vm.md) - Latency, privacy, and hardware trade-offs.

## System Design for AI Architects

- [Distributed Systems Foundations](https://github.com/Alexey-Popov/awesome-ai-architect/blob/main/system-design/distributed-systems-foundations.md) - CAP/PACELC, partial failure, and consistency baselines for AI platforms.
- [Idempotency, Retries & Delivery Semantics](https://github.com/Alexey-Popov/awesome-ai-architect/blob/main/system-design/idempotency-retries-delivery.md) - Safe LLM and tool retries without duplicate side effects.
- [Reliability & Failure Design](https://github.com/Alexey-Popov/awesome-ai-architect/blob/main/system-design/reliability-and-failure-design.md) - Timeouts, breakers, bulkheads, and model/cache/human fallbacks.
- [Caching Layers for AI](https://github.com/Alexey-Popov/awesome-ai-architect/blob/main/system-design/caching-for-ai.md) - CDN, response, embedding, retrieval, and model cache layers.
- [Rate Limiting & Throughput](https://github.com/Alexey-Popov/awesome-ai-architect/blob/main/system-design/rate-limiting-and-throughput.md) - Token/QPS quotas, fairness, and backpressure for LLM APIs.
- [AI Request Path & Gateways](https://github.com/Alexey-Popov/awesome-ai-architect/blob/main/system-design/ai-request-path-and-gateways.md) - Client to edge to gateway to guardrails to router to model.
- [Sync, Async & Streaming APIs](https://github.com/Alexey-Popov/awesome-ai-architect/blob/main/system-design/sync-async-streaming-apis.md) - SSE/WebSocket streaming, 202 jobs, and webhooks for long AI work.
- [Event-Driven AI Pipelines](https://github.com/Alexey-Popov/awesome-ai-architect/blob/main/system-design/event-driven-ai-pipelines.md) - Ingest, embed refresh, and eval streams with brokers and queues.
- [Background Jobs & Durable Workflows](https://github.com/Alexey-Popov/awesome-ai-architect/blob/main/system-design/background-jobs-and-durable-workflows.md) - Agents, batch, and reindex beyond HTTP with durable orchestration.
- [Multi-Tenancy for AI Platforms](https://github.com/Alexey-Popov/awesome-ai-architect/blob/main/system-design/multi-tenancy-for-ai.md) - Isolation of indexes, prompts, caches, and models.
- [Multi-Region & High Availability](https://github.com/Alexey-Popov/awesome-ai-architect/blob/main/system-design/multi-region-and-ha.md) - GPU scarcity, residency, and failover for global AI.
- [AuthN & AuthZ for AI](https://github.com/Alexey-Popov/awesome-ai-architect/blob/main/system-design/authn-authz-for-ai.md) - OAuth/OIDC, agent identity, and fine-grained tool/data auth.
- [Data Movement & Lifecycle](https://github.com/Alexey-Popov/awesome-ai-architect/blob/main/system-design/data-movement-and-lifecycle.md) - Ingest, serve, evolve, and delete for AI data planes.
- [State & Service Boundaries](https://github.com/Alexey-Popov/awesome-ai-architect/blob/main/system-design/state-and-service-boundaries.md) - Session and agent state placement with modular boundaries.
- [Agent & Tool Gateways](https://github.com/Alexey-Popov/awesome-ai-architect/blob/main/system-design/agent-and-tool-gateways.md) - Gated tool access with discovery, policy, quotas, and audit.
- [Prompt Caching vs Semantic Caching](https://github.com/Alexey-Popov/awesome-ai-architect/blob/main/system-design/prompt-and-semantic-caching.md) - Prefix reuse vs similarity hits with tenancy-safe keys.
- [KV Cache & Memory Cost](https://github.com/Alexey-Popov/awesome-ai-architect/blob/main/system-design/kv-cache-and-memory-cost.md) - KV cache as a concurrency and context capacity constraint.
- [LLM Efficiency Techniques](https://github.com/Alexey-Popov/awesome-ai-architect/blob/main/system-design/llm-efficiency-techniques.md) - Quantization, distillation, batching, caching, routing, speculative decoding.
- [Speculative Decoding & Serving Engines](https://github.com/Alexey-Popov/awesome-ai-architect/blob/main/system-design/speculative-decoding-and-serving-engines.md) - Draft/verify pattern and serving engine choice.
- [Context Engineering as Architecture](https://github.com/Alexey-Popov/awesome-ai-architect/blob/main/system-design/context-engineering-as-architecture.md) - Context window as a budgeted, governed resource.
- [Agent Memory Architecture](https://github.com/Alexey-Popov/awesome-ai-architect/blob/main/system-design/agent-memory-architecture.md) - Short, long, episodic, and semantic memory with forget policies.
- [Agent Loop & Harness](https://github.com/Alexey-Popov/awesome-ai-architect/blob/main/system-design/agent-loop-and-harness.md) - Planner/executor runtime, budgets, and human-in-the-loop checkpoints.
- [Multi-Agent & Agent Protocols](https://github.com/Alexey-Popov/awesome-ai-architect/blob/main/system-design/multi-agent-and-agent-protocols.md) - Orchestrator vs peer topologies and protocol roles.
- [Skills vs MCP vs RAG Capability Layers](https://github.com/Alexey-Popov/awesome-ai-architect/blob/main/system-design/skills-mcp-rag-capability-layers.md) - Decision matrix for extending models.
- [Model Customization Decision](https://github.com/Alexey-Popov/awesome-ai-architect/blob/main/system-design/model-customization-decision.md) - Prompt, RAG, fine-tune, and LoRA decision tree.
- [Eval Recipes & LLM-as-Judge](https://github.com/Alexey-Popov/awesome-ai-architect/blob/main/system-design/eval-recipes-and-llm-judge.md) - Offline and online eval pipelines as architecture components.
- [AI Cost & Token Economics](https://github.com/Alexey-Popov/awesome-ai-architect/blob/main/system-design/ai-cost-and-token-economics.md) - Unit economics, routing, showback, and chargeback.
- [Realtime & Multimodal AI Architecture](https://github.com/Alexey-Popov/awesome-ai-architect/blob/main/system-design/realtime-and-multimodal-ai-architecture.md) - Voice, streaming transports, and multimodal ingest.

## AI for Software Engineering Skills

- [MySpec](https://myspec.dev) - Spec-driven development platform compiling guided developer discovery interviews into deterministic 4-file specification bundles (`constitution.md`, `requirements.md`, `solution.md`, `tasks.md`) with MCP server integration.
- [AI Coding Foundations & Trust](https://github.com/Alexey-Popov/awesome-ai-architect/blob/main/ai-for-software-engineering-skills/ai-coding-foundations.md) - AI coding interaction modes, human accountability, and safe adoption.
- [Context, Model & Prompt](https://github.com/Alexey-Popov/awesome-ai-architect/blob/main/ai-for-software-engineering-skills/context-model-prompt.md) - Curate context, route tasks to suitable models, and request verifiable output.
- [Specification-Driven Development](https://github.com/Alexey-Popov/awesome-ai-architect/blob/main/ai-for-software-engineering-skills/specification-driven-development.md) - Durable specs, API contracts, task decomposition, and validation.
- [Secure Model Selection, Privacy & AI Skills](https://github.com/Alexey-Popov/awesome-ai-architect/blob/main/ai-for-software-engineering-skills/secure-model-selection-and-skills.md) - Private evaluations, data controls, least privilege, and reusable workflows.
- [Multi-Agent Coding Workflows](https://github.com/Alexey-Popov/awesome-ai-architect/blob/main/ai-for-software-engineering-skills/multi-agent-coding-workflows.md) - Specialized roles, artifact handoffs, and human phase gates.
- [Model Context Protocol (MCP)](https://github.com/Alexey-Popov/awesome-ai-architect/blob/main/ai-for-software-engineering-skills/model-context-protocol.md) - Safe, standard connectivity from AI clients to engineering tools.
- [AI PR Review Automation & Hooks](https://github.com/Alexey-Popov/awesome-ai-architect/blob/main/ai-for-software-engineering-skills/ai-pr-review-automation.md) - First-pass review, workflow triggers, and quality automation.
- [Agentic Systems Architecture & Frameworks](https://github.com/Alexey-Popov/awesome-ai-architect/blob/main/ai-for-software-engineering-skills/agentic-systems-architecture.md) - Governed agent platforms, BMAD Method, and Superpowers.
- [Working with Legacy Codebases](https://github.com/Alexey-Popov/awesome-ai-architect/blob/main/ai-for-software-engineering-skills/legacy-codebase.md) - Map a safe change surface, preserve verified memory, and make small changes with evidence.

## Learning Resources

- [Courses](https://github.com/Alexey-Popov/awesome-ai-architect/blob/main/courses.md) - AI engineering and solution architecture courses.
- [Certifications](https://github.com/Alexey-Popov/awesome-ai-architect/blob/main/certifications.md) - AI engineering, solution architecture and cloud certifications.

## Career Development

- [Career Guide](https://github.com/Alexey-Popov/awesome-ai-architect/blob/main/career.md) - Role snapshots, portfolio tips, and profile building.

## Interview Preparation

- [Interview Prep](https://github.com/Alexey-Popov/awesome-ai-architect/blob/main/interview-prep.md) - GenAI system design, practice questions, and frameworks.

## Solution Architecture

- [Solution Architecture Fundamentals](https://github.com/Alexey-Popov/awesome-ai-architect/blob/main/solution-architecture/solution-architecture-fundamentals.md) - Core architecture principles, patterns, and practices.
- [Architectural Patterns & Styles](https://github.com/Alexey-Popov/awesome-ai-architect/blob/main/solution-architecture/architectural-patterns-styles.md) - Design patterns and architectural styles for robust solutions.
- [Architecture Decision Records](https://github.com/Alexey-Popov/awesome-ai-architect/blob/main/solution-architecture/architecture-decision-records.md) - Documenting architectural decisions and rationale.
- [Clean Architecture](https://github.com/Alexey-Popov/awesome-ai-architect/blob/main/solution-architecture/clean-architecture.md) - Organizing code with dependency inversion and separation of concerns.
- [Business Architecture](https://github.com/Alexey-Popov/awesome-ai-architect/blob/main/solution-architecture/business-architecture.md) - Bridge business strategy and technology implementation.
- [Technical Architecture](https://github.com/Alexey-Popov/awesome-ai-architect/blob/main/solution-architecture/technical-architecture.md) - Design robust, scalable, and maintainable technical solutions.
- [Requirements Analysis](https://github.com/Alexey-Popov/awesome-ai-architect/blob/main/solution-architecture/requirements-analysis.md) - Master requirements analysis and architecturally significant requirements.
- [Quality Attributes](https://github.com/Alexey-Popov/awesome-ai-architect/blob/main/solution-architecture/quality-attributes.md) - Master quality attributes and their impact on architecture design.
- [Architecture Modeling](https://github.com/Alexey-Popov/awesome-ai-architect/blob/main/solution-architecture/architecture-modeling.md) - Master architecture modeling techniques and notations.
- [Architecture Governance](https://github.com/Alexey-Popov/awesome-ai-architect/blob/main/solution-architecture/architecture-governance.md) - Establish effective governance frameworks for architectural consistency.
- [Architecture Assessment & Maturity](https://github.com/Alexey-Popov/awesome-ai-architect/blob/main/solution-architecture/architecture-assessment-maturity.md) - Evaluate and improve architectural capabilities.
- [Architecture Tools & Practices](https://github.com/Alexey-Popov/awesome-ai-architect/blob/main/solution-architecture/architecture-tools-practices.md) - Master tools, techniques, and practices for effective architecture.
- [Cloud Infrastructure](https://github.com/Alexey-Popov/awesome-ai-architect/blob/main/solution-architecture/cloud-infrastructure.md) - Master cloud infrastructure design and deployment.
- [Estimation Techniques](https://github.com/Alexey-Popov/awesome-ai-architect/blob/main/solution-architecture/estimation-techniques.md) - Master estimation techniques for accurate project planning.
- [Presales Architecture](https://github.com/Alexey-Popov/awesome-ai-architect/blob/main/solution-architecture/presales-architecture.md) - Master presales architecture practices for winning proposals.

## Contributing

Contributions welcome. Please read the [contribution guidelines](contributing.md) first.

## Footnotes

- Topic pages follow a consistent guide format: TL;DR, Quickstart, Key Concepts, pitfalls, and next steps.
- External links are attributed on each topic page with a short note on why they are useful.
