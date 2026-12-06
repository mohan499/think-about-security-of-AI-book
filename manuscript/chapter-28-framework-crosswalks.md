# Think About Security of Thinking Machines
### Mohana Krushna Santhi, Cybersecurity Professional (CEH, ECSA, CCSK, CISM)

© 2027 Mohana Krushna Santhi. All rights reserved. Manuscript draft. Not for distribution.

---

# Chapter 28: Framework Crosswalk Tables

---

> **[FIGURE 28.0: Chapter illustration]**
> *Brief for illustrator:* A railway junction seen from above. Tracks labelled OWASP, ATLAS, NIST, ISO, CSA and EU AI Act all converge on one central platform labelled "Your Control". One train (a control) sits at the platform with destination boards showing every framework. Caption: *"Implement once, comply many times."*

**What you will learn in this chapter**

- A **threat crosswalk** linking OWASP LLM, OWASP Agentic, OWASP MCP, MITRE ATLAS and NIST AI 600-1.
- A **control crosswalk** linking NIST AI RMF, ISO/IEC 42001, ISO/IEC 27001:2022, NIST SP 800-53, CSA AICM and the EU AI Act.
- The **"one control, many frameworks"** method.
- **Gaps and overlaps** between frameworks.

> **⚠️ Read this first.** Crosswalks are **interpretive**: they show where frameworks address *similar* intent, not that they are equivalent. Official mappings exist for some pairs (e.g. NIST has published crosswalks between the AI RMF and other standards; CSA publishes AICM mappings). Use this chapter as a working tool, and confirm against official mappings and the standard's own text for formal compliance claims. ISO control text is copyrighted; we cite numbers and topics only.

---

## 28.1 Threat Crosswalk

**Table 28.1: OWASP LLM ↔ OWASP Agentic ↔ OWASP MCP (beta themes) ↔ MITRE ATLAS ↔ NIST AI 600-1**

| OWASP LLM 2025 | OWASP Agentic 2026 | OWASP MCP (beta) theme | MITRE ATLAS (examples) | NIST AI 600-1 risk | Book chapters |
|---|---|---|---|---|---|
| **LLM01** Prompt Injection | ASI01 Agent Goal Hijack | Prompt injection via contextual payloads; tool poisoning (MCP03) | AML.T0051 (.000 direct, .001 indirect); AML.T0054 (jailbreak) | Information Security | 7, 13, 22 |
| **LLM02** Sensitive Information Disclosure | ASI03 (credential exposure); ASI06 (memory leakage) | Token mismanagement & secret exposure; context over-sharing | AML.T0057 (LLM data leakage); AML.T0024 (exfiltration via inference API) | Data Privacy; Information Security | 9, 10, 15 |
| **LLM03** Supply Chain | ASI04 Agentic Supply Chain* | Supply chain attacks; shadow servers | AML.T0010 (incl. agent-tool sub-technique); AML.T0104 (poisoned agent tool) | Value Chain & Component Integration | 6, 20, 22 |
| **LLM04** Data & Model Poisoning | ASI06 Memory & Context Poisoning* | — | AML.T0020 (poison training data); AML.T0018 (manipulate AI model) | Information Integrity; Information Security | 5, 8, 15 |
| **LLM05** Improper Output Handling | ASI05 Unexpected Code Execution* | Command injection | Execution tactic techniques | Information Security | 10, 16 |
| **LLM06** Excessive Agency | ASI02 Tool Misuse; ASI03 Identity & Privilege Abuse | Privilege escalation via scope creep; insufficient authZ | Agent-tool techniques (2025–26 additions) | Information Security; Human-AI Configuration | 13, 16, 18 |
| **LLM07** System Prompt Leakage | — | Context over-sharing | AML.T0057 | Information Security | 7, 10 |
| **LLM08** Vector & Embedding Weaknesses | ASI06* | — | (RAG poisoning techniques — verify IDs) | Information Security; Data Privacy | 3, 4 |
| **LLM09** Misinformation | ASI09 Human-Agent Trust Exploitation | — | — | Confabulation; Information Integrity | 11, 18 |
| **LLM10** Unbounded Consumption | ASI08 Cascading Failures* | — | AML.T0034 (cost harvesting); AML.T0029 (denial of AI service) | Information Security | 17 |
| — | ASI07 Insecure Inter-Agent Communication* | Insufficient authentication | — | Information Security | 14 |
| — | ASI10 Rogue Agents | Lack of audit & telemetry | — | Information Security | 14, 19 |
| — | — | Tool poisoning / rug pull (**MCP03:2025**) | AML.T0010, AML.T0104, AML.T0051 | Value Chain | 22 |
| — | — | Confused deputy / token passthrough | — | Information Security | 23 |

\* *ASI04–ASI08 names to be verified against the published OWASP list at copy-edit. MCP themes are from the beta project; confirm numbering before citing.*

**MITRE ATLAS tactic view (where attacks sit in the kill chain)**

| ATLAS tactic | AI-specific example | Chapters |
|---|---|---|
| Reconnaissance | Probing which model/tools an app uses | 29 |
| Resource Development | Publishing poisoned datasets, models or agent tools (AML.T0104) | 6, 22 |
| Initial Access | Prompt injection (AML.T0051); supply-chain compromise (AML.T0010) | 6, 7 |
| AI Model Access | Using the inference API (AML.T0040 — verify) | 9 |
| Execution | Agent tool execution; code execution | 16 |
| Persistence | Poisoned memory; backdoored model | 8, 15 |
| Privilege Escalation | Jailbreak (AML.T0054); confused deputy | 7, 18 |
| Defense Evasion | Evading guardrails / classifiers (AML.T0015 — verify) | 11 |
| Discovery | Discovering system prompt and tools | 7 |
| Collection / Exfiltration | Data leakage (AML.T0057); via inference API (AML.T0024) | 9, 10 |
| Impact | Cost harvesting (AML.T0034); denial of AI service (AML.T0029); manipulate model (AML.T0018) | 8, 17 |

---

## 28.2 Control Crosswalk

**Table 28.2: Twenty core AI security controls across frameworks**

| # | Core control | NIST AI RMF | ISO/IEC 42001 (Annex A topic / clause) | ISO/IEC 27001:2022 Annex A | NIST SP 800-53 Rev. 5 | CSA AICM v1.1 domain | EU AI Act (high-risk unless noted) |
|---|---|---|---|---|---|---|---|
| C1 | AI governance, roles & policy | GOVERN 1, 2 | Cl. 5; A.2 policies; A.3 internal organisation | A.5.1, A.5.2 | PM-1, PL-1 | Governance, Risk & Compliance | Art. 17 QMS; Art. 4 AI literacy (all) |
| C2 | AI inventory | GOVERN 1.6 | Cl. 4; A.4 resources | A.5.9 | CM-8, PM-5 | GRC; Supply Chain | Art. 11, 49 |
| C3 | Risk assessment | MAP 1–5; GOVERN 1.3 | Cl. 6.1, 8.2; ISO/IEC 23894 | Cl. 6.1.2, 8.2 | RA-3 | GRC | Art. 9 |
| C4 | Impact assessment (AI, privacy, rights) | MAP 1.1, 5.1 | A.5 impact assessment; ISO/IEC 42005 | A.5.34 | RA-8 (privacy impact) | Data Security & Privacy | Art. 27 FRIA; GDPR Art. 35 |
| C5 | Data governance & provenance | MAP 2.3; MEASURE 2.10 | A.7 data for AI systems | A.5.12, A.5.33, A.5.34 | SI-7, PT-2, SR-4 | Data Security & Privacy Lifecycle | Art. 10 |
| C6 | Supply chain & AI-BOM | GOVERN 6.1, 6.2; MAP 4.1 | A.10 third-party & customer relationships | A.5.19–A.5.23 | SR-3, SR-4, SR-6, SA-9 | Supply Chain Mgmt | Art. 25 |
| C7 | Secure AI development lifecycle | MAP 3, MEASURE 2 | A.6 AI system life cycle | A.8.25, A.8.27, A.8.28 | SA-3, SA-8, SA-11 | Application & Interface Security | Art. 17 |
| C8 | Testing, evaluation & red teaming | MEASURE 1, 2.3, 2.5–2.7 | A.6 (verification & validation) | A.8.29 | CA-8, SA-11, RA-5 | Model Security | Art. 15; Art. 55 (GPAI systemic risk: adversarial testing) |
| C9 | Prompt-injection & input controls | MEASURE 2.7; MANAGE 2.3 | A.6 | A.8.26 | SI-10 | Model Security; Application Security | Art. 15 |
| C10 | Output handling & filtering | MEASURE 2.7 | A.6 | A.8.26, A.8.28 | SI-10, SI-15 | Application Security | Art. 15 |
| C11 | Least privilege for agents & tools | MAP 3.5; MANAGE 2.4 | A.9 use of AI systems | A.5.15, A.5.18, A.8.2 | AC-6, AC-3 | Identity & Access Mgmt | Art. 14, 15 |
| C12 | Agent & NHI identity, token hygiene | MEASURE 2.7 | A.6 | A.5.16, A.5.17, A.8.5 | IA-2, IA-5, IA-9, AC-2 | Identity & Access Mgmt | Art. 15 |
| C13 | Human oversight & approval | MAP 3.5; MANAGE 2.4 | A.9 use of AI systems | A.5.37 (documented procedures) | AC-6, (no direct control; see PM-*) | GRC; Model Security | **Art. 14** |
| C14 | Consumption limits & resilience | MANAGE 2.2 | A.4 resources | A.8.6, A.8.14 | SC-5, SC-6, CP-2 | Infrastructure Security | Art. 15 (robustness) |
| C15 | Logging & traceability | MEASURE 2.7; MANAGE 4.1 | A.6 (event logs) | A.8.15 | AU-2, AU-3, AU-12 | Logging & Monitoring | **Art. 12**; Art. 26(6) |
| C16 | Monitoring & detection | MANAGE 4.1; MEASURE 3.1 | Cl. 9 | A.8.16 | SI-4, CA-7 | Logging & Monitoring | Art. 72 post-market monitoring |
| C17 | AI incident response & reporting | MANAGE 4.3 | Cl. 10 | A.5.24–A.5.28 | IR-4, IR-6, IR-8 | Security Incident Mgmt | **Art. 73** serious incidents |
| C18 | Transparency & documentation | GOVERN 4; MAP 1 | A.8 information for interested parties | A.5.37 | PL-2, SA-5 | GRC; Transparency (verify domain name) | Art. 11, 13; **Art. 50** (all, transparency) |
| C19 | MCP / tool integrity (pinning, review) | GOVERN 6.1; MANAGE 3.1 | A.10 | A.5.21, A.8.19, A.8.32 | SI-7, CM-14, CM-7(5) | Supply Chain; Change Control | Art. 15 |
| C20 | Zero Trust access for AI integrations | MEASURE 2.7; MANAGE 2.2 | A.6 | A.8.20–A.8.22 | AC-24, SC-7, SC-8 | Infrastructure Security; IAM | Art. 15 |

*NIST AI RMF entries show the function and category/subcategory most directly relevant; see the AI RMF Playbook for detail. ISO/IEC 42001 Annex A topic numbering per the 2023 standard (A.2–A.10).*

---

## 28.3 One Control, Many Frameworks

**Method:**

```
  ① Write ONE control statement in your own words (e.g. from Chapter 27)
  ② Map it to every framework you must meet (Table 28.2)
  ③ Define ONE set of evidence that satisfies all of them
  ④ Assign ONE owner and ONE test procedure
  ⑤ Record it in your control library; reuse evidence across audits
             Figure 28.1: Implement once, comply many times
```

**Worked example: control C15 (Logging & traceability) for an agent**

| Element | Content |
|---|---|
| Control statement | "All AI agent runs are logged with user, agent, tool calls, policy decisions, approvals and trace IDs, retained for 12 months, with access restricted to the security team." |
| Satisfies | NIST AI RMF MEASURE 2.7 / MANAGE 4.1 · ISO/IEC 42001 A.6 (event logs) · ISO/IEC 27001 A.8.15 · NIST SP 800-53 AU-2, AU-3, AU-12 · CSA AICM Logging & Monitoring · EU AI Act Art. 12 (and Art. 26(6) deployer retention of at least six months, where applicable) |
| One evidence pack | Logging configuration export · retention setting · sample trace · access-control list · quarterly log review record |
| Owner | Platform security lead |
| Test | Run a known test scenario; retrieve its complete trace within 15 minutes |

> **Tip for auditors and GRC:** if each framework audit asks for different evidence for the same control, you have a control library problem, not an audit problem.

---

## 28.4 Gaps and Overlaps

**Where frameworks overlap strongly (good: reuse evidence)**

| Area | Overlap |
|---|---|
| Governance, roles, policy | AI RMF GOVERN ≈ ISO 42001 Clauses 5–6 ≈ ISO 27001 Clause 5 ≈ AI Act Art. 17 |
| Risk management | AI RMF MAP/MANAGE ≈ ISO 42001 Cl. 6/8 ≈ ISO/IEC 23894 ≈ AI Act Art. 9 |
| Logging | ISO 27001 A.8.15 ≈ 800-53 AU family ≈ AI Act Art. 12 |
| Supplier management | ISO 27001 A.5.19–23 ≈ ISO 42001 A.10 ≈ 800-53 SR/SA-9 |

**Where gaps remain (December 2026)**

| Gap | Comment | Where this book helps |
|---|---|---|
| **Agent-specific technical controls** | Management-system standards (ISO 42001, AI RMF) say *what* to manage, not *how* to configure agents | Ch. 13–19; entries A1–A3, A7 |
| **MCP-specific controls** | No mainstream control catalogue yet has MCP controls; OWASP MCP Top 10 is beta; NIST overlays in development | Ch. 20–24; entries A4–A6, A8 |
| **Non-deterministic testing** | Few frameworks explain sampling and repeat-testing for probabilistic behaviour | Ch. 29.4, 30.4 |
| **Prompt-injection prevention** | All frameworks acknowledge it; none claims a complete fix. Defence relies on architecture | Ch. 7, 16 |
| **Cost / denial-of-wallet** | Mostly covered as availability; little guidance on spend controls as security | Ch. 17 |
| **Agent identity standards** | Emerging (NIST CAISI initiative, IETF/OpenID work); no settled standard | Ch. 18 |
| **800-53 human oversight** | No single control equivalent to AI Act Art. 14; build from AC, PM and procedural controls | Table 28.2 C13 |

**Watch list (likely to change mapping):** NIST COSAiS (SP 800-53 AI overlays), NIST IR 8596 final, OWASP MCP Top 10 final, EU harmonised standards for the AI Act (CEN-CENELEC JTC 21), ISO/IEC 27090 (AI security guidance; verify status) and 27091 (AI privacy; verify status).

---

## Key Takeaways & Cheat Sheet

```
 ╔══════════════════════════════════════════════════════════════════════════╗
 ║                CHAPTER 28: KEY TAKEAWAYS & CHEAT SHEET                   ║
 ╠══════════════════════════════════════════════════════════════════════════╣
 ║ 1. Threat crosswalk: LLM01↔ASI01↔MCP03↔AML.T0051 is the most important   ║
 ║    chain in AI security.                                                 ║
 ║ 2. 20 core controls map across AI RMF, ISO 42001, ISO 27001, 800-53,     ║
 ║    AICM and the EU AI Act.                                               ║
 ║ 3. Crosswalks show similar intent, not equivalence. Confirm with         ║
 ║    official mappings for formal claims.                                  ║
 ║ 4. Implement once → map → one evidence pack → reuse across audits.       ║
 ║ 5. Biggest gaps: agent & MCP technical controls, non-deterministic       ║
 ║    testing, agent identity.                                              ║
 ╚══════════════════════════════════════════════════════════════════════════╝
```

## References (Chapter 28)

1. OWASP Top 10 for LLM Applications 2025; OWASP Top 10 for Agentic Applications 2026; OWASP MCP Top 10 (beta).
2. MITRE ATLAS, atlas.mitre.org.
3. NIST AI RMF 1.0 and Playbook; NIST AI 600-1; NIST crosswalk documents (airc.nist.gov).
4. ISO/IEC 42001:2023; ISO/IEC 27001:2022; ISO/IEC 23894:2023; ISO/IEC 42005:2025.
5. NIST SP 800-53 Rev. 5; CSA AI Controls Matrix v1.1.
6. Regulation (EU) 2024/1689 (AI Act).

## Originality Check (Chapter 28), 6 Dec 2026

| Item | Result | Action |
|---|---|---|
| Crosswalk tables, 20 core controls, method, gap analysis | Original compilation and interpretation for this book | Keep; interpretive disclaimer included |
| Specific IDs | Flagged "verify" where not confirmed in this session (ASI04–08, AML.T0015, AML.T0040, AICM domain names, ISO 27090/27091 status) | Re-verify at copy-edit |
