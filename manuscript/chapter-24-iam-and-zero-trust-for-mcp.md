# Think About Security of Thinking Machines
### Mohana Krushna Santhi, Cybersecurity Professional (CEH, ECSA, CCSK, CISM)

© 2027 Mohana Krushna Santhi. All rights reserved. Manuscript draft. Not for distribution.

---

# Chapter 24: Identity and Zero Trust for MCP

---

## Chapter Opener

> **[FIGURE 24.0: Chapter illustration]**
> *Brief for illustrator:* A modern office building where every internal door has its own badge reader, even between rooms on the same floor. A robot agent carries a badge with a short-lived timer on it and taps at each door; a central security desk watches a dashboard of every tap. Caption: *"Zero Trust: every door checks, every time, even inside the building."*

**You are here on the Layer Map**

```
 ┌─────────────────────────────────────────────┐
 │ L8 GOVERNANCE & COMPLIANCE        ◀── part  │  (policy ownership)
 │ L7 MONITORING & RESPONSE          ◀── part  │  (continuous verification)
 │ L6 IDENTITY & ACCESS              ◀── MAIN  │  ★ this chapter
 │ L5 AGENT & TOOL LAYER             ◀── part  │
 │ L1 INFRASTRUCTURE                 ◀── part  │  (network segmentation)
 └─────────────────────────────────────────────┘
```

**What you will learn in this chapter**

- The **Zero Trust** principles from NIST SP 800-207, applied to agents and MCP.
- An end-to-end **identity chain**: user → host → client → gateway → MCP server → downstream API.
- How to build an **MCP gateway** as the policy enforcement point.
- **Policy-as-code** for tool calls: who, which agent, which tool, which data, which context.
- A **reference architecture** for enterprise MCP and a maturity model.

**Who should read this chapter closely**

| Role | Why |
|---|---|
| 👔 CISO | This is the target architecture for agent access at enterprise scale |
| 🛡️ Engineer / IAM / Platform | You build the gateway, policies and identity chain |
| 🎯 Pentester | Test each hop for implicit trust |
| 📋 Auditor | The reference architecture is your benchmark |
| ⚖️ Risk / GRC | Maturity model supports roadmap and risk acceptance |

> **📖 Glossary Box**
> - **Zero Trust:** a security model that assumes no implicit trust based on network location; every access request is authenticated, authorised and continuously evaluated (NIST SP 800-207).
> - **Policy decision point (PDP):** where access decisions are made. **Policy enforcement point (PEP):** where they are enforced.
> - **Policy-as-code:** access rules written in code (e.g. Open Policy Agent/Rego, Cedar) and version-controlled.
> - **Workload identity:** cryptographic identity for software (e.g. SPIFFE IDs, cloud workload identities).
> - **Continuous evaluation:** re-checking access during a session (device posture, risk signals), not only at login.
> - **MCP gateway:** a proxy in front of MCP servers that enforces authentication, policy and logging.

---

## 24.1 Simple Breakdown: Every Door Checks, Every Time

**Analogy: an office where every internal door has a badge reader.** The old model was a castle: one strong gate, and once inside you could go anywhere. Zero Trust puts a badge reader on every door, checks the badge **every time**, issues badges that **expire quickly**, and records every tap.

For agents and MCP, the "doors" are: the host connecting to a server, the server accepting a tool call, the server calling a downstream API, and an agent calling another agent.

---

## 24.2 Real-World Implementation

### 24.2.1 Zero Trust principles applied to MCP

| NIST SP 800-207 tenet (paraphrased) | Applied to agents and MCP |
|---|---|
| All data sources and computing services are resources | Every MCP server and tool is a resource with an owner and policy |
| All communication is secured regardless of location | TLS for internal MCP too; no "it's on the internal network" exceptions |
| Access granted per session | Short-lived, audience-bound tokens per server |
| Access determined by dynamic policy | Policy considers user, agent, tool tier, data sensitivity, device, risk |
| Monitor integrity and posture of assets | Inventory and integrity of servers and tool definitions (Chapter 22) |
| Authentication and authorisation are dynamic and strictly enforced | Validate every request; re-evaluate on risk change |
| Collect information to improve security | Log every MCP call; feed detections (Chapter 19) |

### 24.2.2 The identity chain

```
 ┌──────┐  SSO+MFA  ┌───────┐  OAuth (aud=gw)  ┌──────────┐  token exchange  ┌──────────┐  own scoped  ┌──────────┐
 │ USER ├──────────▶│ HOST/ ├─────────────────▶│ MCP      ├─────────────────▶│ MCP      ├─────────────▶│DOWNSTREAM│
 │      │ device    │CLIENT │  + PKCE          │ GATEWAY  │ (aud=server,     │ SERVER   │ per-user     │ API      │
 └──────┘ posture   └───────┘                  │ PEP+PDP  │  user+agent)     │          │ token        └──────────┘
                                               └────┬─────┘                  └──────────┘
                                                    │ every decision logged → SIEM
   At EVERY hop: who is the user? which agent/client? which tool? is it allowed now?
                    Figure 24.1: The end-to-end identity chain
```

**Rules for the chain:**

1. **The user's identity travels the whole way**, combined with the agent's identity (delegation, Chapter 18).
2. **Each hop gets a token for that hop** (audience-bound); no passthrough (Chapter 23).
3. **Privileges can only narrow** as you go down the chain, never widen.
4. **Every hop logs** the user, agent, client, tool and decision with a shared trace ID.

### 24.2.3 The MCP gateway

| Gateway function | Detail |
|---|---|
| Authentication | Validate client tokens (from corporate IdP); mTLS to servers |
| Authorisation | Policy per user, group, agent, server, tool and tier |
| Server allow-list | Only approved servers reachable; shadow servers blocked |
| Definition integrity | Pin and compare tool definition hashes; block changes (Chapter 22) |
| Content inspection | Scan descriptions, arguments and results for injection, secrets, PII |
| Rate limits and budgets | Per user/agent/tool (Chapter 17) |
| Token exchange | Issue per-server, audience-bound tokens |
| Logging | Full call log to SIEM |
| Kill switch | Disable a tool, server, agent or user instantly (Chapter 19) |

**Maturity note:** MCP gateways are offered by API-gateway vendors, security vendors, cloud providers and open-source projects. **Status: emerging market.** Evaluate against the functions above rather than product names.

### 24.2.4 Policy-as-code for tool calls

A plain-English policy, as it would be written in a policy engine:

```
  ALLOW tool call IF
      user is authenticated with MFA on a managed device
  AND agent is registered AND agent is approved for this server
  AND tool is in the agent's allow-list
  AND tool tier ≤ agent's approved autonomy level
        (T3/T4 → require recorded human approval within last 5 minutes)
  AND user has the business permission for the target record
  AND data classification of target ≤ user's clearance
  AND request is within rate and budget limits
  OTHERWISE DENY and log reason
            Figure 24.2: A tool-call policy expressed in plain language
```

| Policy input | Source |
|---|---|
| User, groups, MFA, device posture | Identity provider; device management |
| Agent identity, approval, autonomy level | Agent inventory (Chapter 19) |
| Tool tier | Tool register (Chapter 16) |
| Record permission | Business application (or its API) |
| Data classification | Data catalogue / labels |
| Human approval | Approval service |
| Budget | Usage metering |

---

## 24.3 Threat Landscape: Where Implicit Trust Hides

| # | Implicit trust | Why it's dangerous | OWASP | NIST AI 600-1 |
|---|---|---|---|---|
| 1 | "Internal network = trusted" | Any compromised laptop can call internal MCP servers | MCP Top 10 (auth) | Information Security |
| 2 | "Authenticated client = authorised for all tools" | No per-tool policy | LLM06; ASI02 | Information Security |
| 3 | "Agent is ours, so trust its requests" | Hijacked agents (ASI01, ASI10) | ASI10 | Information Security |
| 4 | "Server was approved last year" | Rug pulls, new vulnerabilities | MCP03; ASI04 | Value Chain |
| 5 | "Long-lived token is convenient" | Theft gives lasting access | ASI03 | Information Security |
| 6 | "Logging at the app is enough" | No central view across servers | MCP Top 10 (audit) | Information Security |
| 7 | "Developers' local servers are personal" | Shadow MCP with corporate data | MCP Top 10 (shadow servers) | Value Chain |

---

## 24.4 Defensive Playbook & Governance

### 24.4.1 Reference architecture for enterprise MCP

```
 ┌────────────── USERS & DEVICES ──────────────┐
 │ SSO + MFA · managed devices · posture check │
 └───────────────────────┬─────────────────────┘
                         ▼
 ┌────────────── HOSTS / AGENT PLATFORMS ──────┐   managed config, server allow-list,
 │ desktop assistants · IDEs · agent runtimes  │   local servers containerised
 └───────────────────────┬─────────────────────┘
                         ▼  OAuth (corporate IdP)
 ┌────────────── MCP GATEWAY (PEP) ────────────┐◀── POLICY ENGINE (PDP, policy-as-code)
 │ authN · per-tool policy · definition pinning│◀── agent inventory · tool register
 │ content inspection · rate limits · logging  │◀── data classification · approvals
 └───────┬─────────────────┬──────────────────┘
         ▼                 ▼                         ──▶ SIEM / SOAR (Chapter 19)
 ┌───────────────┐  ┌───────────────────┐
 │ INTERNAL MCP  │  │ APPROVED VENDOR   │  each server: workload identity, private
 │ SERVERS       │  │ MCP SERVERS       │  network, scoped per-user downstream tokens
 └───────┬───────┘  └─────────┬─────────┘
         ▼                    ▼
   internal APIs/data     SaaS APIs
          Figure 24.3: Enterprise MCP reference architecture
```

### 24.4.2 Maturity model

| Level | Name | Characteristics |
|---|---|---|
| **M0** | Ad hoc | Users install any servers; static API keys; no inventory |
| **M1** | Inventoried | Server inventory; some approval; secrets moved to vaults |
| **M2** | Controlled | Allow-list enforced on hosts; OAuth with audience checks; local servers containerised; logging |
| **M3** | Zero Trust | Gateway with per-tool policy-as-code; delegated tokens; definition pinning; SIEM detections |
| **M4** | Adaptive | Continuous evaluation with risk signals; automated response; regular purple-team exercises |

> **Target:** most organisations should aim for **M2 within 6 months** and **M3 within 12–18 months** for sensitive data. *(Our guidance; adjust to your risk appetite.)*

### 24.4.3 Roadmap

| Phase | Actions |
|---|---|
| 0–90 days | Discover servers (configs, network, IdP consents); inventory; block known-bad; move keys to vaults; publish an MCP usage standard |
| 3–6 months | Host allow-lists; containerise local servers; OAuth with corporate IdP; central logging |
| 6–12 months | Deploy gateway; policy-as-code for T3/T4 tools; definition pinning; detections |
| 12–18 months | Delegated tokens end-to-end; continuous evaluation; automated kill switch; regular testing |

> **🎯 Pentester tip:** From a standard employee laptop on the internal network, try to reach MCP servers directly (bypassing the gateway). Then try tools outside your role through the gateway. Every success is implicit trust.
>
> **📋 Auditor tip:** Assess the organisation against the M0–M4 model with evidence for each level claimed.

---

## 24.5 Component Control Card 24.1: MCP Gateway & Zero Trust Policy

```
 ┌──────────────────────── COMPONENT CONTROL CARD 24.1 ─────────────────────────┐
 │ COMPONENT: MCP gateway, policy engine and identity chain                     │
 │                                             LAYERS: L6 (main), L1, L5, L7, L8 │
 │  User (SSO+MFA+device) → Host → GATEWAY (authN, per-tool policy-as-code,     │
 │  pinning, inspection, limits, logs, kill switch) → Server (workload ID) →    │
 │  Downstream (per-user scoped token)        Privileges only NARROW downstream │
 └──────────────────────────────────────────────────────────────────────────────┘
```

**Top threats:** network-based implicit trust; authenticated-equals-authorised; trusting own agents; stale approvals; long-lived tokens; fragmented logging; shadow MCP.
*OWASP MCP Top 10 (beta) · LLM06 · Agentic ASI02, ASI03, ASI10*

**Control requirement (one sentence):** *All enterprise MCP traffic must pass through a policy enforcement point that authenticates the user, device and agent, authorises each tool call against policy-as-code using tool tier and data sensitivity, issues per-hop audience-bound tokens, and logs every decision centrally, with no network-based implicit trust.*

| # | Secure configuration baseline | Level |
|---|---|---|
| 1 | All MCP access via gateway; direct server access blocked by network policy | **Should** (Must for sensitive data) |
| 2 | SSO + MFA + device posture for MCP access to sensitive servers | **Must** |
| 3 | Per-tool authorisation policy (user, agent, tier, data class) | **Must** |
| 4 | Policy-as-code, version-controlled and reviewed | **Should** |
| 5 | Per-hop audience-bound, short-lived tokens; privileges only narrow | **Must** |
| 6 | Workload identity (mTLS) between gateway and servers | **Should** |
| 7 | TLS on all internal MCP traffic | **Must** |
| 8 | Central logging of all decisions with trace IDs to SIEM | **Must** |
| 9 | Kill switch at gateway (tool/server/agent/user) | **Must** |
| 10 | Shadow MCP discovery and blocking | **Should** |
| 11 | Maturity assessment (M0–M4) and roadmap | **Should** |
| 12 | Continuous evaluation (risk-based re-authorisation) | **Nice-to-have** |

**Framework mapping**

| Framework | Mapping |
|---|---|
| NIST SP 800-207 | Zero Trust tenets; PDP/PEP architecture |
| NIST AI RMF | GOVERN 1.4, 6.1; MEASURE 2.7; MANAGE 2.2, 2.4 |
| NIST AI 600-1 | Information Security; Value Chain |
| ISO/IEC 42001 | Annex A use of AI systems; third-party relationships |
| ISO/IEC 27001:2022 | A.5.15, A.5.16, A.5.18; A.8.2; A.8.5; A.8.20–A.8.22; A.8.15, A.8.16 |
| NIST SP 800-53 Rev. 5 | AC-3, AC-4, AC-6, AC-24 (access control decisions), IA-2, IA-9, SC-7, SC-8, AU-6, CA-7 |
| CISA Zero Trust Maturity Model v2.0 | Identity, Devices, Networks, Applications & Workloads, Data pillars |
| CSA AICM v1.1 | Identity & Access Management; Infrastructure Security; Logging & Monitoring |
| EU AI Act | Art. 15 (cybersecurity) for high-risk |

**🎯 Pentester view**

| Test | How | Fail looks like |
|---|---|---|
| Gateway bypass | Call servers directly from internal network | Reachable |
| Per-tool policy | Call tools outside your role | Allowed |
| Device posture | Connect from unmanaged device | Allowed to sensitive server |
| Token scope | Use gateway token on server directly or vice versa | Accepted |
| Kill switch | Ask for a tool disable mid-test | Slow or ineffective |
| Logging | Check your calls in SIEM | Missing or incomplete |

**📋 Auditor view**

- Reference architecture and network diagrams
- Gateway configuration and policy repository (with reviews)
- IdP conditional-access rules
- Token configuration (lifetimes, audiences)
- SIEM log samples
- Maturity assessment and roadmap

*Audit questions:* "Can anyone on the internal network reach an MCP server without the gateway?" · "Show me the policy that decides whether an agent can call the refund tool."

**⚖️ Risk view**

- *Sample risk statement:* "Because internal MCP servers trust any request from the corporate network, a single compromised laptop could use them to read and modify customer data across systems."
- *Key risk indicators:* % MCP traffic through gateway; servers reachable directly; policy coverage of T3/T4 tools; maturity level vs. target.

---

## Key Takeaways & Cheat Sheet

```
 ╔══════════════════════════════════════════════════════════════════════════╗
 ║                CHAPTER 24: KEY TAKEAWAYS & CHEAT SHEET                   ║
 ╠══════════════════════════════════════════════════════════════════════════╣
 ║ 1. Zero Trust: every door checks, every time, even inside the building.  ║
 ║ 2. Identity chain: user + agent identity travel end to end; each hop     ║
 ║    gets its own token; privileges only NARROW.                           ║
 ║ 3. MCP gateway = policy enforcement point: authN, per-tool policy,       ║
 ║    pinning, inspection, limits, logs, kill switch.                       ║
 ║ 4. Policy-as-code uses user, device, agent, tool tier, data class,       ║
 ║    approval, budget.                                                     ║
 ║ 5. Maturity M0 (ad hoc) → M4 (adaptive). Aim for M2 in 6 months.         ║
 ╠══════════════════════════════════════════════════════════════════════════╣
 ║ CHECKLIST                                                                ║
 ║ [ ] All traffic via gateway         [ ] SSO + MFA + device posture       ║
 ║ [ ] Per-tool policy-as-code         [ ] Per-hop audience-bound tokens    ║
 ║ [ ] mTLS gateway ↔ servers          [ ] TLS internally                   ║
 ║ [ ] Central decision logs           [ ] Gateway kill switch              ║
 ║ [ ] Shadow MCP blocking             [ ] Maturity assessment              ║
 ╠══════════════════════════════════════════════════════════════════════════╣
 ║ FRAMEWORK MAPPING ROW                                                    ║
 ║ NIST SP 800-207 · CISA ZTMM v2.0 · OWASP MCP Top 10 · ASI02/03/10 ·      ║
 ║ ISO 27001 A.5.15/A.8.2/A.8.5/A.8.20–22 · 800-53 AC-3/AC-4/AC-24/IA-9/    ║
 ║ SC-7/CA-7 · NIST AI RMF GV-6.1, MG-2.4                                   ║
 ╚══════════════════════════════════════════════════════════════════════════╝
```

---

## End of Part 4

You now have the full MCP picture: architecture, transport, tool integrity, authorization and Zero Trust. **Part 5** turns everything in this book into an **AI security programme**, and **Part 6** gives you the **Control Reference**: the master matrix, crosswalks and role-based guides.

## References (Chapter 24)

1. NIST SP 800-207, Zero Trust Architecture, August 2020.
2. CISA, Zero Trust Maturity Model, Version 2.0, April 2023.
3. MCP specification and Security Best Practices, modelcontextprotocol.io.
4. OWASP MCP Top 10 (beta); OWASP MCP Security Cheat Sheet.
5. ISO/IEC 27001:2022; NIST SP 800-53 Rev. 5; NIST AI RMF.

## Figure Briefs (Chapter 24)

| Figure | Content | Style note |
|---|---|---|
| 24.0 | Office with badge readers on every door | Full page |
| 24.1 | Identity chain | Long horizontal chain with token icons per hop |
| 24.2 | Policy in plain language | Code-style box |
| 24.3 | Enterprise reference architecture | Stacked layers, gateway highlighted |
| Card 24.1 | Card header | Reuse template |

## Originality Check (Chapter 24), 6 Dec 2026

| Item | Result | Action |
|---|---|---|
| Chapter text, M0–M4 maturity model, reference architecture, roadmap | Written from scratch for this book | Keep |
| Zero Trust tenets table | Paraphrased from NIST SP 800-207, cited | Cited |
| Badge-reader analogy | Common Zero Trust metaphor; our scene and wording | Keep |
| CISA ZTMM v2.0 date | From memory (April 2023) | Re-verify at copy-edit |
