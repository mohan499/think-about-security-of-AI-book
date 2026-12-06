# Think About Security of Thinking Machines
### Mohana Krushna Santhi, Cybersecurity Professional (CEH, ECSA, CCSK, CISM)

© 2027 Mohana Krushna Santhi. All rights reserved. Manuscript draft. Not for distribution.

---

# PART 6 — THE AI SECURITY CONTROL REFERENCE

*Built for use on the job. Every page answers five questions: what applies, what is required, how to configure it, how to test it, and what evidence to collect.*

# Chapter 26: How to Use the Control Reference

---

## Chapter Opener

> **[FIGURE 26.0: The one-page poster, "AI System Components and Layers"]**
> *Brief for illustrator:* A tall poster showing the eight Layer Map bands (L1 bottom to L8 top) as floors of a building. Each floor holds small labelled icons for its components (e.g. L2: dataset, RAG pipeline, vector DB; L5: agent, memory, tools, MCP host, MCP servers). Role icons 👔🛡️🎯📋⚖️ sit in the margin. Designed to be printed and pinned on a wall.

**What you will learn in this chapter**

- The **Layer Map** and the **component inventory**: every AI component on one page.
- How to read a **control entry**: requirement → configuration → test → evidence → framework references.
- What the **Must / Should / Nice-to-have** levels mean and how to adapt them.
- Which **frameworks** the reference uses, and how mature each one is.

---

## 26.1 The Layer Map and Component Inventory

```
 ┌─────────────────────────────────────────────────────────────────────────────┐
 │ L8 GOVERNANCE & COMPLIANCE  G1 AI inventory · G2 Risk & impact assessment · │
 │                             G3 Policies & standards · G4 Compliance evidence │
 ├─────────────────────────────────────────────────────────────────────────────┤
 │ L7 MONITORING & RESPONSE    M1 Prompt/response logging · M2 Agent tracing · │
 │                             M3 Detection rules · M4 AI incident response     │
 ├─────────────────────────────────────────────────────────────────────────────┤
 │ L6 IDENTITY & ACCESS        I1 Human users · I2 Agent & non-human identities│
 │                             I3 OAuth tokens & secrets                        │
 ├─────────────────────────────────────────────────────────────────────────────┤
 │ L5 AGENT & TOOL             A1 Agent orchestrator · A2 Agent memory ·        │
 │                             A3 Tool/function connectors · A4 MCP host/client │
 │                             A5 MCP server (local) · A6 MCP server (remote) · │
 │                             A7 Multi-agent links · A8 MCP gateway            │
 ├─────────────────────────────────────────────────────────────────────────────┤
 │ L4 APPLICATION & PROMPT     P1 System prompt & prompt templates ·            │
 │                             P2 Guardrails/filters · P3 Output handling       │
 ├─────────────────────────────────────────────────────────────────────────────┤
 │ L3 MODEL                    S1 Base model (API) · S2 Base model (self-hosted)│
 │                             S3 Fine-tuned model & adapters · S4 Serving      │
 │                             endpoint                                         │
 ├─────────────────────────────────────────────────────────────────────────────┤
 │ L2 DATA                     T1 Training/fine-tuning datasets ·               │
 │                             T2 RAG ingestion pipeline · T3 Vector DB         │
 ├─────────────────────────────────────────────────────────────────────────────┤
 │ L1 INFRASTRUCTURE & SUPPLY  F1 GPU/compute hosts · F2 Model registry & hubs ·│
 │                             F3 AI-BOM & dependencies                         │
 └─────────────────────────────────────────────────────────────────────────────┘
              Figure 26.1: The 30 components of the Control Reference
```

> **Why "S" for models?** L3 uses the prefix **S** (think model **S**ystem) so it does not clash with L7's **M** for **M**onitoring.

**Component IDs at a glance**

| Prefix | Layer | Components | Main chapters |
|---|---|---|---|
| **F** | L1 Infrastructure & supply chain | F1 GPU/compute hosts · F2 Model registry & hubs · F3 AI-BOM & dependencies | 2, 6, 21 |
| **T** | L2 Data | T1 Training/fine-tuning datasets · T2 RAG ingestion · T3 Vector DB | 3, 4, 5, 8 |
| **S** | L3 Model | S1 Base model via API · S2 Self-hosted base model · S3 Fine-tuned model & adapters · S4 Serving endpoint | 2, 5, 9 |
| **P** | L4 Application & prompt | P1 System prompt & templates · P2 Guardrails · P3 Output handling | 7, 10, 11 |
| **A** | L5 Agent & tool | A1 Orchestrator · A2 Memory · A3 Tools · A4 MCP host/client · A5 MCP server local · A6 MCP server remote · A7 Multi-agent links · A8 MCP gateway | 13–24 |
| **I** | L6 Identity & access | I1 Human users · I2 Agent/NHI · I3 Tokens & secrets | 18, 23, 24 |
| **M** | L7 Monitoring & response | M1 Logging · M2 Tracing · M3 Detections · M4 AI IR | 19 |
| **G** | L8 Governance | G1 Inventory · G2 Risk & impact assessment · G3 Policies · G4 Compliance evidence | 12, 25 |

That is **30 components**. Chapter 27 gives each one a control entry.

---

## 26.2 How to Read a Control Entry

Every entry in Chapter 27 uses the same layout:

```
 ┌───────────────────────────────────────────────────────────────────────────┐
 │ [ID] COMPONENT NAME                     Layer · Main chapter · Card ref   │
 ├───────────────────────────────────────────────────────────────────────────┤
 │ TOP THREATS      plain English + OWASP / ATLAS IDs                        │
 │ REQUIREMENT      one sentence: what must be true                          │
 │ CONFIGURATION    the key settings, marked M (Must) / S (Should) / N (Nice)│
 │ 🎯 TEST          how to test it · what a fail looks like                   │
 │ 📋 EVIDENCE      what to ask for                                          │
 │ FRAMEWORKS       NIST AI RMF · ISO 42001 · ISO 27001 · 800-53 · AICM ·    │
 │                  EU AI Act                                                │
 └───────────────────────────────────────────────────────────────────────────┘
                 Figure 26.2: Anatomy of a control entry
```

**How each role uses it**

| Role | Start at | Then |
|---|---|---|
| 👔 CISO | Master matrix (27.1): where are we weakest? | Programme (Ch. 25); board KRIs (Ch. 31) |
| 🛡️ Engineer | REQUIREMENT + CONFIGURATION for your component | Hardening checklists (27.3) |
| 🎯 Pentester | TEST rows | Test-case library (Ch. 29) |
| 📋 Auditor | EVIDENCE + FRAMEWORKS | Evidence checklist (Ch. 30) |
| ⚖️ Risk / GRC | TOP THREATS | Risk statements and KRIs (Ch. 31) |

---

## 26.3 Control Priority Levels

| Level | Meaning | When you may deviate |
|---|---|---|
| **Must (M)** | Baseline for any production system handling non-public data or taking actions | Only with a documented, time-limited risk acceptance by the risk owner and a compensating control |
| **Should (S)** | Expected good practice; strongly recommended for medium-tier and above | Low-tier systems, with a brief justification |
| **Nice-to-have (N)** | Advanced or emerging; adds depth | Optional; prioritise for high/critical tiers |

**Adapting to risk appetite:**

| System risk tier (Ch. 25) | Apply |
|---|---|
| Low | All **M** controls that are relevant |
| Medium | **M** + most **S** |
| High | **M** + all **S** + selected **N** |
| Critical / regulated | All levels; independent verification |

> **Important:** these levels are **this book's guidance**, based on the frameworks and current practice. They are not a regulatory requirement in themselves. Where a regulation or contract sets a stricter rule, the stricter rule wins.

---

## 26.4 The Frameworks and Their Maturity (as of December 2026)

| Framework | Type | Status / maturity | How we use it |
|---|---|---|---|
| **OWASP Top 10 for LLM Applications 2025** | Threat list | Stable (2025 edition) | Threat IDs LLM01–LLM10 |
| **OWASP Top 10 for Agentic Applications 2026** | Threat list | **New** (Dec 2025) | Threat IDs ASI01–ASI10 |
| **OWASP MCP Top 10** | Threat list | **Beta** | Themes; MCP03 tool poisoning |
| **MITRE ATLAS** | Adversary tactics and techniques | Living knowledge base, updated often | Technique IDs (AML.Txxxx) |
| **NIST AI RMF 1.0** | Risk framework (voluntary) | Stable (Jan 2023) | GOVERN/MAP/MEASURE/MANAGE subcategories |
| **NIST AI 600-1** (GenAI Profile) | Risk profile | Stable (Jul 2024) | 12 GenAI risk categories |
| **NIST IR 8596** (Cyber AI Profile) | CSF 2.0 profile for AI | **Draft** (Dec 2025) | Noted; not mapped in detail |
| **NIST SP 800-53 Rev. 5** | Control catalogue | Stable; AI control overlays (COSAiS) **in development** | Control IDs |
| **ISO/IEC 42001:2023** | AI management system (certifiable) | Stable | Clauses and Annex A themes |
| **ISO/IEC 27001:2022** | ISMS (certifiable) | Stable | Annex A control numbers |
| **CSA AI Controls Matrix (AICM) v1.1** | Cloud/AI control matrix | Stable (v1.1: 247 controls in 18 domains) | Domain names |
| **EU AI Act** (Reg. (EU) 2024/1689) | Law | In force; phased obligations 2025–2028 (Digital Omnibus timing; verify) | Article numbers |
| **MCP specification** | Protocol | Maturing; date-versioned (latest 2026-07-28) | Security requirements |

> **Keep it current:** Appendix E lists every standard's version and where to check for updates. Before relying on a specific ID in an audit report or contract, confirm it against the source.

### A note on ISO/IEC 42001 references

ISO/IEC 42001 Annex A groups its controls into topic areas A.2 to A.10 (policies; internal organisation; resources; impact assessment; AI system life cycle; data for AI systems; information for interested parties; use of AI systems; third-party and customer relationships). In this reference we cite the **topic area** rather than individual control numbers, because the standard's text is copyrighted and control-level wording should be read from the licensed standard.

---

## Key Takeaways & Cheat Sheet

```
 ╔══════════════════════════════════════════════════════════════════════════╗
 ║                CHAPTER 26: KEY TAKEAWAYS & CHEAT SHEET                   ║
 ╠══════════════════════════════════════════════════════════════════════════╣
 ║ 1. 8 layers, 30 components, prefixes F T S P A I M G.                    ║
 ║ 2. Each entry: THREATS → REQUIREMENT → CONFIG → TEST → EVIDENCE →        ║
 ║    FRAMEWORKS.                                                           ║
 ║ 3. Must = baseline; Should = expected; Nice = advanced. Stricter law     ║
 ║    or contract always wins.                                              ║
 ║ 4. Match depth to risk tier: Low → M; Critical → everything + independent║
 ║    check.                                                                ║
 ║ 5. Check framework versions (Appendix E) before citing IDs formally.     ║
 ╚══════════════════════════════════════════════════════════════════════════╝
```

## Originality Check (Chapter 26), 6 Dec 2026

| Item | Result | Action |
|---|---|---|
| 30-component inventory, ID prefixes, entry anatomy, priority levels | Written for this book; the book's original organising system | Keep; name consistently |
| Framework maturity table | Facts with sources in each chapter | Re-verify versions at copy-edit |
| CSA AICM control count | Phase 1 research said 247 controls / 18 domains for v1.1 | Re-verify at copy-edit |
