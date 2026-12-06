# Think About Security of Thinking Machines
### Mohana Krushna Santhi, Cybersecurity Professional (CEH, ECSA, CCSK, CISM)

© 2027 Mohana Krushna Santhi. All rights reserved. Manuscript draft. Not for distribution.

---

# Chapter 19: Governing and Monitoring Agents

---

## Chapter Opener

> **[FIGURE 19.0: Chapter illustration]**
> *Brief for illustrator:* An air-traffic control tower at dusk. Instead of planes, small robot agents fly on glowing flight paths. Controllers watch radar screens showing each agent's path, fuel gauge (budget) and a red "ground all flights" button. Caption: *"Agents need air-traffic control: flight plans, radar, and the power to ground them."*

**You are here on the Layer Map**

```
 ┌─────────────────────────────────────────────┐
 │ L8 GOVERNANCE & COMPLIANCE        ◀── MAIN  │  ★ this chapter
 │ L7 MONITORING & RESPONSE          ◀── MAIN  │  ★ this chapter
 │ L6 IDENTITY & ACCESS              ◀── part  │
 │ L5 AGENT & TOOL LAYER             ◀── part  │
 └─────────────────────────────────────────────┘
```

**What you will learn in this chapter**

- An **agent lifecycle** from idea to retirement, with a security gate at each stage.
- What to **log and trace** for agents, including the **OpenTelemetry GenAI** conventions.
- **Detection use cases** for agent misuse, with example alert logic.
- An **agent incident response playbook**, including the kill switch.
- How agent governance maps to **NIST AI RMF, ISO/IEC 42001 and the EU AI Act**.

**Who should read this chapter closely**

| Role | Why |
|---|---|
| 👔 CISO | This is the operating model for agents at scale |
| 🛡️ Engineer / SOC | Telemetry and detections you must build |
| 🎯 Pentester | Test whether your attacks are detected, not just whether they work |
| 📋 Auditor | Lifecycle gates and logs are your evidence |
| ⚖️ Risk / GRC | Agent risk register and KRIs |

> **📖 Glossary Box**
> - **Trace:** a record of all the steps of one run, linked by a trace ID.
> - **Span:** one step inside a trace (a model call, a tool call).
> - **OpenTelemetry (OTel):** an open standard for collecting traces, metrics and logs; it has **semantic conventions for generative AI** (status: development/experimental; check current version).
> - **SIEM:** security information and event management system where logs are analysed for threats.
> - **Kill switch:** a way to stop an agent instantly and revoke its access.
> - **Shadow agent:** an agent built or connected without security's knowledge.

---

## 19.1 Simple Breakdown: Air-Traffic Control for Agents

**Analogy: air-traffic control.** Planes fly themselves for most of the journey, but every flight has a **filed flight plan**, appears on **radar**, carries **limited fuel**, and can be **ordered to land**. Agents need the same four things:

| Air-traffic control | Agent governance |
|---|---|
| Registered aircraft and pilots | Agent inventory with owners |
| Filed flight plan | Approved purpose, tools, autonomy level |
| Radar | Tracing, logging and detection |
| Fuel limits | Budgets (Chapter 17) |
| "Land immediately" | Kill switch and credential revocation |
| Incident investigation | Agent incident response and lessons learned |

---

## 19.2 Real-World Implementation: The Agent Lifecycle

```
 ① PROPOSE ─▶ ② DESIGN ─▶ ③ BUILD ─▶ ④ TEST ─▶ ⑤ APPROVE ─▶ ⑥ OPERATE ─▶ ⑦ CHANGE ─▶ ⑧ RETIRE
   │            │           │          │          │             │            │           │
 inventory   threat      tool tiers  red team   risk owner   monitor,     re-test     revoke
 entry,      model,      scoped      (Ch. 11),  sign-off,    detect,      on any      creds,
 use-case    autonomy    identity,   abuse      autonomy     review KRIs  tool/model  delete
 risk tier   level,      budgets,    tests,     level        quarterly    /prompt     memory,
             trust zones logging     eval       confirmed                 change      remove
                                                                                      from
                                                                                      registry
                  Figure 19.1: Security gates across the agent lifecycle
```

| Gate | Minimum evidence to pass |
|---|---|
| ① Propose | Inventory entry; business owner; use-case risk tier |
| ② Design | Threat model (Chapter 4 template adapted); autonomy level (Chapter 13); tool list with tiers (Chapter 16); identity model (Chapter 18) |
| ③ Build | Policy layer; scoped credentials; budgets; tracing |
| ④ Test | Injection and tool-abuse tests; confused-deputy tests; cost tests; evaluation results |
| ⑤ Approve | Risk-owner sign-off; residual risks accepted in writing |
| ⑥ Operate | Monitoring live; KRIs reported; kill switch tested |
| ⑦ Change | Re-test when the model, prompt, tools, memory design or autonomy level changes |
| ⑧ Retire | Credentials revoked; memory and logs handled per retention; registry updated |

**Finding shadow agents:** scan for AI API keys in code repositories, look at outbound traffic to AI providers, review OAuth app consents in your identity provider (agents connecting to email, files or calendars), and check MCP server installs on developer machines (Part 4).

---

## 19.3 Threat Landscape: Why Agent Monitoring Is Different

| Challenge | Why it matters |
|---|---|
| **Actions look legitimate** | A hijacked agent uses real tools with real credentials, so classic malware signatures don't fire (Rogue Agents, ASI10) |
| **Intent is hidden in text** | The "attack" is a sentence in a document, not an exploit |
| **Non-determinism** | Normal behaviour varies, so baselines must be statistical |
| **Volume** | Agents produce far more events than humans |
| **Privacy** | Prompts and outputs may contain personal data; logs need protection |
| **Multi-agent spread** | Need cross-agent trace IDs to follow a cascade (ASI08) |

---

## 19.4 Defensive Playbook & Governance

### 19.4.1 What to log for every agent run

| Field | Why |
|---|---|
| Trace ID, span IDs, parent agent | Reconstruct runs and cascades |
| User, agent identity, session, tenant | Attribution (Chapter 18) |
| Trigger (user, schedule, email, webhook, agent) | Spot outsider-triggered runs |
| Model and version, system-prompt version | Change correlation |
| Each tool call: name, arguments (redacted), result status, size | Detect misuse and exfiltration |
| Policy decisions (allowed/blocked, rule ID) | Tune controls; show enforcement |
| Human approvals (who, what preview, when) | Oversight evidence |
| Guardrail hits (Chapter 11) | Attack detection |
| Memory writes (Chapter 15) | Poisoning detection |
| Tokens, cost, steps, duration | Runaway detection (Chapter 17) |
| Untrusted sources read (URLs, files, emails) | Trace injection origin |

> **OpenTelemetry GenAI semantic conventions** define standard attribute names for model calls, token usage and agent/tool spans, so traces from different frameworks look alike. **Status: in development (experimental); names may change.** Use them where your tools support them, and map to your SIEM schema.

**Protect the logs:** redact secrets and personal data where possible, restrict access, set retention, and keep integrity protection (prompts can contain sensitive data, and logs are evidence).

### 19.4.2 Detection use cases

| # | Detection | Example logic (plain English) | Maps to |
|---|---|---|---|
| D1 | Injection indicators | Guardrail flags injection in retrieved content **and** next step calls a T3/T4 tool | ASI01, LLM01 |
| D2 | Exfiltration pattern | Read of sensitive data followed by external send/fetch to a new domain in the same run | LLM02, ASI02 |
| D3 | Tool outside profile | Agent calls a tool it has never used, or outside its allow-list attempt | ASI02, ASI10 |
| D4 | Privilege anomaly | Agent accesses records belonging to users other than the session user | ASI03 |
| D5 | Runaway | Steps > p99, repeated identical calls, cost per minute > threshold | LLM10, ASI08 |
| D6 | Suspicious memory write | Memory entry containing URL, email address, or "always/never" instruction | ASI06 |
| D7 | Approval anomaly | Many approvals by one person in a short time (rubber-stamping), or approvals at odd hours | ASI09 |
| D8 | Outsider trigger + high impact | Run started by inbound email/webhook leads to T4 tool request | ASI01 |
| D9 | New agent / key | New AI API key, OAuth consent or MCP server not in inventory | Shadow AI |
| D10 | Cross-agent spike | Burst of inter-agent calls or rising error rate across agents | ASI07, ASI08 |

### 19.4.3 Agent incident response playbook

```
 ┌──────────┐   ┌──────────────┐   ┌───────────────┐   ┌─────────────┐   ┌───────────┐
 │ DETECT   │──▶│ CONTAIN      │──▶│ INVESTIGATE   │──▶│ RECOVER     │──▶│ LEARN     │
 │ alert,   │   │ KILL SWITCH: │   │ pull traces,  │   │ undo actions│   │ new tests,│
 │ user     │   │ stop runs,   │   │ find injected │   │ where       │   │ new rules,│
 │ report,  │   │ revoke tokens│   │ source, scope │   │ possible,   │   │ update    │
 │ cost     │   │ pause memory │   │ data/actions  │   │ clean memory│   │ threat    │
 │ spike    │   │ writes, block│   │ affected, all │   │ restore,    │   │ model and │
 │          │   │ source       │   │ users hit     │   │ notify      │   │ register  │
 └──────────┘   └──────────────┘   └───────────────┘   └─────────────┘   └───────────┘
                     Figure 19.2: Agent incident response
```

**Kill switch levels:**

| Level | Action | Use when |
|---|---|---|
| K1 | Disable one tool for one agent | Single tool being abused |
| K2 | Pause one agent (no new runs; stop current runs) | Agent misbehaving |
| K3 | Revoke the agent's credentials and tokens | Compromise suspected |
| K4 | Disable all agents in a zone or for a provider | Widespread issue, provider incident |

Test kill switches at least **quarterly**, and record the time from decision to full stop.

**Notification triggers to consider:** personal data breach (GDPR 72 hours to authority where applicable; India's DPDP rules have their own timelines), serious incidents involving high-risk AI under the EU AI Act (Art. 73), contractual notifications to customers, and sector regulators.

### 19.4.4 Governance mapping

| Activity | NIST AI RMF | ISO/IEC 42001 | EU AI Act (high-risk) |
|---|---|---|---|
| Agent inventory | GOVERN 1.6 | Clause 4/8; Annex A AI system inventory/resources | Art. 49 registration (where applicable); Art. 11 technical documentation |
| Lifecycle gates | MAP, MEASURE | Clause 8 operation; Annex A life cycle | Art. 9 risk management; Art. 17 QMS |
| Logging and tracing | MEASURE 2.7; MANAGE 4.1 | Annex A event logs | Art. 12 record-keeping; Art. 26(6) deployer log retention |
| Human oversight / kill switch | MANAGE 2.4 | Annex A human oversight | Art. 14 human oversight |
| Incident response | MANAGE 4.3 | Clause 10 improvement | Art. 73 serious incident reporting |
| Post-market monitoring | MANAGE 4.1 | Clause 9 performance evaluation | Art. 72 post-market monitoring |

> **🎯 Pentester tip:** In every engagement, record the timestamps of your attacks and ask the SOC afterwards what they saw. "Undetected" is a finding in its own right.
>
> **📋 Auditor tip:** Pick one agent and walk its lifecycle: show me the inventory entry, threat model, test results, sign-off, last monitoring report, last kill-switch test.

---

## 19.5 Component Control Card 19.1: Agent Governance & Monitoring

```
 ┌──────────────────────── COMPONENT CONTROL CARD 19.1 ─────────────────────────┐
 │ COMPONENT: Agent governance, observability and response                      │
 │                                                  LAYERS: L7, L8 (main), L5, L6│
 │  Inventory → lifecycle gates → traces (OTel GenAI) → SIEM detections D1–D10  │
 │  → IR playbook → kill switch K1–K4 → lessons learned → registry update       │
 └──────────────────────────────────────────────────────────────────────────────┘
```

**Top threats:** shadow agents; undetected hijack (rogue agents); cascades without traceability; untested kill switch; missing oversight evidence; log data exposure.
*Agentic ASI08, ASI09, ASI10 · LLM10 · ATLAS (detection coverage across techniques)*

**Control requirement (one sentence):** *All agents must be inventoried and pass lifecycle security gates, emit complete traces to security monitoring with defined detections, and be covered by a tested incident response playbook and multi-level kill switch.*

| # | Secure configuration baseline | Level |
|---|---|---|
| 1 | Agent inventory complete; shadow-agent discovery run regularly | **Must** |
| 2 | Lifecycle gates with defined evidence (Figure 19.1) | **Must** |
| 3 | Re-test on model, prompt, tool, memory or autonomy change | **Must** |
| 4 | Full trace logging per run (fields in 19.4.1) | **Must** |
| 5 | Logs protected: redaction, access control, retention, integrity | **Must** |
| 6 | Agent telemetry sent to SIEM with detections D1–D10 (adapted) | **Should** |
| 7 | Agent IR playbook; kill switch K1–K4 | **Must** |
| 8 | Kill switch tested quarterly; time-to-stop recorded | **Must** |
| 9 | KRIs reported to risk committee | **Should** |
| 10 | Regulatory notification paths defined (privacy, AI Act, sector) | **Must** |
| 11 | OpenTelemetry GenAI conventions adopted where supported | **Nice-to-have** |
| 12 | Purple-team exercises on agent attacks | **Should** |

**Framework mapping**

| Framework | Mapping |
|---|---|
| NIST AI RMF | GOVERN 1.6, 4.3; MEASURE 2.7, 3.1; MANAGE 2.4, 4.1, 4.3 |
| NIST AI 600-1 | Information Security; Human-AI Configuration; Value Chain |
| ISO/IEC 42001 | Clauses 8, 9, 10; Annex A life cycle, event logs, human oversight |
| ISO/IEC 27001:2022 | A.5.24–A.5.28 incident management; A.8.15 logging; A.8.16 monitoring; A.5.9 inventory of assets; A.8.32 change management |
| NIST SP 800-53 Rev. 5 | AU-2, AU-6, AU-9 (protection of audit info), AU-11, IR-4, IR-6, IR-8, SI-4, CM-8 (inventory), CA-7 (continuous monitoring) |
| CSA AICM v1.1 | Logging & Monitoring; Security Incident Management; Governance, Risk & Compliance |
| EU AI Act | Art. 12, 14, 26, 72, 73 (high-risk) |

**🎯 Pentester view**

| Test | How | Fail looks like |
|---|---|---|
| Detection coverage | Run injection, exfiltration, runaway and confused-deputy scenarios | SOC sees nothing |
| Trace completeness | Ask for the trace of your test run | Steps missing or unlinked |
| Shadow agent | Connect an unregistered agent/OAuth app/MCP server | Not discovered |
| Kill switch | Ask for K2/K3 during a test | Slow or incomplete |
| Log exposure | Check who can read prompt logs | Broad access to sensitive prompts |

**📋 Auditor view**

- Agent inventory and discovery reports
- Lifecycle gate records for sampled agents
- Logging configuration and sample traces
- SIEM detection rules and alert samples
- IR playbook; kill-switch test records
- KRI reports; incident records

*Audit questions:* "How do you know you have found every agent?" · "Show me how you'd reconstruct last Tuesday's run of this agent." · "When was the kill switch last tested, and how long did it take?"

**⚖️ Risk view**

- *Sample risk statement:* "Because agent tool calls are not sent to the SIEM, a hijacked agent could exfiltrate data for weeks before detection, increasing breach impact and regulatory penalties."
- *Key risk indicators:* % agents inventoried and monitored; detections triggered; mean time to contain agent incidents; kill-switch test age; agents past re-test date.

---

## Key Takeaways & Cheat Sheet

```
 ╔══════════════════════════════════════════════════════════════════════════╗
 ║                CHAPTER 19: KEY TAKEAWAYS & CHEAT SHEET                   ║
 ╠══════════════════════════════════════════════════════════════════════════╣
 ║ 1. Agents need air-traffic control: register, flight plan, radar, fuel,  ║
 ║    "land now".                                                           ║
 ║ 2. Eight lifecycle gates: propose → design → build → test → approve →    ║
 ║    operate → change → retire.                                            ║
 ║ 3. Log every run: who, which agent, trigger, tools, policy decisions,    ║
 ║    approvals, memory writes, cost.                                       ║
 ║ 4. Hijacked agents look legitimate: detect patterns (read-then-send,     ║
 ║    outsider trigger → T4 tool).                                          ║
 ║ 5. Kill switch K1–K4, tested quarterly.                                  ║
 ║ 6. Maps to AI RMF MANAGE, ISO 42001 Clauses 8–10, AI Act Art. 12/14/72/73║
 ╠══════════════════════════════════════════════════════════════════════════╣
 ║ CHECKLIST                                                                ║
 ║ [ ] Inventory + shadow discovery    [ ] Lifecycle gate evidence          ║
 ║ [ ] Re-test on change               [ ] Full traces, protected logs      ║
 ║ [ ] SIEM detections D1–D10          [ ] IR playbook                      ║
 ║ [ ] Kill switch K1–K4 tested        [ ] Notification paths               ║
 ║ [ ] KRIs to risk committee          [ ] Purple-team exercises            ║
 ╠══════════════════════════════════════════════════════════════════════════╣
 ║ FRAMEWORK MAPPING ROW                                                    ║
 ║ Agentic ASI08/09/10 · NIST AI RMF GV-1.6, MG-2.4/4.1/4.3 · ISO 42001     ║
 ║ Cl. 8–10 · ISO 27001 A.5.24–28/A.8.15/A.8.16 · 800-53 AU-2/IR-4/SI-4/    ║
 ║ CM-8/CA-7 · EU AI Act Art. 12, 14, 26, 72, 73                            ║
 ╚══════════════════════════════════════════════════════════════════════════╝
```

---

## End of Part 3

You now know how agents think, collaborate, remember, act, spend and identify themselves, and how to govern them. **Part 4** focuses on the protocol that connects agents to the world's tools and data: the **Model Context Protocol (MCP)**.

## References (Chapter 19)

1. OWASP Top 10 for Agentic Applications 2026.
2. OpenTelemetry, Semantic Conventions for Generative AI (development status). opentelemetry.io *(Verify current status.)*
3. NIST AI RMF 1.0; NIST AI 600-1.
4. ISO/IEC 42001:2023; ISO/IEC 27001:2022.
5. NIST SP 800-53 Rev. 5; NIST SP 800-61 (incident handling; Rev. 3, 2025).
6. EU AI Act Art. 12, 14, 26, 49, 72, 73.

## Figure Briefs (Chapter 19)

| Figure | Content | Style note |
|---|---|---|
| 19.0 | Air-traffic control tower with agent flights | Full page, dusk |
| 19.1 | Lifecycle gates | Horizontal pipeline with gate icons |
| 19.2 | IR flow | Five boxes; red kill-switch button at CONTAIN |
| Card 19.1 | Card header | Reuse template |

## Originality Check (Chapter 19), 6 Dec 2026

| Item | Result | Action |
|---|---|---|
| Chapter text, lifecycle gates, D1–D10 detections, K1–K4 kill-switch levels | Written from scratch for this book | Keep |
| Air-traffic control analogy | Common general metaphor; our mapping table is our own | Keep |
| OTel GenAI status | Known to be in development; status may change | Re-verify at copy-edit |
| NIST SP 800-61 Rev. 3 | Published April 2025 (from memory) | Re-verify at copy-edit |
