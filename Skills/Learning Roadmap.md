---
tags:
  - skills
  - roadmap
created: Mon, 02-Nov-2026, 11:14 pm
modified: Mon, 02-Nov-2026, 11:14 pm
---
# Learning Roadmap

> [!note]
> Career path: master Power Platform in CUP&A → build pro-code capability through real work → pivot toward AI engineering.

---

## Direction

**Now:** become a strong low-code builder in CUP&A, delivering useful, secure, maintainable Power Platform solutions.
**Next:** use those solutions to learn APIs, software practices, and custom code; keep low-code for the interface and workflow, and move complex logic into tested services when appropriate.
**Later:** apply that foundation to production AI applications.
**Principle:** prioritize current-role impact; pair each platform skill with one transferable engineering skill; show progress through shipped work, certifications, and measured outcomes.

## Progress Tracking

- **Foundation:** understand concepts and vocabulary.
- **Applied:** build independently.
- **Production:** deploy, secure, operate, and improve reliably.
- **Architecture:** set standards, make trade-offs, and guide others.
Track each capability's target/current level and evidence. Use certifications to structure learning, and take each after relevant hands-on practice.

## Roadmap

### 1. Current role — Power Platform mastery

**Priority:** while working in CUP&A. Master the tools and practices used in the role.
- **Power Automate:** cloud flows, triggers, approvals, expressions, connectors, branching, child flows, retries, and failure handling.
- **Power Apps:** Canvas/model-driven apps, Power Fx, forms, validation, permissions, and usable interfaces.
- **Dataverse, SharePoint, Microsoft 365:** tables/lists, relationships, access controls, connectors, and choosing the right store for the solution.
- **ALM and operations:** solutions, environments, connection references, environment variables, deployment between dev/test/prod, monitoring, ownership, runbooks, and recovery.
- **Governance:** security roles, least privilege, DLP, data handling, and lifecycle management.
- **Power BI:** build reports only where CUP&A work calls for them; keep this as a supporting platform skill, not a separate data-engineering track.
**Target outcome:** independently deliver and support an end-to-end app/flow, follow organizational governance, and document adoption, time, quality, or reliability impact.

### 2. Bridge — low-code to pro-code

Start with real Power Platform projects; expand only when custom code solves a clear need.
- **Integration:** REST/HTTP, JSON, OAuth, webhooks, custom connectors, and API contracts.
- **Developer workflow:** Git/GitHub, branching, tests, logging, error handling, secrets, and CI/CD.
- **Code:** TypeScript/React for Power Apps Component Framework (PCF); Python for APIs and future AI services; C# for Dataverse plug-ins only if the role requires it.
- **Services:** Azure Functions, AWS Lambda, or equivalent for complex logic; secure identity, configuration, and persistence.
- **Build:** extend an app with a custom connector or PCF control, then move one complex rule into a versioned, tested API. Keep Power Platform as the app/workflow layer where it remains the best fit.
**Target outcome:** explain when to use low-code versus code and ship a tested, maintainable extension to a Power Platform solution.

### 3. Later pivot — AI engineering

Build on the software and integration foundation; pursue this as opportunities and readiness grow.
- **AI application basics:** LLM APIs, structured outputs, prompt versioning, and failure handling.
- **Frameworks:** LangChain for model, prompt, tool, and retrieval integrations; LangGraph for stateful, multi-step workflows and agents. Learn them after direct API fundamentals; use them when the added abstraction or control is worthwhile.
- **MCP:** build or use clients/servers that expose approved tools and resources to AI applications; apply authentication, authorization, and least-privilege controls.
- **RAG:** approved sources, ingestion, cleaning, chunking, embeddings, vector search, citations, and retrieval evaluation.
- **Agents:** tools, permissions, guardrails, human review, and controlled execution.
- **Production:** tests/evaluation, deployment, monitoring, latency, cost, quality, and security. Learn cloud patterns across Azure and AWS; for AWS, focus on IAM, S3, Lambda, API Gateway, CloudWatch, and Bedrock as relevant.
- **Integration:** expose AI services through APIs/custom connectors; use Power Apps or Power Automate as a front end/orchestrator when useful. Use only approved business data.
**Target outcome:** ship an evaluated, secure AI feature or service connected to a real application—not just a demo.

## Certification Plan

Prioritize Power Platform credentials while they support the CUP&A role; move into developer and AI credentials as the work shifts. Verify current exam names, codes, prices, and prerequisites before booking.

### Low-code — Power Platform & Copilot Studio

1. **PL-900 — Power Platform Fundamentals** (about \$50): establish platform-wide foundations.
2. **AB-410 — Intelligent Applications Builder Associate** (about \$83): build AI-powered Power Platform apps, flows, and data experiences with low-code tools.
3. **AB-620 — Designing and Building Integrated AI Solutions in Copilot Studio** (about \$83; earns AI Agent Builder Associate): build enterprise agents in Copilot Studio; Foundry, MCP/A2A, and API integrations — a low-code-to-pro-code bridge.

### Pro-code — development & AI architecture

1. **AB-400 — Power Platform Developer Associate** (about \$83): take after building a custom connector, PCF control, or comparable pro-code extension.
2. **AI-901 — Azure AI Fundamentals** (about \$50): foundation for the AI engineering path.
3. **AI-103 — Developing AI Apps and Agents on Azure** (about \$83): continue from the AI-901 foundation into AI app and agent development.
4. **AB-100 — Agentic AI Business Solutions Architect** (about \$83; requires any active Microsoft associate certification): later architecture depth. Exam outline updated Oct 14, 2026 — re-read the study guide before booking.
5. **AI-500 — Designing and Implementing Multi-Agent AI Solutions** (about \$83; requires only the AI-103 certification): generally available since Oct 2026; later multi-agent depth.
**Optional Claude path (partner-gated):** Developer – Foundations (\$125), Architect – Foundations (\$125), then Architect – Professional (\$175). Prepare through Partner Academy; book after Partner access and relevant project experience in orchestration, MCP/tool design, and context management. Verify current eligibility and prices.

## Learning Sequence

- **First — apply at work:** map a CUP&A process, baseline the current outcome, and build a governed Power Automate flow or Power App. Study the relevant platform fundamentals and PL-900.
- **Then — production mastery:** add Dataverse/SharePoint integration, roles, error handling, ALM, monitoring, and support documentation. Complete relevant app/agent certifications and measure the result.
- **Alongside — engineering bridge:** practise Git, REST/JSON/OAuth, testing, and TypeScript or Python in small extensions to real solutions; prepare for AB-400 with a working pro-code project.
- **Later — AI pivot:** build an API-backed AI feature, then a RAG or agent application with LangChain/LangGraph and MCP where useful; deploy on Azure or AWS with evaluation, guardrails, and monitoring. Pursue AI certifications alongside these projects.

## Portfolio Standard

Prioritise **4–6 substantial projects** that show progression from low-code to pro-code to AI. For each, document the user/problem, before-and-after process, architecture, permissions/data handling, testing and recovery, deployment/support, and measured impact. Use synthetic or redacted examples publicly and follow CUP&A policies.
Suggested sequence:
1. Power Automate workflow with approvals, retries, and support notes.
2. Power Apps solution using Dataverse or SharePoint, with role-based access and ALM.
3. Power Platform app extended by a custom connector or PCF control.
4. Python API on Azure Functions or AWS Lambda, connected to a Power Platform front end.
5. RAG assistant or agent using LangChain/LangGraph and an MCP client/server where appropriate, exposed through an API/custom connector, with evaluation and guardrails.
Impact statement: “For **\[person/team\]**, **\[problem\]** was improved by **\[solution\]**, changing **\[time/quality/reliability/adoption metric\]** from **\[before\]** to **\[after\]**.”

## Readiness Gates

- **Power Platform mastery:** independently deliver and support governed apps/flows; understand environments, security, ALM, monitoring, and measurable outcomes; complete the relevant platform certifications.
- **Pro-code bridge:** ship a custom connector, PCF component, or API with version control, tests, secure configuration, and deployment; be ready for AB-400-level work.
- **AI engineering pivot:** build and evaluate a secure RAG/agent feature; integrate it with an application and MCP tools where useful; deploy on Azure or AWS; monitor quality, latency, and cost; explain its controls and trade-offs.
Reassess after major CUP&A projects. Let current work create the evidence and opportunities for the next stage; do not rush past low-code mastery to chase AI tooling prematurely.
