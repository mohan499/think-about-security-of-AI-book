# Think About Security of Thinking Machines
### Mohana Krushna Santhi, Cybersecurity Professional (CEH, ECSA, CCSK, CISM)

© 2027 Mohana Krushna Santhi. All rights reserved. Manuscript draft. Not for distribution.

---

# PART 5 — PUTTING IT ALL TOGETHER

# Chapter 25: Building Your AI Security Programme

---

## Chapter Opener

> **[FIGURE 25.0: Chapter illustration]**
> *Brief for illustrator:* An architect's drafting table with a blueprint titled "AI Security Programme". On the blueprint, a building has eight floors labelled L1 to L8. Around the table: a CISO, an engineer, a pentester, an auditor and a risk manager, each pointing at a different floor. Caption: *"A programme is the blueprint that makes every chapter of this book happen on purpose, not by accident."*

**You are here on the Layer Map**

```
 ┌─────────────────────────────────────────────┐
 │ L1–L8  ALL LAYERS                 ◀── MAIN  │  ★ this chapter ties them together
 └─────────────────────────────────────────────┘
```

**What you will learn in this chapter**

- How to **threat-model an AI system end to end**, with a full worked example: a **RAG agent using three MCP servers**.
- A **Secure AI Development Lifecycle (SAIDL)** with **release gates**.
- **Metrics**, a programme **maturity model**, and how to **report to the board**.
- A **30/60/90-day roadmap** for a CISO starting from zero.

**Who should read this chapter closely**

| Role | Why |
|---|---|
| 👔 CISO | This is your plan |
| 🛡️ Engineer | Release gates and threat modelling are part of your workflow |
| 🎯 Pentester | Testing is a gate, not an afterthought |
| 📋 Auditor | The programme is what you audit |
| ⚖️ Risk / GRC | Metrics and board reporting live here |

> **📖 Glossary Box**
> - **Threat model:** a structured look at what you're building, what can go wrong, what you'll do about it, and whether you did a good job.
> - **STRIDE:** a classic threat-modelling checklist: Spoofing, Tampering, Repudiation, Information disclosure, Denial of service, Elevation of privilege.
> - **Release gate:** a checkpoint a system must pass before going live.
> - **KPI / KRI:** key performance indicator (is the programme working?) / key risk indicator (is risk rising?).
> - **AI Centre of Excellence (CoE):** a cross-functional group that sets AI standards and reviews AI use.

---

## 25.1 Threat-Modelling AI Systems End to End

### 25.1.1 The four questions

The widely used four-question frame (from the threat-modelling community, popularised by Adam Shostack) works well for AI:

| Question | AI-specific prompts |
|---|---|
| **What are we building?** | Draw the components (Chapter 1 stack), data flows, trust boundaries, tools, memory, MCP servers, identities |
| **What can go wrong?** | Walk each component through STRIDE **plus** the AI lists: OWASP LLM, Agentic, MCP; ATLAS |
| **What are we going to do about it?** | Pick controls from the Component Control Cards and Chapter 27 |
| **Did we do a good job?** | Test (Chapter 29), audit (Chapter 30), monitor (Chapter 19) |

### 25.1.2 STRIDE + AI cheat table

| STRIDE | Classic meaning | AI-era examples |
|---|---|---|
| **S**poofing | Pretending to be someone | Fake agent; look-alike MCP server; forged agent card |
| **T**ampering | Changing data or code | Data poisoning; memory poisoning; tool rug pull; model file tampering |
| **R**epudiation | Denying an action | Agent actions not attributable; missing traces |
| **I**nformation disclosure | Leaking data | Prompt/system-prompt leakage; RAG permission bypass; exfiltration via tools; model inversion |
| **D**enial of service | Making it unavailable | Denial-of-wallet; runaway agents; model DoS |
| **E**levation of privilege | Gaining rights | Prompt injection → tool misuse; confused deputy; over-privileged agent identity |
| *+ AI-specific* | — | Misinformation/confabulation; excessive agency; harmful content; bias |

### 25.1.3 Worked example: "HelpDesk Copilot", a RAG agent with three MCP servers

**What we are building:** an internal IT helpdesk agent. Employees ask questions; the agent searches the IT knowledge base (RAG), reads and updates tickets, and can reset passwords for the requesting employee.

```
  ┌──────────┐  SSO   ┌────────────────────────────────────────────┐
  │ Employee ├───────▶│ HelpDesk Copilot (host + agent)            │
  └──────────┘        │  LLM (vendor API) · memory (per user)      │
                      │  RAG: vector DB of IT knowledge articles   │
                      └──┬───────────────┬──────────────────┬──────┘
                         │ MCP           │ MCP              │ MCP
                         ▼               ▼                  ▼
                 ┌──────────────┐ ┌──────────────┐  ┌──────────────────┐
                 │ ① Ticketing  │ │ ② Directory  │  │ ③ Web search     │
                 │ server (vendor│ │ server       │  │ server           │
                 │ remote, OAuth)│ │ (internal;   │  │ (community, local│
                 │ read/update  │ │ reset pwd)   │  │ stdio)           │
                 └──────────────┘ └──────────────┘  └──────────────────┘
   Trust boundaries: ── employee input ── KB articles (editable by IT staff) ──
   ticket text (written by any employee) ── web pages (anyone on the internet)
              Figure 25.1: HelpDesk Copilot system diagram
```

**What can go wrong (top findings):**

| # | Threat | Where | Ref | Severity before controls |
|---|---|---|---|---|
| 1 | Indirect injection in a **ticket** (written by any employee) makes the agent reset **another user's** password | Ticketing → Directory | LLM01, ASI01, ASI03 | **Critical** |
| 2 | Injection in a **web page** makes the agent leak ticket contents via the search query | Web search server | LLM01, LLM02, lethal trifecta | High |
| 3 | Community web-search server is malicious or gets rug-pulled; shadows the directory tool | ③ | MCP03, ASI04 | High |
| 4 | Directory server uses an **admin service account** for everyone | ② | ASI03, LLM06 | Critical |
| 5 | KB article edited by an insider contains instructions or wrong reset steps | RAG | LLM04, LLM08 | Medium |
| 6 | Agent stores a "fact" from a ticket in memory ("user X is an admin") | Memory | ASI06 | Medium |
| 7 | Loop between ticket updates and searches runs up cost | Agent | LLM10 | Low–Medium |
| 8 | Ticket text containing personal data sent to vendor LLM without agreement | LLM API | LLM02, privacy | Medium |

**What we will do about it:**

| # | Controls | Chapter |
|---|---|---|
| 1 | Password reset only for the **authenticated requester** (enforced in the directory server, not the prompt); T4 → user re-authenticates with MFA to confirm | 16, 18 |
| 2 | Break the trifecta: the agent that reads web pages has **no access** to tickets; web search runs in a separate, read-only sub-agent returning structured summaries | 14, 16 |
| 3 | Replace community server with vendor/internal one; pin version; hash-pin definitions; gateway | 22, 24 |
| 4 | Delegated, user-scoped tokens; directory server checks the user identity on every call | 18, 23 |
| 5 | KB write access limited and reviewed; ingestion scanning; provenance in retrieval | 4, 8 |
| 6 | Memory write gate; no writes while ticket/web content is in context | 15 |
| 7 | Step/cost limits; circuit breaker | 17 |
| 8 | DPA with LLM vendor; PII redaction before prompts where possible; no training on data | 10, 12 |

**Did we do a good job?** Release-gate tests: confused-deputy test for password resets; injection canaries in tickets and web pages; rug-pull test on server ③; cost test. Monitoring: detections D1, D2, D4, D8 from Chapter 19.

**Residual risk:** medium (model can still be manipulated into wrong *answers*); accepted by the IT service owner with a quarterly review.

---

## 25.2 Secure AI Development Lifecycle and Release Gates

```
  ┌────────┐  ┌────────┐  ┌────────┐  ┌────────┐  ┌────────┐  ┌────────┐
  │ PLAN   │─▶│ DESIGN │─▶│ BUILD  │─▶│ TEST   │─▶│ RELEASE│─▶│ OPERATE│──┐
  └───┬────┘  └───┬────┘  └───┬────┘  └───┬────┘  └───┬────┘  └───┬────┘  │
     G0          G1          G2          G3          G4          G5       │
   use-case   threat      secure     red team,   sign-off,    monitor,    │
   intake,    model,      coding,    evals,      docs,        re-test on  │
   risk tier  controls    AI-BOM,    abuse tests transparency change ◀────┘
              selected    secrets    pass?       notices
                  Figure 25.2: SAIDL with six gates
```

| Gate | Required for all AI systems | Additional for high-risk / agents |
|---|---|---|
| **G0 Intake** | Inventory entry; owner; purpose; data types; risk tier; vendor check | EU AI Act classification (prohibited? high-risk? Art. 50 transparency?) |
| **G1 Design** | Threat model; control selection from Chapter 27 | Autonomy level; tool tiers; identity model; FRIA (Art. 27) if required |
| **G2 Build** | Secrets in vault; dependency/model scanning; AI-BOM; logging | Policy layer; budgets; sandboxing |
| **G3 Test** | Prompt-injection and leakage tests; evaluation for accuracy and safety | Full red team; confused-deputy, tool-abuse, rug-pull, cost tests |
| **G4 Release** | Risk sign-off; user documentation; transparency notices | Conformity assessment and registration where required; human-oversight procedures |
| **G5 Operate** | Monitoring; incident playbook; periodic review | Post-market monitoring plan; serious-incident reporting path; kill-switch tests |

**Risk tiering (to size the effort):**

| Tier | Example | Gate depth |
|---|---|---|
| **Low** | Internal summariser of public data, no tools | Light: G0, short G1, basic G3 |
| **Medium** | Internal RAG over confidential data; read-only tools | Standard gates |
| **High** | Customer-facing; agents with write tools; personal data | Full gates + red team |
| **Critical / regulated** | EU AI Act high-risk; financial/medical decisions; T4 tools | Full gates + independent review + legal |

---

## 25.3 Metrics, Maturity and Board Reporting

### 25.3.1 Programme metrics

| Type | Metric | Target example |
|---|---|---|
| Coverage (KPI) | % AI systems in inventory (vs. discovery) | > 95% |
| Coverage | % high-risk systems with current threat model | 100% |
| Assurance | % agents/MCP servers tested before release | 100% |
| Assurance | Open critical/high AI findings past due date | 0 |
| Control | % MCP traffic through gateway | Rising to > 90% |
| Control | Agents with shared/admin credentials | 0 |
| Detection | Mean time to detect / contain AI incidents | Falling |
| People | % staff completed AI literacy training (EU AI Act Art. 4) | > 90% |
| Cost | AI spend vs. budget; anomalies investigated | Within 10% |

### 25.3.2 Programme maturity model

| Level | Name | Description |
|---|---|---|
| **1** | Initial | AI used ad hoc; no inventory; security consulted occasionally |
| **2** | Developing | Policy published; inventory started; basic vendor checks |
| **3** | Defined | SAIDL gates in use; Control Cards applied; testing before release |
| **4** | Managed | Metrics tracked; central monitoring; gateway; regular red teaming; ISO 42001-aligned AIMS |
| **5** | Optimising | Continuous improvement; automated controls; contributes to industry standards |

### 25.3.3 One-page board report template

```
 ┌──────────────────── AI SECURITY & GOVERNANCE — QUARTERLY ───────────────────┐
 │ 1. HEADLINE      "AI risk is WITHIN appetite / ABOVE appetite because…"     │
 │ 2. AI FOOTPRINT  # AI systems · # agents · # MCP servers · # high-risk      │
 │ 3. TOP 5 RISKS   risk · trend ▲▼ · owner · action · due date               │
 │ 4. KRIs          traffic lights vs. thresholds (Chapter 31)                 │
 │ 5. INCIDENTS     count · severity · lessons learned                         │
 │ 6. REGULATION    EU AI Act milestones · ISO 42001 status · new obligations  │
 │ 7. DECISIONS     what we need from the board (budget, risk acceptance)      │
 └─────────────────────────────────────────────────────────────────────────────┘
                 Figure 25.3: Board report on one page
```

---

## 25.4 The 30/60/90-Day Roadmap for CISOs

| Days | Actions | Output |
|---|---|---|
| **1–30: See it** | Discover AI use (SaaS, APIs, keys, OAuth consents, MCP configs, agents); create inventory; name an AI security lead; publish interim acceptable-use guidance; block highest-risk uses (unapproved data to public AI, unknown MCP servers with write access) | Inventory v1; interim policy; top-10 risk list |
| **31–60: Control it** | Adopt SAIDL gates G0–G4; risk-tier existing systems; threat-model the top 3; move AI keys to vaults; start vendor reviews; set budgets and alerts; start AI literacy training | Gates live; 3 threat models; vendor list; training launched |
| **61–90: Prove it** | Test top systems (Chapter 29); fix critical findings; deploy logging/tracing to SIEM; define KRIs; first board report; plan ISO 42001 gap assessment and MCP gateway | Test reports; KRIs; board report; 12-month plan |

**Beyond 90 days:** MCP gateway and Zero Trust (Chapter 24); ISO/IEC 42001 AI management system; EU AI Act readiness for any high-risk systems (Annex III obligations from 2 December 2027 under the Digital Omnibus timetable; verify the final dates); regular red teaming; maturity level 4.

### Roles (RACI summary)

| Activity | CISO | AI/Eng lead | Data/Privacy | Legal/Compliance | Business owner | Internal audit |
|---|---|---|---|---|---|---|
| AI security policy | **A** | C | C | C | I | I |
| Inventory | A | **R** | C | I | R | I |
| Threat model / gates | A | **R** | C | C | C | I |
| Risk acceptance | C | C | C | C | **A** | I |
| Regulatory classification | C | C | C | **A/R** | C | I |
| Independent assurance | I | I | I | I | I | **A/R** |

*R = Responsible, A = Accountable, C = Consulted, I = Informed.*

---

## 25.5 Component Control Card 25.1: AI Security Programme

```
 ┌──────────────────────── COMPONENT CONTROL CARD 25.1 ─────────────────────────┐
 │ COMPONENT: AI security programme (organisation-wide)        LAYERS: L8 + all │
 │  Inventory → risk tier → SAIDL gates G0–G5 → threat models → controls (Ch.27)│
 │  → testing (Ch.29) → monitoring (Ch.19) → metrics/KRIs → board report        │
 └──────────────────────────────────────────────────────────────────────────────┘
```

**Control requirement (one sentence):** *The organisation must run a governed AI security programme with an accountable owner, a complete AI inventory, risk-tiered lifecycle gates including threat modelling and testing, defined metrics and KRIs, and regular reporting to senior leadership.*

| # | Secure configuration baseline | Level |
|---|---|---|
| 1 | Named accountable executive and AI security lead | **Must** |
| 2 | AI policy and acceptable-use standard | **Must** |
| 3 | AI inventory with discovery process | **Must** |
| 4 | Risk tiering and SAIDL gates G0–G5 | **Must** |
| 5 | Threat models for medium-tier and above | **Must** |
| 6 | Pre-release security testing proportional to tier | **Must** |
| 7 | AI literacy training for staff | **Must** (EU AI Act Art. 4 where applicable) |
| 8 | Metrics, KRIs and quarterly leadership reporting | **Should** |
| 9 | Vendor AI risk process | **Must** |
| 10 | Maturity self-assessment annually | **Should** |
| 11 | ISO/IEC 42001-aligned management system | **Nice-to-have** (Should for AI providers) |
| 12 | Independent assurance (internal audit / external) | **Should** |

**Framework mapping**

| Framework | Mapping |
|---|---|
| NIST AI RMF | GOVERN 1–6 (whole function); MAP 1; MANAGE 1 |
| NIST CSF 2.0 | GOVERN function (GV.OC, GV.RM, GV.RR, GV.PO, GV.OV, GV.SC) |
| ISO/IEC 42001 | Clauses 4–10; Annex A.2 policies, A.3 organisation, A.5 impact assessment |
| ISO/IEC 27001:2022 | Clauses 5, 6, 9; A.5.1 policies; A.5.2 roles; A.5.8 security in project management |
| NIST SP 800-53 Rev. 5 | PM family (programme management), PL-2, RA-3, SA-3 (SDLC), SA-8, SA-11, AT-2 |
| CSA AICM v1.1 | Governance, Risk & Compliance; Human Resources (training) |
| EU AI Act | Art. 4 (AI literacy), Art. 9 (risk management), Art. 17 (QMS), Art. 26 (deployers), Art. 27 (FRIA) |

**🎯 Pentester view:** Is testing a mandatory gate with fix deadlines? Are re-tests triggered on change?
**📋 Auditor view:** Policy, inventory, gate records, threat models, test reports, metrics, board minutes.
**⚖️ Risk view:** *"Because AI systems can go live without security gates, high-risk weaknesses may reach production unassessed."* KRIs: systems live without gate records; overdue findings; inventory coverage.

---

## Key Takeaways & Cheat Sheet

```
 ╔══════════════════════════════════════════════════════════════════════════╗
 ║                CHAPTER 25: KEY TAKEAWAYS & CHEAT SHEET                   ║
 ╠══════════════════════════════════════════════════════════════════════════╣
 ║ 1. Threat model with 4 questions + STRIDE + OWASP/ATLAS lists.           ║
 ║ 2. Worked example: the critical risks were confused deputy and the       ║
 ║    lethal trifecta — fixed in CODE and DESIGN, not prompts.              ║
 ║ 3. SAIDL gates G0–G5, depth set by risk tier.                            ║
 ║ 4. Measure coverage, assurance, control, detection, people, cost.        ║
 ║ 5. Board report on one page: headline, top risks, KRIs, decisions.       ║
 ║ 6. 30/60/90: SEE it → CONTROL it → PROVE it.                             ║
 ╠══════════════════════════════════════════════════════════════════════════╣
 ║ CHECKLIST                                                                ║
 ║ [ ] Accountable exec + AI sec lead  [ ] Policy + acceptable use          ║
 ║ [ ] Inventory + discovery           [ ] Risk tiering + gates             ║
 ║ [ ] Threat models                   [ ] Pre-release testing              ║
 ║ [ ] AI literacy training            [ ] KRIs + board report              ║
 ║ [ ] Vendor AI risk                  [ ] Maturity assessment              ║
 ╠══════════════════════════════════════════════════════════════════════════╣
 ║ FRAMEWORK MAPPING ROW                                                    ║
 ║ NIST AI RMF GOVERN · NIST CSF 2.0 GV · ISO 42001 Cl. 4–10 · ISO 27001    ║
 ║ A.5.1/A.5.8 · 800-53 PM/SA-3/SA-11/AT-2 · EU AI Act Art. 4, 9, 17, 26, 27║
 ╚══════════════════════════════════════════════════════════════════════════╝
```

---

## Coming Up: Part 6

The rest of the book is the **Control Reference**: built for looking things up on the job.

## References (Chapter 25)

1. A. Shostack, *Threat Modeling: Designing for Security*, Wiley, 2014 (four-question frame; STRIDE origin at Microsoft).
2. Threat Modeling Manifesto, 2020.
3. NIST AI RMF 1.0; NIST CSF 2.0 (Feb 2024).
4. ISO/IEC 42001:2023; ISO/IEC 27001:2022.
5. EU AI Act Art. 4, 9, 17, 26, 27; Digital Omnibus timetable (verify final).
6. NIST SP 800-53 Rev. 5.

## Figure Briefs (Chapter 25)

| Figure | Content | Style note |
|---|---|---|
| 25.0 | Blueprint with eight floors | Full page |
| 25.1 | HelpDesk Copilot system diagram | Trust boundaries as dashed red lines |
| 25.2 | SAIDL with six gates | Pipeline with gate icons |
| 25.3 | One-page board report | Mock dashboard |
| Card 25.1 | Card header | Reuse template |

## Originality Check (Chapter 25), 6 Dec 2026

| Item | Result | Action |
|---|---|---|
| HelpDesk Copilot worked example, SAIDL gates, metrics, maturity model, 30/60/90 roadmap | Written from scratch for this book; fictional example | Keep |
| Four-question frame, STRIDE | Not ours: credited to Shostack / Microsoft / Threat Modeling Manifesto | Credited |
| Board report template | Our own layout | Keep |
