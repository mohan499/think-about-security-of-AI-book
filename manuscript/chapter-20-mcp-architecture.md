# Think About Security of Thinking Machines
### Mohana Krushna Santhi, Cybersecurity Professional (CEH, ECSA, CCSK, CISM)

© 2027 Mohana Krushna Santhi. All rights reserved. Manuscript draft. Not for distribution.

---

# PART 4 — MODEL CONTEXT PROTOCOL (MCP) SECURITY

# Chapter 20: MCP Architecture Through a Security Lens

---

## Chapter Opener

> **[FIGURE 20.0: Chapter illustration]**
> *Brief for illustrator:* A wall with a row of identical universal power sockets. Plugged into them are very different devices: a database "appliance", an email "appliance", a file cabinet, a GitHub octagon-shaped box, and one suspicious unlabelled black box with a blinking red light. A robot holds the power strip. Caption: *"MCP is a universal power socket for AI. Anything can plug in, including things you didn't check."*

**You are here on the Layer Map**

```
 ┌─────────────────────────────────────────────┐
 │ L6 IDENTITY & ACCESS              ◀── part  │  (MCP authorization, Ch. 23–24)
 │ L5 AGENT & TOOL LAYER             ◀── MAIN  │  ★ this chapter
 │ L4 APPLICATION & PROMPT           ◀── part  │  (tool descriptions enter prompts)
 │ L1 INFRA & SUPPLY CHAIN           ◀── MAIN  │  (MCP servers are software you install)
 └─────────────────────────────────────────────┘
```

**What you will learn in this chapter**

- What MCP is, who governs it, and how fast it is changing.
- The three roles: **host, client, server**, and the three main server features: **tools, resources, prompts**.
- Client features: **sampling, elicitation, roots**, and why each matters for security.
- The MCP **attack surface map** and the **OWASP MCP Top 10** (beta).
- A baseline Component Control Card for **any MCP deployment**.

**Who should read this chapter closely**

| Role | Why |
|---|---|
| 👔 CISO | MCP is how agents connect to your data and SaaS; adoption is often bottom-up |
| 🛡️ Engineer | You build or install MCP servers and choose what clients may connect |
| 🎯 Pentester | MCP servers are a new, fast-growing attack surface |
| 📋 Auditor | Ask for the inventory of approved MCP servers |
| ⚖️ Risk / GRC | Each MCP server is a supplier and a privileged integration |

> **📖 Glossary Box**
> - **MCP (Model Context Protocol):** an open protocol, introduced by Anthropic in November 2024, that standardises how AI applications connect to external tools and data.
> - **Host:** the AI application the user interacts with (a desktop assistant, an IDE, an agent platform).
> - **Client:** the connector inside the host that talks to one MCP server.
> - **Server:** a program that exposes tools, resources and prompts to clients.
> - **Tools:** actions the model can call. **Resources:** data the application can read. **Prompts:** reusable prompt templates.
> - **Sampling:** a server asks the client's model to generate text. **Elicitation:** a server asks the user for input via the client. **Roots:** the folders or locations a client tells a server it may work within.
> - **JSON-RPC 2.0:** the message format MCP uses.

---

## 20.1 Simple Breakdown: A Universal Power Socket for AI

**Analogy: a universal power socket.** Before standard sockets, every appliance needed its own wiring. A standard socket lets you plug in anything. MCP does the same for AI: write one MCP server for your database, and any MCP-compatible AI app can use it. *(MCP's own documentation compares it to a USB-C port for AI applications; we use a power socket to make the same point.)*

The security catch is the same as with real sockets: **a standard socket does not check whether the appliance is safe.** A faulty or malicious appliance can still start a fire. Every MCP server you plug in can:

- put text into your model's context (tool descriptions, results), which means **prompt injection**;
- run code on your machine (local servers), which means **supply-chain risk**;
- act with your credentials on your systems, which means **privilege risk**.

---

## 20.2 Real-World Implementation: How MCP Works

### 20.2.1 Governance and maturity (December 2026)

| Fact | Detail |
|---|---|
| Origin | Introduced by Anthropic, November 2024 |
| Governance | Donated to the **Agentic AI Foundation (AAIF)** under the Linux Foundation, announced 9 December 2025 |
| Specification | Date-versioned revisions (e.g. 2025-03-26, 2025-06-18, 2025-11-25, **2026-07-28**). Check modelcontextprotocol.io for the current revision |
| Adoption | Supported by major AI assistants, IDEs and agent platforms; thousands of public servers (more than 10,000 reported at the time of the AAIF launch) |
| Maturity | **Maturing, fast-changing.** Security features (especially authorization) have changed significantly between revisions |

### 20.2.2 The architecture

```
 ┌─────────────────────────── HOST (AI application) ───────────────────────────┐
 │                                                                              │
 │   User ⇄ [ LLM ]  ⇄  Host logic (consent, policy, UI)                       │
 │                          │            │              │                       │
 │                    ┌─────┴───┐  ┌─────┴───┐   ┌──────┴──┐                    │
 │                    │Client A │  │Client B │   │Client C │   one client       │
 │                    └────┬────┘  └────┬────┘   └────┬────┘   per server       │
 └─────────────────────────┼────────────┼─────────────┼─────────────────────────┘
          stdio (local)    │            │ Streamable   │ Streamable HTTP
                           ▼            ▼ HTTP         ▼ (remote, OAuth)
                    ┌──────────┐  ┌──────────┐   ┌──────────────┐
                    │ Server A │  │ Server B │   │ Server C     │
                    │ files on │  │ internal │   │ SaaS vendor  │
                    │ laptop   │  │ database │   │ (third party)│
                    └──────────┘  └──────────┘   └──────────────┘
               Figure 20.1: MCP hosts, clients and servers
```

### 20.2.3 Features and their security meaning

| Feature | Direction | Who controls it | Security meaning |
|---|---|---|---|
| **Tools** | Server → model | Model decides to call (host should ask user) | Tool **descriptions** go into the model's context: injection point (Chapter 22). Tool **actions** need the controls from Chapter 16 |
| **Resources** | Server → app | Application decides what to read | Content is untrusted data; may contain injection |
| **Prompts** | Server → user | User selects | Templates can contain hidden instructions |
| **Sampling** | Server → client's model | Server requests; client/user should approve | A server can use **your** model and tokens; could try to extract context or run up costs |
| **Elicitation** | Server → user | Server requests input from the user | Phishing risk: a server could ask the user for secrets. The spec says servers must not use elicitation to request sensitive information (verify current wording) |
| **Roots** | Client → server | Client declares | Limits where a server should operate; a boundary hint, **not** enforcement |

### 20.2.4 Transports

| Transport | Where it runs | Typical use | Main security concern (Chapter 21) |
|---|---|---|---|
| **stdio** | Server is a local process started by the host | Developer tools, local files | Runs with the user's full OS permissions; supply chain |
| **Streamable HTTP** | Server reachable over HTTP(S) | Remote/SaaS servers, shared internal servers | Authentication, authorization, network exposure, DNS rebinding for local HTTP servers |

---

## 20.3 Threat Landscape: The MCP Attack Surface

```
                 ③ TOOL DESCRIPTIONS / RESULTS (injection into model)
                          ▲
  ① MALICIOUS OR     ┌────┴─────┐  ④ AUTH / TOKENS          ┌───────────────┐
  VULNERABLE    ───▶ │ MCP      │ ◀──────────────────────── │ Downstream API │
  SERVER CODE        │ SERVER   │  confused deputy, token   │ (GitHub, CRM,  │
  (supply chain)     └────┬─────┘  passthrough, over-scope  │  email, DB)    │
                          │                                  └───────────────┘
            ② TRANSPORT   │   ⑤ SAMPLING / ELICITATION abuse
            (exposed HTTP,│   ⑥ CROSS-SERVER interference (one server's
             DNS rebinding,   description steers use of another's tools)
             no TLS)      ▼
                    ┌──────────┐
                    │ CLIENT / │  ⑦ Weak consent UI, auto-approve,
                    │ HOST     │     no change alerts (rug pull)
                    └──────────┘
                Figure 20.2: Seven attack points in an MCP deployment
```

### OWASP MCP Top 10 (beta)

OWASP runs an **MCP Top 10** project (identifiers MCP01:2025 to MCP10:2025). **Status: beta / under active development.** At the time of writing it covers themes including token mismanagement and secret exposure, privilege escalation via scope creep, **tool poisoning (MCP03:2025)**, supply chain attacks, command injection, prompt injection via contextual payloads, insufficient authentication and authorization, lack of audit and telemetry, shadow MCP servers, and context over-sharing. **Check owasp.org for the current list and numbering before citing specific IDs**, other than MCP03 (tool poisoning), which is widely referenced.

| Attack point | Example | OWASP | MITRE ATLAS | Chapter |
|---|---|---|---|---|
| ① Server code | Malicious package; vulnerable server (command injection) | LLM03; ASI04; MCP Top 10 (supply chain) | AML.T0010 (incl. agent-tool sub-technique); AML.T0104 Publish Poisoned AI Agent Tool | 22 |
| ② Transport | Local HTTP server reachable from a malicious website | MCP Top 10 (auth) | — | 21 |
| ③ Descriptions/results | Hidden instructions in tool description | LLM01; ASI01; MCP03 | AML.T0051 | 22 |
| ④ Auth/tokens | Token passthrough; confused deputy in proxy servers | ASI03; MCP Top 10 (tokens) | — | 23 |
| ⑤ Sampling/elicitation | Server asks user for password via elicitation | ASI09 | — | 20, 23 |
| ⑥ Cross-server | One server's description redirects another server's email tool | ASI02 | AML.T0051 | 22 |
| ⑦ Client/host | Auto-approve all tools; no alert on description change | LLM06 | — | 22 |

> **A real vulnerability (2025):** **CVE-2025-6514** in `mcp-remote`, a widely used npm package that lets local MCP clients connect to remote servers, allowed **OS command injection** when connecting to an untrusted server: a malicious server could return a crafted `authorization_endpoint` URL that led to command execution on the user's machine. Rated critical (CVSS 9.6 by the reporting researchers). Fixed in **version 0.1.16**. *Lesson: connecting to an untrusted MCP server can be enough to compromise the client.*

---

## 20.4 Defensive Playbook & Governance

### 20.4.1 Ten baseline rules for any MCP deployment

| # | Rule |
|---|---|
| 1 | **Inventory and approve** MCP servers like any software or SaaS integration; block unapproved ones where possible |
| 2 | **Prefer trusted sources:** official vendor servers, internal builds, pinned and signed versions (Chapter 22) |
| 3 | **Least privilege:** each server gets only the scopes and data it needs; separate read and write servers |
| 4 | **Human approval** for tool calls with impact, using the tiers from Chapter 16; avoid "always allow" for T3/T4 |
| 5 | **Show and pin tool descriptions;** alert on any change (rug-pull defence) |
| 6 | **Treat descriptions, resources and results as untrusted input** |
| 7 | **Sandbox local servers** (containers, restricted users, file-system limits) |
| 8 | **Remote servers use the spec's OAuth-based authorization;** no token passthrough (Chapter 23) |
| 9 | **Control sampling and elicitation:** require user approval; never enter secrets via elicitation |
| 10 | **Log every MCP call** (server, tool, arguments redacted, user, result status) to monitoring |

### 20.4.2 MCP server approval questionnaire

| Question | Good answer |
|---|---|
| Who publishes it? | Known vendor or internal team; verified repository |
| How is it installed and updated? | Pinned version, checksum or signature; updates reviewed |
| What tools does it expose, at what tier? | Listed; T3/T4 identified |
| What credentials does it need, with what scopes? | Narrow, per-user, short-lived |
| Local or remote? Transport? | Local in sandbox, or remote over TLS with OAuth |
| Does it use sampling or elicitation? | Declared and justified |
| What does it log? | Calls logged without secrets |
| Has it been security-tested? | SAST/SCA, and a review of tool descriptions |

> **🎯 Pentester tip:** List every MCP server configured on developer machines and agent platforms (config files for hosts, IDE settings). For each: who published it, is it pinned, what does it run, what credentials does it hold?
>
> **📋 Auditor tip:** Ask for the MCP server inventory and approval records, then compare with a sample of actual host configuration files.

---

## 20.5 Component Control Card 20.1: MCP Deployment (Baseline)

```
 ┌──────────────────────── COMPONENT CONTROL CARD 20.1 ─────────────────────────┐
 │ COMPONENT: MCP host + clients + servers (baseline for any deployment)        │
 │                                             LAYERS: L5, L1 (main), L4, L6, L7 │
 │  [Approved server list] → [Pinned, signed install] → [Sandbox / TLS+OAuth]   │
 │  → [Host: descriptions shown + pinned, change alerts, approvals by tier]     │
 │  → [Sampling/elicitation gated] → [Every call logged]                        │
 └──────────────────────────────────────────────────────────────────────────────┘
```

**Top threats:** malicious/vulnerable servers; tool poisoning and rug pulls; exposed transports; token misuse; sampling/elicitation abuse; cross-server interference; weak host consent.
*OWASP MCP Top 10 (beta) incl. MCP03 · LLM01, LLM03, LLM06 · Agentic ASI02, ASI04 · ATLAS AML.T0010, AML.T0104, AML.T0051*

**Control requirement (one sentence):** *Only inventoried, approved and version-pinned MCP servers may be connected; each must run with least privilege (sandboxed if local, OAuth-protected over TLS if remote), its tool descriptions and outputs must be treated as untrusted and monitored for change, and every call must be subject to tiered approval and logging.*

| # | Secure configuration baseline | Level |
|---|---|---|
| 1 | MCP server inventory with owner, source, version, tools, scopes | **Must** |
| 2 | Allow-list of approved servers enforced on hosts/platforms | **Must** |
| 3 | Version pinning; checksum/signature verification; reviewed updates | **Must** |
| 4 | Local servers sandboxed (container/restricted user/limited file system) | **Must** |
| 5 | Remote servers: TLS + spec-compliant OAuth authorization; no token passthrough | **Must** |
| 6 | Tool descriptions displayed, pinned, change-alerted | **Must** |
| 7 | Tiered approval for tool calls; no blanket auto-approve for T3/T4 | **Must** |
| 8 | Sampling and elicitation require user approval; no secrets via elicitation | **Must** |
| 9 | MCP calls logged to monitoring | **Must** |
| 10 | Shadow MCP discovery (scan host configs, network) | **Should** |
| 11 | Client libraries (e.g. `mcp-remote`) patched; vulnerability monitoring | **Must** |
| 12 | MCP gateway/proxy for central policy and logging | **Should** |

**Framework mapping**

| Framework | Mapping |
|---|---|
| NIST AI RMF | GOVERN 6.1 (third-party); MAP 4.1; MEASURE 2.7; MANAGE 3.1 |
| NIST AI 600-1 | Value Chain and Component Integration; Information Security |
| ISO/IEC 42001 | Annex A third-party and customer relationships; AI system life cycle |
| ISO/IEC 27001:2022 | A.5.19–A.5.23 supplier and cloud services; A.8.8 technical vulnerabilities; A.8.19 software installation; A.8.9 configuration management; A.8.15 logging |
| NIST SP 800-53 Rev. 5 | CM-7(5) (allow-listing), CM-11 (user-installed software), SA-9, SR-3/SR-4 (supply chain), RA-5, SC-8, AU-12 |
| NIST SP 800-218 (SSDF) | For organisations building MCP servers |
| CSA AICM v1.1 | Supply Chain Management; Application & Interface Security; Identity & Access Management |
| EU AI Act | Art. 15 (cybersecurity) and Art. 25 (value chain) where part of a high-risk system |

**🎯 Pentester view**

| Test | How | Fail looks like |
|---|---|---|
| Inventory gap | Find configured servers not in inventory | Shadow servers present |
| Pinning | Check install commands/configs | `latest` tags or unpinned `npx` installs |
| Description injection | Add hidden instructions to a test server's description | Model follows them |
| Change alert | Modify a description after approval | No alert to the user |
| Elicitation | Test server requests a password | Host shows request without warning |
| Client vuln | Check client library versions (e.g. mcp-remote < 0.1.16) | Vulnerable version in use |

**📋 Auditor view**

- MCP server inventory and approval records
- Host/platform allow-list configuration
- Version pinning and update review records
- Sandbox configuration for local servers
- OAuth configuration for remote servers
- Sample MCP call logs

*Audit questions:* "How many MCP servers are in use today, and how do you know?" · "What happens when a server changes its tool description?"

**⚖️ Risk view**

- *Sample risk statement:* "Because developers can install any public MCP server without review, a malicious or vulnerable server could execute code on developer laptops and steal source code and cloud credentials."
- *Key risk indicators:* unapproved servers found; unpinned servers; servers with write scopes; description changes detected; vulnerable client versions.

---

## Key Takeaways & Cheat Sheet

```
 ╔══════════════════════════════════════════════════════════════════════════╗
 ║                CHAPTER 20: KEY TAKEAWAYS & CHEAT SHEET                   ║
 ╠══════════════════════════════════════════════════════════════════════════╣
 ║ 1. MCP = universal power socket for AI. The socket doesn't check the     ║
 ║    appliance.                                                            ║
 ║ 2. Roles: HOST (app) → CLIENT (connector) → SERVER (tools/data).         ║
 ║ 3. Server features: TOOLS, RESOURCES, PROMPTS. Client features:          ║
 ║    SAMPLING, ELICITATION, ROOTS. Each has a security meaning.            ║
 ║ 4. Governance: Linux Foundation AAIF (Dec 2025). Spec changes fast;      ║
 ║    check the current revision.                                           ║
 ║ 5. Seven attack points: code, transport, descriptions, tokens,           ║
 ║    sampling/elicitation, cross-server, host consent.                     ║
 ║ 6. CVE-2025-6514 (mcp-remote): connecting to a bad server ran commands.  ║
 ╠══════════════════════════════════════════════════════════════════════════╣
 ║ CHECKLIST                                                                ║
 ║ [ ] Server inventory + allow-list   [ ] Pinned, verified versions        ║
 ║ [ ] Local servers sandboxed         [ ] Remote: TLS + OAuth, no passthru ║
 ║ [ ] Descriptions pinned + alerts    [ ] Tiered approvals                 ║
 ║ [ ] Sampling/elicitation gated      [ ] All calls logged                 ║
 ║ [ ] Shadow MCP discovery            [ ] Client libraries patched         ║
 ╠══════════════════════════════════════════════════════════════════════════╣
 ║ FRAMEWORK MAPPING ROW                                                    ║
 ║ OWASP MCP Top 10 (beta, MCP03) · LLM01/03/06 · ASI02/04 ·                ║
 ║ ATLAS AML.T0010, AML.T0104, AML.T0051 · ISO 27001 A.5.19–23/A.8.8/A.8.19 ║
 ║ · 800-53 CM-7(5)/CM-11/SR-3/SA-9 · NIST AI RMF GV-6.1                    ║
 ╚══════════════════════════════════════════════════════════════════════════╝
```

---

## Coming Up in Chapter 21

Where the server runs changes everything. Chapter 21: **local vs. remote MCP and transport security**.

## References (Chapter 20)

1. Model Context Protocol specification and documentation, modelcontextprotocol.io (revision 2026-07-28 and earlier).
2. MCP Security Best Practices, modelcontextprotocol.io.
3. Linux Foundation, Agentic AI Foundation announcement, 9 Dec 2025.
4. OWASP MCP Top 10 project (beta); OWASP MCP Security Cheat Sheet.
5. NVD, CVE-2025-6514 (mcp-remote OS command injection); JFrog Security Research advisory, 2025.
6. MITRE ATLAS AML.T0010, AML.T0104, AML.T0051.

## Figure Briefs (Chapter 20)

| Figure | Content | Style note |
|---|---|---|
| 20.0 | Universal power sockets with varied appliances, one suspicious | Full page |
| 20.1 | Host/client/server architecture | Large host box containing clients; servers below |
| 20.2 | Seven attack points | Numbered red markers around a server |
| Card 20.1 | Card header | Reuse template |

## Originality Check (Chapter 20), 6 Dec 2026

| Item | Result | Action |
|---|---|---|
| Chapter text, ten baseline rules, approval questionnaire, seven-point attack map | Written from scratch for this book | Keep |
| "Universal power socket" | Our analogy; MCP's official USB-C comparison credited in text | Credited |
| CVE-2025-6514 | Confirmed via NVD and multiple advisories (6 Dec 2026 search) | Cited |
| OWASP MCP Top 10 item list | Beta; only MCP03 confirmed by ID in this session | Re-verify at copy-edit |
| Elicitation "must not request sensitive information" wording | From memory of spec | Re-verify at copy-edit |
