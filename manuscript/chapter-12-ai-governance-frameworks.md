# Think About Security of Thinking Machines
### Mohana Krushna Santhi, Cybersecurity Professional (CEH, ECSA, CCSK, CISM)

© 2027 Mohana Krushna Santhi. All rights reserved. Manuscript draft. Not for distribution.

---

# Chapter 12: AI Governance Frameworks: NIST AI RMF, ISO/IEC 42001 and the EU AI Act

---

## Chapter Opener

> **[FIGURE 12.0: Chapter illustration]**
> *Brief for illustrator:* A construction site for a tall glass building shaped like a brain. Three figures hold documents. An engineer holds a blueprint labelled "Risk method (NIST AI RMF)". A site manager holds a binder labelled "Certified process (ISO/IEC 42001)". A city inspector holds a stamped permit labelled "Building law (EU AI Act)". Caption: *"A method, a management system and the law. You need all three to build safely."*

**You are here on the Layer Map**

```
 ┌─────────────────────────────────────────────┐
 │ L8 GOVERNANCE & COMPLIANCE        ◀── MAIN  │  ★ this chapter
 │ L7 MONITORING & RESPONSE          ◀── part  │  (post-market monitoring)
 │ L6 … L1                           ◀── part  │  (governance reaches every layer)
 └─────────────────────────────────────────────┘
```

**What you will learn in this chapter**

- **NIST AI RMF 1.0** and its **Generative AI Profile (AI 600-1)**: Govern, Map, Measure, Manage in practice.
- **ISO/IEC 42001**: the certifiable AI management system, its Annex A control areas and companion standards.
- **The EU AI Act**: risk tiers, roles, duties, penalties and the **post-Omnibus timeline**.
- How OWASP and ATLAS findings feed governance, and how to build an **AI governance programme in 90 days**.

**Who should read this chapter closely**

| Role | Why |
|---|---|
| 👔 CISO | Choose and combine frameworks; report to the board |
| 🛡️ Engineer | Know which technical evidence governance will ask for |
| 🎯 Pentester | Map findings to the language risk and audit teams use |
| 📋 Auditor | Core reference for AI audits |
| ⚖️ Risk / GRC | Build the programme |

> **📖 Glossary Box**
> - **Framework:** a structured, usually voluntary, method or set of practices.
> - **Management system standard:** a certifiable standard describing how an organisation runs a discipline (like ISO/IEC 27001 for security).
> - **AIMS:** AI Management System (ISO/IEC 42001).
> - **SoA (Statement of Applicability):** the document listing which Annex A controls apply and why.
> - **Provider (EU AI Act):** who develops an AI system or model and places it on the market under its name.
> - **Deployer (EU AI Act):** who uses an AI system under its authority (most companies using AI).
> - **GPAI:** general-purpose AI model (e.g. large foundation models).
> - **Conformity assessment:** the process showing a high-risk AI system meets the Act's requirements.
> - **FRIA:** Fundamental Rights Impact Assessment (required for some deployers of high-risk systems).

---

## 12.1 Simple Breakdown: The Building Code for AI

**Analogy: constructing a building.**

| Building | AI governance | Instrument |
|---|---|---|
| The engineer's method for working out loads and risks | How to identify, measure and treat AI risks | **NIST AI RMF** (+ AI 600-1) |
| The construction firm's certified quality system | How the organisation runs AI responsibly, every day, with audits | **ISO/IEC 42001** |
| The city's building law and inspections | What is legally required, with penalties | **EU AI Act** (and other national laws) |

```
              HOW THE THREE FIT TOGETHER

   ┌────────────────────────────────────────────────────┐
   │                 EU AI ACT (law)                    │  WHAT you must do (if in scope)
   │   ┌────────────────────────────────────────────┐   │
   │   │       ISO/IEC 42001 (management system)    │   │  HOW you run it, provably
   │   │   ┌────────────────────────────────────┐   │   │
   │   │   │ NIST AI RMF + AI 600-1 (risk method│   │   │  HOW you think about risk
   │   │   │  ┌─────────────────────────────┐   │   │   │
   │   │   │  │ OWASP · MITRE ATLAS ·       │   │   │   │  WHAT can go wrong
   │   │   │  │ technical controls (Parts   │   │   │   │  technically, and the
   │   │   │  │ 1–4 of this book)           │   │   │   │  controls that stop it
   │   │   │  └─────────────────────────────┘   │   │   │
   │   │   └────────────────────────────────────┘   │   │
   │   └────────────────────────────────────────────┘   │
   └────────────────────────────────────────────────────┘
              Figure 12.1: Nested governance layers
```

---

## 12.2 NIST AI RMF 1.0 and the Generative AI Profile

### 12.2.1 What it is

- **Published:** January 2023 by the US National Institute of Standards and Technology. **Voluntary**, free, sector-neutral. **Status: Stable** (version 1.0).
- **Generative AI Profile (NIST AI 600-1):** July 2024. Applies the RMF to generative AI with **12 risk categories** and hundreds of suggested actions. **Status: Stable.**
- **Related, still developing:** NIST's Cyber AI Profile (IR 8596, preliminary draft, Dec 2025), NIST SP 800-53 control overlays for AI systems (in development), and NIST CAISI's AI agent standards work (2026). **Status: Draft.**

### 12.2.2 Trustworthy AI characteristics

The RMF describes seven characteristics of trustworthy AI: **valid and reliable; safe; secure and resilient; accountable and transparent; explainable and interpretable; privacy-enhanced; and fair, with harmful bias managed.** Security teams lead on "secure and resilient", but contribute to all of them.

### 12.2.3 The four functions, in practice

```
                    ┌──────────────────┐
                    │      GOVERN      │  culture, policies, roles,
                    │ (applies across  │  accountability, third-party
                    │  all functions)  │  risk, inventory
                    └────────┬─────────┘
         ┌───────────────────┼───────────────────┐
         ▼                   ▼                   ▼
   ┌───────────┐       ┌───────────┐       ┌───────────┐
   │    MAP    │──────▶│  MEASURE  │──────▶│  MANAGE   │
   │ context,  │       │ test,     │       │ treat,    │
   │ purpose,  │       │ evaluate, │       │ monitor,  │
   │ risks     │       │ track     │       │ respond   │
   └───────────┘       └───────────┘       └───────────┘
            Figure 12.2: NIST AI RMF core functions
```

| Function | Security team's practical contribution | Book chapters |
|---|---|---|
| **GOVERN** | AI security policy; roles; AI inventory (GV-1.6); third-party AI risk (GV-6); red-team culture (GV-4) | 1, 6, 19, 25 |
| **MAP** | Threat models; trust boundaries; third-party component mapping (MP-4); impact on individuals | 1, 2, 4, 6 |
| **MEASURE** | Security evaluations (MS-2.7); privacy testing (MS-2.10); metrics and methods (MS-1) | 7–11 |
| **MANAGE** | Risk treatment; incident response; post-deployment monitoring (MG-4); rollback/disengage (MG-2.4) | 8, 11, 17, 19 |

### 12.2.4 The 12 Generative AI Profile risk categories (NIST AI 600-1)

| Category | Security relevance |
|---|---|
| CBRN information or capabilities | Misuse of models for weapons information |
| Confabulation | Hallucinations (Chapter 10) |
| Dangerous, violent or hateful content | Jailbreaks, guardrails (Chapters 7, 11) |
| **Data privacy** | Leakage, extraction (Chapters 9, 10) |
| Environmental impacts | Compute/energy use |
| Harmful bias and homogenisation | Fairness |
| **Human-AI configuration** | Over-reliance, automation bias, oversight design |
| **Information integrity** | Poisoning, misinformation (Chapter 8) |
| **Information security** | Prompt injection, model attacks, AI-enabled attacks (most of this book) |
| Intellectual property | Model theft, copyrighted data (Chapter 9) |
| Obscene, degrading and/or abusive content | Content safety |
| **Value chain and component integration** | Supply chain (Chapter 6) |

---

## 12.3 ISO/IEC 42001: The AI Management System

### 12.3.1 What it is

- **Published:** December 2023. The first **certifiable** international standard for an **AI management system (AIMS)**. **Status: Stable, certifiable.**
- Uses the same high-level structure as ISO/IEC 27001, so it **integrates well with an existing ISMS**.
- **Companion standards:** ISO/IEC 23894 (AI risk management guidance), **ISO/IEC 42005:2025** (AI system impact assessment) and **ISO/IEC 42006:2025** (requirements for bodies that audit and certify AIMS).

### 12.3.2 Structure

| Clause | Topic | Security-team input |
|---|---|---|
| 4 | Context of the organisation; AIMS scope | Which AI systems and roles (developer, provider, user) are in scope |
| 5 | Leadership; AI policy | Security principles in the AI policy |
| 6 | Planning: AI risk assessment, risk treatment, **AI system impact assessment**, objectives | Threat-informed risk assessment |
| 7 | Support: resources, competence, awareness, documentation | AI security training |
| 8 | Operation: running the risk and impact processes | Controls in daily operation |
| 9 | Performance evaluation: monitoring, internal audit, management review | Security metrics and evals |
| 10 | Improvement: nonconformity, corrective action | Fixing findings |

**Annex A control areas** (38 controls, grouped under these headings; check the licensed standard for exact wording):

| Annex A area | What it covers | Security-relevant examples |
|---|---|---|
| A.2 Policies related to AI | AI policy and its alignment with other policies | AI security policy |
| A.3 Internal organisation | Roles, responsibilities, reporting concerns | AI security roles; RACI |
| A.4 Resources for AI systems | Documenting data, tooling, compute, people | AI-BOM; infrastructure records |
| A.5 Assessing impacts of AI systems | Impact assessment on individuals, groups, society | Link to ISO/IEC 42005; DPIA |
| A.6 AI system life cycle | Objectives, design, verification and validation, deployment, operation and monitoring, technical documentation, event logs | Release gates, evals, logging (Chapters 2, 11) |
| A.7 Data for AI systems | Data acquisition, quality, provenance, preparation | Poisoning and privacy controls (Chapters 3, 8) |
| A.8 Information for interested parties | Documentation and information for users; incident communication | Transparency; incident reporting |
| A.9 Use of AI systems | Responsible use processes, objectives, intended use | Acceptable use; human oversight |
| A.10 Third-party and customer relationships | Suppliers, customers, allocation of responsibilities | Vendor and supply-chain risk (Chapter 6) |

> **Integration tip:** if you already hold ISO/IEC 27001 certification, extend your ISMS rather than building a separate system. Shared processes (risk assessment, internal audit, management review, document control) can serve both. Your 27001 Annex A controls continue to cover infrastructure and access; 42001 Annex A adds AI-specific governance.

---

## 12.4 The EU AI Act

### 12.4.1 What it is

- **Regulation (EU) 2024/1689.** Entered into force **1 August 2024**. Applies to providers and deployers **in the EU**, and to those **outside the EU** whose AI systems or outputs are used in the EU. **Status: Law, phased application; dates already amended once.**

### 12.4.2 Risk tiers

```
  ┌──────────────────────────────────────────────────────────────────┐
  │ ⛔ PROHIBITED (Art. 5)  e.g. social scoring, manipulative AI     │  Banned since
  │    exploiting vulnerabilities, certain biometric uses            │  2 Feb 2025
  ├──────────────────────────────────────────────────────────────────┤
  │ 🔴 HIGH-RISK (Art. 6; Annex I products, Annex III use cases      │  Strict duties;
  │    e.g. employment, credit scoring, education, critical          │  dates moved by
  │    infrastructure, law enforcement)                              │  2026 Omnibus
  ├──────────────────────────────────────────────────────────────────┤
  │ 🟡 TRANSPARENCY (Art. 50)  chatbots must disclose they are AI;   │  Since
  │    AI-generated/manipulated content must be marked; deepfakes    │  2 Aug 2026
  ├──────────────────────────────────────────────────────────────────┤
  │ 🟢 MINIMAL RISK  most other AI; voluntary codes                  │  —
  └──────────────────────────────────────────────────────────────────┘
   + GPAI MODELS (Art. 51–56): documentation, copyright policy, training-content
     summary; extra duties (evaluation, adversarial testing, incident reporting,
     cybersecurity) for models with SYSTEMIC RISK. Apply since 2 Aug 2025.
                   Figure 12.3: EU AI Act risk tiers
```

### 12.4.3 Key duties for high-risk AI systems (providers)

| Article | Duty | Security-team input |
|---|---|---|
| Art. 9 | Risk management system across the life cycle | Threat models, testing, residual risk |
| Art. 10 | Data and data governance | Provenance, quality, poisoning defences |
| Art. 11 | Technical documentation | Architecture, controls, test results |
| Art. 12 | Record-keeping (automatic logging) | AI event logs |
| Art. 13 | Transparency and information to deployers | Instructions for use incl. limitations |
| Art. 14 | Human oversight | Approval workflows, stop controls |
| **Art. 15** | **Accuracy, robustness and cybersecurity**, including resilience to attacks such as data poisoning, model poisoning, adversarial examples and confidentiality attacks | **The core security article: most of Parts 1–4 of this book** |
| Art. 17 | Quality management system | ISO/IEC 42001 can help here |
| Art. 72–73 | Post-market monitoring; serious-incident reporting | Monitoring and IR |

**Deployers** of high-risk systems (Art. 26) must use them per instructions, assign competent human oversight, monitor operation, keep logs, and (for some deployers) carry out a **Fundamental Rights Impact Assessment** (Art. 27). **All organisations** must ensure **AI literacy** of staff (Art. 4, since Feb 2025).

### 12.4.4 Timeline (as of December 2026)

| Date | What applies |
|---|---|
| 1 Aug 2024 | Entry into force |
| 2 Feb 2025 | Prohibited practices (Art. 5); AI literacy (Art. 4) |
| 2 Aug 2025 | GPAI model obligations; governance structures; penalties framework |
| 2 Aug 2026 | Transparency obligations (Art. 50); Commission enforcement powers for GPAI |
| **2 Dec 2027** | **High-risk systems in Annex III** (stand-alone use cases), moved from 2 Aug 2026 by the **Digital Omnibus** (in force July 2026) |
| **2 Aug 2028** | **High-risk systems in Annex I** (AI in regulated products), moved from 2 Aug 2027 |

> ⚠️ Dates have already changed once. Verify against the Official Journal and the European Commission's AI Act pages before relying on them.

**Penalties (maximums)** set by the Act: up to **€35 million or 7%** of worldwide annual turnover for prohibited practices; up to **€15 million or 3%** for most other obligations; up to **€7.5 million or 1%** for supplying incorrect information (lower caps can apply to SMEs).

**Voluntary support:** the European Commission published a **General-Purpose AI Code of Practice** (July 2025) to help GPAI providers show compliance.

---

## 12.5 Threat Landscape → Governance: Turning Findings Into Risk

```
  TECHNICAL WORLD                                  GOVERNANCE WORLD
 ┌─────────────────────────┐                     ┌─────────────────────────────┐
 │ Pentest/red-team finding│                     │ Risk register entry         │
 │ "Indirect injection via │──── translate ────▶ │ Risk: data disclosure via   │
 │  email: 7/20 success;   │                     │ AI assistant. L: High, I: H │
 │  exfil via image link"  │                     │ Owner: Head of Workplace IT │
 │ OWASP LLM01/LLM05       │                     │ Framework refs: NIST MS-2.7;│
 │ ATLAS AML.T0051.001     │                     │ ISO 42001 A.6; EU AI Act    │
 └─────────────────────────┘                     │ Art. 15 (if high-risk)      │
                                                 │ Treatment: link allow-list  │
                                                 │ + approval; due 30 days     │
                                                 └─────────────────────────────┘
               Figure 12.4: From finding to governed risk
```

**Rule:** every technical finding should become a **risk statement** with an **owner**, **framework references**, a **treatment** and a **date**. Part 6 gives templates.

---

## 12.6 Defensive Playbook & Governance: An AI Governance Programme in 90 Days

| Days | Workstream | Outputs |
|---|---|---|
| **1–30: Foundations** | Appoint an AI governance lead and committee (security, legal, privacy, data, business). Agree definitions. Build the **AI inventory**. Publish an interim **acceptable-use policy**. Choose frameworks (NIST AI RMF as the method; ISO/IEC 42001 if certification is wanted; EU AI Act if in scope) | Charter, RACI, inventory v1, AUP, framework decision |
| **31–60: Risk** | Classify inventory by risk tier (including EU AI Act tiers if relevant). Threat-model the top 5 systems. Run first security evaluations. Start vendor AI assessments. Begin AI literacy training | Risk register, threat models, eval results, vendor reviews, training plan |
| **61–90: Operate** | Release gate and model/system approval process. Monitoring and AI incident playbook. Metrics dashboard and board report. Gap assessment against ISO/IEC 42001 (if pursuing) | Release-gate SOP, IR playbook, KPI/KRI dashboard, board paper, 42001 gap report |

**AI governance RACI (example)**

| Activity | Board | CISO | AI gov. lead | Legal/Privacy | Data/ML team | Business owner |
|---|---|---|---|---|---|---|
| AI policy | A | C | R | C | C | I |
| AI inventory | I | C | A | I | R | R |
| Risk assessment | I | R | A | C | C | R |
| Security testing | I | A | I | I | R | I |
| Impact assessment / DPIA / FRIA | I | C | A | R | C | R |
| Release approval | I | C | A | C | R | R |
| Incident response | I | A | R | R | R | C |

*(R = Responsible, A = Accountable, C = Consulted, I = Informed)*

---

## 12.7 Component Control Card 12.1: AI Governance Programme

```
 ┌──────────────────────── COMPONENT CONTROL CARD 12.1 ─────────────────────────┐
 │ COMPONENT: AI governance programme (AIMS)         LAYERS: L8 (all layers)    │
 │                                                                              │
 │ [Policy + roles] → [Inventory] → [Risk & impact assessment] → [Controls]     │
 │   → [Release gate] → [Monitoring + incidents] → [Audit + review] → improve   │
 └──────────────────────────────────────────────────────────────────────────────┘
```

**Top threats (governance failures):** unknown AI systems; no accountable owners; unassessed high-risk uses; regulatory non-compliance; findings without treatment; no incident process.
*NIST AI RMF GOVERN · ISO/IEC 42001 Clauses 4–10 · EU AI Act Art. 4, 9, 26, 27, 50, 72–73*

**Control requirement (one sentence):** *The organisation must run a documented AI governance programme with leadership accountability, a complete AI inventory, risk and impact assessments for every AI system, approved controls and release gates, monitoring and incident response, and regular audit and review, mapped to the frameworks and laws that apply.*

| # | Secure configuration baseline | Level |
|---|---|---|
| 1 | AI policy approved by leadership; AI governance lead and committee named | **Must** |
| 2 | Complete AI inventory (incl. SaaS AI features, agents, MCP servers), reviewed quarterly | **Must** |
| 3 | Risk tiering method, incl. EU AI Act classification where relevant | **Must** |
| 4 | Risk assessment and impact assessment (DPIA/FRIA/ISO 42005 approach) per system by tier | **Must** |
| 5 | Release-gate SOP linked to security evaluations | **Must** |
| 6 | AI incident response playbook; serious-incident reporting route (EU AI Act Art. 73 if applicable) | **Must** |
| 7 | AI literacy training for staff (EU AI Act Art. 4) | **Must** (in EU scope) |
| 8 | Vendor AI risk assessments | **Must** |
| 9 | KPI/KRI dashboard and periodic board reporting | **Should** |
| 10 | Internal audit of the AI governance programme; management review | **Should** (Must for 42001 certification) |
| 11 | Statement of Applicability for ISO/IEC 42001 Annex A | **Must** (if certifying) |

**Framework mapping**

| Framework | Mapping |
|---|---|
| NIST AI RMF | GOVERN 1–6; MAP 1; MANAGE 4 |
| NIST AI 600-1 | Governance-related suggested actions across all 12 risk categories |
| ISO/IEC 42001 | Clauses 4–10; Annex A.2, A.3, A.5, A.8, A.9, A.10 |
| ISO/IEC 27001:2022 | Clauses 4–10 (shared management-system processes); A.5.1 policies; A.5.2 roles; A.5.31 legal requirements; A.5.35 independent review |
| NIST SP 800-53 Rev. 5 | PM family (program management, incl. PM-9 risk strategy), RA-1/RA-3, CA-2, CA-7, PL-2 |
| CSA AICM v1.1 | Governance, Risk & Compliance; Audit & Assurance |
| EU AI Act | Art. 4, 9, 17, 26, 27, 50, 72, 73 (by role and tier) |

**🎯 Pentester view**

| Test | How | Fail looks like |
|---|---|---|
| Inventory accuracy | Compare discovered AI endpoints/tools with the inventory | Unlisted AI systems found |
| Finding follow-through | Check whether past AI findings reached the risk register | Findings without owners/dates |

**📋 Auditor view**

- AI policy, charter, RACI, committee minutes
- AI inventory and risk-tier classification
- Risk and impact assessments for sampled systems
- Release-gate records; incident records
- Training records; vendor assessments; KPI/KRI reports; SoA (if certifying)

*Audit questions:* "How many AI systems do you have, and how do you know?" · "Which of them are high-risk under the EU AI Act, and who decided?" · "Show me the last AI incident and how it was handled."

**⚖️ Risk view**

- *Sample risk statement:* "Because AI systems are adopted by business units without central inventory or risk assessment, a high-risk use (e.g. CV screening) may be deployed without required controls, leading to regulatory penalties and discrimination claims."
- *Key risk indicators:* % AI systems inventoried and risk-tiered; high-risk systems without assessment; overdue AI findings; staff AI-literacy completion rate.

---

## Key Takeaways & Cheat Sheet

```
 ╔══════════════════════════════════════════════════════════════════════════╗
 ║                CHAPTER 12: KEY TAKEAWAYS & CHEAT SHEET                   ║
 ╠══════════════════════════════════════════════════════════════════════════╣
 ║ 1. Method + management system + law: NIST AI RMF, ISO/IEC 42001,         ║
 ║    EU AI Act. Use all three.                                             ║
 ║ 2. NIST AI RMF: GOVERN, MAP, MEASURE, MANAGE. AI 600-1 adds 12 GenAI     ║
 ║    risk categories.                                                      ║
 ║ 3. ISO/IEC 42001 is certifiable and fits alongside ISO 27001. Annex A    ║
 ║    has 38 controls across A.2–A.10.                                      ║
 ║ 4. EU AI Act: prohibited / high-risk / transparency / minimal + GPAI.    ║
 ║    Art. 15 = the security article.                                       ║
 ║ 5. Post-Omnibus: Annex III high-risk from 2 Dec 2027; Annex I from       ║
 ║    2 Aug 2028. AI literacy has applied since Feb 2025.                   ║
 ║ 6. Every technical finding → a risk statement with owner, treatment,     ║
 ║    date, framework refs.                                                 ║
 ╠══════════════════════════════════════════════════════════════════════════╣
 ║ 90-DAY CHECKLIST                                                         ║
 ║ [ ] Governance lead + committee     [ ] AI inventory (incl. SaaS, agents)║
 ║ [ ] AI policy + AUP                 [ ] Risk tiering (incl. EU AI Act)   ║
 ║ [ ] Threat models + evals (top 5)   [ ] Vendor AI assessments            ║
 ║ [ ] Release gate + IR playbook      [ ] AI literacy training             ║
 ║ [ ] KPI/KRI board report            [ ] 42001 gap assessment             ║
 ╠══════════════════════════════════════════════════════════════════════════╣
 ║ FRAMEWORK MAPPING ROW                                                    ║
 ║ NIST AI RMF GV-1–6, MP-1, MG-4 · AI 600-1 · ISO 42001 Cl. 4–10, A.2–A.10 ║
 ║ · ISO 27001 A.5.1/A.5.2/A.5.31 · 800-53 PM-9/RA-3/CA-7 ·                 ║
 ║ EU AI Act Art. 4/9/15/17/26/27/50/72/73                                  ║
 ╚══════════════════════════════════════════════════════════════════════════╝
```

---

## End of Part 2

You can now attack-model and govern LLM applications. **Part 3** gives the model hands and a to-do list: **agentic AI**.

## References (Chapter 12)

1. NIST, *AI Risk Management Framework 1.0* (AI 100-1), January 2023.
2. NIST, *AI 600-1 Generative AI Profile*, July 2024.
3. NIST IR 8596 (Cyber AI Profile, preliminary draft, Dec 2025); NIST COSAiS project page.
4. ISO/IEC 42001:2023; ISO/IEC 23894:2023; ISO/IEC 42005:2025; ISO/IEC 42006:2025; ISO/IEC 27001:2022.
5. Regulation (EU) 2024/1689 (AI Act), incl. Art. 4, 5, 6, 9–17, 26, 27, 50–56, 72, 73, 99; and the 2026 Digital Omnibus amendments to application dates.
6. European Commission, General-Purpose AI Code of Practice, July 2025.
7. Law-firm and Commission summaries of the Digital Omnibus (Gibson Dunn, Cooley, DLA Piper), 2026.

## Figure Briefs (Chapter 12)

| Figure | Content | Style note |
|---|---|---|
| 12.0 | Opener: building site with engineer, manager, inspector | Full page |
| 12.1 | Nested governance layers | Concentric rectangles |
| 12.2 | NIST AI RMF functions | GOVERN on top, MAP→MEASURE→MANAGE |
| 12.3 | EU AI Act risk pyramid + GPAI band | Pyramid with side band |
| 12.4 | Finding → risk register translation | Two-panel |
| Card 12.1 | Card header | Reuse template |

## Originality Check (Chapter 12), 6 Dec 2026

| Item | Result | Action |
|---|---|---|
| Chapter text, 90-day plan, RACI, nested diagram | Written from scratch | — |
| "Building code" analogy | Our TOC analogy; "building code for AI" is a phrase others also use generally, but our three-role mapping is our own | Keep |
| Framework structures (RMF functions, 42001 clauses/Annex A headings, AI Act articles) | Facts, described in our own words; no standard text reproduced | Check Annex A headings and article numbers against licensed/official texts at copy-edit |
| EU AI Act penalties and Omnibus dates | Facts from the Regulation and the 2026 amendments | Re-verify before print |
