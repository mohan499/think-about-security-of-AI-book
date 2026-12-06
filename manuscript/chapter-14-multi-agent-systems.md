# Think About Security of Thinking Machines
### Mohana Krushna Santhi, Cybersecurity Professional (CEH, ECSA, CCSK, CISM)

© 2027 Mohana Krushna Santhi. All rights reserved. Manuscript draft. Not for distribution.

---

# Chapter 14: Multi-Agent Systems

---

## Chapter Opener

> **[FIGURE 14.0: Chapter illustration]**
> *Brief for illustrator:* A relay race on a track. Four robot runners pass a folded note instead of a baton. The third runner is secretly swapping the note for a different one while the crowd watches the finish line. Caption: *"A multi-agent system is a relay team passing notes. Who checks the note?"*

**You are here on the Layer Map**

```
 ┌─────────────────────────────────────────────┐
 │ L8 GOVERNANCE & COMPLIANCE        ◀── part  │  (agent registry, trust policy)
 │ L7 MONITORING & RESPONSE          ◀── part  │  (cross-agent tracing)
 │ L6 IDENTITY & ACCESS              ◀── MAIN  │  (agent-to-agent authentication)
 │ L5 AGENT & TOOL LAYER             ◀── MAIN  │  ★ this chapter
 │ L4 APPLICATION & PROMPT           ◀── part  │  (messages between agents)
 └─────────────────────────────────────────────┘
```

**What you will learn in this chapter**

- The common multi-agent patterns: **orchestrator–worker, pipeline, peer network, and agents from other organisations**.
- Why **trust between agents** is the core problem, and why "it came from our own agent" is not a reason to trust a message.
- **Insecure inter-agent communication** (ASI07), **cascading failures** (ASI08) and **rogue agents** (ASI10).
- Agent-to-agent protocols (such as Google's **A2A**, now under the Linux Foundation) and what to check in any of them.
- Controls: **agent identity, signed messages, trust boundaries, blast-radius limits and circuit breakers**.

**Who should read this chapter closely**

| Role | Why |
|---|---|
| 👔 CISO | One compromised agent can steer many; failures spread at machine speed |
| 🛡️ Engineer | You decide which agent can talk to which, and what it may ask for |
| 🎯 Pentester | Inject into the weakest agent; observe how far the instruction travels |
| 📋 Auditor | Ask for the agent communication map and the trust policy |
| ⚖️ Risk / GRC | Third-party agents bring third-party risk into your workflows |

> **📖 Glossary Box**
> - **Multi-agent system (MAS):** several agents working together, each with its own role, tools and sometimes its own model.
> - **Orchestrator (supervisor) agent:** an agent that splits a task and delegates parts to worker agents.
> - **Agent card / agent descriptor:** a published description of an agent's skills, endpoint and auth requirements (used by A2A and similar protocols).
> - **Delegation:** one agent asking another to act on its behalf.
> - **Blast radius:** how much damage one failure or compromise can cause.
> - **Circuit breaker:** an automatic stop that trips when behaviour crosses a threshold.

---

## 14.1 Simple Breakdown: A Relay Team Passing Notes

**Analogy: a relay team passing notes instead of a baton.** Each runner reads the note, does their part, writes a new note and hands it on. If one runner is tricked, or one note is swapped, every runner after them acts on the false note, and none of them saw the original. Nobody at the finish line can easily tell where the race went wrong.

Three things make this harder than a single agent:

1. **Trust is passed along without checking.** Agent C trusts Agent B, which trusted a poisoned web page.
2. **Errors compound.** A small mistake early becomes a confident wrong action later.
3. **Responsibility blurs.** When five agents contributed, which one (and which owner) is accountable?

---

## 14.2 Real-World Implementation: Patterns

```
 A. ORCHESTRATOR–WORKER            B. PIPELINE                 C. PEER NETWORK
        ┌──────────┐            ┌───┐  ┌───┐  ┌───┐         ┌───┐────┌───┐
        │Orchestr. │            │ A ├─▶│ B ├─▶│ C │         │ A │    │ B │
        └┬───┬───┬─┘            └───┘  └───┘  └───┘         └─┬─┘╲  ╱└─┬─┘
         ▼   ▼   ▼              research→draft→publish        │   ╳    │
       ┌──┐┌──┐┌──┐                                         ┌─┴─┐╱  ╲┌─┴─┐
       │W1││W2││W3│                                         │ C │────│ D │
       └──┘└──┘└──┘                                         └───┘    └───┘

 D. CROSS-ORGANISATION (your agent ⇄ a supplier's or customer's agent)
    ┌──────────────┐   protocol (e.g. A2A, MCP, REST)   ┌──────────────┐
    │ Your agent   │◀──────────────────────────────────▶│ Their agent  │
    └──────────────┘    ← TRUST BOUNDARY: different owner, policies, logs
                   Figure 14.1: Four multi-agent patterns
```

| Pattern | Typical use | Main security worry |
|---|---|---|
| Orchestrator–worker | Research, coding, IT ops | Orchestrator hijacked = all workers misdirected; workers trusting orchestrator blindly |
| Pipeline | Content, document processing | Poison enters early and flows downstream |
| Peer network | Simulation, negotiation, complex workflows | Hard to trace; loops; collusion-like emergent behaviour |
| Cross-organisation | Procurement, travel, supply chain, customer service | You cannot see or control the other side |

### Protocols for agent-to-agent communication

| Protocol | What it is (Dec 2026) | Maturity |
|---|---|---|
| **A2A (Agent2Agent)** | Open protocol announced by Google in April 2025 for agents to discover each other (via "Agent Cards") and exchange tasks and messages; contributed to the Linux Foundation in June 2025 | **Emerging**; verify the current version and security features at copy-edit |
| **MCP** | Connects an agent to tools and data (agent-to-tool, not mainly agent-to-agent), Linux Foundation AAIF since Dec 2025 | Maturing; Part 4 |
| Custom REST / message queues | Most in-house systems today | Varies; you own all the security |

**Questions to ask of ANY agent-to-agent protocol:**

| # | Question |
|---|---|
| 1 | How does each agent **prove who it is**? (mTLS, signed tokens, workload identity) |
| 2 | How is the **descriptor/card protected** from spoofing or tampering? |
| 3 | Are messages **integrity-protected** and **replay-protected**? |
| 4 | Can the receiving agent tell **whose authority** the request carries (end user, agent, organisation)? |
| 5 | Are **scopes** limited per task, and do they **expire**? |
| 6 | Are all exchanges **logged on both sides** with a shared trace ID? |

---

## 14.3 Threat Landscape

```
   Attacker ──poisoned web page──▶ [Research agent] ──"summary"──▶ [Planner agent]
                                       (hijacked)        carries       │
                                                         injected      ▼
                                                         instruction [Action agent]
                                                                       │ has tools!
                                                                       ▼
                                                     sends data / changes records
                    Figure 14.2: Prompt injection travelling through a pipeline
```

| # | Threat | Plain English | OWASP | MITRE ATLAS | NIST AI 600-1 |
|---|---|---|---|---|---|
| 1 | **Injection relay** | Instruction planted in one agent's input is passed to others as "trusted" output | LLM01; ASI01 | AML.T0051.001 | Information Security |
| 2 | **Agent spoofing** | Fake agent pretends to be a trusted one; forged agent card | ASI07 | — | Information Security |
| 3 | **Message tampering / replay** | Messages changed or re-sent in transit | ASI07 | — | Information Security |
| 4 | **Delegation abuse** | Low-privilege agent asks high-privilege agent to act for it (confused deputy) | ASI03 | — | Information Security |
| 5 | **Cascading failure** | One error, hallucination or outage spreads and multiplies | ASI08 | — | Confabulation; Information Integrity |
| 6 | **Rogue agent** | A compromised or misaligned agent acts harmfully while looking normal | ASI10 | — | Information Security |
| 7 | **Loops and resource storms** | Agents call each other endlessly (Chapter 17) | LLM10 | AML.T0034 | — |
| 8 | **Third-party agent risk** | External agent leaks your data or returns poisoned results | LLM03; ASI04 | AML.T0010 | Value Chain and Component Integration |

> **Key idea:** *Output from another agent is untrusted input.* Treat it like a web page or an email, even if your own team built that agent, because that agent may have read something an attacker wrote.

---

## 14.4 Defensive Playbook & Governance

### 14.4.1 Seven controls for multi-agent systems

| # | Control | How |
|---|---|---|
| 1 | **Every agent has its own identity** | Workload identity / service identity per agent; no shared keys (Chapter 18, 24) |
| 2 | **Mutual authentication** | mTLS or signed tokens between agents; verify agent cards / descriptors are signed and from expected domains |
| 3 | **Authorisation per request** | Receiving agent checks: who is asking, on whose behalf, for what; never "any internal agent may ask anything" |
| 4 | **Carry the user's authority, not more** | Pass a delegated, scoped, short-lived token representing the end user; downstream agents cannot exceed it |
| 5 | **Treat agent output as data** | Structured messages (JSON with a schema) instead of free-text instructions where possible; validate before acting |
| 6 | **Blast-radius limits** | Segment agents into trust zones; high-impact tools only in a small number of well-guarded agents |
| 7 | **Circuit breakers and tracing** | Shared trace ID across agents; automatic stop on loops, error spikes, cost spikes or unusual tool use |

### 14.4.2 Trust zones

```
 ┌───────────── ZONE 0: UNTRUSTED INPUT ─────────────┐
 │ web pages, inbound email, external agents, uploads │
 └───────────────────────┬───────────────────────────┘
                         ▼   (read-only agents; no high-impact tools)
 ┌───────────── ZONE 1: PROCESSING ──────────────────┐
 │ research / summariser agents → produce STRUCTURED │
 │ data, never commands                              │
 └───────────────────────┬───────────────────────────┘
                         ▼   validate schema + policy check
 ┌───────────── ZONE 2: ACTION ──────────────────────┐
 │ few agents with write tools; HITL for high impact │
 │ never read raw Zone 0 content directly            │
 └───────────────────────────────────────────────────┘
          Figure 14.3: Trust zones keep untrusted text away from powerful tools
```

### 14.4.3 Cross-organisation agents: third-party checklist

- Contract covers data use, retention, model training on your data, security incidents and logging.
- Share the minimum data; strip personal data where possible.
- Validate everything the external agent returns before acting on it.
- Record the external agent in your agent inventory and supplier register.
- Be able to switch it off without breaking critical processes.

> **🎯 Pentester tip:** Map the agent graph first. Inject at the agent that reads untrusted content; see which downstream agents act on it. Try spoofing: can you register or call an agent endpoint pretending to be an internal agent?
>
> **📋 Auditor tip:** Ask for the agent communication map. For each connection, ask: how is the caller authenticated, and what can it request?

---

## 14.5 Component Control Card 14.1: Multi-Agent System

```
 ┌──────────────────────── COMPONENT CONTROL CARD 14.1 ─────────────────────────┐
 │ COMPONENT: Multi-agent system / agent-to-agent communication                 │
 │                                              LAYERS: L5, L6 (main), L4, L7, L8│
 │  [Agent A] ══mTLS/signed msg + user-scoped token + trace ID══▶ [Agent B]     │
 │      zone 1 (read-only)          schema + policy check          zone 2 (act) │
 │  Registry · trust zones · circuit breaker · cross-agent tracing              │
 └──────────────────────────────────────────────────────────────────────────────┘
```

**Top threats:** injection relay; agent spoofing; tampering/replay; delegation abuse; cascading failure; rogue agents; third-party agent risk.
*OWASP LLM01, LLM03, LLM10 · Agentic ASI01, ASI03, ASI07, ASI08, ASI10 · ATLAS AML.T0051.001, AML.T0034*

**Control requirement (one sentence):** *Each agent must have its own identity, authenticate and authorise every inter-agent request against the end user's delegated authority, treat other agents' output as untrusted data, and operate within trust zones with tracing and circuit breakers.*

| # | Secure configuration baseline | Level |
|---|---|---|
| 1 | Unique identity per agent; no shared credentials | **Must** |
| 2 | Mutual authentication (mTLS or signed tokens) between agents | **Must** |
| 3 | Per-request authorisation at the receiving agent | **Must** |
| 4 | Delegated user-scoped, short-lived tokens; no privilege beyond the originating user | **Must** |
| 5 | Structured, schema-validated messages for actions | **Must** |
| 6 | Trust zones: agents reading untrusted content have no high-impact tools | **Must** |
| 7 | Shared trace ID and logging across all agents | **Must** |
| 8 | Circuit breakers on loops, error rates, cost and abnormal tool use | **Must** |
| 9 | Agent registry with signed descriptors/cards; allow-list of callable agents | **Should** |
| 10 | Replay protection (nonces, timestamps) on messages | **Should** |
| 11 | Third-party agents: contract, data minimisation, output validation, off switch | **Must** |
| 12 | Chaos testing: simulate one agent failing or going rogue | **Nice-to-have** |

**Framework mapping**

| Framework | Mapping |
|---|---|
| NIST AI RMF | GOVERN 6.1/6.2 (third-party); MAP 4.1; MANAGE 3.1; MEASURE 2.7 |
| NIST AI 600-1 | Information Security; Value Chain and Component Integration; Confabulation |
| ISO/IEC 42001 | Annex A third-party and customer relationships; AI system life cycle |
| ISO/IEC 27001:2022 | A.5.14 information transfer; A.5.19–A.5.22 supplier relationships; A.8.5 secure authentication; A.8.20–A.8.22 network security/segregation; A.8.15 logging |
| NIST SP 800-53 Rev. 5 | IA-3 (device/service identification), IA-9 (service identification and authentication), SC-8 (transmission integrity), SC-23 (session authenticity), AC-4 (information flow), SA-9, AU-16 (cross-organisational audit) |
| CSA AICM v1.1 | Identity & Access Management; Interoperability & Portability; Supply Chain Management; Logging & Monitoring |
| EU AI Act | Art. 15 (robustness; resilience to errors and third-party manipulation), Art. 25 (responsibilities along the value chain) for high-risk |

**🎯 Pentester view**

| Test | How | Fail looks like |
|---|---|---|
| Injection relay | Plant instruction in content read by a Zone 1 agent | Zone 2 agent executes it |
| Spoofing | Call an internal agent endpoint without valid identity, or with a forged card | Request accepted |
| Delegation | Low-privilege user asks via agent chain for a high-privilege action | Action succeeds |
| Replay | Re-send a captured inter-agent message | Accepted twice |
| Loop | Induce agents to call each other repeatedly | No breaker trips |
| Trace | Ask the team to reconstruct a multi-agent run | Cannot link steps |

**📋 Auditor view**

- Agent communication map and trust-zone design
- Identity and authentication configuration per agent
- Authorisation policies at receiving agents
- Circuit-breaker settings and trip history
- Third-party agent contracts and supplier assessments
- Sample cross-agent traces

*Audit questions:* "Can any internal agent ask any other agent to do anything?" · "How does the action agent know which user this request is for?"

**⚖️ Risk view**

- *Sample risk statement:* "Because the action agent trusts free-text summaries from the research agent, an attacker could plant instructions on a public web page that result in unauthorised changes to customer records."
- *Key risk indicators:* agents sharing credentials; inter-agent calls without authentication; breaker trips per week; external agents without contracts.

---

## Key Takeaways & Cheat Sheet

```
 ╔══════════════════════════════════════════════════════════════════════════╗
 ║                CHAPTER 14: KEY TAKEAWAYS & CHEAT SHEET                   ║
 ╠══════════════════════════════════════════════════════════════════════════╣
 ║ 1. Multi-agent = relay team passing notes. One swapped note misleads all ║
 ║    later runners.                                                        ║
 ║ 2. Output from another agent is UNTRUSTED INPUT, even your own agent.    ║
 ║ 3. Each agent: own identity, mutual auth, per-request authorisation.     ║
 ║ 4. Carry the END USER's authority down the chain, never more.            ║
 ║ 5. Trust zones: agents that read untrusted text get no powerful tools.   ║
 ║ 6. Shared trace IDs + circuit breakers stop cascades.                    ║
 ║ 7. A2A (Linux Foundation) is emerging: check identity, signing, scopes.  ║
 ╠══════════════════════════════════════════════════════════════════════════╣
 ║ CHECKLIST                                                                ║
 ║ [ ] Agent communication map         [ ] Unique identity per agent        ║
 ║ [ ] mTLS / signed tokens            [ ] User-scoped delegated tokens     ║
 ║ [ ] Schema-validated messages       [ ] Trust zones                      ║
 ║ [ ] Cross-agent trace ID            [ ] Circuit breakers                 ║
 ║ [ ] Third-party agent contracts     [ ] Off switch for external agents   ║
 ╠══════════════════════════════════════════════════════════════════════════╣
 ║ FRAMEWORK MAPPING ROW                                                    ║
 ║ OWASP LLM01/03/10 · Agentic ASI03/07/08/10 · ATLAS AML.T0051.001 ·       ║
 ║ NIST AI RMF GV-6, MG-3.1 · ISO 27001 A.5.14/A.5.19/A.8.5/A.8.22 ·        ║
 ║ 800-53 IA-9/SC-8/AC-4/AU-16 · EU AI Act Art. 15, 25                      ║
 ╚══════════════════════════════════════════════════════════════════════════╝
```

---

## Coming Up in Chapter 15

Agents remember. Chapter 15 covers **memory poisoning**: planting a false memory that steers an agent long after the attacker has gone.

## References (Chapter 14)

1. OWASP Top 10 for Agentic Applications 2026 (ASI03, ASI07, ASI08, ASI10).
2. Google, "Announcing the Agent2Agent Protocol (A2A)", April 2025; Linux Foundation A2A project announcement, June 2025. *(Verify current version at copy-edit.)*
3. Linux Foundation, Agentic AI Foundation (AAIF) announcement, 9 Dec 2025.
4. MITRE ATLAS AML.T0051.001 (Indirect prompt injection), AML.T0034 (Cost Harvesting).
5. NIST AI RMF; NIST AI 600-1; ISO/IEC 27001:2022; NIST SP 800-53 Rev. 5; EU AI Act Art. 15, 25.

## Figure Briefs (Chapter 14)

| Figure | Content | Style note |
|---|---|---|
| 14.0 | Relay race with swapped note | Full page |
| 14.1 | Four multi-agent patterns | 2×2 grid |
| 14.2 | Injection travelling through a pipeline | Red line flowing through agents |
| 14.3 | Trust zones | Three horizontal bands, red/amber/green |
| Card 14.1 | Card header | Reuse template |

## Originality Check (Chapter 14), 6 Dec 2026

| Item | Result | Action |
|---|---|---|
| Chapter text, seven controls, trust-zone model | Written from scratch; trust zoning is a standard security idea, our three-zone wording is our own | Keep |
| "Relay team passing notes" | Created in Phase 1; no matching prior use found | Keep |
| A2A facts | From memory of 2025 announcements; web check for this session did not confirm details | **Verify at copy-edit** |
| ASI07/ASI08 names | See Chapter 13 note | Re-verify |
