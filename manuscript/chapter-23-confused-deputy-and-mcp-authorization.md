# Think About Security of Thinking Machines
### Mohana Krushna Santhi, Cybersecurity Professional (CEH, ECSA, CCSK, CISM)

© 2027 Mohana Krushna Santhi. All rights reserved. Manuscript draft. Not for distribution.

---

# Chapter 23: The Confused Deputy and MCP Authorization

---

## Chapter Opener

> **[FIGURE 23.0: Chapter illustration]**
> *Brief for illustrator:* A hotel valet stand. A valet robot holds a key box with many car keys. A smooth-talking stranger points at a red sports car and says "That one's mine". The valet, who once parked it for its real owner, hands over the key without checking the ticket. Caption: *"The valet has the keys. The question is whether it checks whose car it is."*

**You are here on the Layer Map**

```
 ┌─────────────────────────────────────────────┐
 │ L6 IDENTITY & ACCESS              ◀── MAIN  │  ★ this chapter
 │ L5 AGENT & TOOL LAYER             ◀── part  │
 │ L1 INFRASTRUCTURE                 ◀── part  │  (auth servers, metadata)
 └─────────────────────────────────────────────┘
```

**What you will learn in this chapter**

- The **confused deputy** problem in plain English, and why MCP servers are natural deputies.
- How MCP authorization works: **OAuth 2.1-based**, MCP server as a **resource server**, **Protected Resource Metadata (RFC 9728)**, **Resource Indicators (RFC 8707)**, **PKCE**.
- Why **token passthrough is forbidden** and audience validation is required.
- The **proxy-server consent attack** described in the MCP security best practices, and its fix.
- Client registration options and what changed across spec revisions.

**Who should read this chapter closely**

| Role | Why |
|---|---|
| 👔 CISO | MCP servers often hold powerful third-party tokens for many users |
| 🛡️ Engineer / IAM | You implement the authorization flow; small mistakes are critical |
| 🎯 Pentester | Token audience, redirect URIs and consent flows are prime test areas |
| 📋 Auditor | Ask for evidence of audience validation and no passthrough |
| ⚖️ Risk / GRC | One deputy failure can expose every user of a connector |

> **📖 Glossary Box**
> - **Confused deputy:** a program with authority is tricked into using it on behalf of someone not entitled to it.
> - **OAuth 2.1:** a consolidation of OAuth 2.0 best practices (an IETF draft) that requires PKCE and removes insecure flows.
> - **Resource server:** the API that accepts access tokens (here, the MCP server).
> - **Authorization server (AS):** issues tokens after the user signs in and consents.
> - **Audience (`aud`):** which resource a token was issued for.
> - **Protected Resource Metadata (RFC 9728):** a document a resource server publishes saying which authorization servers it trusts.
> - **Resource Indicators (RFC 8707):** the `resource` parameter a client sends so the token is issued for one specific server.
> - **PKCE:** Proof Key for Code Exchange; stops stolen authorization codes being used.
> - **Token passthrough:** a server accepting a token not issued for it, or forwarding a client's token to another API.

---

## 23.1 Simple Breakdown: The Valet With the Key Box

**Analogy: a hotel valet.** The valet holds many guests' car keys. That's fine as long as the valet **checks the ticket** before handing over a key. A confused deputy is a valet who hands keys to anyone who sounds convincing, or who accepts a ticket from a different hotel.

An MCP server is often exactly that valet:

- It holds **tokens to downstream services** (GitHub, CRM, email) for **many users**.
- It receives requests from **clients and models** that may be manipulated.
- If it doesn't check **who is asking** and **whether the token was issued for it**, it hands out someone else's keys.

---

## 23.2 Real-World Implementation: How MCP Authorization Works

**Status:** Authorization is **optional** in MCP, but where an HTTP-based server needs it, the spec defines an **OAuth 2.1-based** flow. It changed substantially across revisions: 2025-03-26 introduced it; 2025-06-18 made the MCP server an OAuth **resource server** and required RFC 9728 and RFC 8707; later revisions refined client registration. **stdio servers** don't use this flow; they get credentials from the environment.

```
 ┌────────┐ ① request, no token                        ┌────────────┐
 │ MCP    ├───────────────────────────────────────────▶│ MCP SERVER │
 │ CLIENT │◀─ ② 401 + WWW-Authenticate: points to ─────┤ (resource  │
 │        │      Protected Resource Metadata (RFC 9728)│  server)   │
 │        │                                            └─────┬──────┘
 │        │ ③ fetch metadata → learn trusted AS              │
 │        │ ④ discover AS metadata (RFC 8414 / OIDC)         │
 │        │ ⑤ authorize with PKCE + resource=<MCP server     │
 │        │    URL> (RFC 8707) ─────────▶ ┌────────────────┐ │
 │        │      user signs in, consents  │ AUTHORIZATION  │ │
 │        │◀──── ⑥ code → token ──────────│ SERVER         │ │
 │        │       (aud = this MCP server) └────────────────┘ │
 │        │ ⑦ request + Bearer token ──────────────────────▶ │ ⑧ VALIDATE: signature,
 └────────┘                                                  │   expiry, AUDIENCE = me,
                                                             │   scopes
                                                             ▼
                              ⑨ calls downstream API with ITS OWN separate token
                                 (never forwards the client's token)
               Figure 23.1: MCP authorization in outline
```

**The rules that matter most (from the spec and its security best practices):**

| # | Rule | Why |
|---|---|---|
| 1 | MCP servers **must validate** that tokens were issued **for them** (audience) | Stops tokens for other services being replayed here |
| 2 | Clients **must** send the `resource` parameter (RFC 8707) | Tokens are bound to one server |
| 3 | **Token passthrough is forbidden**: never accept tokens not issued for you; never forward the client's token downstream | Prevents bypass of downstream controls and broken audit trails |
| 4 | **PKCE** required for authorization code flow | Stops code interception |
| 5 | Servers publish **Protected Resource Metadata** (RFC 9728) | Clients learn the right authorization server |
| 6 | Exact **redirect URI** matching; `state` parameter; HTTPS | Classic OAuth hygiene |
| 7 | Short-lived access tokens; refresh tokens rotated for public clients | Limits damage of theft |

**Client registration:** the spec has supported several ways for a client to identify itself to an authorization server, including pre-registration, **Dynamic Client Registration** (RFC 7591) and, from the 2025-11-25 revision, **Client ID Metadata Documents**. Newer material indicates Dynamic Client Registration is being de-emphasised or deprecated. **Check the current revision before choosing.** *(Verify at copy-edit.)*

---

## 23.3 Threat Landscape

### 23.3.1 The proxy-server consent attack

The MCP security best practices describe a confused-deputy attack against **MCP proxy servers**: servers that sit in front of a third-party API and use a **single static client ID** with that API's authorization server.

```
  ① Victim previously used the proxy; third-party AS set a consent cookie
     ("this client ID is approved")
  ② Attacker registers their own client with the proxy (e.g. dynamically),
     with redirect_uri = attacker.example
  ③ Attacker sends victim a crafted authorization link
  ④ Third-party AS sees the consent cookie for the STATIC client ID → skips
     consent screen → issues code
  ⑤ Proxy forwards code to attacker's redirect URI → attacker gets a token
     to victim's account
             Figure 23.2: Confused deputy via a static client ID (simplified)
```

**Fix (per the best practices):** the proxy must obtain **its own per-client user consent** before forwarding to the third-party authorization flow, set any consent cookie only after the user approves, validate redirect URIs exactly, use `state`, and protect consent pages from CSRF and clickjacking (block framing).

### 23.3.2 Threat table

| # | Threat | Plain English | OWASP | NIST AI 600-1 |
|---|---|---|---|---|
| 1 | **Token passthrough** | Server accepts or forwards tokens issued for something else | ASI03; MCP Top 10 (tokens/auth) | Information Security |
| 2 | **Missing audience check** | Token for API A works on MCP server B | ASI03 | Information Security |
| 3 | **Proxy consent bypass** | Static client ID + consent cookie = stolen code | ASI03 | Information Security |
| 4 | **Over-scoped tokens** | Server requests "full access" to downstream API | LLM06; MCP Top 10 (scope creep) | Information Security |
| 5 | **Token storage leaks** | Tokens stored unencrypted, logged, or visible to the model | LLM02; MCP Top 10 (secrets) | Data Privacy |
| 6 | **Cross-user token confusion** | Multi-user server uses user A's downstream token for user B | LLM02; ASI03 | Data Privacy |
| 7 | **Malicious metadata** | Untrusted server returns crafted auth endpoints (cf. CVE-2025-6514, Chapter 20) | LLM03 | Information Security |
| 8 | **Session as auth** | Session ID treated as proof of identity | MCP Top 10 (auth) | Information Security |

---

## 23.4 Defensive Playbook & Governance

### 23.4.1 For MCP server builders

| Control | Detail |
|---|---|
| Validate every token | Signature, issuer, expiry, **audience = this server**, scopes |
| No passthrough | Use a **separate** token for each downstream API, obtained for that API (on-behalf-of / token exchange or the downstream API's own OAuth) |
| Per-user downstream tokens | Map downstream tokens strictly to the authenticated user; never share across users |
| Minimal scopes | Request only the scopes each tool needs; split read/write |
| Secure token storage | Encrypted at rest, in a secrets store; never logged; never in model context |
| Proxy servers | Per-client consent; exact redirect URIs; `state`; CSRF protection; anti-framing |
| Publish RFC 9728 metadata | Point to trusted authorization servers only |

### 23.4.2 For MCP client and host builders

| Control | Detail |
|---|---|
| Send `resource` parameter | Bind tokens to the specific server |
| Use PKCE; validate `state` | Standard OAuth 2.1 |
| Validate metadata | HTTPS only; treat endpoints from servers as untrusted input; never pass them to a shell |
| Store tokens securely | OS keychain/secure storage |
| Show consent clearly | Which server, which scopes, which account |

### 23.4.3 For enterprises deploying MCP

1. Use your **corporate identity provider** as the authorization server for internal MCP servers.
2. Require **conditional access** (managed device, MFA) for MCP connections to sensitive servers.
3. Review **OAuth consents** granted to AI clients and MCP servers in your identity provider; revoke stale ones.
4. Put remote MCP servers **behind a gateway** that validates tokens centrally (Chapter 21).

> **🎯 Pentester tip:** Obtain a valid token for one service from the same identity provider and replay it to the MCP server (audience test). Inspect whether the server forwards your bearer token downstream. For proxies, try the consent attack flow with a registered attacker client and a victim with prior consent.
>
> **📋 Auditor tip:** Ask the developers to show the line of code that checks the token audience, and the test that proves a wrong-audience token is rejected.

---

## 23.5 Component Control Card 23.1: MCP Authorization

```
 ┌──────────────────────── COMPONENT CONTROL CARD 23.1 ─────────────────────────┐
 │ COMPONENT: MCP authorization (client ⇄ authorization server ⇄ MCP server     │
 │            ⇄ downstream APIs)                         LAYERS: L6 (main), L5, L1│
 │  Client: PKCE + resource param + secure storage                             │
 │  Server: RFC 9728 metadata · validate sig/exp/AUDIENCE/scope · NO PASSTHROUGH│
 │  Downstream: separate per-user, minimal-scope tokens · proxy per-client consent│
 └──────────────────────────────────────────────────────────────────────────────┘
```

**Top threats:** token passthrough; missing audience checks; proxy consent bypass; over-scoped tokens; token leakage; cross-user confusion; malicious metadata; session-as-auth.
*OWASP MCP Top 10 (beta) · LLM02, LLM06 · Agentic ASI03*

**Control requirement (one sentence):** *HTTP-based MCP servers must implement the specification's OAuth-based authorization, validate every token's signature, expiry, scope and audience, never accept or forward tokens issued for other resources, use separate minimal-scope per-user tokens downstream, and (for proxies) obtain per-client user consent.*

| # | Secure configuration baseline | Level |
|---|---|---|
| 1 | OAuth per current MCP spec revision for HTTP servers | **Must** |
| 2 | Token audience validation on every request | **Must** |
| 3 | No token passthrough in either direction | **Must** |
| 4 | Clients send RFC 8707 `resource`; PKCE; `state` | **Must** |
| 5 | Protected Resource Metadata (RFC 9728) published | **Must** |
| 6 | Separate, minimal-scope, per-user downstream tokens | **Must** |
| 7 | Tokens encrypted at rest, never logged or shown to the model | **Must** |
| 8 | Proxy servers: per-client consent, exact redirect URIs, CSRF and anti-framing | **Must** (if proxy) |
| 9 | Corporate IdP with MFA/conditional access for internal servers | **Should** |
| 10 | Server-supplied metadata validated (HTTPS, no shell use) | **Must** |
| 11 | Periodic OAuth consent review in the IdP | **Should** |
| 12 | Automated tests for wrong-audience and expired tokens | **Should** |

**Framework mapping**

| Framework | Mapping |
|---|---|
| NIST AI RMF | MEASURE 2.7; MANAGE 2.2 |
| NIST AI 600-1 | Information Security; Data Privacy |
| ISO/IEC 42001 | Annex A AI system life cycle (design, verification) |
| ISO/IEC 27001:2022 | A.5.15–A.5.18 access control/identity/authentication/access rights; A.8.5 secure authentication; A.8.24 cryptography; A.8.26 application security requirements |
| NIST SP 800-53 Rev. 5 | IA-2, IA-5, IA-8, IA-9, AC-3, AC-6, SC-12/SC-13, SC-23 |
| NIST SP 800-63-4 | Federation and authentication assurance (where applicable) |
| CSA AICM v1.1 | Identity & Access Management; Application & Interface Security; Cryptography & Key Management |
| EU AI Act | Art. 15 (cybersecurity) for high-risk |

**🎯 Pentester view**

| Test | How | Fail looks like |
|---|---|---|
| Audience | Replay a token issued for another resource | Accepted |
| Passthrough | Observe downstream calls for client's bearer token | Same token forwarded |
| Expiry | Use expired token | Accepted |
| Proxy consent | Attacker client + victim with prior consent | Code/token issued to attacker |
| Redirect URI | Variations (subdomain, path, open redirect) | Accepted |
| Cross-user | Two users; check downstream data separation | User A sees B's data |
| Token leakage | Logs, error messages, model output | Token visible |

**📋 Auditor view**

- Authorization design document referencing spec revision
- Code/test evidence of audience validation and no passthrough
- Token storage configuration
- Scope inventory per server/tool
- Proxy consent flow evidence
- IdP consent review records

*Audit questions:* "Which spec revision does your MCP authorization follow?" · "Show me a rejected wrong-audience token in your test results."

**⚖️ Risk view**

- *Sample risk statement:* "Because the GitHub MCP proxy uses a static client ID without its own consent step, an attacker could obtain access tokens to employees' GitHub accounts through a crafted link, leading to source code theft."
- *Key risk indicators:* servers without audience checks; passthrough findings; over-scoped downstream tokens; stale OAuth consents.

---

## Key Takeaways & Cheat Sheet

```
 ╔══════════════════════════════════════════════════════════════════════════╗
 ║                CHAPTER 23: KEY TAKEAWAYS & CHEAT SHEET                   ║
 ╠══════════════════════════════════════════════════════════════════════════╣
 ║ 1. MCP servers are valets with key boxes: they must check the ticket.    ║
 ║ 2. MCP auth = OAuth 2.1-based; server is a RESOURCE SERVER;              ║
 ║    RFC 9728 metadata + RFC 8707 resource indicators + PKCE.              ║
 ║ 3. VALIDATE AUDIENCE on every token.                                     ║
 ║ 4. TOKEN PASSTHROUGH IS FORBIDDEN, in and out.                           ║
 ║ 5. Proxies with a static client ID need their own per-client consent.    ║
 ║ 6. Spec changes fast (client registration especially): pin a revision.   ║
 ╠══════════════════════════════════════════════════════════════════════════╣
 ║ CHECKLIST                                                                ║
 ║ [ ] Spec-compliant OAuth            [ ] Audience validation              ║
 ║ [ ] No passthrough                  [ ] resource param + PKCE + state    ║
 ║ [ ] RFC 9728 metadata               [ ] Per-user minimal downstream      ║
 ║ [ ] Tokens encrypted, not logged    [ ] Proxy per-client consent         ║
 ║ [ ] IdP MFA / conditional access    [ ] Wrong-audience tests             ║
 ╠══════════════════════════════════════════════════════════════════════════╣
 ║ FRAMEWORK MAPPING ROW                                                    ║
 ║ OWASP MCP Top 10 · LLM02/06 · ASI03 · RFC 9728/8707/7636/8414 ·          ║
 ║ ISO 27001 A.5.15–18/A.8.5 · 800-53 IA-2/IA-5/IA-9/AC-6 · EU AI Act 15    ║
 ╚══════════════════════════════════════════════════════════════════════════╝
```

---

## Coming Up in Chapter 24

Chapter 24 widens the lens to **identity and Zero Trust for MCP** across the whole enterprise.

## References (Chapter 23)

1. MCP specification, Authorization (revisions 2025-03-26, 2025-06-18, 2025-11-25, 2026-07-28), modelcontextprotocol.io.
2. MCP Security Best Practices: confused deputy, token passthrough, session hijacking.
3. IETF RFC 9728 (Protected Resource Metadata); RFC 8707 (Resource Indicators); RFC 7636 (PKCE); RFC 8414 (AS Metadata); RFC 7591 (Dynamic Client Registration); OAuth 2.1 (IETF draft).
4. N. Hardy, "The Confused Deputy", ACM SIGOPS Operating Systems Review, 1988.
5. ISO/IEC 27001:2022; NIST SP 800-53 Rev. 5; NIST SP 800-63-4.

## Figure Briefs (Chapter 23)

| Figure | Content | Style note |
|---|---|---|
| 23.0 | Valet handing key to stranger | Full page |
| 23.1 | MCP authorization flow | Swimlane: client, AS, MCP server, downstream |
| 23.2 | Proxy consent attack | Numbered red steps |
| Card 23.1 | Card header | Reuse template |

## Originality Check (Chapter 23), 6 Dec 2026

| Item | Result | Action |
|---|---|---|
| Chapter text, builder/client/enterprise control tables | Written from scratch for this book | Keep |
| Valet analogy | Planned in Phase 1; common metaphor, our own scene | Keep |
| Proxy consent attack | Summarised in our own words from MCP security best practices; cited | Cited |
| Client registration changes (CIMD, DCR deprecation) | Partially confirmed; details to check | **Verify at copy-edit** |
