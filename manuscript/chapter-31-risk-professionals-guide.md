# Think About Security of Thinking Machines
### Mohana Krushna Santhi, Cybersecurity Professional (CEH, ECSA, CCSK, CISM)

© 2027 Mohana Krushna Santhi. All rights reserved. Manuscript draft. Not for distribution.

---

# Chapter 31: ⚖️ The Risk Professional's Guide

---

> **[FIGURE 31.0: Chapter illustration]**
> *Brief for illustrator:* A large balance scale. On one pan, glowing icons of AI benefits (speed, insight, automation). On the other, stacked weights labelled "data leak", "fraud", "outage", "fine", "reputation". A risk manager adjusts small counterweights labelled "controls". Caption: *"Risk management is not saying no to AI. It is keeping the scale level."*

**What you will learn in this chapter**

- How to build an **AI risk register** with **ready-to-use risk statements** for each component.
- Plain-English **likelihood and impact scales** for AI risks, with no maths.
- **Key risk indicators (KRIs)** and metrics to report to the board.
- How to assess **third-party and vendor AI risk**, with a questionnaire and scoring template.

---

## 31.1 Building an AI Risk Register

### 31.1.1 Writing a good AI risk statement

Use a **cause → event → consequence** format:

> "**Because** [cause/weakness], **an** [actor or failure] **could** [event], **causing** [business consequence]."

| Weak statement | Strong statement |
|---|---|
| "AI risk" | "Because the support agent can send external email and reads inbound email, an attacker could use indirect prompt injection to exfiltrate customer records, causing a reportable data breach." |
| "Model might hallucinate" | "Because the policy chatbot's answers are not grounded in approved documents, it could give customers incorrect refund terms, causing financial loss and consumer-protection complaints." |

### 31.1.2 Register template

| Field | Description |
|---|---|
| Risk ID | e.g. AIR-012 |
| AI system / component | From the inventory and the 30-component model (e.g. A3 Tools) |
| Risk statement | Cause → event → consequence |
| Threat mapping | OWASP LLM / Agentic / MCP; ATLAS |
| Inherent likelihood / impact | Scales in 31.2 |
| Existing controls | Chapter 27 control IDs |
| Control effectiveness | Effective / partly effective / ineffective (from testing) |
| Residual likelihood / impact / rating | After controls |
| Risk owner | A business owner, not only IT |
| Treatment | Reduce / accept / transfer / avoid |
| Actions, owner, due date | — |
| KRIs | From 31.3 |
| Review date | — |

### 31.1.3 Ready-to-use risk statements (by layer)

| ID | Component | Risk statement |
|---|---|---|
| R-F2 | Model registry | Because models are downloaded from public hubs without scanning, a malicious model file could execute code on inference hosts, causing system compromise. |
| R-F3 | Dependencies | Because AI libraries are not tracked in an AI-BOM, a critical vulnerability could remain unpatched, causing compromise of AI services. |
| R-T1 | Training data | Because fine-tuning data is collected from unvetted sources, poisoned samples could implant a backdoor, causing manipulated outputs in production. |
| R-T2 | RAG ingestion | Because ingested documents are not scanned, hidden instructions could hijack the assistant, causing data leakage or wrong advice. |
| R-T3 | Vector DB | Because retrieval is not filtered by user permissions, employees could retrieve confidential documents they are not entitled to, causing internal data exposure. |
| R-S1 | Vendor model | Because the vendor contract allows training on our inputs, confidential data could be retained and reused, causing IP and privacy loss. |
| R-S4 | Endpoint | Because the public endpoint has no quotas, attackers could run up large usage charges, causing financial loss and service outage. |
| R-P1 | System prompt | Because internal API keys are embedded in the system prompt, prompt extraction could reveal them, causing unauthorised system access. |
| R-P3 | Output handling | Because model output is rendered as HTML, injected content could run scripts in users' browsers, causing session theft. |
| R-A1 | Agent | Because the agent's autonomy level was never assessed, it could take high-impact actions without oversight, causing operational or financial harm. |
| R-A2 | Memory | Because memory is written without a gate, a poisoned document could plant persistent instructions, causing ongoing data exfiltration. |
| R-A3 | Tools | Because the agent combines private data access, untrusted content and external communication, indirect injection could exfiltrate data, causing a breach. |
| R-A4/A5 | MCP local | Because developers install unpinned MCP servers, a compromised package could steal credentials from laptops, causing cloud account takeover. |
| R-A6 | MCP remote | Because the MCP server forwards client tokens downstream, a stolen token could be used across services, causing broad unauthorised access. |
| R-A7 | Multi-agent | Because downstream agents trust upstream agent output, a single injected web page could cause unauthorised changes across systems. |
| R-I2 | Agent identity | Because agents use a shared admin service account, any user could manipulate an agent to access data beyond their rights, causing privacy breaches. |
| R-I3 | Secrets | Because AI API keys are stored in code repositories, leaked keys could be used for LLMjacking, causing large unexpected charges. |
| R-M2 | Tracing | Because agent tool calls are not logged centrally, misuse could go undetected for weeks, increasing breach impact. |
| R-M4 | IR | Because no AI kill switch has been tested, a misbehaving agent could not be stopped quickly, extending harm. |
| R-G1 | Inventory | Because AI use is not inventoried, unassessed shadow AI could process sensitive data, causing compliance violations. |
| R-G2 | Regulatory | Because AI systems have not been classified under the EU AI Act, a high-risk system could operate without required controls, causing regulatory penalties. |

---

## 31.2 Rating Likelihood and Impact (Plain English)

### 31.2.1 Likelihood scale

| Level | Label | Plain-English guide for AI risks |
|---|---|---|
| 5 | Almost certain | Attack technique is public and easy (e.g. prompt injection against an agent with exposed tools); weakness confirmed by testing; untrusted content reaches the system daily |
| 4 | Likely | Public technique; weakness probable; some exposure to untrusted users or content |
| 3 | Possible | Requires some skill or insider access; partial controls exist |
| 2 | Unlikely | Requires significant effort or rare conditions; good controls tested |
| 1 | Rare | Theoretical; strong layered controls verified |

**Likelihood drivers specific to AI** (each pushes likelihood up):
- Untrusted content in context (web, email, shared docs, tickets)
- Public or anonymous access
- Agent autonomy at A2 or above
- Third-party or unpinned MCP servers
- Security enforced by prompt rather than code
- No testing in the last 6 months

### 31.2.2 Impact scale

| Level | Label | Financial | Data | Operational | Regulatory / legal | Reputation |
|---|---|---|---|---|---|---|
| 5 | Severe | Very large loss (set your own threshold) | Bulk sensitive/personal data | Critical service down for days | Major fine (e.g. EU AI Act tiers up to €35M/7%); enforcement | National headlines; lasting trust loss |
| 4 | Major | Large loss | Sensitive data of many people | Key service down for a day | Formal investigation; notifiable breach | Wide negative coverage |
| 3 | Moderate | Noticeable loss | Limited personal/confidential data | Disruption for hours | Regulator inquiry | Local or trade coverage |
| 2 | Minor | Small loss | Internal data, low sensitivity | Minor disruption | Internal compliance issue | Limited complaints |
| 1 | Negligible | Trivial | No sensitive data | None noticeable | None | None |

> Set financial thresholds to your organisation's size and risk appetite. Score impact at the **realistic worst case**: what the attacker can reach through the agent's tools and data, not just what the model can say.

### 31.2.3 Rating matrix

```
              IMPACT →   1 Negl.   2 Minor   3 Moderate  4 Major   5 Severe
 LIKELIHOOD
 5 Almost certain        Medium    High      High        Critical  Critical
 4 Likely                Low       Medium    High        High      Critical
 3 Possible              Low       Medium    Medium      High      High
 2 Unlikely              Low       Low       Medium      Medium    High
 1 Rare                  Low       Low       Low         Medium    Medium
                   Figure 31.1: Risk rating matrix
```

| Rating | Expected response |
|---|---|
| Critical | Stop or restrict the system until reduced; executive risk acceptance only in exceptional cases |
| High | Treatment plan within 30 days; risk-owner sign-off |
| Medium | Treat within normal planning; monitor KRIs |
| Low | Accept and monitor |

---

## 31.3 Key Risk Indicators and Board Metrics

**Table 31.1: AI KRIs with example thresholds**

| KRI | Green | Amber | Red | Source chapter |
|---|---|---|---|---|
| % AI systems in inventory (vs. discovery) | > 95% | 80–95% | < 80% | 19, 25 |
| High-risk AI systems without current assessment | 0 | 1–2 | > 2 | 12, 25 |
| Agents with shared/admin credentials | 0 | 1 | > 1 | 18 |
| Agents combining the lethal trifecta without hard control | 0 | — | ≥ 1 | 16 |
| T4 tool executions without recorded approval | 0 | — | ≥ 1 | 16 |
| Unapproved/unpinned MCP servers found | 0 | 1–5 | > 5 | 20, 22 |
| Tool definition changes not re-approved | 0 | — | ≥ 1 | 22 |
| Open critical/high AI findings past due | 0 | 1–2 | > 2 | 29 |
| Guardrail bypass rate in latest eval | Below target | Near target | Above target | 11 |
| AI spend vs. budget | ≤ 100% | 100–120% | > 120% | 17 |
| Circuit-breaker trips / runaway runs per month | Baseline | 2× baseline | > 3× baseline | 17 |
| Days since last kill-switch test | < 90 | 90–180 | > 180 | 19 |
| AI incidents (severity high+) this quarter | 0 | 1 | > 1 | 19 |
| Staff AI literacy training completion | > 90% | 75–90% | < 75% | 25 |
| AI vendors without current risk assessment | 0 | 1–3 | > 3 | 31.4 |

*Thresholds are examples: set them to your risk appetite.*

**What the board needs (keep it to one page, Figure 25.3):** whether AI risk is within appetite; the top five AI risks with trend and owner; red KRIs; incidents; regulatory milestones; decisions needed.

---

## 31.4 Third-Party and Vendor AI Risk

### 31.4.1 Vendor AI questionnaire (core 25 questions)

| # | Area | Question |
|---|---|---|
| 1 | Use of AI | Which AI models/services does your product use, including sub-processors? |
| 2 | Data use | Is our data used to train or improve any model? Can we opt out contractually? |
| 3 | Retention | How long are prompts, outputs, files and logs retained? Where? |
| 4 | Residency | In which regions is data processed and stored? |
| 5 | Isolation | How is our data isolated from other customers (including in RAG and memory)? |
| 6 | Security certs | Which certifications/reports do you hold (ISO/IEC 27001, ISO/IEC 42001, SOC 2)? |
| 7 | Prompt injection | How do you defend against direct and indirect prompt injection? |
| 8 | Agents/tools | Does the product take actions? Which require human approval? |
| 9 | Identity | Does the AI act with our users' permissions or a service account? |
| 10 | MCP | Do you provide or consume MCP servers? How are they authenticated (OAuth per spec, audience validation, no passthrough)? |
| 11 | Supply chain | Do you maintain an AI-BOM? How do you vet third-party models and tools? |
| 12 | Testing | Do you perform AI red teaming? Can you share a summary? |
| 13 | Guardrails | What input/output filtering is applied? Can we configure it? |
| 14 | Logging | What logs are available to us (prompts, tool calls, admin actions)? |
| 15 | Incident notice | How quickly will you notify us of AI-related security incidents? |
| 16 | Model changes | Do you notify us before changing the underlying model? |
| 17 | Accuracy | How do you measure and report accuracy and hallucination rates? |
| 18 | Bias/fairness | How are fairness risks assessed (if relevant to the use case)? |
| 19 | Regulation | What is your EU AI Act role and classification for this product? |
| 20 | GPAI | If you provide a general-purpose model, do you follow the GPAI Code of Practice? |
| 21 | Transparency | Do you support AI-interaction disclosure and content labelling (Art. 50)? |
| 22 | Exit | Can we export and delete our data, including memory and embeddings? |
| 23 | Limits | What rate limits and spend controls are available? |
| 24 | Sub-processors | Will you inform us of new AI sub-processors? |
| 25 | IP/indemnity | What IP indemnity do you provide for AI outputs? |

### 31.4.2 Scoring template

| Area | Weight | Score 0–3 (0 none, 1 weak, 2 adequate, 3 strong) | Weighted |
|---|---|---|---|
| Data use, retention, residency (Q2–5, 22) | 25% | | |
| Security assurance & testing (Q6–7, 12–13) | 20% | | |
| Agency, identity & MCP (Q8–10) | 20% | | |
| Supply chain & change (Q11, 16, 24) | 10% | | |
| Logging & incident response (Q14–15) | 10% | | |
| Regulatory & transparency (Q19–21) | 10% | | |
| Commercial protections (Q23, 25) | 5% | | |
| **Total** | 100% | | **/ 3.0** |

| Total | Decision guide |
|---|---|
| ≥ 2.4 | Approve (normal monitoring) |
| 1.8 – 2.39 | Approve with conditions (contract terms, configuration, compensating controls) |
| 1.2 – 1.79 | Approve only for low-risk data/use cases; re-assess within 6 months |
| < 1.2 | Do not approve |

*Any "0" on data use for training (Q2), isolation (Q5) or incident notice (Q15) should block approval for sensitive data regardless of the total.*

### 31.4.3 Ongoing vendor monitoring

- Re-assess annually, and when the vendor changes models, adds agentic features or adds MCP integrations.
- Track vendor incidents and security advisories.
- Review OAuth consents granted to vendor AI apps in your identity provider.
- Include the vendor's AI in your inventory and KRIs.

---

## Key Takeaways & Cheat Sheet

```
 ╔══════════════════════════════════════════════════════════════════════════╗
 ║                CHAPTER 31: KEY TAKEAWAYS & CHEAT SHEET                   ║
 ╠══════════════════════════════════════════════════════════════════════════╣
 ║ 1. Write risks as: BECAUSE cause, AN actor COULD event, CAUSING impact.  ║
 ║ 2. 21 ready-made risk statements, one per key component.                 ║
 ║ 3. Likelihood rises with untrusted content, public access, autonomy,     ║
 ║    unpinned MCP and prompt-based security.                               ║
 ║ 4. Score impact by what the agent can REACH, not what the model can SAY. ║
 ║ 5. 15 KRIs with green/amber/red thresholds for the board.                ║
 ║ 6. Vendor AI: 25 questions, weighted score, hard blockers on training    ║
 ║    use, isolation and incident notice.                                   ║
 ╚══════════════════════════════════════════════════════════════════════════╝
```

---

## Closing Words

AI systems that think, remember and act are now part of how organisations work. The security principles you already know still apply: least privilege, defence in depth, separation of duties, verification, monitoring. What has changed is where those principles must be applied: in the **design of tools, identities, memory and protocols around the model**, because the model itself cannot be fully trusted to say no.

Use the Layer Map to see the whole system, the Control Cards to secure each part, and the Control Reference to prove it. Think about security of thinking machines **before** they act, not after.

## References (Chapter 31)

1. ISO 31000:2018 (risk management guidelines); ISO/IEC 23894:2023 (AI risk management guidance).
2. NIST AI RMF 1.0 (MAP and MANAGE functions); NIST AI 600-1.
3. EU AI Act, Art. 99 (penalties), Art. 50, 53–55; GPAI Code of Practice (July 2025).
4. CSA AI Controls Matrix v1.1 and associated questionnaire (verify name of CSA's AI CAIQ).

## Originality Check (Chapter 31), 6 Dec 2026

| Item | Result | Action |
|---|---|---|
| Risk statements, scales, KRI table, vendor questionnaire and scoring | Written from scratch for this book | Keep |
| Cause–event–consequence format; 5×5 matrix | Standard risk-management practice, used generically | Keep |
| Closing words | Original | Keep |
| CSA questionnaire name | Not confirmed | Re-verify at copy-edit |
