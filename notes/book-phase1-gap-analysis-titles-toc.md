# Phase 1: Market Gap Analysis, Titles and Table of Contents

**Book title:** Think About Security of Thinking Machines
**Author:** Mohana Krushna Santhi, Cybersecurity Professional (CEH, ECSA, CCSK, CISM)
**Audience:** Cybersecurity professionals moving into AI security: CISOs, security engineers, AppSec, **pentesters / red teamers, auditors, risk and GRC professionals**
**Promise:** One easy-English reference. For every AI component and every security layer, it tells you which framework controls apply, what each control requires, how to configure it securely, how to test it and what evidence proves it.
**Status:** Phase 1, revision 2, for approval. No chapters written yet.
**Facts checked:** 6 December 2026

---

## 1. Market Gap Analysis

### 1.1 What the standards look like right now (December 2026)

| Standard / resource | Current state | How mature it is |
|---|---|---|
| **OWASP Top 10 for LLM Applications** | 2025 edition: LLM01 Prompt Injection, LLM02 Sensitive Information Disclosure, LLM03 Supply Chain, LLM04 Data and Model Poisoning, LLM05 Improper Output Handling, LLM06 Excessive Agency, LLM07 System Prompt Leakage, LLM08 Vector and Embedding Weaknesses, LLM09 Misinformation, LLM10 Unbounded Consumption | Stable and widely used. One secondary source hints at a 2026 renumbering. **Check genai.owasp.org before the manuscript is locked.** |
| **OWASP Top 10 for Agentic Applications 2026** (OWASP GenAI Security Project) | Published 9 Dec 2025. Entries ASI01–ASI10, led by ASI01 Agent Goal Hijack. Introduces the idea of "least agency" | New (one year old), peer reviewed. Expect revisions. |
| **OWASP MCP Top 10** | MCP01:2025–MCP10:2025, a "living document" hosted on GitHub | **Beta / early.** Third-party guides call it v0.1 and phase 3 of 5. Cite with care. |
| **OWASP MCP Security Cheat Sheet** | Defines tool poisoning, rug pulls and the confused deputy for MCP | Practical, community maintained |
| **MITRE ATLAS** | 16 tactics. Now ships roughly monthly. Agentic techniques added from late 2025 (for example AML.T0104 "Publish Poisoned AI Agent Tool"). Later 2026 releases add many techniques tagged as agentic | Mature, but counts change monthly. **The book will quote no technique counts**, only stable IDs, checked again at copy-edit. |
| **NIST AI RMF 1.0** (AI 100-1) + **Generative AI Profile** (AI 600-1, July 2024) | Govern / Map / Measure / Manage. AI 600-1 lists 12 GenAI risk categories | Stable. No formal AI RMF 2.0 yet. |
| **NIST Cyber AI Profile** (IR 8596) | Preliminary draft (Dec 2025), built on Secure / Defend / Thwart. NIST says the agentic content needs more work | **Draft.** Also NIST CAISI's AI Agent Standards Initiative (launched Feb 2026): voluntary, outputs still pending |
| **ISO/IEC 42001:2023** | Certifiable AI management system (AIMS). Annex A controls, Statement of Applicability. Companion standards ISO/IEC 42005:2025 (AI impact assessment) and ISO/IEC 42006:2025 (requirements for certification bodies) | Stable and certifiable. Clause-level wording will be checked against the licensed text. |
| **EU AI Act** | In force since 1 Aug 2024. Prohibitions and AI literacy since 2 Feb 2025. GPAI obligations since 2 Aug 2025. Article 50 transparency since 2 Aug 2026. The **Digital Omnibus** (in force July 2026) moved stand-alone Annex III high-risk duties to **2 Dec 2027** and Annex I product-embedded high-risk duties to **2 Aug 2028** | Law, but the dates have already moved once. The book gets a dated "timeline as of" box. |
| **Model Context Protocol spec** | Latest stable revision **2026-07-28** (before it, 2025-11-25). Hosts, clients and servers over JSON-RPC. Transports: stdio (local) and Streamable HTTP (remote). 2026-07-28 removes protocol-level sessions (`Mcp-Session-Id`) from Streamable HTTP. Authorization is optional, and where used it is OAuth 2.1-based: Protected Resource Metadata (RFC 9728) and resource indicators (RFC 8707) are required, tokens must be issued for that specific server, and token passthrough is forbidden | Fast moving (several revisions a year). The book is written to the 2026-07-28 revision and shows readers how to check for a newer one. |

### 1.2 What existing books cover

| Title (author, publisher, year) | Strengths | Gaps for our reader |
|---|---|---|
| *The Developer's Playbook for Large Language Model Security* (Steve Wilson, O'Reilly, 2024) | Written by the OWASP LLM Top 10 lead. Clear on LLM threats | Written for developers. Before agents and MCP. Light on GRC |
| *Not with a Bug, But with a Sticker* (Ram Shankar Siva Kumar & Hyrum Anderson, Wiley, 2023) | Great storytelling on adversarial ML | Strategy and narrative, not a hands-on manual. Before LLM apps |
| *Adversarial AI Attacks, Mitigations, and Defense Strategies* (John Sotiropoulos, Packt, 2024) | Broad and code-heavy | Python- and ML-heavy, so a steep climb for CISOs and GRC readers. Before MCP |
| *AI-Native LLM Security* (Malik, Huang & Dawson, Packt, Dec 2025) | Goes through the OWASP LLM risks one by one in depth | LLM-focused. Agents and MCP get little space. Little on governance |
| *Securing AI Agents* (Ken Huang & Chris Hughes, Springer, 2025) | Agent frameworks and threat models | Academic and expensive. Written before the agentic Top 10 and before MCP 2025-11 / 2026-07 auth |
| *Breaking the Model Context Protocol* (Srinivasan Sekar et al., Apress) | The only MCP-focused security book found: malicious servers, DNS rebinding, confused deputy | Offensive, narrow on MCP. No LLM, agent or governance coverage |
| Free resources: OWASP lists and cheat sheets, CSA research notes, MITRE ATLAS, NIST profiles | Authoritative and current | Scattered across sources. Each speaks its own language. No single story connects them |

### 1.3 The gap and where this book fits

1. **Nobody covers the whole stack.** Books cover either LLMs, agents or MCP. None takes a security professional from "what is an embedding" all the way to "how do I run zero trust IAM over a fleet of MCP servers".
2. **Governance and engineering sit in separate books.** Technical books skip ISO 42001 and the EU AI Act. GRC material skips how the attacks actually work. CISOs need both on the same page.
3. **The frameworks are never cross-walked.** Practitioners must map one threat across OWASP LLM, OWASP Agentic, OWASP MCP, ATLAS and NIST themselves. Every topic in this book does that mapping for them.
4. **The books are out of date.** Most were written before the Agentic Top 10 (Dec 2025), the MCP 2025-11-25 and 2026-07-28 authorization rules, and the EU AI Act Digital Omnibus dates.
5. **They talk past security people.** Most assume an ML or Python background. This book starts from what the reader already knows (IAM, AppSec, threat modelling, supply chain, audit) and shows how AI changes it.
6. **There is no single control reference.** A pentester, an auditor and a risk analyst all ask the same question: *"For this AI component, which controls apply, what do they require, how is it securely configured, and how do I check it?"* Today the answer is spread across 8–10 documents. (The CSA AI Controls Matrix is a strong catalogue, with 247 control objectives in 18 domains in v1.1, but it is organised by control domain, not by AI component, and it carries no test steps.) **This book's Control Reference Matrix fills that gap.**

**Positioning statement:** *The one easy-English reference that takes security professionals from "how does this AI system work" to "which controls apply to each component, how do I configure them, how do I test them, and what proves they work". Mapped to every major framework and current to the 2026 standards.*

**Editorial guardrails for every chapter:** no invented CVEs, libraries or clauses. Incidents are named only where publicly documented and cited. Evolving standards carry a maturity label ("Stable", "New", "Draft/Beta") and an "as of" date.

---

## 2. Title and Subtitle

**Title (fixed): Think About Security of Thinking Machines**
**Author:** Mohana Krushna Santhi, Cybersecurity Professional (CEH, ECSA, CCSK, CISM)

Subtitle options (the subtitle carries the search keywords on Amazon and Google Books):

1. *A Practical Guide to AI, Agentic, and MCP Security & Governance, with Framework Controls, Secure Configurations, and Test Checklists for Every AI Component*
2. *The Easy-English Control Reference for Pentesters, Auditors, and Risk Professionals Securing LLMs, AI Agents, and the Model Context Protocol*
3. *Securing LLMs, AI Agents, and MCP Layer by Layer, Mapped to OWASP, MITRE ATLAS, NIST AI RMF, ISO 42001, and the EU AI Act*

*Recommendation:* Subtitle 1. It names all three technologies and promises the control reference that sets the book apart.

---

## 3. Detailed Table of Contents

### The 4-Part Frame (every topic in every chapter)

```
┌──────────────────────────┐   ┌──────────────────────────┐
│ 1. SIMPLE BREAKDOWN      │──▶│ 2. REAL-WORLD            │
│    plain English +       │   │    IMPLEMENTATION        │
│    an everyday analogy   │   │    how it's built today  │
└──────────────────────────┘   └────────────┬─────────────┘
                                            ▼
┌──────────────────────────┐   ┌──────────────────────────┐
│ 4. DEFENSIVE PLAYBOOK &  │◀──│ 3. THREAT LANDSCAPE      │
│    GOVERNANCE            │   │    mapped to OWASP /     │
│    controls, owners,     │   │    MITRE ATLAS / NIST    │
│    evidence, metrics     │   │                          │
└──────────────────────────┘   └──────────────────────────┘
```

**Every chapter in Parts 1–4 contains** the Component Control Card(s) for the components it covers (described below). **Every chapter ends with** a *Key Takeaways & Cheat Sheet* box (5–7 takeaways, a one-page control checklist, a framework mapping row) and includes at least one ASCII diagram and one table.

### The Control Reference System (the book's signature feature)

The control reference works at three levels, so readers can find answers fast.

**Level 1: the AI Security Layer Map** (one picture, used in every chapter as a "you are here" marker)

```
            THINK ABOUT SECURITY OF THINKING MACHINES: LAYER MAP
 ┌───────────────────────────────────────────────────────────────────┐
 │ L8  GOVERNANCE & COMPLIANCE   policy, inventory, risk, audit, law │
 ├───────────────────────────────────────────────────────────────────┤
 │ L7  MONITORING & RESPONSE     logs, tracing, detection, IR        │
 ├───────────────────────────────────────────────────────────────────┤
 │ L6  IDENTITY & ACCESS         users, agents, tokens, NHI, OAuth   │
 ├───────────────────────────────────────────────────────────────────┤
 │ L5  AGENT & TOOL LAYER        agents, memory, tools, MCP          │
 ├───────────────────────────────────────────────────────────────────┤
 │ L4  APPLICATION & PROMPT      prompts, guardrails, output handling│
 ├───────────────────────────────────────────────────────────────────┤
 │ L3  MODEL LAYER               base / fine-tuned model, serving    │
 ├───────────────────────────────────────────────────────────────────┤
 │ L2  DATA LAYER                training data, RAG, vector DB       │
 ├───────────────────────────────────────────────────────────────────┤
 │ L1  INFRASTRUCTURE & SUPPLY   cloud, GPU, network, model hubs     │
 └───────────────────────────────────────────────────────────────────┘
```

**Level 2: a Component Control Card in every chapter** (one card per AI component, same layout throughout)

| Field | What the reader gets |
|---|---|
| Component & layer | e.g. "Vector database, L2 Data" |
| Picture | small diagram of the component and its trust boundaries |
| Top threats | in plain English, with OWASP LLM / Agentic / MCP IDs and MITRE ATLAS technique IDs |
| Control requirement | what must be true, in one sentence ("Retrieval must respect the user's document permissions") |
| Framework mapping | NIST AI RMF (function/subcategory), NIST AI 600-1, ISO/IEC 42001 Annex A, ISO/IEC 27001:2022 Annex A, NIST SP 800-53 Rev. 5, CSA AI Controls Matrix domain, EU AI Act article where relevant (e.g. Art. 10 data governance, Art. 12 record-keeping, Art. 14 human oversight, Art. 15 accuracy, robustness and cybersecurity) |
| Secure configuration baseline | concrete settings, with "Must / Should / Nice-to-have" levels |
| **Pentester view** | test cases to run and what a "fail" looks like |
| **Auditor view** | evidence to request and audit questions to ask |
| **Risk view** | likelihood/impact drivers, risk-register wording, key risk indicators |

Sample row (illustrates the format; final mappings will be checked against each standard's text):

| Component | Control requirement | Secure configuration | Framework refs | Pentester test | Auditor evidence |
|---|---|---|---|---|---|
| MCP server (remote), L5/L6 | Accept only tokens issued for this server; never forward client tokens | Validate token audience; publish protected resource metadata; TLS only; check the Origin header | MCP spec 2026-07-28 Authorization; OWASP MCP Top 10; NIST AI RMF MANAGE; ISO 27001 A.8.5 secure authentication | Replay a token minted for another server; expect a rejection | Configuration export, token validation code review, auth logs |

**Level 3: the Master Control Reference (Part 6):** the full component × layer matrix in one place, plus role-based quick guides. It is designed to be photocopied, bookmarked and used in real assessments.

### Pictures and visuals policy
- Every chapter opens with a **one-page illustrated overview** (component picture + Layer Map marker).
- Every attack gets an **"attack path" diagram**, and every defence a **"where the control sits" diagram**.
- In the manuscript the diagrams are drawn in ASCII. Each one also carries a figure brief so an illustrator can produce the print-quality version.
- Icons mark content for each role: 🎯 Pentester · 📋 Auditor · ⚖️ Risk · 🛡️ Engineer · 👔 CISO.
- Easy-English rule: short sentences, every acronym explained on first use, a glossary term box in each chapter, no maths.

---

### Front Matter
- Copyright page: © notice, all rights reserved, ISBN(s), no-AI-training clause, trademark acknowledgements, disclaimer
- Foreword (placeholder)
- Preface: Why security professionals must own AI security now
- How to Use This Book: the 4-part frame, the Layer Map, Component Control Cards, maturity labels, and **reading paths for CISO, Engineer, AppSec, Pentester, Auditor and Risk/GRC**
- A Note on Fast-Moving Standards: version table "as of" the publication date

---

### PART 1 — AI/ML Foundations for Security Professionals

**Chapter 1: The AI Stack Through a Security Lens**
- 1.1 AI, ML, deep learning, generative AI and LLMs: the terms without the hype
- 1.2 The LLM application stack: model, prompt, context, tools, output
- 1.3 Where the trust boundaries are (and why "the prompt" is a trust boundary)
- 1.4 What stays the same: CIA, least privilege, defence in depth
- 1.5 What changes: probabilistic behaviour, natural-language attack surface, non-determinism
- 1.6 A first tour of the frameworks: OWASP, ATLAS, NIST AI RMF, ISO 42001, EU AI Act
- Diagram: the layered AI application stack with trust boundaries
- Table: traditional AppSec idea → its AI-era counterpart
- Key Takeaways & Cheat Sheet

**Chapter 2: Training vs. Inference: Two Lifecycles, Two Attack Surfaces**
- 2.1 Simple Breakdown: training as "going to school", inference as "taking the exam"
- 2.2 Real-World Implementation: pre-training, post-training/RLHF, hosting, APIs vs self-hosted
- 2.3 Threat Landscape: training-time attacks (poisoning) vs inference-time attacks (evasion, extraction, injection), mapped to ATLAS tactics and NIST AI 600-1 risks
- 2.4 Defensive Playbook & Governance: lifecycle controls, the ISO 42001 AI system lifecycle, model cards and documentation
- Diagram: the ML lifecycle with attack injection points
- Key Takeaways & Cheat Sheet

**Chapter 3: Embeddings and Vector Databases**
- 3.1 Simple Breakdown: embeddings as "GPS coordinates for meaning"
- 3.2 Real-World Implementation: chunking, embedding models, vector stores, similarity search, metadata filters
- 3.3 Threat Landscape: embedding inversion, cross-tenant leakage, poisoned vectors, access-control bypass (OWASP LLM08)
- 3.4 Defensive Playbook & Governance: per-tenant isolation, permission-aware retrieval, encryption, data classification and retention
- Diagram: text → embedding → vector store → nearest-neighbour lookup
- Key Takeaways & Cheat Sheet

**Chapter 4: Retrieval-Augmented Generation (RAG)**
- 4.1 Simple Breakdown: RAG as "an open-book exam"
- 4.2 Real-World Implementation: ingestion pipelines, retrievers, rerankers, prompt assembly, citations
- 4.3 Threat Landscape: indirect prompt injection via documents, knowledge-base poisoning, over-broad retrieval and data disclosure (LLM01, LLM02, LLM04, LLM08; ATLAS mapping)
- 4.4 Defensive Playbook & Governance: content provenance, ingestion scanning, document-level access control, output grounding checks, a RAG threat-model template
- Diagram: RAG data flow with five attack points
- Key Takeaways & Cheat Sheet

**Chapter 5: Fine-Tuning and Model Customisation**
- 5.1 Simple Breakdown: fine-tuning as "on-the-job training for a new hire"
- 5.2 Real-World Implementation: full fine-tuning, parameter-efficient methods (e.g. LoRA adapters), hosted fine-tuning APIs
- 5.3 Threat Landscape: backdoors, safety-alignment erosion, memorisation of sensitive data (LLM03, LLM04; ATLAS poisoning techniques)
- 5.4 Defensive Playbook & Governance: dataset vetting, evaluation gates, red-team before release, change management and sign-off
- Table: prompting vs RAG vs fine-tuning, with a security trade-off for each
- Key Takeaways & Cheat Sheet

**Chapter 6: The AI Supply Chain: Models, Datasets and Hugging Face**
- 6.1 Simple Breakdown: the model hub as "an app store with no review team"
- 6.2 Real-World Implementation: model hubs, serialisation formats (pickle vs safetensors), datasets, inference libraries, third-party APIs
- 6.3 Threat Landscape: malicious model files, typosquatted and look-alike repos, poisoned datasets, dependency risk (LLM03; ATLAS supply-chain compromise; NIST AI 600-1 value-chain risk)
- 6.4 Defensive Playbook & Governance: model allow-lists, scanning, signing and provenance, AI-BOM, vendor due diligence, ISO 42001 supplier controls
- Diagram: the AI supply chain from data source to production endpoint
- Key Takeaways & Cheat Sheet

---

### PART 2 — LLM Security and Governance

**Chapter 7: Prompt Injection: Direct and Indirect**
- 7.1 Simple Breakdown: prompt injection as "social engineering for machines"
- 7.2 Real-World Implementation: system prompts, user prompts, context windows, why instructions and data mix
- 7.3 Threat Landscape: direct injection and jailbreaks, indirect injection (web, email, documents, tool output), system prompt leakage (LLM01, LLM07; ATLAS LLM prompt injection techniques; NIST AI 600-1 information security)
- 7.4 Defensive Playbook & Governance: why there is no complete fix, layered mitigations (privilege separation, input/output filtering, spotlighting and delimiting, human approval), testing and red-team procedures
- Diagram: direct vs indirect injection paths
- Key Takeaways & Cheat Sheet

**Chapter 8: Data Poisoning and Model Integrity**
- 8.1 Simple Breakdown: poisoning as "contaminating the water supply"
- 8.2 Real-World Implementation: where training, fine-tuning and RAG data come from
- 8.3 Threat Landscape: targeted vs indiscriminate poisoning, backdoor triggers, split-view and web-scale poisoning (LLM04; ATLAS poisoning techniques)
- 8.4 Defensive Playbook & Governance: data lineage, integrity checks, anomaly detection, evaluation suites, incident response for a poisoned model
- Key Takeaways & Cheat Sheet

**Chapter 9: Model Inversion, Extraction and Privacy Attacks**
- 9.1 Simple Breakdown: model inversion as "reverse-engineering a recipe from tasting the cake"
- 9.2 Real-World Implementation: API exposure, logits/confidence outputs, rate limits
- 9.3 Threat Landscape: model inversion, membership inference, training-data extraction, model stealing (LLM02; ATLAS exfiltration and model-theft techniques; NIST AI 600-1 data privacy)
- 9.4 Defensive Playbook & Governance: output minimisation, rate limiting and query monitoring, differential privacy (explained without the maths), privacy impact assessments, GDPR overlap
- Key Takeaways & Cheat Sheet

**Chapter 10: Sensitive Information Disclosure and Output Handling**
- 10.1 Simple Breakdown: the LLM as "an over-helpful receptionist"
- 10.2 Real-World Implementation: PII in prompts, logs and conversation history; LLM output rendered in browsers, shells and SQL
- 10.3 Threat Landscape: data leakage, secrets in context, improper output handling leading to XSS/SSRF/command execution, misinformation (LLM02, LLM05, LLM09)
- 10.4 Defensive Playbook & Governance: DLP for AI, redaction, treat output as untrusted input, logging policy, acceptable-use policy for staff
- Table: output sink → classic vulnerability → control
- Key Takeaways & Cheat Sheet

**Chapter 11: Guardrails, Evaluation and AI Red Teaming**
- 11.1 Simple Breakdown: guardrails as "bumpers in a bowling lane", not walls
- 11.2 Real-World Implementation: input/output classifiers, policy engines, moderation APIs, open-source guardrail frameworks (named only after verification)
- 11.3 Threat Landscape: guardrail bypass, encoding and multilingual evasion, over-blocking and its business cost; unbounded consumption (LLM10)
- 11.4 Defensive Playbook & Governance: building an evaluation pipeline, red-team programme design, metrics (attack success rate, false refusal rate), release gates
- Diagram: guardrail placement in the request/response path
- Key Takeaways & Cheat Sheet

**Chapter 12: AI Governance Frameworks: NIST AI RMF, ISO/IEC 42001 and the EU AI Act**
- 12.1 Simple Breakdown: governance as "the building code for AI"
- 12.2 NIST AI RMF 1.0 and the Generative AI Profile (AI 600-1): Govern, Map, Measure, Manage in practice; status of the NIST Cyber AI Profile (draft)
- 12.3 ISO/IEC 42001: the AIMS, Annex A controls, Statement of Applicability, and the companion ISO/IEC 42005 (impact assessment) and 42006 (certification bodies); integrating with an existing ISO 27001 ISMS
- 12.4 The EU AI Act: risk tiers, roles (provider/deployer), GPAI duties, transparency, and the post-Omnibus timeline (dated table)
- 12.5 Threat Landscape → governance: how OWASP and ATLAS findings feed risk registers
- 12.6 Defensive Playbook & Governance: building an AI governance programme in 90 days, AI inventory, RACI, policy set, board reporting
- Table: NIST AI RMF ↔ ISO 42001 ↔ EU AI Act crosswalk (high level)
- Key Takeaways & Cheat Sheet

---

### PART 3 — Agentic AI Security

**Chapter 13: Anatomy of an AI Agent**
- 13.1 Simple Breakdown: an agent as "a new employee handed the master keys on day one"
- 13.2 Real-World Implementation: the plan → act → observe loop, tools/function calling, memory, orchestrators and agent frameworks
- 13.3 Threat Landscape: introducing the OWASP Top 10 for Agentic Applications 2026 (ASI01–ASI10), excessive agency (LLM06), ATLAS agentic techniques
- 13.4 Defensive Playbook & Governance: "least agency", autonomy levels, agent inventory and ownership
- Diagram: the agent loop with tool, memory and model boundaries
- Table: autonomy levels and the oversight each requires
- Key Takeaways & Cheat Sheet

**Chapter 14: Multi-Agent Systems and Agent-to-Agent Trust**
- 14.1 Simple Breakdown: multi-agent systems as "a relay team passing notes"
- 14.2 Real-World Implementation: orchestrator/worker patterns, agent-to-agent communication protocols, delegation
- 14.3 Threat Landscape: goal hijack spreading between agents, rogue or impersonated agents, cascading failures, insecure inter-agent communication (ASI mapping; ATLAS)
- 14.4 Defensive Playbook & Governance: agent identity, message signing, trust tiers, blast-radius design, kill switches
- Diagram: hierarchical multi-agent system with trust zones
- Key Takeaways & Cheat Sheet

**Chapter 15: Memory Poisoning and Context Manipulation**
- 15.1 Simple Breakdown: memory poisoning as "planting a false memory"
- 15.2 Real-World Implementation: short-term context, long-term memory stores, shared memory, reflection/summarisation
- 15.3 Threat Landscape: persistent injected instructions, cross-session and cross-user contamination, context-window flooding (ASI memory/context entry; LLM04, LLM08)
- 15.4 Defensive Playbook & Governance: memory provenance tags, write controls, expiry, isolation per user/tenant, memory audits
- Key Takeaways & Cheat Sheet

**Chapter 16: Tool-Use Abuse and Excessive Agency**
- 16.1 Simple Breakdown: tools as "the agent's hands": what it can touch, it can break
- 16.2 Real-World Implementation: function schemas, API connectors, code execution sandboxes, browser and computer-use agents
- 16.3 Threat Landscape: tool misuse, parameter injection, unexpected code execution, data exfiltration through tool calls (ASI tool-misuse and code-execution entries; LLM05, LLM06; ATLAS)
- 16.4 Defensive Playbook & Governance: tool allow-lists, scoped credentials, argument validation, sandboxing, human-in-the-loop for high-impact actions
- Table: tool risk-tiering matrix (read / write / execute / transact)
- Key Takeaways & Cheat Sheet

**Chapter 17: Runaway Agents: Infinite Loops, Resource Exhaustion and Denial-of-Wallet**
- 17.1 Simple Breakdown: denial-of-wallet as "a taxi meter that never stops"
- 17.2 Real-World Implementation: token billing, recursive planning, retries, agent-to-agent ping-pong
- 17.3 Threat Landscape: infinite loops, induced recursion, cost amplification, rate-limit exhaustion (LLM10; relevant ASI entries; NIST AI 600-1)
- 17.4 Defensive Playbook & Governance: step/token/time budgets, circuit breakers, spend alerts, FinOps ownership, SLOs for agents
- Diagram: loop detection and circuit-breaker flow
- Key Takeaways & Cheat Sheet

**Chapter 18: Privilege Escalation and Identity in Non-Deterministic Workflows**
- 18.1 Simple Breakdown: "the same request can take a different path every time"
- 18.2 Real-World Implementation: service accounts, delegated user tokens, on-behalf-of flows, non-human identities
- 18.3 Threat Landscape: identity and privilege abuse, privilege chaining across tools, inherited over-permissioned credentials, human-agent trust exploitation (ASI identity/privilege entries; ATLAS)
- 18.4 Defensive Playbook & Governance: per-task just-in-time credentials, policy-as-code authorization, monitoring for agent behaviour drift, logging that can be audited
- Table: deterministic vs non-deterministic workflow, what changes for access control
- Key Takeaways & Cheat Sheet

**Chapter 19: Governing and Monitoring Agentic Systems**
- 19.1 Simple Breakdown: "you can't supervise what you can't see"
- 19.2 Real-World Implementation: agent observability, tracing, decision logs, approval workflows
- 19.3 Threat Landscape: lack of traceability, repudiation, shadow agents
- 19.4 Defensive Playbook & Governance: agent registration, risk assessment templates, applying NIST AI RMF / ISO 42001 / EU AI Act human-oversight duties to agents, incident response playbook for a compromised agent
- Key Takeaways & Cheat Sheet

---

### PART 4 — Model Context Protocol (MCP) Security

**Chapter 20: MCP Architecture Explained**
- 20.1 Simple Breakdown: MCP as "a universal power socket for AI": one standard plug, any appliance (the MCP project itself uses a USB-C comparison, which the chapter will credit)
- 20.2 Real-World Implementation: hosts, clients and servers; JSON-RPC messages; capabilities (tools, resources, prompts; client-side features such as sampling and elicitation); spec revisions and how to check which one you're on (2026-07-28 at time of writing)
- 20.3 Threat Landscape: the MCP attack surface; introducing the OWASP MCP Top 10 (beta) and MCP Security Cheat Sheet; ATLAS agent-tool techniques
- 20.4 Defensive Playbook & Governance: MCP inventory, server ownership, approval process for new servers
- Diagram: host ↔ client ↔ server topology with trust boundaries
- Key Takeaways & Cheat Sheet

**Chapter 21: Local vs. Remote MCP Servers and Transport Security**
- 21.1 Simple Breakdown: local server = "a tool in your own toolbox"; remote server = "a contractor you let into the building"
- 21.2 Real-World Implementation: stdio for local servers, Streamable HTTP for remote servers, the 2026-07-28 transport changes (sessionless, required headers)
- 21.3 Threat Landscape: local servers running with user privileges, malicious install commands, DNS rebinding against localhost servers, missing Origin validation, TLS gaps, exposed endpoints
- 21.4 Defensive Playbook & Governance: sandboxing local servers, Origin checks, binding to localhost, TLS, network segmentation, an endpoint-security policy for developer machines
- Table: local vs remote, risk and control comparison
- Key Takeaways & Cheat Sheet

**Chapter 22: Tool Poisoning, Rug Pulls and Malicious Servers**
- 22.1 Simple Breakdown: tool poisoning as "a forged instruction manual"; rug pull as "a trusted vendor swapping the product after you signed"
- 22.2 Real-World Implementation: how tool descriptions and schemas reach the model; server registries and marketplaces
- 22.3 Threat Landscape: hidden instructions in tool metadata, tool shadowing across servers, post-approval definition changes, typosquatted servers (OWASP MCP Top 10; ASI supply-chain entry; ATLAS "Publish Poisoned AI Agent Tool")
- 22.4 Defensive Playbook & Governance: pinning and hashing tool definitions, change alerts, review gates, private registries, MCP supply-chain policy
- Diagram: rug-pull timeline (approve → change → exploit)
- Key Takeaways & Cheat Sheet

**Chapter 23: The Confused Deputy Problem and MCP Authorization**
- 23.1 Simple Breakdown: the confused deputy as "a valet who'll drive any car whose key you hand them"
- 23.2 Real-World Implementation: MCP authorization (OAuth 2.1-based): protected resource metadata, resource indicators, audience-bound tokens, client registration options, enterprise-managed authorization
- 23.3 Threat Landscape: confused deputy via proxy servers, token passthrough (forbidden by the spec), over-permissioned static credentials, session hijacking, consent-screen abuse
- 23.4 Defensive Playbook & Governance: audience validation, per-client consent, token exchange instead of passthrough, scope minimisation, step-up authorization
- Diagram: correct vs confused-deputy token flow
- Key Takeaways & Cheat Sheet

**Chapter 24: IAM and Zero Trust for MCP Ecosystems**
- 24.1 Simple Breakdown: zero trust as "check every badge at every door, every time"
- 24.2 Real-World Implementation: MCP gateways and proxies, central IdP integration, non-human identity management, policy enforcement points
- 24.3 Threat Landscape: lateral movement across servers, identity sprawl, unmonitored shadow MCP servers
- 24.4 Defensive Playbook & Governance: a zero-trust reference architecture for MCP, continuous verification, logging and SIEM integration, mapping to NIST zero trust principles and ISO 42001 controls
- Diagram: zero-trust MCP reference architecture
- Key Takeaways & Cheat Sheet

---

### PART 5 — Putting It All Together

**Chapter 25: Building Your AI Security Programme**
- 25.1 Threat-modelling AI systems end to end (worked example: a RAG agent using three MCP servers)
- 25.2 Secure AI development lifecycle and release gates
- 25.3 Metrics, maturity model and board reporting
- 25.4 30/60/90-day roadmap for CISOs
- Key Takeaways & Cheat Sheet

---

### PART 6 — The AI Security Control Reference (the quick-lookup part of the book)

*Designed to be used on the job: every page answers "what applies, what's required, how to configure, how to test, what evidence".*

**Chapter 26: How to Use the Control Reference**
- 26.1 The Layer Map (L1–L8) and the component inventory: every AI component on one page
- 26.2 How to read a control entry: requirement → secure configuration → test → evidence → framework references
- 26.3 Control priority levels (Must / Should / Nice-to-have) and how to adapt them to your risk appetite
- 26.4 The frameworks used and how mature each one is: OWASP LLM Top 10, OWASP Agentic Top 10, OWASP MCP Top 10 (beta), MITRE ATLAS, NIST AI RMF and AI 600-1, NIST SP 800-53 Rev. 5 (plus NIST's AI control overlays, in development), ISO/IEC 42001, ISO/IEC 27001:2022, CSA AI Controls Matrix v1.1, EU AI Act
- Picture: the one-page "AI system components and layers" poster

**Chapter 27: Master Control Matrix: Component × Security Layer**
- 27.1 The master matrix: rows are AI components, columns are the 8 layers, and each cell points to the controls that apply
- 27.2 Control entries for each component (each component gets 1–3 pages):
  - L1 Infrastructure & supply chain: GPU/compute hosts, model registries and hubs, AI-BOM and dependencies
  - L2 Data: training and fine-tuning datasets, RAG ingestion pipeline, vector database / embeddings
  - L3 Model: base model (self-hosted and API), fine-tuned model and adapters, model serving endpoint
  - L4 Application: prompt and system prompt, guardrails / filters, output handling and rendering
  - L5 Agent & tools: agent orchestrator, agent memory, tool/function connectors, MCP host and client, MCP server (local), MCP server (remote), multi-agent links
  - L6 Identity: human users, agent and non-human identities, OAuth tokens and secrets
  - L7 Monitoring: prompt/response logging, agent tracing, detection rules, AI incident response
  - L8 Governance: AI inventory, risk assessment and impact assessment, policies, compliance evidence
- 27.3 Secure configuration baselines in one place (hardening checklists per component)
- Table: the master matrix (fold-out / two-page spread in print)

**Chapter 28: Framework Crosswalk Tables**
- 28.1 Threat crosswalk: OWASP LLM ↔ OWASP Agentic ↔ OWASP MCP ↔ MITRE ATLAS
- 28.2 Control crosswalk: NIST AI RMF ↔ ISO/IEC 42001 Annex A ↔ ISO/IEC 27001:2022 Annex A ↔ NIST SP 800-53 ↔ CSA AICM ↔ EU AI Act articles
- 28.3 "One control, many frameworks": implement it once, show compliance with several frameworks
- 28.4 Notes on gaps and overlaps between frameworks

**Chapter 29: 🎯 The Pentester's and Red Teamer's Guide**
- 29.1 Rules of engagement and scoping for AI systems (what is and is not in scope, safety limits)
- 29.2 Test plan for each component: LLM app, RAG, agent, MCP server
- 29.3 Test-case library: prompt injection, data leakage, tool abuse, confused deputy, rug pull, denial-of-wallet, each with pass/fail criteria
- 29.4 How to report AI findings: severity, reproducibility with non-deterministic results, mapping each finding to OWASP and ATLAS IDs
- Picture: AI pentest workflow

**Chapter 30: 📋 The Auditor's Guide**
- 30.1 Planning an AI audit against ISO/IEC 42001, NIST AI RMF and the EU AI Act
- 30.2 Evidence checklist for each component (what to ask for, what good looks like, red flags)
- 30.3 Audit question bank for interviews with data science, engineering, product and legal
- 30.4 Sampling and testing controls in non-deterministic systems
- Table: control → evidence → test procedure

**Chapter 31: ⚖️ The Risk Professional's Guide**
- 31.1 Building an AI risk register: risk statements ready to use for each component
- 31.2 Rating likelihood and impact for AI risks (plain-English scales, no maths)
- 31.3 Key risk indicators (KRIs) and metrics to report to the board
- 31.4 Third-party and vendor AI risk: questionnaire and scoring template
- Table: AI risk register template with sample entries

### Appendices
- A. Quick-lookup index: "I'm looking at component X; go to page Y" (by component, by framework ID and by threat)
- B. Checklists: RAG review, agent launch review, MCP server onboarding, AI pentest scoping, AI audit evidence request
- C. Policy templates: AI acceptable use, model/vendor intake, agent autonomy standard
- D. Glossary
- E. Standards version table and how to track updates
- F. References and further reading

---

## 4. Book Cover

- Front cover: `book-cover-front.svg` (vector, editable) and `book-cover-front.png` (1600 × 2400 px, 2:3 ratio, which fits a 6 × 9 in trim).
- Concept: a brain split in two. The cyan half is the "machine" (circuit traces), the amber half is the "thinking" (brain folds), and a locked shield sits in the middle. Around it are **8 hexagon rings, one for each of the book's 8 security layers**.
- **Originality:** drawn from scratch with code. It uses no stock photos, no AI image generator, no third-party logos and no brand marks, so the design belongs to the author.
- Still to do before print: a full wrap (spine + back cover with blurb, barcode/ISBN and author bio). That needs the final page count, because spine width depends on it, and the printer's template (KDP, IngramSpark or Indian printers such as Notion Press). Print files are usually at 300 DPI: 6 × 9 in = 1800 × 2700 px plus bleed. The SVG scales to any size.

---

## 5. Originality and Plagiarism Check Report (Phase 1 material), 6 Dec 2026

**What was checked:** the book title, the plan's signature concepts and its analogies, using web searches. **Not checked yet:** the chapters themselves, which do not exist yet. Each chapter will get the same check when it is written.

| Item checked | Result | Action |
|---|---|---|
| Title "Think About Security of Thinking Machines" | ✅ **No book with this or a near-identical title found.** Closest titles: *Secure Intelligent Machines* (Joel Yonts, 2023), *Securing AI Systems* (O'Reilly), *Practical AI Security* (No Starch, 2026). These are different enough. | None |
| "Thinking Machines" as a trademark | ⚠️ Thinking Machines Lab Inc. has a **pending** US trademark application (Serial 99054776, filed Feb 2025) for computer hardware/software, education and related classes, **not** Class 16 (printed books). Using a phrase inside a descriptive book title is usually low risk, but this is not legal advice. | Use no company logos. Check USPTO TSDR and the Indian Trade Marks Registry before print. Consider asking a trademark lawyer |
| Layer Map + "Component Control Card" (pentester / auditor / risk views per component) | ✅ No matching named concept found. Related ideas exist (Google SAIF risk map, CSA AICM, Microsoft security benchmark), but none is organised component × layer with test and evidence views | This is the book's original contribution, so name it consistently |
| Analogy "MCP = USB-C port for AI" | ❌ **This is MCP's own official analogy**, repeated widely | **Replaced** with an original analogy (universal power socket), and the USB-C comparison will be credited to the MCP project |
| Analogy "agent = intern with a company credit card" | ⚠️ Very close to analogies widely used in fintech and press coverage (2026) | **Replaced** with "a new employee handed the master keys on day one" |
| "Social engineering for machines", "valet" confused-deputy analogy | ✅ No exact prior use found | Keep |
| Framework names, OWASP/ATLAS IDs, standard titles | Facts, not creative text. They must be cited, not reworded | Reference list in every chapter |

**Plagiarism method for each chapter (proposed):**
1. Every chapter is written from scratch. It does not paraphrase other books.
2. Every factual claim gets a citation. Quotes stay under 15 words, in quotation marks and credited.
3. After each chapter: a spot-check of distinctive sentences on the web, reported to you in a table like the one above.
4. **Before publishing, run the finished manuscript through a professional plagiarism checker** (for example Grammarly Premium, Copyleaks, Quetext or iThenticate). I cannot run those paid tools myself. You upload the manuscript, and I fix anything they flag. Some publishers run iThenticate for you.

---

## 6. Copyright, Registration and Anti-Piracy Plan

*No method can make piracy impossible. These steps make the book legally protected, traceable and harder to pirate. This is general information, not legal advice.*

**A. Register and prove ownership**
| Step | What it does | Where |
|---|---|---|
| Copyright notice on the copyright page | "© 2027 Mohana Krushna Santhi. All rights reserved." Copyright exists automatically, and the notice warns copiers | In the book |
| Copyright registration | Official proof of ownership, needed to sue or claim damages in many countries | **India:** Copyright Office (copyright.gov.in), literary work. **US sales:** U.S. Copyright Office (copyright.gov), eCO online filing |
| ISBN for each format | Unique identity for paperback, hardback and eBook | India: free ISBNs via the Raja Rammohun Roy National Agency (isbn.gov.in). US: Bowker. Or the publisher/KDP provides one |
| Cover art | Covered by the same copyright, and can be registered as an artistic work | Same offices |
| Title / series brand (optional) | Titles alone are not protected by copyright. A trademark protects a series brand | Trade Marks Registry (India) / USPTO |
| Dated evidence | Keep dated drafts (this plan, chapter files, version history) | Your own storage + email to yourself |

**B. Copyright page clauses (to be drafted with the front matter)**
- All rights reserved. No reproduction, storage or transmission without written permission.
- **No-AI-training clause:** no part may be used to train, fine-tune or ground AI/ML systems without permission. This is increasingly common in 2025–26 books.
- Trademark acknowledgement (OWASP, MITRE ATLAS, NIST, ISO and so on belong to their owners) and a professional-advice disclaimer.

**C. Anti-piracy controls**
- **eBook DRM:** enable it at publishing (KDP lets you turn DRM on at first publication only, and it cannot be changed later; Google Play Books also offers DRM).
- **Selling channels:** sell through stores that enforce DRM and takedowns. Avoid emailing PDF copies.
- **Review / advance copies:** watermarked PDFs carrying each reviewer's name, so a leak can be traced to its source.
- **Monitoring:** set Google Alerts for the exact title plus "pdf" / "free download", and search for it monthly.
- **Takedowns:** send DMCA notices (US platforms, Google Search removal) and Indian IT Rules 2021 grievance notices to the platform. Services such as Blasty, Red Points or BrandShield can automate this.
- **Make the legal copy more valuable:** bonus downloadable templates and checklists for verified buyers only, updated with each standards revision. Pirated copies go out of date.

---

**Next step:** Approve, or ask for changes to, the gap analysis, title, TOC and cover. Chapter 1 will be written only after approval.

### Sources consulted (fact-check, Dec 2026)
- OWASP GenAI Security Project: genai.owasp.org (LLM Top 10 2025; Top 10 for Agentic Applications 2026)
- OWASP MCP Top 10: owasp.org/www-project-mcp-top-10 · OWASP MCP Security Cheat Sheet: cheatsheetseries.owasp.org
- MCP specification and changelogs: modelcontextprotocol.io/specification (2025-11-25, 2026-07-28)
- NIST AI RMF: nist.gov/itl/ai-risk-management-framework · NIST IR 8596 preliminary draft: csrc.nist.gov/pubs/ir/8596/iprd
- ISO/IEC 42006:2025: iso.org/standard/42006
- CSA AI Controls Matrix v1.1: cloudsecurityalliance.org/artifacts/ai-controls-matrix-v1-1
- NIST SP 800-53 AI control overlays (COSAiS): csrc.nist.gov/projects/cosais
- MITRE ATLAS / CTID: ctid.mitre.org
- EU AI Act Digital Omnibus: Gibson Dunn, Cooley and DLA Piper client notes
- Book landscape: publisher listings and roundups (computingforgeeks.com, practical-devsecops.com, blackwells.co.uk)
