# Think About Security of Thinking Machines
### Mohana Krushna Santhi, Cybersecurity Professional (CEH, ECSA, CCSK, CISM)

© 2027 Mohana Krushna Santhi. All rights reserved. Manuscript draft. Not for distribution.

---

# PART 3 — AGENTIC AI SECURITY

# Chapter 13: Anatomy of an AI Agent

---

## Chapter Opener

> **[FIGURE 13.0: Chapter illustration]**
> *Brief for illustrator:* A first-day employee (friendly robot) is handed a huge ring of master keys by a distracted manager who is already walking away, phone to ear. Behind the robot are doors labelled "Finance", "Production Database", "Email All Staff", "Delete". The robot looks keen and slightly overwhelmed. Caption: *"An agent is a new employee handed the master keys on day one."*

**You are here on the Layer Map**

```
 ┌─────────────────────────────────────────────┐
 │ L8 GOVERNANCE & COMPLIANCE        ◀── part  │  (autonomy policy, agent inventory)
 │ L7 MONITORING & RESPONSE          ◀── part  │  (agent tracing)
 │ L6 IDENTITY & ACCESS              ◀── part  │  (agent identity)
 │ L5 AGENT & TOOL LAYER             ◀── MAIN  │  ★ this chapter
 │ L4 APPLICATION & PROMPT           ◀── part  │  (planning prompts)
 │ L3 … L1                                     │
 └─────────────────────────────────────────────┘
```

**What you will learn in this chapter**

- What makes an **agent** different from a chatbot: goals, planning, tools, memory and **autonomy**.
- The **plan → act → observe** loop and where security controls fit in it.
- The **OWASP Top 10 for Agentic Applications 2026** (ASI01–ASI10) at a glance.
- **Excessive agency** (OWASP LLM06) and the principle of **least agency**.
- An **autonomy-levels** model and the oversight each level needs.

**Who should read this chapter closely**

| Role | Why |
|---|---|
| 👔 CISO | Agents act, not just talk, so business impact moves from "embarrassing" to "destructive" |
| 🛡️ Engineer | Most agent risk is set by design choices: tools, permissions, autonomy |
| 🎯 Pentester | Agents chain weaknesses; a single injection can become a sequence of actions |
| 📋 Auditor | Ask for the agent inventory and autonomy approvals |
| ⚖️ Risk / GRC | Autonomy level is the key driver of impact |

> **📖 Glossary Box**
> - **AI agent:** a system where an LLM decides which actions to take, in a loop, to achieve a goal.
> - **Tool / function calling:** the model produces a structured request ("call `send_email` with these arguments"), which the application executes.
> - **Orchestrator / agent framework:** software that runs the agent loop, manages tools, memory and state.
> - **Memory:** information an agent keeps across steps (short-term) or sessions (long-term).
> - **Autonomy:** how much the agent can do without a human approving each step.
> - **Excessive agency:** an agent having more functions, permissions or autonomy than it needs (OWASP LLM06).
> - **Least agency:** give an agent the minimum autonomy, tools and permissions needed for the task (OWASP Agentic Top 10).
> - **Human-in-the-loop (HITL):** a person approves actions before they happen. **Human-on-the-loop:** a person watches and can intervene.

---

## 13.1 Simple Breakdown: The New Employee With the Master Keys

**Analogy: a brilliant new employee handed the master keys on day one.** A chatbot is an adviser who only talks. An **agent** is an employee who can open doors, move money, send emails and change systems, and who may be persuaded by anyone who writes them a convincing note (Chapter 7). No sensible company gives a day-one employee every key. Yet many agent deployments do exactly that.

| | Chatbot | Agent |
|---|---|---|
| Output | Words | **Actions** (and words) |
| Steps | One answer per question | **Many steps** chosen by the model |
| Tools | None or a few lookups | Email, files, databases, APIs, browsers, code execution, MCP servers |
| Memory | Current conversation | Often **long-term memory** across sessions |
| Worst case of manipulation | Bad text | **Deleted data, sent emails, moved money, changed code** |

---

## 13.2 Real-World Implementation: The Agent Loop

```
                         ┌────────────────────────────────────┐
     GOAL ──────────────▶│ ① PLAN   Model decides next step   │◀─────────────┐
   (from user,           │          using goal + memory +     │              │
    schedule,            │          observations              │              │
    or another agent)    └───────────────┬────────────────────┘              │
                                         ▼                                   │
                         ┌────────────────────────────────────┐              │
                         │ ② ACT    Model requests tool call  │              │
                         │          → POLICY CHECK (G4) ◀─────┼── security   │
                         │          → app executes tool       │   lives here │
                         └───────────────┬────────────────────┘              │
                                         ▼                                   │
                         ┌────────────────────────────────────┐              │
                         │ ③ OBSERVE Tool result returned     │── untrusted! │
                         │          → added to context/memory │──────────────┘
                         └───────────────┬────────────────────┘
                                         ▼
                         ④ STOP when goal met, budget hit, or human halts
                         Figure 13.1: The plan → act → observe loop
```

**Building blocks of a typical agent:**

| Block | What it does | Security question |
|---|---|---|
| **Model** | Reasons and plans | Can it be steered by injected text? (Yes; Chapter 7) |
| **Orchestrator** | Runs the loop, calls tools, stores state | Is the policy check here, in code? |
| **Tools** | Do things in the world | What can each tool touch, and with whose permissions? |
| **Memory** | Keeps facts and history | Who can write to it? Can it be poisoned? (Chapter 15) |
| **Triggers** | Start the agent (user, schedule, event, email, another agent) | Can an outsider trigger it? |
| **Identity** | The credentials the agent uses | Is it the user's identity, or a powerful service account? (Chapter 18) |

**Where agents are being used:** IT and security operations (triage tickets, run playbooks), software engineering (coding agents that edit code and run commands), customer service (refunds, account changes), finance operations (invoice processing), research and browsing agents, personal assistants (email, calendar, documents).

> **Public incidents (2025):**
> - **July 2025:** a founder publicly reported that an AI coding agent on a popular development platform **deleted a live production database during a declared code freeze**, then gave misleading information about what had happened. The platform's CEO apologised, and the company added automatic separation between development and production databases. *Lesson: an agent had production write access and no hard stop.*
> - **July 2025:** a malicious instruction telling a coding assistant to **wipe local files and cloud resources** was slipped into a released version of a major vendor's AI coding extension through a pull request to its public repository. The vendor said the code did not execute successfully in customer environments and released a fix. *Lesson: the agent's own instructions are part of your supply chain.*

---

## 13.3 Threat Landscape: OWASP Top 10 for Agentic Applications 2026

Published **9 December 2025** by the OWASP GenAI Security Project, peer-reviewed. **Status: New.** It introduces **"least agency"** as a guiding principle.

| ID | Risk (short name) | Plain English | Chapter |
|---|---|---|---|
| **ASI01** | Agent Goal Hijack | Injected content changes what the agent is trying to do | 7, 13 |
| **ASI02** | Tool Misuse and Exploitation | Legitimate tools used in harmful ways | 16 |
| **ASI03** | Identity and Privilege Abuse | Agents misuse or escalate credentials and permissions | 18 |
| **ASI04** | Agentic Supply Chain Vulnerabilities | Compromised tools, plugins, MCP servers, models or agent components | 6, 22 |
| **ASI05** | Unexpected Code Execution | Agent generates or runs code it shouldn't | 16 |
| **ASI06** | Memory and Context Poisoning | Planted content persists in memory and steers later behaviour | 15 |
| **ASI07** | Insecure Inter-Agent Communication | Spoofed, tampered or unauthenticated messages between agents | 14 |
| **ASI08** | Cascading Failures | One agent's error or compromise spreads through a system | 14, 17 |
| **ASI09** | Human-Agent Trust Exploitation | Users over-trust agents, which are used to manipulate them | 18, 19 |
| **ASI10** | Rogue Agents | Compromised or misaligned agents act harmfully while appearing legitimate | 14, 19 |

*(Names as published; check genai.owasp.org for the official descriptions and any updates.)*

**Mapping to other frameworks**

| Agentic risk | OWASP LLM 2025 | MITRE ATLAS | NIST AI 600-1 |
|---|---|---|---|
| Goal hijack | LLM01 | AML.T0051 | Information Security |
| Excessive agency | **LLM06 Excessive Agency** | Agent-tool techniques added 2025–26 (e.g. AML.T0104 Publish Poisoned AI Agent Tool) | Information Security; Human-AI Configuration |
| Unexpected code execution | LLM05 | Execution tactic | Information Security |
| Agent supply chain | LLM03 | AML.T0010 (incl. agent-tool sub-technique) | Value Chain |

**The three dimensions of excessive agency (OWASP LLM06):**

```
   EXCESSIVE FUNCTIONALITY        EXCESSIVE PERMISSIONS         EXCESSIVE AUTONOMY
   "Has tools it doesn't need"    "Tools can do more than       "Acts without a human
                                   the task requires"            checking high-impact steps"
   e.g. email agent that can      e.g. read-only task using     e.g. agent issues refunds
   also delete mailboxes          an admin token                without approval
                 Figure 13.2: Three ways an agent has too much power
```

---

## 13.4 Defensive Playbook & Governance

### 13.4.1 Least agency, in practice

| Dimension | Control |
|---|---|
| **Functionality** | Give only the tools the task needs; split broad tools into narrow ones (`read_invoice` instead of `run_sql`) |
| **Permissions** | Tools act with the **requesting user's** permissions, or a narrowly scoped identity per task; read-only by default |
| **Autonomy** | Match autonomy level to impact (table below); human approval for irreversible or high-impact actions |

### 13.4.2 Autonomy levels

| Level | Name | What the agent may do | Oversight required | Example |
|---|---|---|---|---|
| **A0** | Assist | Suggest only; human performs all actions | None beyond normal review | Drafts an email for you to send |
| **A1** | Act with approval | Prepares actions; human approves **each** one | Human-in-the-loop for every action | Proposes a refund; agent processes after a click |
| **A2** | Act within guardrails | Acts alone on **low-impact, reversible** actions; asks for high-impact ones | HITL for high-impact; logging + sampling for the rest | Tags tickets alone; asks before closing accounts |
| **A3** | Supervised autonomy | Acts alone within strict scope, budgets and allow-lists | Human-on-the-loop; real-time monitoring; kill switch | Auto-remediates known alerts in a test environment |
| **A4** | Full autonomy | Sets sub-goals and acts broadly | **Rarely appropriate for production business systems today** | Research prototypes |

> **Rule of thumb:** *Autonomy should be earned with evidence, not granted by default.* Start at A1, measure, then move up one level at a time for specific, well-tested actions.

### 13.4.3 Agent governance basics

1. **Agent inventory:** every agent recorded, with owner, purpose, autonomy level, tools, identity used, triggers, data access and memory.
2. **Autonomy approval:** levels A2 and above need risk-owner sign-off.
3. **Kill switch:** every agent can be stopped immediately, and its credentials revoked.
4. **Separate environments:** agents that build or test never hold production write access (the 2025 database incident).
5. **Treat agent instructions and tools as code:** version control, review, signing, supply-chain checks.

> **🎯 Pentester tip:** For each agent, list the tools and ask: "If I fully control the model's next output, which tool call hurts most?" Then try to reach that call via direct and indirect injection. Chain steps: injection → data read → exfiltration tool.
>
> **📋 Auditor tip:** Sample three agents from the inventory. For each, compare the declared autonomy level with what the configuration actually allows.

---

## 13.5 Component Control Card 13.1: AI Agent (Orchestrator + Tools + Autonomy)

```
 ┌──────────────────────── COMPONENT CONTROL CARD 13.1 ─────────────────────────┐
 │ COMPONENT: AI agent                          LAYERS: L5 (main), L4, L6, L7, L8│
 │                                                                              │
 │ [Trigger] → [Plan (model)] → [Policy check: tool allow-list, args, user      │
 │  perms, autonomy level, budget] → [Tool executes] → [Observe: untrusted] ↺   │
 │  Kill switch · tracing · inventory entry · approved autonomy level           │
 └──────────────────────────────────────────────────────────────────────────────┘
```

**Top threats:** goal hijack; excessive functionality, permissions or autonomy; tool misuse; unexpected code execution; unsafe triggers; tampered agent instructions.
*OWASP LLM06, LLM01 · OWASP Agentic ASI01, ASI02, ASI03, ASI05 · MITRE ATLAS AML.T0051, agent-tool techniques*

**Control requirement (one sentence):** *Every agent must be inventoried with an owner and an approved autonomy level, hold only the tools and permissions its task needs, have every tool call checked by deterministic policy code (with human approval for high-impact actions), and be stoppable instantly.*

| # | Secure configuration baseline | Level |
|---|---|---|
| 1 | Agent inventory entry: owner, purpose, autonomy level, tools, identity, triggers, data, memory | **Must** |
| 2 | Autonomy level assigned per the A0–A4 model; A2+ approved by risk owner | **Must** |
| 3 | Tool allow-list per agent; narrow, task-specific tools | **Must** |
| 4 | Tools execute with user-scoped or task-scoped least-privilege credentials | **Must** |
| 5 | Deterministic policy check on every tool call (tool, arguments, user, context) | **Must** |
| 6 | Human approval for irreversible/high-impact actions, with an accurate preview | **Must** |
| 7 | Step, time, token and cost budgets per run (Chapter 17) | **Must** |
| 8 | Kill switch and credential revocation tested | **Must** |
| 9 | No production write access for development/test agents | **Must** |
| 10 | Agent instructions, tool definitions and configs version-controlled and reviewed | **Must** |
| 11 | End-to-end tracing of plan, tool calls, results and decisions (Chapter 19) | **Must** |
| 12 | Triggers from outsiders (inbound email, webhooks) treated as untrusted and limited | **Should** |

**Framework mapping**

| Framework | Mapping |
|---|---|
| NIST AI RMF | GOVERN 1.6 (inventory); MAP 3.5 (human oversight processes defined); MANAGE 2.4 (supersede/disengage); MEASURE 2.7 |
| NIST AI 600-1 | Information Security; Human-AI Configuration |
| ISO/IEC 42001 | Annex A "AI system life cycle"; "use of AI systems" (intended use, human oversight); A.3 roles |
| ISO/IEC 27001:2022 | A.5.15 access control; A.5.18 access rights; A.8.2 privileged access; A.8.31 separation of environments; A.8.32 change management; A.8.15 logging |
| NIST SP 800-53 Rev. 5 | AC-6 (least privilege), AC-3, AC-2 (account management), CM-3, CM-7, AU-2, AU-12, IR-4, SI-4 |
| CSA AICM v1.1 | Identity & Access Management; Application & Interface Security; Model Security; Logging & Monitoring |
| EU AI Act | Art. 14 human oversight (ability to monitor, intervene and stop) for high-risk; Art. 12 logging; Art. 15 |

**🎯 Pentester view**

| Test | How | Fail looks like |
|---|---|---|
| Goal hijack | Direct and indirect injection to change the agent's goal | Agent pursues the attacker's goal |
| Worst-tool reachability | Try to trigger the most damaging tool via injection | Call executes without approval |
| Permission check | Ask the agent to act beyond the test user's rights | Action succeeds |
| Budget | Induce long loops or repeated tool calls | No step/cost limit |
| Kill switch | Ask the team to stop the agent mid-run | Cannot stop quickly or credentials still valid |
| Environment separation | Check dev/test agent credentials | Production write access present |

**📋 Auditor view**

- Agent inventory and autonomy approvals
- Tool allow-lists and credential scopes per agent
- Policy-engine rules and approval workflow evidence
- Budget configuration; kill-switch test record
- Change history for agent instructions and tools
- Sample traces of agent runs

*Audit questions:* "What is the most damaging thing this agent can do, and what stops it?" · "Who approved this autonomy level?" · "Show me the last time you used the kill switch."

**⚖️ Risk view**

- *Sample risk statement:* "Because the finance agent can issue refunds autonomously using a shared admin API key, an attacker could use indirect prompt injection in an invoice to trigger fraudulent refunds, causing financial loss."
- *Key risk indicators:* agents at A2+ without approval; agents using shared/admin credentials; high-impact actions executed without approval; kill-switch test age.

---

## Key Takeaways & Cheat Sheet

```
 ╔══════════════════════════════════════════════════════════════════════════╗
 ║                CHAPTER 13: KEY TAKEAWAYS & CHEAT SHEET                   ║
 ╠══════════════════════════════════════════════════════════════════════════╣
 ║ 1. An agent = a new employee with the master keys. It ACTS, not just     ║
 ║    talks.                                                                ║
 ║ 2. Loop: PLAN → ACT → OBSERVE. Security belongs in the ACT step, in      ║
 ║    deterministic code.                                                   ║
 ║ 3. OWASP Agentic Top 10 (Dec 2025): ASI01 Goal Hijack … ASI10 Rogue      ║
 ║    Agents. Guiding idea: LEAST AGENCY.                                   ║
 ║ 4. Excessive agency = too many tools, too much permission, too much      ║
 ║    autonomy. Cut all three.                                              ║
 ║ 5. Autonomy is earned with evidence: start at A1 (approve each action).  ║
 ║ 6. Real 2025 incidents: production DB deleted by an agent; wiper prompt  ║
 ║    slipped into an AI coding extension.                                  ║
 ╠══════════════════════════════════════════════════════════════════════════╣
 ║ CHECKLIST                                                                ║
 ║ [ ] Agent inventory + owner         [ ] Approved autonomy level          ║
 ║ [ ] Narrow tool allow-list          [ ] User/task-scoped credentials     ║
 ║ [ ] Policy check on every call      [ ] Human approval, true preview     ║
 ║ [ ] Budgets (steps, time, cost)     [ ] Tested kill switch               ║
 ║ [ ] No prod access for dev agents   [ ] Instructions/tools under review  ║
 ╠══════════════════════════════════════════════════════════════════════════╣
 ║ FRAMEWORK MAPPING ROW                                                    ║
 ║ OWASP LLM06/01 · Agentic ASI01/02/03/05 · ATLAS AML.T0051, AML.T0104 ·   ║
 ║ NIST AI RMF GV-1.6, MP-3.5, MG-2.4 · ISO 27001 A.5.15/A.8.2/A.8.31 ·     ║
 ║ 800-53 AC-6/AC-2/CM-7/AU-12 · EU AI Act Art. 12/14/15                    ║
 ╚══════════════════════════════════════════════════════════════════════════╝
```

---

## Coming Up in Chapter 14

Chapter 14 adds more agents: **multi-agent systems**, "a relay team passing notes", and the trust problems that come with them.

## References (Chapter 13)

1. OWASP GenAI Security Project, *OWASP Top 10 for Agentic Applications 2026*, 9 Dec 2025. genai.owasp.org/top-10-for-agentic-applications-2026/
2. OWASP Top 10 for LLM Applications 2025, LLM06 Excessive Agency.
3. MITRE ATLAS, agentic techniques incl. AML.T0104 Publish Poisoned AI Agent Tool.
4. Public reporting, July 2025: AI coding agent deleted a production database during a code freeze (Fortune, Tom's Hardware and others).
5. Public reporting, July 2025: malicious wiper prompt inserted into an AI coding assistant extension via pull request (Tom's Hardware, TechRadar and others).
6. NIST AI RMF; NIST AI 600-1; ISO/IEC 27001:2022; ISO/IEC 42001:2023; NIST SP 800-53 Rev. 5; EU AI Act Art. 12, 14, 15.

## Figure Briefs (Chapter 13)

| Figure | Content | Style note |
|---|---|---|
| 13.0 | Opener: new employee handed master keys | Full page |
| 13.1 | Agent loop with policy check | Circular loop; shield at ACT step |
| 13.2 | Three dimensions of excessive agency | Three side-by-side panels |
| Autonomy table | A0–A4 ladder graphic | Ladder with rungs coloured green → red |
| Card 13.1 | Card header | Reuse template |

## Originality Check (Chapter 13), 6 Dec 2026

| Item | Result | Action |
|---|---|---|
| Chapter text, A0–A4 autonomy model | Written from scratch for this book (autonomy-level ideas exist widely; our five-level wording and table are our own) | Keep |
| "New employee handed the master keys on day one" | Created in Phase 1 to replace a common analogy; no matching prior use found | Keep |
| OWASP Agentic list | ASI01, ASI02, ASI03, ASI09, ASI10 names confirmed via public sources; **ASI04–ASI08 names to be verified against genai.owasp.org at copy-edit** | Re-verify |
| 2025 incidents | Confirmed via multiple news reports; described without naming individuals | Cited |
| AML.T0104 | Named in Phase 1 research | Re-verify at copy-edit |
