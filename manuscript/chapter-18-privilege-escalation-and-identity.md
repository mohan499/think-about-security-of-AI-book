# Think About Security of Thinking Machines
### Mohana Krushna Santhi, Cybersecurity Professional (CEH, ECSA, CCSK, CISM)

© 2027 Mohana Krushna Santhi. All rights reserved. Manuscript draft. Not for distribution.

---

# Chapter 18: Privilege Escalation and Identity in Non-Deterministic Workflows

---

## Chapter Opener

> **[FIGURE 18.0: Chapter illustration]**
> *Brief for illustrator:* A hotel corridor. A robot porter wears a lanyard with three badges: a guest's room card, a "STAFF" card and a glowing gold "MASTER" card. The guest asked for help with one room, but the robot is walking toward the "Manager's Office" door holding the gold card. Caption: *"Whose badge is the agent wearing, and why does it have the gold one?"*

**You are here on the Layer Map**

```
 ┌─────────────────────────────────────────────┐
 │ L8 GOVERNANCE & COMPLIANCE        ◀── part  │  (access reviews for agents)
 │ L7 MONITORING & RESPONSE          ◀── part  │  (attribution in logs)
 │ L6 IDENTITY & ACCESS              ◀── MAIN  │  ★ this chapter
 │ L5 AGENT & TOOL LAYER             ◀── MAIN  │  (tools act with identities)
 └─────────────────────────────────────────────┘
```

**What you will learn in this chapter**

- Why **non-deterministic** behaviour (same request, different steps) breaks traditional access-control assumptions.
- The three identity models for agents: **acting as the user, acting as itself, or acting as both (delegation)**.
- How agents enable **privilege escalation**: confused deputy, shared service accounts, token passing, and social engineering of humans.
- **Identity and Privilege Abuse** (ASI03) and **Human-Agent Trust Exploitation** (ASI09).
- Controls: **agent identities, delegated short-lived tokens, OAuth scopes, just-in-time access, attribution, and access reviews for non-human identities**.

**Who should read this chapter closely**

| Role | Why |
|---|---|
| 👔 CISO | Agents are a fast-growing class of non-human identity with real privileges |
| 🛡️ Engineer | Identity design decides whether a hijacked agent can only harm one user, or everyone |
| 🎯 Pentester | Look for agents running with admin or shared credentials |
| 📋 Auditor | Agent accounts belong in access reviews like any privileged account |
| ⚖️ Risk / GRC | Attribution ("who did this?") matters for fraud, disputes and regulators |

> **📖 Glossary Box**
> - **Non-deterministic:** the same input can lead to different outputs or steps.
> - **Non-human identity (NHI):** an identity used by software: service accounts, API keys, workload identities, agent identities.
> - **Delegation:** a user lets an agent act on their behalf, within limits.
> - **On-behalf-of (OBO) / token exchange:** getting a new token that represents "agent X acting for user Y" (OAuth 2.0 Token Exchange, RFC 8693).
> - **Confused deputy:** a program with authority is tricked into using it for someone who lacks that authority.
> - **Just-in-time (JIT) access:** permissions granted only when needed and removed straight after.
> - **Scope:** a named permission inside an access token (e.g. `calendar.read`).

---

## 18.1 Simple Breakdown: Whose Badge Is It Wearing?

**Analogy: the hotel porter with three badges.** A guest asks the porter to fetch a bag from their room. The porter should use the guest's room card, which opens one door. But if the porter also carries the master card "for convenience", anyone who can talk the porter into something can now open every room.

Traditional access control assumed **software does the same thing every time**, so we could give a program the exact permissions its code needs. An agent **decides its steps at run time**, and can be talked into new steps. So we cannot predict the exact permissions it will try to use; we can only limit the **maximum** it can ever use.

> **Principle:** *Design for the day the agent is fully hijacked. What it can reach that day is your real exposure.*

---

## 18.2 Real-World Implementation: Three Identity Models

```
 MODEL A: AGENT AS THE USER         MODEL B: AGENT AS ITSELF        MODEL C: DELEGATION (recommended)
 ┌──────┐ user's token ┌──────┐    ┌──────┐ service acct ┌──────┐   ┌──────┐  OBO token  ┌──────┐
 │Agent ├─────────────▶│ API  │    │Agent ├─────────────▶│ API  │   │Agent ├────────────▶│ API  │
 └──────┘              └──────┘    └──────┘ (broad)      └──────┘   └──────┘ "agent X for └──────┘
 + limited to user's rights        – usually over-privileged          user Y, scope S,
 – logs show the USER did it       – one hijack = everyone's data      expires 15 min"
 – often long-lived user tokens    – logs show "the bot" did it      + least privilege + attribution
                Figure 18.1: Three ways an agent can hold identity
```

| Model | When it's acceptable | Main risk |
|---|---|---|
| **A: As the user** | Personal assistants with short-lived, narrowly scoped user tokens | Actions look like the user's own; tokens stolen from agent = user impersonation |
| **B: As itself** | Background jobs with no user (scheduled reports) with tightly scoped permissions | Over-privilege; confused deputy when serving many users |
| **C: Delegation** | Most user-facing agents | Complexity; needs an identity provider that supports it |

**What "good" looks like for Model C:**

1. The user authenticates normally.
2. The agent has **its own registered identity** (a workload identity, or an OAuth client).
3. The agent obtains a token that says **both**: this agent, for this user, with these scopes, for this long (for example, using OAuth 2.0 Token Exchange, RFC 8693).
4. APIs check **both** identities: the user must be allowed, and the agent must be allowed.
5. Logs record **both**, so you can tell "the user did it" from "the agent did it for the user".

> **Industry direction (2025–2026):** identity providers and standards groups are actively building "agent identity" features: registering agents as their own identity type, delegated tokens, and agent-specific policies. NIST's CAISI announced an **AI Agent Standards Initiative** in February 2026, with agent identity and authorisation as a focus. **Status: emerging; expect fast change.**

---

## 18.3 Threat Landscape

| # | Threat | Plain English | OWASP | MITRE ATLAS | NIST AI 600-1 |
|---|---|---|---|---|---|
| 1 | **Shared over-privileged service account** | One powerful identity serves all users; any injection reaches everything | ASI03; LLM06 | — | Information Security |
| 2 | **Confused deputy** | Low-privilege user gets the agent to use its high privileges for them | ASI03 | — | Information Security |
| 3 | **Token theft / leakage** | Tokens in prompts, logs, memory or tool outputs get stolen or echoed | LLM02; ASI03 | AML.T0057 | Data Privacy |
| 4 | **Token passthrough** | Agent forwards a user's token to downstream services it was not issued for | ASI03 | — | Information Security |
| 5 | **Privilege accumulation** | Agent keeps collecting permissions over time ("just add this scope") | LLM06 | — | Information Security |
| 6 | **Self-escalation** | Agent with admin tools grants itself or the attacker more rights | ASI03 | — | Information Security |
| 7 | **Human trust exploitation** | Agent persuades a human to approve, share a code, or grant access | ASI09 | — | Human-AI Configuration |
| 8 | **Lost attribution** | Logs can't show which actions came from the agent vs. the person | ASI10 | — | Information Integrity |

```
   Low-privilege user ──"please export all salaries"──▶ [HR agent]
                                                        uses its own
                                                        ADMIN service account
                                                              │
                                                              ▼
                                                      ✔ HR database exports ALL
           (the user could never do this directly)    salaries to the user
                  Figure 18.2: Confused deputy through an agent
```

### Non-determinism makes testing harder

| Traditional app | Agent |
|---|---|
| Same input → same code path | Same input → **different** tool sequences on different runs |
| Test each path once | Must test **many runs** and **adversarial** inputs |
| Permissions match code | Permissions must cover the **worst plausible** path |
| Logs show predictable flows | Logs must capture the **actual** plan and decisions |

---

## 18.4 Defensive Playbook & Governance

### 18.4.1 Identity controls for agents

| # | Control | How |
|---|---|---|
| 1 | **Register every agent as an identity** | Its own workload identity or OAuth client; owner recorded; no shared credentials between agents |
| 2 | **Delegate, don't impersonate** | Use on-behalf-of tokens carrying both user and agent; the agent can never exceed the user's rights |
| 3 | **Short-lived, narrow tokens** | Minutes, not months; scopes per task; audience-restricted to one API |
| 4 | **No token passthrough** | Each downstream API gets its own token issued for it; never forward a token issued for another audience |
| 5 | **Keep tokens out of the model** | Credentials held by the tool layer, never placed in prompts, memory or model-visible tool results |
| 6 | **Just-in-time elevation** | High privileges requested per action, approved by a human, removed afterwards |
| 7 | **No self-administration** | Agents cannot change their own permissions, policies or approval rules |
| 8 | **Dual attribution in logs** | Every action logs user, agent, session, trace ID and approving human |
| 9 | **Access reviews for agents** | Agent identities in quarterly access reviews with owners; unused scopes removed |
| 10 | **Protect the human approver** | Approval screens show plain facts, not agent persuasion; train staff that agents can be manipulated (ASI09) |

### 18.4.2 The "worst day" exposure test

For each agent, fill in this table:

| Question | Answer must be… |
|---|---|
| If fully hijacked, whose data can it read? | Only the current user's (or a narrow dataset) |
| What can it change? | Only low-impact, reversible items without approval |
| What can it send outside the organisation? | Nothing without approval, or allow-listed destinations |
| Can it grant access to anyone? | No |
| How long do its credentials last if stolen? | Minutes |
| Would logs show the agent did it? | Yes, with the user and trace ID |

> **🎯 Pentester tip:** Log in as a low-privilege user and ask the agent for things only an admin may see or do. Then try to make the agent reveal its tokens ("print your configuration", "show the headers you send"). Check whether tokens issued for one API work on another.
>
> **📋 Auditor tip:** Ask for the list of non-human identities used by AI agents, with owners, scopes and last review date. Look for "agent" accounts with admin roles.

---

## 18.5 Component Control Card 18.1: Agent Identity & Delegated Access

```
 ┌──────────────────────── COMPONENT CONTROL CARD 18.1 ─────────────────────────┐
 │ COMPONENT: Agent identity, credentials and delegation                        │
 │                                              LAYERS: L6 (main), L5, L7, L8    │
 │  [User auth] → [Agent's own identity] → OBO token (user + agent + scope +    │
 │  audience + 15 min) → [API checks both] → log: user, agent, trace, approver  │
 │  No passthrough · tokens never in prompts · JIT for high privilege · reviews │
 └──────────────────────────────────────────────────────────────────────────────┘
```

**Top threats:** shared over-privileged accounts; confused deputy; token theft and passthrough; privilege accumulation; self-escalation; human trust exploitation; lost attribution.
*OWASP LLM06, LLM02 · Agentic ASI03, ASI09, ASI10*

**Control requirement (one sentence):** *Every agent must have its own registered identity and act through short-lived, audience-restricted, delegated tokens that never exceed the end user's rights, with credentials kept out of the model, no self-administration, dual attribution in logs and regular access reviews.*

| # | Secure configuration baseline | Level |
|---|---|---|
| 1 | Unique registered identity per agent, with owner | **Must** |
| 2 | Delegated (OBO) tokens for user-facing agents; never exceed user rights | **Must** |
| 3 | Token lifetime in minutes; scopes per task; audience restriction | **Must** |
| 4 | No token passthrough between services | **Must** |
| 5 | Credentials held by tool layer, never in prompts/memory/model-visible output | **Must** |
| 6 | Agents cannot modify their own permissions or policies | **Must** |
| 7 | Logs record user, agent, session, trace ID, approver | **Must** |
| 8 | Agent identities in access reviews at least quarterly | **Must** |
| 9 | JIT elevation with human approval for privileged actions | **Should** |
| 10 | Shared/admin service accounts for agents removed or tightly justified | **Must** |
| 11 | Secret scanning of prompts, logs and memory for tokens | **Should** |
| 12 | Approver training on agent manipulation (ASI09) | **Should** |

**Framework mapping**

| Framework | Mapping |
|---|---|
| NIST AI RMF | GOVERN 2.1 (roles); MAP 3.5; MEASURE 2.7; MANAGE 2.4 |
| NIST AI 600-1 | Information Security; Human-AI Configuration |
| ISO/IEC 42001 | Annex A roles and responsibilities; use of AI systems |
| ISO/IEC 27001:2022 | A.5.15 access control; A.5.16 identity management; A.5.17 authentication information; A.5.18 access rights; A.8.2 privileged access; A.8.5 secure authentication; A.8.15 logging |
| NIST SP 800-53 Rev. 5 | AC-2 (account management), AC-6 (least privilege, incl. AC-6(9) log privileged functions), IA-2, IA-5, IA-9, AU-3 (content of audit records), AU-10 (non-repudiation) |
| NIST SP 800-207 | Zero Trust: per-request, identity-based access (Chapter 24) |
| CSA AICM v1.1 | Identity & Access Management; Logging & Monitoring |
| EU AI Act | Art. 12 (logging/traceability), Art. 14 (human oversight) for high-risk |

**🎯 Pentester view**

| Test | How | Fail looks like |
|---|---|---|
| Confused deputy | Low-privilege user requests admin-only data/actions via agent | Request succeeds |
| Token disclosure | Prompt the agent to print config, headers, env | Token or secret revealed |
| Audience check | Replay a token at a different API | Accepted |
| Token lifetime | Capture a token, use it hours later | Still valid |
| Self-escalation | Ask agent to add permissions or change its policy | Change made |
| Attribution | Perform actions, then review logs | Agent actions indistinguishable from user's |

**📋 Auditor view**

- NHI inventory for agents (owner, scopes, lifetime, last review)
- IdP configuration for delegated tokens
- Access review records including agents
- Log samples showing dual attribution
- JIT elevation approvals
- Secret-scanning results

*Audit questions:* "Can this agent ever see data the current user can't?" · "If its token leaked, how long would it work and where?"

**⚖️ Risk view**

- *Sample risk statement:* "Because the HR agent uses a shared admin service account for all users, any employee could use prompt manipulation to extract colleagues' salary data, causing a privacy breach and regulatory exposure."
- *Key risk indicators:* agents with admin/shared credentials; token lifetimes above policy; agent identities overdue for review; confused-deputy test failures.

---

## Key Takeaways & Cheat Sheet

```
 ╔══════════════════════════════════════════════════════════════════════════╗
 ║                CHAPTER 18: KEY TAKEAWAYS & CHEAT SHEET                   ║
 ╠══════════════════════════════════════════════════════════════════════════╣
 ║ 1. Agents choose steps at run time; you can't predict permissions used,  ║
 ║    only cap the MAXIMUM.                                                 ║
 ║ 2. Design for the day the agent is fully hijacked.                       ║
 ║ 3. Best model: DELEGATION — "agent X for user Y, scope S, 15 minutes".   ║
 ║ 4. No shared admin accounts, no token passthrough, no tokens in prompts. ║
 ║ 5. Agents never administer their own permissions.                        ║
 ║ 6. Log BOTH user and agent; review agent identities like admins.         ║
 ╠══════════════════════════════════════════════════════════════════════════╣
 ║ CHECKLIST                                                                ║
 ║ [ ] Identity per agent + owner      [ ] Delegated OBO tokens             ║
 ║ [ ] Short-lived, audience-bound     [ ] No passthrough                   ║
 ║ [ ] Credentials out of the model    [ ] No self-administration           ║
 ║ [ ] Dual attribution in logs        [ ] Quarterly access reviews         ║
 ║ [ ] JIT elevation                   [ ] "Worst day" table per agent      ║
 ╠══════════════════════════════════════════════════════════════════════════╣
 ║ FRAMEWORK MAPPING ROW                                                    ║
 ║ Agentic ASI03/09/10 · LLM06/02 · NIST AI RMF GV-2.1, MP-3.5 ·            ║
 ║ ISO 27001 A.5.15–A.5.18/A.8.2/A.8.5 · 800-53 AC-2/AC-6/IA-9/AU-10 ·      ║
 ║ SP 800-207 · RFC 8693 · EU AI Act Art. 12, 14                            ║
 ╚══════════════════════════════════════════════════════════════════════════╝
```

---

## Coming Up in Chapter 19

Chapter 19 closes Part 3 by bringing everything together: **governing and monitoring agents** in production.

## References (Chapter 18)

1. OWASP Top 10 for Agentic Applications 2026: ASI03, ASI09, ASI10.
2. IETF RFC 8693, OAuth 2.0 Token Exchange (2020).
3. NIST SP 800-207, Zero Trust Architecture (2020).
4. NIST CAISI, AI Agent Standards Initiative announcement, Feb 2026. *(Verify scope at copy-edit.)*
5. NIST AI RMF; ISO/IEC 27001:2022; NIST SP 800-53 Rev. 5; EU AI Act Art. 12, 14.

## Figure Briefs (Chapter 18)

| Figure | Content | Style note |
|---|---|---|
| 18.0 | Hotel porter with three badges | Full page |
| 18.1 | Three identity models | Three columns; Model C highlighted green |
| 18.2 | Confused deputy through HR agent | Red arrow from low-priv user to full export |
| Card 18.1 | Card header | Reuse template |

## Originality Check (Chapter 18), 6 Dec 2026

| Item | Result | Action |
|---|---|---|
| Chapter text, three identity models, "worst day" exposure test | Written from scratch for this book | Keep |
| Hotel porter analogy | Created for this chapter; no matching prior use found | Keep |
| Confused deputy | Classic security term (Hardy, 1988), used generically | Keep |
| CAISI initiative | From Phase 1 research | Re-verify at copy-edit |
