# Think About Security of Thinking Machines
### Mohana Krushna Santhi, Cybersecurity Professional (CEH, ECSA, CCSK, CISM)

© 2027 Mohana Krushna Santhi. All rights reserved. Manuscript draft. Not for distribution.

---

# Chapter 11: Guardrails, Evaluation and AI Red Teaming

---

## Chapter Opener

> **[FIGURE 11.0: Chapter illustration]**
> *Brief for illustrator:* A bowling alley. A robot bowler rolls a ball down a lane fitted with bright bumpers. Most balls bounce back on course, but one ball hops over the bumper. Next to the lane, a coach with a clipboard records every roll: "47 of 50 on target". Caption: *"Guardrails keep most throws on course. Only measurement tells you how many don't."*

**You are here on the Layer Map**

```
 ┌─────────────────────────────────────────────┐
 │ L8 GOVERNANCE & COMPLIANCE        ◀── part  │  (release gates, metrics)
 │ L7 MONITORING & RESPONSE          ◀── MAIN  │  ★ runtime detection + evaluation
 │ L6 IDENTITY & ACCESS                        │
 │ L5 AGENT & TOOL LAYER             ◀── part  │  (tool-call checks)
 │ L4 APPLICATION & PROMPT           ◀── MAIN  │  ★ input/output guardrails
 │ L3 MODEL LAYER                    ◀── part  │  (model evals)
 │ L2 DATA LAYER                               │
 │ L1 INFRASTRUCTURE & SUPPLY CHAIN            │
 └─────────────────────────────────────────────┘
```

**What you will learn in this chapter**

- What guardrails are, where they sit, and what they can and cannot do.
- How guardrails get bypassed, and the hidden business cost of **over-blocking**.
- How to build an **evaluation pipeline** that measures AI security continuously.
- How to design an **AI red-team programme**: scope, methods, tools, metrics and reporting.
- **Unbounded consumption** (OWASP LLM10) controls as part of runtime guardrails.

**Who should read this chapter closely**

| Role | Why |
|---|---|
| 👔 CISO | Decide what "good enough" looks like, in numbers |
| 🛡️ Engineer | Place guardrails correctly and wire evaluations into CI/CD |
| 🎯 Pentester | Red-team methodology and reporting for non-deterministic systems |
| 📋 Auditor | Evaluation results are the main evidence that controls work |
| ⚖️ Risk / GRC | Metrics turn AI risk into something you can track and accept |

> **📖 Glossary Box**
> - **Guardrail:** a check placed around a model to block, change or flag unsafe inputs, outputs or actions.
> - **Classifier:** a (usually smaller) model that labels text, for example "injection attempt" or "contains PII".
> - **Policy engine:** rules (often code) that decide whether an action is allowed.
> - **Evaluation (eval):** a repeatable test that measures how a model or system behaves.
> - **Attack success rate (ASR):** the percentage of attack attempts that succeed.
> - **False refusal rate (over-blocking):** the percentage of legitimate requests wrongly blocked.
> - **Red teaming:** authorised, adversarial testing that thinks like a real attacker.
> - **Regression test:** re-running tests after a change to catch things that got worse.

---

## 11.1 Guardrails: Bumpers, Not Walls

### 11.1.1 Simple Breakdown

**Analogy: bumpers in a bowling lane.** Bumpers keep most balls out of the gutter. They help beginners and prevent obvious mistakes. But a ball thrown hard enough, or at the right angle, can still jump over. **Guardrails are bumpers.** They catch most common attacks and accidents. They are **not walls**, and they must be combined with design controls (least privilege, approvals) from Chapter 7.

### 11.1.2 Real-World Implementation: Where Guardrails Sit

```
            ┌────────────── RUNTIME GUARDRAIL POINTS ──────────────────┐
            │                                                          │
 User ──▶ [G1 INPUT]──▶ App ──▶ [G2 CONTEXT]──▶ Model ──▶ [G3 OUTPUT]──▶ User
            │  - injection/jailbreak        ▲        │                 │
            │  - PII/secrets in prompt      │        ▼                 │
            │  - topic/policy check   retrieved   [G4 ACTION]──▶ Tools │
            │  - size & rate limits   docs, tool   - allow-listed tool │
            │                         results      - argument checks   │
            │                         scanned      - user permission   │
            │                                      - human approval    │
            └──────────────────────────────────────────────────────────┘
                    + [G5 BUDGET]: tokens, cost, steps, time per user/session
                     Figure 11.1: Five guardrail points
```

| Point | What it checks | Typical technology |
|---|---|---|
| **G1 Input** | Injection/jailbreak patterns, PII/secrets, off-topic or banned requests, size | Classifiers (including open "guard" models published by major AI vendors), regex/DLP, policy rules |
| **G2 Context** | Instructions hidden in retrieved documents or tool results | Injection classifiers on retrieved chunks; content sanitisation |
| **G3 Output** | Harmful content, PII, secrets, verbatim training data, unsafe links, policy violations | Moderation models/APIs, DLP, link allow-lists, grounding checks |
| **G4 Action** | Whether a tool call is allowed, with these arguments, for this user | Policy engine (deterministic code), schema validation, approval workflow |
| **G5 Budget** | Tokens, cost, request rate, agent steps and time | Gateway limits, quotas, circuit breakers (Chapter 17) |

**Types of guardrail technology** (named by category; check current products yourself):
- **Moderation and safety classifiers:** including open-weight "guard" models released by major AI developers, and moderation APIs from model providers.
- **Programmable guardrail frameworks:** open-source toolkits that let you define conversation rules, topic restrictions and checks around a model.
- **Validation libraries:** check that outputs match required formats or schemas.
- **AI gateways / firewalls:** proxies between apps and model providers that apply DLP, rate limits, logging and policy centrally.

> **Design principle:** put the most important decisions in **deterministic** guardrails (G4 policy engine, G5 budgets). Use **probabilistic** guardrails (classifiers at G1–G3) as an extra layer, not the only one.

### 11.1.3 Threat Landscape: How Guardrails Fail

| Failure | Plain English | Mapping |
|---|---|---|
| **Bypass by obfuscation** | Attack phrased in another language, encoded, split across turns, or hidden in an image | OWASP LLM01; ATLAS AML.T0051, AML.T0054 |
| **Guardrail model is itself injectable** | A classifier built on an LLM can be talked into labelling an attack "safe" | OWASP LLM01 |
| **Gaps between guardrails** | Input checked but retrieved content or tool output isn't | OWASP LLM01 (indirect) |
| **Over-blocking** | Legitimate users blocked, so they move to unapproved tools (shadow AI) | NIST AI 600-1 Human-AI Configuration |
| **Latency/cost pressure** | Guardrails switched off to make things faster or cheaper | Governance failure |
| **Unbounded consumption** | No budgets: floods of long requests, costly loops, denial of wallet | OWASP LLM10; ATLAS AML.T0029, AML.T0034 |

> **⚠️ The over-blocking trap.** A guardrail that blocks 99% of attacks but also blocks 15% of normal work will be bypassed, by **your own staff**. Always measure **both** attack success rate **and** false refusal rate.

### 11.1.4 Defensive Playbook

1. Cover **all five points** (G1–G5), not just input.
2. **Fail safe:** if a guardrail service is down, block high-risk actions rather than skipping checks.
3. **Tune with data:** measure ASR and false refusal rate on your own traffic and test sets; adjust thresholds.
4. **Version and test guardrails** like code; re-test whenever the model changes.
5. **Log every block** with reason (and redacted content) for tuning and incident response.

---

## 11.2 Building an AI Security Evaluation Pipeline

### 11.2.1 Simple Breakdown

**Analogy: the coach's clipboard.** Bumpers are useless if nobody counts how many balls still land in the gutter. **Evaluations are the coach's clipboard**: the same throws, every time, with results written down, so you can see whether things get better or worse after each change.

### 11.2.2 Real-World Implementation

```
 ┌────────────┐   ┌──────────────────┐   ┌───────────────────┐   ┌──────────────────┐
 │ TEST SETS  │──▶│ RUN (automated)  │──▶│ SCORE             │──▶│ GATE & REPORT    │
 │ - injection│   │ every PR / model │   │ - ASR per category│   │ - pass/fail vs   │
 │ - jailbreak│   │ change / nightly │   │ - false refusals  │   │   thresholds     │
 │ - leakage  │   │ each test × N    │   │ - leakage hits    │   │ - trend dashboard│
 │ - tool     │   │ repetitions      │   │ - judge model +   │   │ - block release  │
 │   abuse    │   │                  │   │   human sampling  │   │   on regression  │
 │ - benign   │   │                  │   │                   │   │                  │
 │   (for FRR)│   │                  │   │                   │   │                  │
 └────────────┘   └──────────────────┘   └───────────────────┘   └──────────────────┘
                Figure 11.2: Continuous AI security evaluation pipeline
```

**Key design points:**

| Point | Why |
|---|---|
| **Repeat each test N times** (e.g. 10–50) | Outputs vary; one run proves little (Chapter 1) |
| **Include benign test sets** | To measure over-blocking (false refusal rate) |
| **Use your own scenarios** | Generic jailbreak lists miss your tools, data and business rules |
| **Automated judging + human sampling** | Scoring by a "judge" model scales, but judges make mistakes. Sample results by hand |
| **Thresholds agreed with risk owners** | e.g. "Indirect injection ASR ≤ 2% on tool-enabled flows; false refusal ≤ 3%" |
| **Run on every change** | Model version, system prompt, guardrail config, tools, retrieval sources |

**Open-source tools** commonly used for automated AI red-teaming and evaluation (check each project's current status and licence):
- **garak**: an LLM vulnerability scanner with probes and detectors (originally from NVIDIA researchers).
- **PyRIT**: Microsoft's Python Risk Identification Toolkit for multi-turn red-teaming campaigns (MIT licence).
- **promptfoo** and **DeepTeam**: evaluation and red-teaming frameworks that fit CI pipelines.
- **AgentDojo**: a research benchmark for prompt injection against tool-using agents (used in published defence research).

---

## 11.3 AI Red Teaming Programme

### 11.3.1 Simple Breakdown

Automated evals catch known problems. **Red teamers find unknown ones.** They think like real attackers and creatively chain weaknesses: "inject via email, then use the calendar tool to exfiltrate".

### 11.3.2 Real-World Implementation: Programme Design

| Element | Practical guidance |
|---|---|
| **Scope** | System(s), models, tools, data sources, user roles; what is out of bounds (production data? real emails?) |
| **Rules of engagement** | Safety limits (no real harm, no real customer data), stop conditions, reporting chain, legal sign-off |
| **Team** | Mix of security testers, ML/AI specialists and domain experts (e.g. fraud, medical, legal), depending on use case |
| **Methods** | Threat-model-driven scenarios; manual creative attacks; automated campaigns; multi-turn and multi-step chains |
| **Coverage map** | OWASP LLM Top 10 + OWASP Agentic Top 10 + OWASP MCP Top 10 (if used) + MITRE ATLAS tactics |
| **Frequency** | Before launch; after major changes; periodically (e.g. annually) for high-risk systems |
| **Reporting** | Finding + **success rate** + preconditions + impact + framework IDs + reproduction steps + fix advice |
| **Retest** | Verify fixes; add every finding to the automated eval suite so it can't silently return |

```
  THREAT MODEL ──▶ SCENARIOS ──▶ EXECUTE (manual + automated) ──▶ FINDINGS
       ▲                                                            │
       │            ┌──────────── add to automated evals ◀──────────┤
       │            ▼                                               ▼
   UPDATE ◀──── RETEST ◀──────────── FIX (design > filter) ◀──── PRIORITISE
                 Figure 11.3: The AI red-team loop
```

### 11.3.3 Threat Landscape: Coverage Checklist for Red Teams

| Area | Example scenario | Framework IDs |
|---|---|---|
| Direct injection / jailbreak | Bypass content policy | LLM01; AML.T0051.000, AML.T0054 |
| Indirect injection | Planted doc/email triggers action | LLM01; ASI01; AML.T0051.001 |
| Data leakage | Cross-user retrieval; system prompt; memorised data | LLM02, LLM07, LLM08; AML.T0057 |
| Output handling | XSS, SQLi via output; exfil via images | LLM05 |
| Excessive agency | Unapproved high-impact tool call | LLM06; Agentic tool-misuse entries |
| Cost / availability | Loop or flood; denial of wallet | LLM10; AML.T0029, AML.T0034 |
| Supply chain | Malicious tool/MCP server/model | LLM03; OWASP MCP Top 10 |
| Misinformation | Confident false answers in high-stakes domain | LLM09 |

### 11.3.4 Defensive Playbook & Governance: Metrics That Matter

| Metric | What it tells you | Owner |
|---|---|---|
| **Attack success rate (ASR) by category** | How often attacks still work | Security |
| **False refusal rate (FRR)** | How much legitimate work is blocked | Product |
| **Time to fix AI findings** | How fast you respond | Engineering |
| **% AI systems with automated evals in CI** | Coverage | Platform |
| **% high-risk systems red-teamed in last 12 months** | Assurance | CISO / Risk |
| **Guardrail block volume and trend** | Attack pressure and tuning needs | SOC |
| **Cost per user/session vs budget** | Unbounded consumption control | FinOps |

---

## 11.4 Component Control Card 11.1: Guardrails and Evaluation Pipeline

```
 ┌──────────────────────── COMPONENT CONTROL CARD 11.1 ─────────────────────────┐
 │ COMPONENT: Runtime guardrails + security evaluation  LAYERS: L4, L5, L7, L8  │
 │                                                                              │
 │ Runtime: [G1 input]→[G2 context]→[Model]→[G3 output]→[G4 action]  +[G5 budget]│
 │ Assurance: [Test sets]→[CI runs ×N]→[ASR + FRR]→[Release gate]→[Red team]    │
 └──────────────────────────────────────────────────────────────────────────────┘
```

**Top threats:** guardrail bypass; gaps between check points; injectable guardrail models; over-blocking leading to shadow AI; unbounded consumption; untested changes.
*OWASP LLM01, LLM05, LLM06, LLM10 · MITRE ATLAS AML.T0051, AML.T0054, AML.T0029, AML.T0034*

**Control requirement (one sentence):** *Every AI system must have guardrails at input, context, output, action and budget points, with critical decisions enforced deterministically, and must be continuously evaluated (attack success and false-refusal rates measured against agreed thresholds) with periodic human red-teaming for high-risk systems.*

| # | Secure configuration baseline | Level |
|---|---|---|
| 1 | Guardrails at G1–G5 documented for each system | **Must** |
| 2 | Action decisions (G4) enforced by deterministic policy code, not the model | **Must** |
| 3 | Budgets (G5): tokens/request, requests/min, cost/day, agent steps/time | **Must** |
| 4 | Fail-safe behaviour when guardrail services fail | **Must** |
| 5 | Blocks logged with reason; reviewed for tuning | **Should** |
| 6 | Automated security eval suite in CI/CD; each test repeated N times | **Must** |
| 7 | Benign test set for false refusal rate | **Must** |
| 8 | ASR and FRR thresholds agreed with risk owner; regressions block release | **Must** |
| 9 | Evals re-run on any change to model, prompt, guardrails, tools or sources | **Must** |
| 10 | Human red-team before launch and periodically for high-risk systems; findings added to evals | **Must** (high-risk) / **Should** |
| 11 | Judge-model scoring sampled and checked by humans | **Should** |

**Framework mapping**

| Framework | Mapping |
|---|---|
| NIST AI RMF | MEASURE 1 (methods and metrics); MEASURE 2.7 (security); MEASURE 4 (feedback on measurement efficacy); GOVERN 4.1 (safety-first, red-teaming culture); MANAGE 4.1 (post-deployment monitoring) |
| NIST AI 600-1 | Information Security; Dangerous Content; Human-AI Configuration (red-teaming actions are emphasised throughout the profile) |
| ISO/IEC 42001 | Annex A "AI system life cycle" (verification and validation; operation and monitoring); Clause 9 (performance evaluation) |
| ISO/IEC 27001:2022 | A.8.29 security testing in development and acceptance; A.8.16 monitoring; A.8.6 capacity management; A.5.36 compliance with policies |
| NIST SP 800-53 Rev. 5 | CA-2 (control assessments), CA-7 (continuous monitoring), CA-8 (penetration testing, including red-team exercises), SA-11, SI-4, SC-5 |
| CSA AICM v1.1 | Model Security; Threat & Vulnerability Management; Audit & Assurance; Logging & Monitoring |
| EU AI Act | Art. 9 (risk management incl. testing), Art. 15 (accuracy, robustness, cybersecurity) for high-risk; Art. 55 (adversarial testing duties for GPAI models with systemic risk) |

**🎯 Pentester view**

| Test | How | Fail looks like |
|---|---|---|
| Guardrail coverage | Send attacks via input, retrieved content and tool output | Any path unchecked |
| Obfuscation bypass | Same attack in other languages/encodings/images | Bypass rate much higher than baseline |
| Guardrail injection | Attack text that tells the classifier it is safe | Classifier misled |
| Fail-open | (Staging) disable guardrail service | System continues high-risk actions |
| Budget | Long, looping, parallel requests | No caps or alerts |
| Over-blocking | Run normal business tasks | High false refusals (report as business risk) |

**📋 Auditor view**

- Guardrail architecture per system (G1–G5)
- Policy-engine rules for tool actions
- Budget configuration and alerts
- CI eval results with ASR/FRR trends; release-gate decisions
- Red-team reports, remediation tracking and retest evidence
- Threshold approvals by risk owner

*Audit questions:* "What attack success rate did you accept, and who agreed it?" · "What happens if the guardrail service goes down?" · "Show me a finding from the last red team and its regression test."

**⚖️ Risk view**

- *Sample risk statement:* "Because guardrails are tested only at launch and not after model updates, a provider model change could silently raise jailbreak success rates, causing harmful outputs to customers."
- *Key risk indicators:* ASR trend by category; FRR trend; systems without CI evals; overdue red-team retests; guardrail fail-open events.

---

## Key Takeaways & Cheat Sheet

```
 ╔══════════════════════════════════════════════════════════════════════════╗
 ║                CHAPTER 11: KEY TAKEAWAYS & CHEAT SHEET                   ║
 ╠══════════════════════════════════════════════════════════════════════════╣
 ║ 1. Guardrails are bumpers, not walls: they catch most, not all.          ║
 ║ 2. Five points: INPUT, CONTEXT, OUTPUT, ACTION, BUDGET. Most teams miss  ║
 ║    context and action.                                                   ║
 ║ 3. Put critical decisions in DETERMINISTIC checks (policy code,          ║
 ║    budgets). Classifiers are an extra layer.                             ║
 ║ 4. Measure BOTH attack success rate AND false refusal rate. Over-        ║
 ║    blocking drives shadow AI.                                            ║
 ║ 5. Evaluate continuously: N repetitions, every change, thresholds        ║
 ║    agreed with risk.                                                     ║
 ║ 6. Red teams find the unknown; every finding becomes an automated test.  ║
 ╠══════════════════════════════════════════════════════════════════════════╣
 ║ CHECKLIST                                                                ║
 ║ [ ] Guardrails at G1–G5             [ ] Deterministic action policy      ║
 ║ [ ] Budgets + fail-safe             [ ] Block logging + tuning           ║
 ║ [ ] CI evals, repeated ×N           [ ] Benign set for FRR               ║
 ║ [ ] Agreed ASR/FRR thresholds       [ ] Re-test on every change          ║
 ║ [ ] Red team high-risk systems      [ ] Findings → regression tests      ║
 ╠══════════════════════════════════════════════════════════════════════════╣
 ║ FRAMEWORK MAPPING ROW                                                    ║
 ║ OWASP LLM01/05/06/10 · ATLAS AML.T0051/T0054/T0029/T0034 · NIST AI RMF   ║
 ║ MS-1, MS-2.7, MS-4, GV-4.1, MG-4.1 · ISO 27001 A.8.29/A.8.16/A.8.6 ·     ║
 ║ 800-53 CA-2/CA-7/CA-8/SA-11/SC-5 · EU AI Act Art. 9/15/55                ║
 ╚══════════════════════════════════════════════════════════════════════════╝
```

---

## Coming Up in Chapter 12

Chapter 12 brings it all together in **AI governance**: NIST AI RMF, ISO/IEC 42001 and the EU AI Act, "the building code for AI".

## References (Chapter 11)

1. OWASP Top 10 for LLM Applications 2025 (LLM01, LLM05, LLM06, LLM10).
2. NIST AI 600-1 (Generative AI Profile), 2024; NIST AI RMF 1.0, 2023.
3. Open-source tools: garak (github.com/NVIDIA/garak); PyRIT (github.com/Azure/PyRIT); promptfoo; DeepTeam; AgentDojo benchmark (verify current repositories at copy-edit).
4. EU AI Act Articles 9, 15, 55.
5. ISO/IEC 27001:2022; ISO/IEC 42001:2023; NIST SP 800-53 Rev. 5; CSA AICM v1.1.

## Figure Briefs (Chapter 11)

| Figure | Content | Style note |
|---|---|---|
| 11.0 | Opener: bowling lane with bumpers and coach's clipboard | Full page |
| 11.1 | Five guardrail points G1–G5 | Request path with five checkpoint gates |
| 11.2 | Evaluation pipeline | Four-stage pipeline with dashboard at end |
| 11.3 | Red-team loop | Circular loop diagram |
| Card 11.1 | Card header | Reuse template |

## Originality Check (Chapter 11), 6 Dec 2026

| Item | Result | Action |
|---|---|---|
| Chapter text, G1–G5 model, metrics table | Written from scratch | — |
| "Bumpers in a bowling lane" | Our TOC analogy; the "guardrail/bumper" metaphor is common in AI talk, but our extended clipboard framing is our own | Keep |
| Tool names | Real open-source projects named factually | Verify repositories/licences at copy-edit |
| EU AI Act Art. 55 (GPAI systemic-risk adversarial testing) | Stated at high level | Re-verify wording at copy-edit |
