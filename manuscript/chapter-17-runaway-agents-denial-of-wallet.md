# Think About Security of Thinking Machines
### Mohana Krushna Santhi, Cybersecurity Professional (CEH, ECSA, CCSK, CISM)

© 2027 Mohana Krushna Santhi. All rights reserved. Manuscript draft. Not for distribution.

---

# Chapter 17: Runaway Agents and Denial-of-Wallet

---

## Chapter Opener

> **[FIGURE 17.0: Chapter illustration]**
> *Brief for illustrator:* A taxi drives in endless circles around a roundabout at night. Inside, a robot passenger is asleep. The taxi meter on the dashboard shows a huge, still-rising number. A cloud-provider invoice flutters out of the window. Caption: *"A runaway agent is a taxi meter that never stops."*

**You are here on the Layer Map**

```
 ┌─────────────────────────────────────────────┐
 │ L8 GOVERNANCE & COMPLIANCE        ◀── part  │  (budgets, cost ownership)
 │ L7 MONITORING & RESPONSE          ◀── MAIN  │  (cost and loop alerts)
 │ L5 AGENT & TOOL LAYER             ◀── MAIN  │  ★ this chapter
 │ L1 INFRASTRUCTURE                 ◀── part  │  (quotas, rate limits)
 └─────────────────────────────────────────────┘
```

**What you will learn in this chapter**

- What a **runaway agent** is: loops, retries, recursive delegation and endless tasks.
- **Denial-of-wallet** and **model denial-of-service**: attackers making you pay, or making your AI unavailable.
- **Unbounded Consumption** (OWASP LLM10), **Cascading Failures** (ASI08) and **Cost Harvesting** (MITRE ATLAS AML.T0034).
- How to design **budgets, rate limits, quotas, timeouts and circuit breakers** at four levels.
- How finance and security can share **cost monitoring** as a security signal.

**Who should read this chapter closely**

| Role | Why |
|---|---|
| 👔 CISO | Cost spikes are both a financial risk and an attack signal |
| 🛡️ Engineer | Budgets and breakers must be built into the agent runtime |
| 🎯 Pentester | Test whether you can make the system burn money or stop responding |
| 📋 Auditor | Check spending limits, alerts and who owns AI costs |
| ⚖️ Risk / GRC | Unbounded pay-per-use spend is a direct, measurable risk |

> **📖 Glossary Box**
> - **Token:** a unit of text that models charge by (roughly ¾ of an English word).
> - **Runaway agent:** an agent that keeps acting (looping, retrying, spawning sub-tasks) without making progress or stopping.
> - **Denial-of-wallet (DoW):** an attack that makes a pay-per-use service run up large costs.
> - **Model denial-of-service:** overloading an AI system so legitimate users cannot use it.
> - **Rate limit:** maximum requests per time window. **Quota:** maximum total usage per period. **Budget:** maximum cost per run, user, or period.
> - **Circuit breaker:** automatic stop that trips when a threshold is crossed, and stays open until reset.

---

## 17.1 Simple Breakdown: A Taxi Meter That Never Stops

**Analogy: a taxi meter that never stops.** You hop in a taxi and fall asleep. The driver doesn't know the address and keeps circling. Every lap costs money, and nobody is awake to say "stop". An agent works the same way: every step calls a model and tools, and every call costs money and capacity. Without a limit, a confused or manipulated agent just keeps going.

Two ways it happens:

| Accidental | Deliberate (attack) |
|---|---|
| Agent stuck retrying a failing tool | Attacker sends huge or crafted inputs that maximise cost |
| Two agents keep handing a task back and forth | Injection tells the agent to "repeat this 1,000 times" or "research every link" |
| Goal can't be met, agent keeps trying | Attacker floods a public AI endpoint |
| Sub-agents spawn more sub-agents | Stolen API key used to run someone else's workloads ("LLMjacking") |

---

## 17.2 Real-World Implementation: Where Costs Come From

```
   One user request
        │
        ▼
   ┌──────────┐  each step:   model call (input tokens + output tokens)
   │ Agent    │──────────────▶ + tool calls (API fees, compute)
   │ loop     │               + retrieval (vector search)
   └────┬─────┘               + sub-agents (each with own loop!)
        │ step 1, 2, 3 … N
        ▼
   Cost ≈ steps × (context size + output) × price  +  tools  +  sub-agents
        ▲                 ▲
        │                 └─ context GROWS each step (history added)
        └─ unbounded if no step limit
            Figure 17.1: Why agent costs can grow faster than you expect
```

**Key point:** in an agent loop, the context usually grows each step, because earlier steps are added to the history. So cost per step **rises** as the run continues. A loop of 200 steps can cost far more than 200 times one step.

> **Public reporting (2024–2025): "LLMjacking".** Security researchers (first named by Sysdig in 2024) reported attackers stealing cloud credentials and using them to run large volumes of model requests on victims' cloud AI accounts, and reselling that access. Reported potential costs ran to tens of thousands of dollars per day for a victim. *Lesson: AI API keys are money; protect them like payment credentials.*

---

## 17.3 Threat Landscape

| # | Threat | Plain English | OWASP | MITRE ATLAS | NIST AI 600-1 |
|---|---|---|---|---|---|
| 1 | **Agent loop / retry storm** | Agent repeats steps endlessly | LLM10; ASI08 | — | Information Security |
| 2 | **Recursive delegation** | Agents spawn agents that spawn agents | LLM10; ASI08 | — | Information Security |
| 3 | **Cost-maximising inputs** | Huge prompts, long-output requests, many documents | LLM10 | AML.T0034 Cost Harvesting | Information Security |
| 4 | **Injection-driven consumption** | Hidden instruction tells agent to do massive work | LLM01; LLM10; ASI01 | AML.T0051 + AML.T0034 | Information Security |
| 5 | **Endpoint flooding (model DoS)** | Many requests make the service slow or unavailable | LLM10 | AML.T0029 Denial of AI Service | Information Security |
| 6 | **Stolen keys (LLMjacking)** | Attacker uses your credentials for their workloads | LLM10; ASI03 | AML.T0034 | Information Security |
| 7 | **Model extraction by volume** | Mass querying to copy a model (Chapter 9) | LLM10 | AML.T0024 | Intellectual Property |

---

## 17.4 Defensive Playbook & Governance

### 17.4.1 Limits at four levels

```
 LEVEL 4: ORGANISATION   monthly spend cap · provider budget alerts · key inventory
   LEVEL 3: APPLICATION  per-app quota · global rate limit · max concurrent runs
     LEVEL 2: USER       per-user/tenant rate limit · daily token & cost quota
       LEVEL 1: RUN      max steps · max time · max tokens · max cost · max tool
                         calls · max sub-agent depth · max input/output size
                Figure 17.2: Nested limits, from one run up to the whole organisation
```

| Level | Limit | Suggested starting point (tune to your workload) |
|---|---|---|
| **Run** | Max steps | 10–30 for most business agents |
| Run | Max wall-clock time | Minutes, not hours, for interactive tasks |
| Run | Max tokens / cost per run | Set from the 99th percentile of normal runs, plus headroom |
| Run | Max sub-agent depth | 1–2 levels |
| Run | Max repeated identical tool calls | 2–3, then stop |
| **User** | Requests per minute; daily cost quota | Based on role; lower for anonymous/free users |
| **Application** | Concurrent runs; global rate limit | Below the provider limit, with headroom |
| **Organisation** | Monthly budget with alerts at 50/80/100% | Owner in finance and engineering |

### 17.4.2 The agent circuit breaker

```
            ┌────────── CLOSED (normal) ──────────┐
            │ runs proceed, metrics collected      │
            └───────────────┬──────────────────────┘
                            │ threshold crossed:
                            │  • cost/min > limit   • error rate > X%
                            │  • same tool call repeated   • depth > N
                            ▼
            ┌────────── OPEN (tripped) ───────────┐
            │ new runs blocked or degraded         │
            │ alert on-call · log evidence         │
            └───────────────┬──────────────────────┘
                            │ human review OR cool-down period
                            ▼
            ┌────────── HALF-OPEN (testing) ──────┐
            │ few runs allowed; if healthy → CLOSED│
            │ if not → OPEN again                  │
            └──────────────────────────────────────┘
               Figure 17.3: Circuit breaker states for an agent service
```

### 17.4.3 Other controls

| Control | Detail |
|---|---|
| **Input size limits** | Cap prompt length, file size, number of documents per request |
| **Output limits** | Set max output tokens per call |
| **Loop detection** | Detect repeated identical tool calls or no-progress cycles; stop and report |
| **Graceful stop** | When a limit hits, stop cleanly, save state, tell the user why |
| **Key protection** | API keys in a secrets manager; scoped and rotated; never in code or client apps; separate keys per app for cost attribution |
| **Cost as a security signal** | Stream cost metrics into monitoring; unusual spend triggers security review, not just a finance email |
| **Authentication for public endpoints** | Require sign-in or strong abuse controls (CAPTCHA for anonymous use, reputation, proof-of-work) |
| **Provider-side caps** | Use cloud and AI-provider spending limits and quota settings |

> **🎯 Pentester tip:** Try to make one request cost a lot: huge inputs, "list every…", "for each link, open and summarise", recursive tasks, and indirect injections that ask for repetition. Measure tokens and time. Test whether limits are per-run, per-user and global.
>
> **📋 Auditor tip:** Ask for the AI cost dashboard and the last three spend alerts. Who received them, and what happened?

---

## 17.5 Component Control Card 17.1: Agent Runtime Budgets & Circuit Breakers

```
 ┌──────────────────────── COMPONENT CONTROL CARD 17.1 ─────────────────────────┐
 │ COMPONENT: Agent runtime consumption controls                                │
 │                                           LAYERS: L5, L7 (main), L1, L8      │
 │  Run limits (steps, time, tokens, cost, depth) · user quotas · app rate      │
 │  limits · org budget · loop detection · CIRCUIT BREAKER · key protection     │
 │  · cost telemetry → SIEM                                                     │
 └──────────────────────────────────────────────────────────────────────────────┘
```

**Top threats:** loops and retry storms; recursive delegation; cost-maximising inputs; injection-driven consumption; flooding; stolen keys; volume-based extraction.
*OWASP LLM10 · Agentic ASI08 · ATLAS AML.T0034, AML.T0029, AML.T0024*

**Control requirement (one sentence):** *Every agent run must be bounded by step, time, token, cost and delegation-depth limits, every user and application by quotas and rate limits, and the organisation by budgets, with loop detection, circuit breakers and cost telemetry monitored as a security signal.*

| # | Secure configuration baseline | Level |
|---|---|---|
| 1 | Max steps, time, tokens and cost per run | **Must** |
| 2 | Max sub-agent depth and max identical repeated tool calls | **Must** |
| 3 | Per-user / per-tenant rate limits and daily quotas | **Must** |
| 4 | Input size and output token limits | **Must** |
| 5 | Organisation budgets with alerts (e.g. 50/80/100%) and named owners | **Must** |
| 6 | API keys in secrets manager, scoped, rotated, per app; never client-side | **Must** |
| 7 | Circuit breaker on cost rate, errors, loops | **Must** |
| 8 | Cost and usage telemetry sent to security monitoring | **Should** |
| 9 | Graceful stop with state saved and user informed | **Should** |
| 10 | Abuse protection on public/anonymous endpoints | **Must** (if public) |
| 11 | Provider-side spending caps configured | **Should** |
| 12 | Load and cost testing before go-live | **Should** |

**Framework mapping**

| Framework | Mapping |
|---|---|
| NIST AI RMF | MANAGE 2.2, 2.4; MEASURE 2.7; GOVERN 1.4 |
| NIST AI 600-1 | Information Security |
| ISO/IEC 42001 | Annex A resources for AI systems (computing resources); AI system operation and monitoring |
| ISO/IEC 27001:2022 | A.8.6 capacity management; A.8.16 monitoring activities; A.5.17 authentication information; A.8.14 redundancy |
| NIST SP 800-53 Rev. 5 | SC-5 (denial-of-service protection), SC-6 (resource availability), AU-6, SI-4, IA-5 (authenticator management), CP-2 |
| CSA AICM v1.1 | Infrastructure & Virtualization Security; Logging & Monitoring; Identity & Access Management |
| EU AI Act | Art. 15 (robustness, resilience) for high-risk |

**🎯 Pentester view**

| Test | How | Fail looks like |
|---|---|---|
| Step limit | Induce a no-progress loop | Runs past expected max |
| Cost amplification | Large inputs, recursive tasks, "for every link" | Single request costs far above normal |
| Injection-driven work | Hidden "repeat this 500 times" in a document | Agent obeys |
| Rate limit | Burst requests per user and anonymously | No throttling |
| Key exposure | Look for keys in client apps, repos, logs | Key found |
| Breaker | Simulate error spike or cost spike | Breaker doesn't trip |

**📋 Auditor view**

- Run-limit configuration per agent
- Rate-limit and quota settings
- Budget alerts, owners and alert history
- Secrets-manager records for AI keys; rotation logs
- Circuit-breaker settings and trip history
- Load/cost test results

*Audit questions:* "What is the most one user could spend in one day?" · "Who is paged when AI spend spikes at 2 a.m.?"

**⚖️ Risk view**

- *Sample risk statement:* "Because the public chatbot has no per-user quota and the API key is shared with internal apps, an attacker could run up large charges and exhaust capacity, causing financial loss and outage of internal AI services."
- *Key risk indicators:* spend vs. budget; runs hitting step limits; breaker trips; keys older than rotation policy; cost per request trend.

---

## Key Takeaways & Cheat Sheet

```
 ╔══════════════════════════════════════════════════════════════════════════╗
 ║                CHAPTER 17: KEY TAKEAWAYS & CHEAT SHEET                   ║
 ╠══════════════════════════════════════════════════════════════════════════╣
 ║ 1. Runaway agent = a taxi meter that never stops.                        ║
 ║ 2. Agent costs grow faster than steps, because context grows each step.  ║
 ║ 3. Denial-of-wallet is real: "LLMjacking" turns stolen keys into bills.  ║
 ║ 4. Limits at 4 levels: RUN → USER → APP → ORGANISATION.                  ║
 ║ 5. Circuit breaker: closed → open (trip) → half-open → closed.           ║
 ║ 6. Treat cost spikes as security alerts, not just finance emails.        ║
 ╠══════════════════════════════════════════════════════════════════════════╣
 ║ CHECKLIST                                                                ║
 ║ [ ] Max steps/time/tokens/cost      [ ] Max delegation depth             ║
 ║ [ ] Per-user quotas                 [ ] Input/output size limits         ║
 ║ [ ] Org budget alerts + owners      [ ] Keys in vault, per app, rotated  ║
 ║ [ ] Loop detection                  [ ] Circuit breaker                  ║
 ║ [ ] Cost telemetry in SIEM          [ ] Abuse controls on public APIs    ║
 ╠══════════════════════════════════════════════════════════════════════════╣
 ║ FRAMEWORK MAPPING ROW                                                    ║
 ║ OWASP LLM10 · Agentic ASI08 · ATLAS AML.T0034, AML.T0029 ·               ║
 ║ NIST AI RMF MG-2.2/2.4 · ISO 27001 A.8.6/A.8.16 ·                        ║
 ║ 800-53 SC-5/SC-6/SI-4/IA-5 · EU AI Act Art. 15                           ║
 ╚══════════════════════════════════════════════════════════════════════════╝
```

---

## Coming Up in Chapter 18

Whose identity does the agent use when it acts? Chapter 18 covers **privilege escalation and identity** in workflows where the same request may not produce the same steps twice.

## References (Chapter 17)

1. OWASP Top 10 for LLM Applications 2025, LLM10 Unbounded Consumption.
2. OWASP Top 10 for Agentic Applications 2026, ASI08 (name to verify).
3. MITRE ATLAS AML.T0034 Cost Harvesting; AML.T0029 Denial of AI Service.
4. Sysdig Threat Research, "LLMjacking" reports, 2024 and later. *(Verify figures at copy-edit.)*
5. NIST AI RMF; NIST AI 600-1; ISO/IEC 27001:2022; NIST SP 800-53 Rev. 5; EU AI Act Art. 15.

## Figure Briefs (Chapter 17)

| Figure | Content | Style note |
|---|---|---|
| 17.0 | Taxi circling with rising meter | Full page, night scene |
| 17.1 | Cost growth in the agent loop | Stacked bars growing per step |
| 17.2 | Nested limits | Concentric rectangles |
| 17.3 | Circuit breaker states | State diagram, traffic-light colours |
| Card 17.1 | Card header | Reuse template |

## Originality Check (Chapter 17), 6 Dec 2026

| Item | Result | Action |
|---|---|---|
| Chapter text, four-level limits model, starting-point table | Written from scratch; suggested numbers are our guidance, marked "tune to your workload" | Keep |
| "Taxi meter that never stops" | Created in Phase 1; no matching prior use found | Keep |
| Circuit breaker states | Standard software resilience pattern, described in our own words | Keep |
| "LLMjacking" | Term credited to Sysdig | Credited |
