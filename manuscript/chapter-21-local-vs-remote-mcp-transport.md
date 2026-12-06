# Think About Security of Thinking Machines
### Mohana Krushna Santhi, Cybersecurity Professional (CEH, ECSA, CCSK, CISM)

© 2027 Mohana Krushna Santhi. All rights reserved. Manuscript draft. Not for distribution.

---

# Chapter 21: Local vs. Remote MCP and Transport Security

---

## Chapter Opener

> **[FIGURE 21.0: Chapter illustration]**
> *Brief for illustrator:* Split scene. Left: a tradesperson working inside your house, with access to every room (local server). Right: a delivery hatch in a secure wall, where a courier hands parcels through a window after showing ID to a camera (remote server). Caption: *"A local server is a worker inside your house. A remote server is a courier at the hatch. Secure each differently."*

**You are here on the Layer Map**

```
 ┌─────────────────────────────────────────────┐
 │ L6 IDENTITY & ACCESS              ◀── part  │  (remote auth)
 │ L5 AGENT & TOOL LAYER             ◀── part  │
 │ L1 INFRASTRUCTURE                 ◀── MAIN  │  ★ this chapter (hosts, network, TLS)
 └─────────────────────────────────────────────┘
```

**What you will learn in this chapter**

- The difference between **stdio (local)** and **Streamable HTTP (remote or local-network)** MCP transports.
- Why local servers run with **your full permissions**, and how to sandbox them.
- **DNS rebinding** and why local HTTP servers must validate the **Origin** header and bind to localhost.
- Hardening **remote MCP servers**: TLS, authentication, sessions, rate limits, network placement.
- A decision table for choosing local, internal-remote or third-party-remote.

**Who should read this chapter closely**

| Role | Why |
|---|---|
| 👔 CISO | Developer laptops running local MCP servers are a new endpoint risk |
| 🛡️ Engineer / Platform | You choose the transport and the hosting pattern |
| 🎯 Pentester | Look for MCP servers listening on network ports without auth |
| 📋 Auditor | Check sandboxing for local servers and TLS/auth for remote |
| ⚖️ Risk / GRC | Location decides who is responsible and what can go wrong |

> **📖 Glossary Box**
> - **stdio transport:** the host starts the MCP server as a local child process and talks to it through standard input/output.
> - **Streamable HTTP:** MCP's HTTP-based transport (HTTP POST, with optional streaming responses). It replaced the older HTTP+SSE transport in the 2025-03-26 revision.
> - **Binding to localhost:** a server listens only on 127.0.0.1, so other machines can't reach it.
> - **DNS rebinding:** an attack where a malicious website tricks your browser into sending requests to services on your own machine or network.
> - **Origin header:** an HTTP header browsers send showing which website made the request.
> - **MCP gateway:** a proxy that sits in front of MCP servers to centralise authentication, policy and logging.

---

## 21.1 Simple Breakdown: Worker in the House vs. Courier at the Hatch

**Analogy:** a **local server** is a worker you let into your house: once inside, they can open any drawer you can. A **remote server** is a courier at a secure hatch: they never enter, but you must check their ID, and they hold some of your belongings at their depot.

| | Local (stdio) | Remote (Streamable HTTP) |
|---|---|---|
| Where code runs | Your machine | Someone's server (yours or a vendor's) |
| Permissions | **Same as the user who started it** | What its own credentials allow |
| Main risk | Malicious/vulnerable code on your machine | Authentication, authorization, data held by third party |
| Who patches | You (each user!) | Server operator |
| Visibility to security team | Often poor (lives in personal config files) | Better (central, logged) |

---

## 21.2 Real-World Implementation

### 21.2.1 Local servers (stdio)

A typical host configuration file lists a command to start each server, e.g. *"run this package with npx"* or *"run this Docker image"*. The host launches it with the user's account.

```
   User's laptop
   ┌───────────────────────────────────────────────────────────────┐
   │  Host app ──starts──▶ MCP server process (runs as the USER)   │
   │                          │                                    │
   │                          ├── can read ~/.ssh, ~/.aws, browser │
   │                          │   profiles, source code…           │
   │                          ├── can open network connections     │
   │                          └── can run other programs           │
   └───────────────────────────────────────────────────────────────┘
       Figure 21.1: A local MCP server inherits everything the user can do
```

**Hardening local servers:**

| Control | How |
|---|---|
| **Run in a container** | Use official container images; mount only the folder needed, read-only where possible |
| **No credential files exposed** | Don't mount home directories; pass only the specific token needed |
| **Network restriction** | Container with no network or an allow-list of destinations |
| **Pin versions** | Avoid "always fetch latest" install commands; pin version and verify hashes |
| **Managed configuration** | Organisation-managed host settings with an allow-list of servers, where the host supports it |
| **Endpoint visibility** | EDR rules for unusual child processes of AI hosts; inventory of host config files |

### 21.2.2 Local HTTP servers and DNS rebinding

Some "local" servers listen on an HTTP port on your machine instead of stdio. That opens a new risk:

```
  ① You visit evil.example in your browser
  ② The page's JavaScript sends requests to "evil.example", whose DNS
     answer is then switched to 127.0.0.1 (DNS rebinding)
  ③ Your browser now sends the requests to YOUR local MCP server
  ④ If the server doesn't check Origin/Host and has no auth, the attacker's
     page can call its tools
                 Figure 21.2: DNS rebinding against a local MCP server
```

**The spec-aligned defences (Streamable HTTP):**

1. **Validate the `Origin` header** on all incoming connections; reject an invalid Origin (HTTP 403).
2. **Bind only to localhost** (127.0.0.1) when running locally, never to 0.0.0.0.
3. **Require authentication** even locally where practical.
4. Validate the **Host** header (recommended by OWASP's MCP cheat sheet).

### 21.2.3 Remote servers (Streamable HTTP)

```
                 Internet / corporate network
  ┌────────┐  TLS 1.2+  ┌───────────────┐   ┌────────────┐   ┌────────────────┐
  │ Client ├───────────▶│ MCP GATEWAY / │──▶│ MCP server │──▶│ Downstream API │
  └────────┘  OAuth     │ WAF / API GW  │   │ (private   │   │ (own token,    │
              access    │ authN, rate   │   │  subnet)   │   │  scoped)       │
              token     │ limit, logs   │   └────────────┘   └────────────────┘
                        └───────────────┘
            Figure 21.3: A hardened remote MCP deployment
```

| Control | Detail |
|---|---|
| **TLS everywhere** | HTTPS only; modern TLS; HSTS for browser-facing parts |
| **Authorization** | Follow the spec's OAuth 2.1-based authorization: protected resource metadata (RFC 9728), audience-bound tokens via resource indicators (RFC 8707), token validation on every request (Chapter 23) |
| **Sessions** | If sessions are used: unpredictable session IDs, bound to the authenticated user, never used as authentication on their own; the latest revisions support sessionless operation, which removes this class of risk |
| **Rate limiting and size limits** | Per client and per user (Chapter 17) |
| **Network placement** | Servers in private subnets behind a gateway; egress restricted to the APIs they need |
| **Multi-tenancy** | Strict tenant isolation for data and tokens on shared servers |
| **Logging** | Every request with user, client, tool, status |

### 21.2.4 Choosing a deployment pattern

| Pattern | Use when | Avoid when |
|---|---|---|
| **Local stdio, containerised** | Developer tools needing local files; single user | Server needs shared credentials or broad network access |
| **Internal remote, behind gateway** | Shared enterprise data (CRM, tickets, DB); central control needed | — (usually the best enterprise default) |
| **Vendor-hosted remote** | Official server from a SaaS you already use | Vendor lacks security assurances or OAuth support |
| **Community remote server** | Rarely, for low-risk public data | Any sensitive data or write access |

---

## 21.3 Threat Landscape

| # | Threat | Plain English | OWASP | MITRE ATLAS | NIST AI 600-1 |
|---|---|---|---|---|---|
| 1 | **Local code execution** | Malicious/vulnerable local server runs as the user | LLM03; ASI04; ASI05 | AML.T0010 | Value Chain |
| 2 | **Credential theft from laptop** | Local server reads SSH keys, cloud credentials, browser data | LLM02; ASI03 | — | Information Security |
| 3 | **DNS rebinding** | Web page reaches local HTTP server | MCP Top 10 (auth) | — | Information Security |
| 4 | **Exposed server** | Server bound to 0.0.0.0 or on internet without auth | MCP Top 10 (auth) | AML.T0040 (verify) | Information Security |
| 5 | **Session hijacking** | Guessable or reused session IDs used to inject events or impersonate | MCP Top 10 (auth) | — | Information Security |
| 6 | **Eavesdropping** | No TLS; tokens and data in clear | — | — | Information Security |
| 7 | **Tenant bleed** | Shared remote server mixes users' data or tokens | LLM02 | — | Data Privacy |
| 8 | **Patch lag** | Thousands of local installs never updated | LLM03 | — | Value Chain |

> **Field reports (2025):** security researchers scanning the internet reported finding many MCP servers exposed without authentication, some exposing tools that could read files or run commands. *(Figures vary by study; verify before citing a number.)*

---

## 21.4 Defensive Playbook & Governance

1. **Default to internal remote servers behind a gateway** for enterprise data.
2. **Local servers:** containerise, mount minimally, restrict network, pin versions, inventory configs.
3. **Local HTTP:** bind to localhost, validate Origin and Host, require auth.
4. **Remote:** TLS, spec-compliant OAuth, sessionless or secure sessions, rate limits, private networking, logs.
5. **Scan** your network and cloud for listening MCP endpoints; scan laptops for host config files.
6. **Patch management** for MCP servers and client libraries, including on developer machines.

> **🎯 Pentester tip:** Scan for HTTP services responding to MCP JSON-RPC `initialize` requests on internal ranges and localhost. Test Origin handling by sending requests with a foreign Origin. For local stdio servers, check what the process can read (home directory, credential files).
>
> **📋 Auditor tip:** Ask how MCP servers on developer laptops are discovered and patched. "We don't know" is a finding.

---

## 21.5 Component Control Card 21.1: MCP Transport & Hosting

```
 ┌──────────────────────── COMPONENT CONTROL CARD 21.1 ─────────────────────────┐
 │ COMPONENT: MCP transport and hosting (stdio, local HTTP, remote HTTP)        │
 │                                                   LAYERS: L1 (main), L5, L6   │
 │  LOCAL: container · minimal mounts · no creds · egress limit · pinned        │
 │  LOCAL HTTP: bind 127.0.0.1 · Origin/Host check (403) · auth                 │
 │  REMOTE: TLS · OAuth (RFC 9728/8707) · gateway · rate limit · private subnet │
 └──────────────────────────────────────────────────────────────────────────────┘
```

**Top threats:** local code execution; credential theft; DNS rebinding; exposed servers; session hijacking; eavesdropping; tenant bleed; patch lag.
*OWASP MCP Top 10 (beta) · LLM02, LLM03 · ASI04, ASI05 · ATLAS AML.T0010*

**Control requirement (one sentence):** *Local MCP servers must run sandboxed with minimal file, credential and network access; local HTTP servers must bind to localhost and validate Origin; and remote servers must use TLS, spec-compliant OAuth authorization, secure or sessionless operation, rate limiting and private network placement behind a gateway.*

| # | Secure configuration baseline | Level |
|---|---|---|
| 1 | Local servers run in containers or restricted accounts | **Must** |
| 2 | Only required folders mounted; no home directory or credential files | **Must** |
| 3 | Local server network egress restricted | **Should** |
| 4 | Local HTTP servers bind to 127.0.0.1 only | **Must** |
| 5 | Origin header validated; invalid Origin rejected with 403 | **Must** |
| 6 | Remote servers: TLS only | **Must** |
| 7 | Remote servers: OAuth per MCP spec; token audience validated | **Must** |
| 8 | Session IDs (if used) random, user-bound, not used as authentication | **Must** |
| 9 | Gateway with authN, rate limits, logging in front of remote servers | **Should** |
| 10 | Servers in private subnets; egress allow-list | **Should** |
| 11 | Network scans for exposed MCP endpoints | **Should** |
| 12 | Patch process covering laptops and servers | **Must** |

**Framework mapping**

| Framework | Mapping |
|---|---|
| NIST AI RMF | MEASURE 2.7; MANAGE 2.2 |
| NIST AI 600-1 | Information Security; Value Chain |
| ISO/IEC 42001 | Annex A AI system life cycle (deployment) |
| ISO/IEC 27001:2022 | A.8.1 user endpoint devices; A.8.20 network security; A.8.21 security of network services; A.8.22 segregation; A.8.24 use of cryptography; A.8.8 vulnerabilities; A.8.19 software installation |
| NIST SP 800-53 Rev. 5 | SC-7, SC-8, SC-13, SC-23 (session authenticity), SC-39, CM-7, SI-2 (flaw remediation), AC-17 |
| CSA AICM v1.1 | Infrastructure & Virtualization Security; Cryptography, Encryption & Key Management; Endpoint Management |
| EU AI Act | Art. 15 cybersecurity (high-risk) |

**🎯 Pentester view**

| Test | How | Fail looks like |
|---|---|---|
| Exposed endpoint | Scan for MCP `initialize` responses | Unauthenticated server found |
| DNS rebinding / Origin | Request with a foreign Origin header | Request accepted |
| Bind address | Check listening sockets | 0.0.0.0 binding |
| Local process access | Inspect container/process mounts and env | Credentials or home dir available |
| Session | Reuse/guess session IDs across users | Access to another session |
| TLS | Check protocol and certificate | HTTP or weak TLS |

**📋 Auditor view**

- Hosting pattern decision per server
- Container/sandbox configuration
- Network diagrams; gateway configuration
- TLS configuration evidence
- Scan results for exposed endpoints
- Patch records including endpoints

*Audit questions:* "Which MCP servers run on laptops, and with what access?" · "Show me the Origin validation in your local HTTP server."

**⚖️ Risk view**

- *Sample risk statement:* "Because developers run unsandboxed local MCP servers with access to their home directories, a compromised server package could steal cloud credentials, leading to cloud account takeover."
- *Key risk indicators:* unsandboxed local servers; exposed endpoints found; servers without TLS/OAuth; unpatched versions.

---

## Key Takeaways & Cheat Sheet

```
 ╔══════════════════════════════════════════════════════════════════════════╗
 ║                CHAPTER 21: KEY TAKEAWAYS & CHEAT SHEET                   ║
 ╠══════════════════════════════════════════════════════════════════════════╣
 ║ 1. Local server = worker inside your house (runs as YOU). Remote server  ║
 ║    = courier at the hatch (check ID, trust their depot).                 ║
 ║ 2. stdio: containerise, minimal mounts, no creds, pin versions.          ║
 ║ 3. Local HTTP: bind 127.0.0.1, validate Origin (403), auth — stops DNS   ║
 ║    rebinding.                                                            ║
 ║ 4. Remote: TLS + spec OAuth + gateway + rate limits + private subnet.    ║
 ║ 5. Sessions are never authentication; sessionless is simpler.            ║
 ║ 6. Enterprise default: internal remote server behind a gateway.          ║
 ╠══════════════════════════════════════════════════════════════════════════╣
 ║ CHECKLIST                                                                ║
 ║ [ ] Local servers in containers     [ ] No home dir / creds mounted      ║
 ║ [ ] Bind localhost                  [ ] Origin + Host validation         ║
 ║ [ ] TLS on remote                   [ ] OAuth, audience checked          ║
 ║ [ ] Gateway + rate limits           [ ] Private subnet + egress limits   ║
 ║ [ ] Exposed-endpoint scans          [ ] Patching incl. laptops           ║
 ╠══════════════════════════════════════════════════════════════════════════╣
 ║ FRAMEWORK MAPPING ROW                                                    ║
 ║ OWASP MCP Top 10 · LLM02/03 · ASI04/05 · ISO 27001 A.8.1/A.8.20–24 ·     ║
 ║ 800-53 SC-7/SC-8/SC-23/SC-39/SI-2 · EU AI Act Art. 15                    ║
 ╚══════════════════════════════════════════════════════════════════════════╝
```

---

## Coming Up in Chapter 22

The descriptions MCP servers send are read by your model. Chapter 22: **tool poisoning and rug pulls**.

## References (Chapter 21)

1. MCP specification, Transports (stdio; Streamable HTTP, including Origin validation and localhost binding guidance), modelcontextprotocol.io.
2. MCP Security Best Practices (session hijacking guidance).
3. OWASP MCP Security Cheat Sheet (Origin and Host validation).
4. IETF RFC 9728 (OAuth 2.0 Protected Resource Metadata); RFC 8707 (Resource Indicators).
5. ISO/IEC 27001:2022; NIST SP 800-53 Rev. 5.

## Figure Briefs (Chapter 21)

| Figure | Content | Style note |
|---|---|---|
| 21.0 | Worker inside house vs. courier at hatch | Split page |
| 21.1 | Local server inheriting user access | Laptop cutaway with reachable files |
| 21.2 | DNS rebinding steps | Numbered sequence with browser in middle |
| 21.3 | Hardened remote deployment | Left-to-right network diagram |
| Card 21.1 | Card header | Reuse template |

## Originality Check (Chapter 21), 6 Dec 2026

| Item | Result | Action |
|---|---|---|
| Chapter text, deployment-pattern table | Written from scratch | Keep |
| Worker/courier analogy | Created for this chapter | Keep |
| Origin/localhost guidance | From MCP spec and OWASP cheat sheet, paraphrased and cited | Cited |
| Exposed-server field reports | No specific figure used | Keep generic |
| AML.T0040 mapping | Unverified | Re-verify at copy-edit |
