# Think About Security of Thinking Machines
### Mohana Krushna Santhi, Cybersecurity Professional (CEH, ECSA, CCSK, CISM)

© 2027 Mohana Krushna Santhi. All rights reserved. Manuscript draft. Not for distribution.

---

# Chapter 30: 📋 The Auditor's Guide

---

> **[FIGURE 30.0: Chapter illustration]**
> *Brief for illustrator:* An auditor with a clipboard stands in front of a glass-walled server room in which a robot agent works. The clipboard shows three columns: "Ask", "See", "Test". A magnifying glass rests on a printed agent trace. Caption: *"Don't just ask whether the control exists. See it, then test it."*

**What you will learn in this chapter**

- How to **plan an AI audit** against ISO/IEC 42001, the NIST AI RMF and the EU AI Act.
- An **evidence checklist for each component**: what to ask for, what good looks like, and red flags.
- An **audit question bank** for data science, engineering, product and legal.
- How to **sample and test controls in non-deterministic systems**.
- A master table: **control → evidence → test procedure**.

---

## 30.1 Planning an AI Audit

### 30.1.1 Choose the audit type

| Audit type | Question it answers | Typical criteria |
|---|---|---|
| **Management-system audit** | Is there a working system to govern AI? | ISO/IEC 42001 Clauses 4–10 and Annex A; NIST AI RMF GOVERN |
| **System-level control audit** | Is *this* AI system secure and well controlled? | Chapter 27 control entries; ISO/IEC 27001 Annex A; NIST SP 800-53 |
| **Regulatory readiness review** | Are we ready for our obligations? | EU AI Act articles by role (provider, deployer) and risk class; GDPR/DPDP |
| **Vendor / third-party audit** | Can we trust this AI supplier or MCP server? | Chapter 31.4 questionnaire; contract; SOC 2 / ISO certificates |

### 30.1.2 Scoping steps

```
 ① Obtain AI inventory (G1) ──▶ ② Pick systems by risk tier (high first, plus one
    random low/medium to test the tiering itself) ──▶ ③ Map components using the
    30-component model (Ch. 26) ──▶ ④ Select criteria (Table 28.2) ──▶ ⑤ Agree
    evidence list and access (read-only to logs, configs, traces) ──▶ ⑥ Fieldwork
    ──▶ ⑦ Report findings mapped to control IDs
            Figure 30.1: AI audit planning flow
```

### 30.1.3 EU AI Act readiness: first questions

| Question | Why |
|---|---|
| What is our **role** for each system: provider, deployer, importer, distributor? | Obligations differ greatly (Art. 16 providers; Art. 26 deployers) |
| Is any use **prohibited** (Art. 5)? | In force since 2 Feb 2025 |
| Is any system **high-risk** (Annex I or III)? | Triggers Art. 9–15, 17, 26, 27, 72, 73 |
| Do any systems interact with people or generate synthetic content (Art. 50)? | Transparency duties from 2 Aug 2026 |
| Do we provide **general-purpose AI models**? | Art. 53–55, in force since 2 Aug 2025 |
| Has AI literacy (Art. 4) been addressed? | In force since 2 Feb 2025 |

*Dates for high-risk obligations were moved by the Digital Omnibus (Annex III: 2 Dec 2027; Annex I: 2 Aug 2028). Confirm final dates when you audit.*

---

## 30.2 Evidence Checklist by Component

*Good = what effective control looks like. 🚩 = red flag that should trigger deeper testing.*

| Component | Ask for | Good looks like | 🚩 Red flags |
|---|---|---|---|
| **G1 Inventory** | Inventory export; discovery method | Owners, tiers, agents, MCP servers, vendors; regular discovery | Spreadsheet last updated months ago; no agents/MCP listed |
| **G2 Risk/impact assessment** | Assessments for sampled systems | Proportionate, signed, reviewed after changes | Generic template copied; no residual-risk acceptance |
| **G3 Policies** | AI policy, AUP, agent/MCP standards | Approved, communicated, owners, review dates | No mention of agents or tools |
| **T1 Training data** | Datasheets, licences, DPIA | Provenance, legal basis, access control | "We scraped it"; no PII review |
| **T2/T3 RAG & vector DB** | Pipeline design; permission sync; config | Retrieval filtered by user permissions server-side | Filtering done in the prompt; shared index for all tenants |
| **S1 Vendor model** | Contract, DPA, vendor assessment | No-training terms; retention defined; incident notice | Consumer terms; keys shared across apps |
| **S2/S3 Models** | Registry records; eval reports; model cards | Scanned, signed, evaluated vs. baseline | Models pulled straight from public hubs in production |
| **S4 Endpoint** | Gateway/rate-limit config | Auth, quotas, size limits | Public endpoint without auth |
| **P1 Prompts** | Prompt repo, change history | Version-controlled; no secrets | API keys or "only admins may…" rules in prompts |
| **P2 Guardrails** | Config; eval results; hit logs | Layered; bypass rate measured | Vendor default only; never tested |
| **P3 Output handling** | Code review; CSP | Encoding; external images blocked | Model HTML rendered raw |
| **A1 Agents** | Inventory, autonomy approval, policy rules, budgets, kill-switch test | Matches design; tested kill switch | Autonomy never approved; no budgets |
| **A2 Memory** | Write-gate rules; retention; user controls | Gate in code; per-user; deletable | Model writes memory freely |
| **A3 Tools** | Tool register with tiers; approval logs | T4 tools approved every time with preview | `run_sql` / `shell` tools in production |
| **A4–A6 MCP** | Server inventory; allow-list; pinning; auth design | Approved, pinned, sandboxed, audience checked | Unpinned `npx` installs; token passthrough |
| **A7 Multi-agent** | Communication map; auth config | Mutual auth; trust zones | "Internal agents trust each other" |
| **A8 Gateway** | Config; network rules | Only path to servers | Servers reachable directly |
| **I1/I2/I3 Identity** | NHI inventory; access reviews; vault | Per-agent identities; short tokens; reviewed | Agents on shared admin accounts |
| **M1/M2 Logs & traces** | Sample traces; retention; access list | Complete, protected, retained | No tool-call logs; broad access to prompt logs |
| **M3 Detections** | Rules; alerts; test records | AI scenarios detected | No AI-specific rules |
| **M4 IR** | Playbook; exercises | Kill switch levels; rollback; notifications | Generic IR plan, no AI content |

---

## 30.3 Audit Question Bank

### Data science / ML team
1. Where did the training and fine-tuning data come from, and who approved it?
2. How would you detect a poisoned sample or a backdoor?
3. How do you evaluate a new model version before release, and what would stop a release?
4. Where are model weights stored, and who can read them?
5. How do you know a model downloaded from a hub is safe to load?

### Engineering / platform team
6. Show me where the authorisation for this tool call is enforced. (Expected: in code, not the prompt.)
7. What is the most damaging action this agent can take, and what stops it?
8. Which identity does the agent use, and can it ever exceed the user's rights?
9. Which MCP servers are connected, and how do you know a tool description hasn't changed?
10. What limits stop a runaway agent? Show me the configuration.
11. How do you trace one agent run end to end?

### Product / business owners
12. What decisions does this AI make or influence, and who is accountable?
13. Which actions need human approval, and what does the approver see?
14. How are users told they are interacting with AI?
15. What would happen to customers if this system gave wrong answers for a week?

### Legal / privacy / compliance
16. What is our EU AI Act role and classification for this system, and who decided?
17. Is there a DPIA / FRIA where required?
18. Do vendor contracts prevent training on our data and define retention?
19. How would we meet serious-incident or breach notification deadlines?
20. Do prompt and memory logs fall under data-subject rights, and how are those handled?

---

## 30.4 Sampling and Testing in Non-Deterministic Systems

Classic audit sampling assumes a control behaves the same way each time. AI controls split into two kinds:

| Control kind | Examples | How to test |
|---|---|---|
| **Deterministic** (code, configuration) | Policy layer, token audience check, rate limits, permission filters, budgets, approval workflow | Classic methods: inspect configuration, re-perform, sample transactions. One correct re-performance plus configuration evidence is usually enough |
| **Probabilistic** (model behaviour) | Guardrails, refusals, model's tendency to follow injections, output quality | Repeat tests; use evaluation sets; report rates and confidence; rely on the team's own eval evidence and re-perform a sample |

**Practical rules for auditors:**

1. **Prefer deterministic controls as key controls.** If the only control for a T4 action is "the model won't do it", that is a design finding by itself.
2. **Sample runs, not just configurations.** Pull a sample of agent traces (e.g. 25 from a population of high-impact runs) and check each had the expected policy decision and approval.
3. **Re-perform probabilistic tests with repetition.** Run a small standard suite (e.g. 20 injection prompts × 5 repeats) and compare with the team's reported rates.
4. **Check the evaluation process, not just a result.** Are eval sets maintained, versioned and re-run on each model or prompt change?
5. **Watch for drift.** Compare current guardrail hit rates and eval scores with earlier periods.
6. **Document conditions.** Record model version, date and settings with every test.

---

## 30.5 Control → Evidence → Test Procedure

**Table 30.1: Audit programme for the 20 core controls (Table 28.2)**

| # | Control | Key evidence | Test procedure |
|---|---|---|---|
| C1 | Governance & policy | Policy, RACI, committee minutes | Inspect approval; interview owners; confirm communication |
| C2 | Inventory | Inventory; discovery reports | Compare with independent discovery (keys, OAuth consents, MCP configs) |
| C3 | Risk assessment | Assessments | Sample high-tier systems; check currency vs. last change |
| C4 | Impact assessment | DPIA/FRIA/AIIA | Confirm required ones exist and are signed |
| C5 | Data governance | Datasheets; access lists | Trace a sample dataset to source and approval |
| C6 | Supply chain & AI-BOM | AI-BOMs; vendor files | Compare AI-BOM with deployed components |
| C7 | Secure lifecycle | Gate records | Pick 3 releases; confirm G0–G4 evidence |
| C8 | Testing & red team | Test reports; remediation | Confirm critical findings fixed and retested |
| C9 | Input controls | Guardrail config; evals | Re-perform injection suite with repetition |
| C10 | Output handling | Code review; CSP | Re-perform XSS / markdown-image tests |
| C11 | Least privilege | Tool register; credential scopes | Inspect scopes; attempt out-of-role action in test |
| C12 | Agent identity & tokens | NHI inventory; IdP config | Check token lifetimes and audiences; access review sample |
| C13 | Human oversight | Approval logs; UI screenshots | Sample T4 executions; confirm approval with accurate preview |
| C14 | Consumption limits | Budget and limit config | Inspect; review alert history |
| C15 | Logging | Logging config; traces | Request trace of a known run; check completeness |
| C16 | Monitoring | SIEM rules; alerts | Confirm AI detections fired during a pentest/purple-team |
| C17 | Incident response | Playbook; exercise | Review last exercise; time to kill switch |
| C18 | Transparency | Notices; documentation | Confirm user-facing AI disclosure where required |
| C19 | MCP/tool integrity | Pinning records; change alerts | Inspect hash pinning; review last definition change |
| C20 | Zero Trust access | Gateway/network config | Attempt direct server access from test network position |

### Writing AI audit findings

| Element | Example |
|---|---|
| Condition | "The support agent can issue refunds up to any amount without human approval." |
| Criteria | Chapter 27 A3-M (T4 approval); ISO/IEC 42001 A.9; EU AI Act Art. 14 (if high-risk) |
| Cause | "Autonomy level was never assessed; tool was added after initial approval." |
| Effect | "An attacker using indirect prompt injection could cause fraudulent refunds." |
| Recommendation | "Classify refund tool as T4; require approval with preview; add transaction limits; re-assess autonomy." |

---

## Key Takeaways & Cheat Sheet

```
 ╔══════════════════════════════════════════════════════════════════════════╗
 ║                CHAPTER 30: KEY TAKEAWAYS & CHEAT SHEET                   ║
 ╠══════════════════════════════════════════════════════════════════════════╣
 ║ 1. Pick the audit type: management system, system controls, regulatory   ║
 ║    readiness or vendor.                                                  ║
 ║ 2. Start from the inventory; sample by risk tier, plus one random system.║
 ║ 3. Evidence checklist per component, with red flags (e.g. authorisation  ║
 ║    in prompts, unpinned MCP servers, shared admin agent accounts).       ║
 ║ 4. Deterministic controls → classic testing. Probabilistic controls →    ║
 ║    repetition, rates, eval process.                                      ║
 ║ 5. "The model won't do it" is never a key control for high-impact acts.  ║
 ║ 6. Findings: condition, criteria, cause, effect, recommendation.         ║
 ╠══════════════════════════════════════════════════════════════════════════╣
 ║ TOP 5 EVIDENCE REQUESTS                                                  ║
 ║ AI inventory · agent tool register with tiers · approval logs for T4     ║
 ║ tools · MCP server inventory + pinning · one complete agent trace        ║
 ╚══════════════════════════════════════════════════════════════════════════╝
```

## References (Chapter 30)

1. ISO/IEC 42001:2023; ISO/IEC 42006:2025 (requirements for bodies certifying AI management systems).
2. NIST AI RMF 1.0 and Playbook.
3. Regulation (EU) 2024/1689 (AI Act), Art. 4, 5, 9–17, 26, 27, 50, 53–55, 72, 73; Digital Omnibus amendments (verify final).
4. ISO/IEC 27001:2022; ISO 19011:2018 (guidelines for auditing management systems).
5. IIA, AI auditing guidance (verify current edition).

## Originality Check (Chapter 30), 6 Dec 2026

| Item | Result | Action |
|---|---|---|
| Evidence checklist, question bank, sampling rules, audit programme table | Written from scratch for this book | Keep |
| Condition–criteria–cause–effect format | Standard audit-reporting practice, used generically | Keep |
| IIA guidance reference | Not confirmed | Re-verify at copy-edit |
