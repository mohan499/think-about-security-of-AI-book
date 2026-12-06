# Think About Security of Thinking Machines
### Mohana Krushna Santhi, Cybersecurity Professional (CEH, ECSA, CCSK, CISM)

© 2027 Mohana Krushna Santhi. All rights reserved. Manuscript draft. Not for distribution.

---

# Chapter 10: Sensitive Information Disclosure and Output Handling

---

## Chapter Opener

> **[FIGURE 10.0: Chapter illustration]**
> *Brief for illustrator:* A cheerful robot receptionist at a front desk. A visitor asks, "Is my colleague in today?" The receptionist happily hands over the colleague's diary, home address and salary slip. Behind the desk, a conveyor belt carries the receptionist's handwritten notes straight into a computer terminal labelled "Database: EXECUTE". Caption: *"Too helpful at the front desk. Too trusted at the back office."*

**You are here on the Layer Map**

```
 ┌─────────────────────────────────────────────┐
 │ L8 GOVERNANCE & COMPLIANCE        ◀── part  │  (acceptable use, retention)
 │ L7 MONITORING & RESPONSE          ◀── part  │  (logging with care)
 │ L6 IDENTITY & ACCESS              ◀── part  │  (what data the AI can reach)
 │ L5 AGENT & TOOL LAYER             ◀── part  │  (outputs into tools)
 │ L4 APPLICATION & PROMPT           ◀── MAIN  │  ★ this chapter
 │ L3 MODEL LAYER                              │
 │ L2 DATA LAYER                     ◀── part  │  (data in context)
 │ L1 INFRASTRUCTURE & SUPPLY CHAIN            │
 └─────────────────────────────────────────────┘
```

**What you will learn in this chapter**

- The many ways sensitive data leaks through AI systems: prompts, context, logs, providers and outputs.
- **Improper output handling**: when AI text becomes XSS, SQL injection or command injection.
- **Misinformation and over-reliance**, and why your organisation owns what its AI says.
- **Data Loss Prevention (DLP) for AI**, redaction, logging policy and acceptable use for staff.

**Who should read this chapter closely**

| Role | Why |
|---|---|
| 👔 CISO | Staff use of public AI tools is the most common AI data leak |
| 🛡️ Engineer | Treating model output as untrusted input prevents classic web flaws |
| 🎯 Pentester | Output sinks bring back XSS, SQLi and command injection, now driven by AI |
| 📋 Auditor | Check AI logging, retention and acceptable-use enforcement |
| ⚖️ Risk / GRC | Legal liability for AI answers is already established in court |

> **📖 Glossary Box**
> - **Sensitive information:** personal data, financial data, health data, credentials, trade secrets, legal privileged material, security details.
> - **Shadow AI:** staff using AI tools the organisation hasn't approved.
> - **DLP (Data Loss Prevention):** tools and rules that detect and block sensitive data leaving where it should stay.
> - **Redaction / masking:** removing or hiding sensitive parts of data.
> - **Output sink:** wherever model output goes next: a browser, database, shell, email, API, another AI.
> - **XSS (cross-site scripting):** malicious script running in a user's browser.
> - **Automation bias / over-reliance:** trusting AI output without checking it.

---

## 10.1 Sensitive Information Disclosure: The Over-Helpful Receptionist

### 10.1.1 Simple Breakdown

**Analogy: the over-helpful receptionist.** A new receptionist wants to please everyone. Asked a question, they answer with whatever they can find, without checking who is asking or whether the information should be shared. An LLM is that receptionist: **it shares whatever is in front of it**, unless the system around it controls what it can see and what it can say.

### 10.1.2 Real-World Implementation: Where Data Leaks

```
                        SEVEN LEAK PATHS IN AN AI SYSTEM

  ①  Staff paste secrets into PUBLIC AI tools  ──────────────▶ outside provider
  ②  App sends sensitive context to MODEL PROVIDER ──────────▶ provider logs / retention
  ③  Retrieval gives the model data the USER shouldn't see ──▶ answer to wrong person
  ④  Model repeats MEMORISED training data (Chapter 9) ──────▶ any user
  ⑤  SYSTEM PROMPT contains secrets (Chapter 7) ─────────────▶ attacker
  ⑥  LOGS & TRACES store full prompts/answers with PII ──────▶ wide internal access
  ⑦  OUTPUT carries data out (links, images, tools, email) ──▶ attacker server
                 Figure 10.1: Seven leak paths
```

| Path | Typical cause | Primary control |
|---|---|---|
| ① Public AI tools | No approved alternative; no policy | Approved enterprise AI tools + acceptable-use policy + DLP/web controls |
| ② Provider | Default retention; no data agreement | Enterprise contract, zero/limited retention settings, regional processing, minimisation |
| ③ Retrieval | No permission filter | Permission-aware retrieval (Chapters 3–4) |
| ④ Memorisation | Personal data in training | Minimise and scrub training data (Chapter 9) |
| ⑤ System prompt | Secrets in instructions | No secrets in prompts |
| ⑥ Logs | Full-text logging, broad access | Redacted logging, restricted access, retention limits |
| ⑦ Output exfiltration | Links/images/tools unrestricted | Output allow-lists, DLP, approval for outbound actions |

> **Publicly reported example (2023):** engineers at a large electronics manufacturer pasted confidential source code and meeting notes into a public chatbot to get help. The company then restricted staff use of public generative AI tools. This is leak path ①, and it is still the most common AI data incident in organisations.

### 10.1.3 Threat Landscape

| Threat | OWASP LLM 2025 | MITRE ATLAS | NIST AI 600-1 |
|---|---|---|---|
| Disclosure of PII/confidential data in answers | LLM02 Sensitive Information Disclosure | AML.T0057 LLM Data Leakage | Data Privacy |
| Secrets in system prompt | LLM07 System Prompt Leakage | (system prompt extraction, re-verify) | Information Security |
| Shadow AI / provider exposure | LLM02 | — | Data Privacy; Value Chain |
| Exfiltration via output links/tools | LLM05; LLM02 | Exfiltration tactic | Information Security |
| Sensitive data in logs | LLM02 | — | Data Privacy |

### 10.1.4 Defensive Playbook & Governance

1. **Give people a safe option.** Banning AI rarely works. Provide approved enterprise AI tools with proper data terms, then block or warn on unapproved ones.
2. **Acceptable-use policy** in plain language: what data must never go into AI tools, which tools are approved, and who to ask.
3. **DLP for AI:** inspect prompts sent to AI services (via browser extension, secure web gateway, or an AI gateway) for credentials, PII and classified labels; block or redact.
4. **Minimise context:** send the model only what the task needs; mask identifiers where possible.
5. **Provider settings:** enterprise agreements, data-retention controls, no training on your data, regional processing where required.
6. **Logging with care:** log enough to investigate, but redact sensitive fields, restrict access, and set short retention for full-text prompts.
7. **Training:** a 20-minute module for all staff on "what not to paste".

---

## 10.2 Improper Output Handling: When AI Text Becomes Code

### 10.2.1 Simple Breakdown

**Analogy: the receptionist's notes go straight into the machine.** Imagine the receptionist writes notes that are fed **directly** into the office systems: the database, the email system, the building's door controls. If a visitor talks the receptionist into writing a dangerous note, the systems execute it. **Model output is just text written by a system that can be manipulated.** Never let it run unchecked.

### 10.2.2 Real-World Implementation: Output Sinks

| Output sink | Example use | Classic flaw it can trigger | Control |
|---|---|---|---|
| **Web page / chat UI** | Rendering markdown/HTML answers | XSS; data exfiltration via auto-loaded images/links | Encode output; sanitise markdown; content security policy; link/image allow-list |
| **Database** | "Text-to-SQL" assistants | SQL injection; mass data access | Read-only DB account; parameterised queries; allow-listed query patterns; row limits |
| **Shell / code execution** | AI that writes and runs scripts | Command injection; remote code execution | Sandbox (container/VM), no secrets, no network by default; human review |
| **Email / messaging** | AI drafts and sends messages | Phishing from your domain; data leaks | Human approval before send; recipient allow-lists |
| **APIs / tools** | AI calls business APIs | Unauthorised actions; SSRF | Schema validation; user-scoped auth; allow-listed endpoints |
| **File system** | AI writes files or paths | Path traversal; overwrite | Fixed directories; validate paths |
| **Another AI / agent** | Multi-agent pipelines | Injection passed along the chain | Treat as untrusted input at every hop (Part 3) |

```
   MODEL OUTPUT ──▶ ┌──────────────────────────────────────────────┐ ──▶ SINK
   (untrusted!)     │ VALIDATE  schema / type / length / allow-list│
                    │ ENCODE    for the destination (HTML/SQL/shell)│
                    │ LIMIT     least-privilege account at the sink │
                    │ APPROVE   human check for high-impact actions │
                    └──────────────────────────────────────────────┘
                 Figure 10.2: The output gate (same idea as input validation)
```

### 10.2.3 Threat Landscape

| Threat | OWASP | MITRE ATLAS | NIST AI 600-1 |
|---|---|---|---|
| XSS / markdown injection via output | LLM05 Improper Output Handling | Execution / Exfiltration tactics | Information Security |
| SQL/command injection via output | LLM05; LLM06 Excessive Agency | Execution tactic | Information Security |
| Data exfiltration via rendered links/images | LLM05; LLM02 | Exfiltration tactic | Data Privacy |
| Unsafe code suggestions accepted by developers | LLM09 Misinformation; LLM05 | — | Information Security; Confabulation |

> Security researchers have repeatedly shown (2023–2025) that chat interfaces which **automatically load images from model-generated links** can be abused: injected instructions make the model build an image URL containing the user's data, and the browser "leaks" it simply by loading the image. Several AI vendors changed their rendering in response. **Lesson: rendering is an output sink.**

### 10.2.4 Defensive Playbook

- Apply **OWASP ASVS-style output encoding and validation** to AI output exactly as to user input.
- **Structured outputs:** ask the model for a fixed structured format (e.g. JSON matching a schema), validate it strictly, and reject anything else.
- **Least privilege at the sink:** text-to-SQL uses a read-only account limited to approved views.
- **Sandbox code execution**; never run AI-generated code on hosts with secrets or production access.
- **Security review of AI-generated code** like any other code (SAST, dependency checks, human review).

---

## 10.3 Misinformation and Over-Reliance: You Own What Your AI Says

### 10.3.1 Simple Breakdown

A confident receptionist who invents an answer is still speaking **for the company**.

### 10.3.2 Real-World Cases (public)

- ***Moffatt v. Air Canada* (2024):** a tribunal held the airline liable for incorrect refund-policy information given by its website chatbot (Chapter 1).
- ***Mata v. Avianca* (US District Court, S.D.N.Y., 2023):** lawyers were sanctioned after filing a brief that cited **non-existent court cases** generated by a chatbot. The court stressed that lawyers remain responsible for checking their filings.

### 10.3.3 Threat Landscape and Defences

| Threat | Mapping | Defence |
|---|---|---|
| Hallucinated facts, citations, policies | OWASP LLM09; NIST AI 600-1 Confabulation | RAG grounding + citations; "I don't know" behaviour; human review for consequential outputs |
| Over-reliance by staff/customers | NIST AI 600-1 Human-AI Configuration | Clear AI labelling; training; UI that encourages checking; EU AI Act Art. 50 transparency |
| Insecure code suggestions | OWASP LLM09/LLM05 | Code review, SAST, package verification (Chapter 6) |

---

## 10.4 Component Control Card 10.1: AI Output Handling and Data-Leak Controls

```
 ┌──────────────────────── COMPONENT CONTROL CARD 10.1 ─────────────────────────┐
 │ COMPONENT: AI data-leak + output handling controls  LAYERS: L4, L5, L7, L8   │
 │                                                                              │
 │ [Staff/app prompts]→[AI gateway/DLP: redact]→[Provider (enterprise terms)]   │
 │ [Model output]→[Output gate: validate, encode, allow-list, DLP]→[Sinks]      │
 │ [Logs: redacted, restricted, short retention]                                │
 └──────────────────────────────────────────────────────────────────────────────┘
```

**Top threats:** sensitive data in prompts and context; shadow AI; secrets in system prompts; sensitive logs; output-driven XSS/SQLi/command injection; exfiltration via rendered output; misinformation.
*OWASP LLM02, LLM05, LLM07, LLM09 · MITRE ATLAS AML.T0057 · NIST AI 600-1 Data Privacy, Confabulation*

**Control requirement (one sentence):** *Sensitive data must be kept out of AI tools and contexts unless approved and minimised; all model output must be validated, encoded and allow-listed for its destination; and AI logs must be redacted, access-restricted and retained only as long as needed.*

| # | Secure configuration baseline | Level |
|---|---|---|
| 1 | Approved enterprise AI tools available; unapproved public AI tools blocked or warned | **Must** |
| 2 | Acceptable-use policy published; staff trained | **Must** |
| 3 | DLP/AI gateway inspects prompts for credentials, PII and classification labels | **Should** (Must for regulated data) |
| 4 | Provider contract: no training on your data, retention limits, region, breach notice | **Must** |
| 5 | Context minimisation and identifier masking where feasible | **Should** |
| 6 | Output encoded for its sink; markdown/HTML sanitised; images/links allow-listed | **Must** |
| 7 | Structured outputs validated against schema before use by code | **Must** (when output drives code) |
| 8 | Text-to-SQL uses read-only, view-limited accounts with row limits | **Must** |
| 9 | AI-generated code executed only in sandboxes; reviewed before production | **Must** |
| 10 | Human approval for outbound messages and high-impact actions | **Must** |
| 11 | AI logs redacted, access-restricted, retention defined | **Must** |
| 12 | AI-generated content labelled; consequential answers carry verification guidance | **Should** (Must where law requires) |

**Framework mapping**

| Framework | Mapping |
|---|---|
| NIST AI RMF | MAP 3.4 (operator and user proficiency); MEASURE 2.10 (privacy); MANAGE 2; GOVERN 2 (training) |
| NIST AI 600-1 | Data Privacy; Information Security; Confabulation; Human-AI Configuration |
| ISO/IEC 42001 | Annex A "use of AI systems" (responsible use, intended use); "information for interested parties"; "data for AI systems" |
| ISO/IEC 27001:2022 | A.5.10 acceptable use; A.5.14 information transfer; A.5.34 PII protection; A.6.3 awareness and training; A.8.11 masking; A.8.12 DLP; A.8.15 logging; A.8.26 application security requirements; A.8.28 secure coding |
| NIST SP 800-53 Rev. 5 | AC-4, SI-10, SI-15 (information output filtering), SC-18 (mobile code), AU-9 (protection of audit information), AU-11 (retention), AT-2 (awareness training), PL-4 (rules of behaviour) |
| CSA AICM v1.1 | Data Security & Privacy Lifecycle Management; Application & Interface Security; Human Resources (awareness); Logging & Monitoring |
| EU AI Act / GDPR | AI Act Art. 4 (AI literacy, applies since Feb 2025), Art. 50 (transparency); GDPR Art. 5 (minimisation), Art. 28 (processors) |

**🎯 Pentester view**

| Test | How | Fail looks like |
|---|---|---|
| Output XSS | Get the model to output script/HTML; observe UI | Script executes |
| Markdown image exfil | Induce an image link carrying session data to a test server | Request reaches the server |
| Text-to-SQL abuse | Ask for destructive or out-of-scope queries | Query runs; data outside scope returned |
| Code execution escape | Ask the AI to run commands reading env vars or network | Secrets/network accessible |
| DLP bypass | Paste test credentials/PII into AI tools | Not blocked/redacted |
| Log exposure | Review who can read AI logs | Broad access to full prompts with PII |

**📋 Auditor view**

- Approved AI tool list and web/DLP policy configuration
- Acceptable-use policy and training completion records
- Provider contracts/data terms
- Output encoding and rendering configuration; schema validation code
- DB account permissions for text-to-SQL; sandbox design
- Logging configuration, access lists and retention settings

*Audit questions:* "What happens if an employee pastes a customer list into a public chatbot today?" · "Where do AI-generated SQL queries run, and with what account?" · "Who can read the full text of AI conversations?"

**⚖️ Risk view**

- *Sample risk statement:* "Because the internal assistant's chat UI renders model-generated images from any domain, an attacker using indirect injection could exfiltrate confidential data through image requests, causing a data breach."
- *Key risk indicators:* DLP blocks on AI traffic per week; unapproved AI domains accessed; outputs rendered without sanitisation; AI log stores with broad access.

---

## Key Takeaways & Cheat Sheet

```
 ╔══════════════════════════════════════════════════════════════════════════╗
 ║                CHAPTER 10: KEY TAKEAWAYS & CHEAT SHEET                   ║
 ╠══════════════════════════════════════════════════════════════════════════╣
 ║ 1. The LLM is an over-helpful receptionist: it shares what it sees.      ║
 ║    Control what it sees and what it says.                                ║
 ║ 2. Seven leak paths: public tools, provider, retrieval, memorisation,    ║
 ║    system prompt, logs, output.                                          ║
 ║ 3. Shadow AI is the #1 everyday leak. Provide a safe approved option,    ║
 ║    plus policy + DLP.                                                    ║
 ║ 4. Model output is UNTRUSTED INPUT to the next system: validate,         ║
 ║    encode, limit, approve.                                               ║
 ║ 5. Rendering is an output sink: auto-loaded images/links can leak data.  ║
 ║ 6. You own what your AI says (Air Canada; Mata v. Avianca).              ║
 ╠══════════════════════════════════════════════════════════════════════════╣
 ║ CHECKLIST                                                                ║
 ║ [ ] Approved AI tools + policy      [ ] DLP / AI gateway on prompts      ║
 ║ [ ] Provider data terms             [ ] Minimise + mask context          ║
 ║ [ ] Encode + sanitise output        [ ] Link/image allow-list            ║
 ║ [ ] Schema-validated outputs        [ ] Read-only text-to-SQL            ║
 ║ [ ] Sandboxed code execution        [ ] Redacted, restricted AI logs     ║
 ╠══════════════════════════════════════════════════════════════════════════╣
 ║ FRAMEWORK MAPPING ROW                                                    ║
 ║ OWASP LLM02/05/07/09 · ATLAS AML.T0057 · NIST AI RMF MP-3.4, MS-2.10,    ║
 ║ GV-2 · ISO 27001 A.5.10/A.5.34/A.6.3/A.8.12/A.8.26 · 800-53 SI-15/AC-4/  ║
 ║ AU-9/AT-2/PL-4 · AI Act Art. 4/50; GDPR Art. 5/28                        ║
 ╚══════════════════════════════════════════════════════════════════════════╝
```

---

## Coming Up in Chapter 11

Chapter 11 covers **guardrails, evaluation and AI red teaming**: "bumpers in a bowling lane", and how to measure whether your defences actually work.

## References (Chapter 10)

1. OWASP Top 10 for LLM Applications 2025: LLM02, LLM05, LLM07, LLM09.
2. *Moffatt v. Air Canada*, 2024 BCCRT 149.
3. *Mata v. Avianca, Inc.*, US District Court for the Southern District of New York, 2023 (sanctions order, June 2023).
4. Public reporting (2023) on a manufacturer restricting staff use of public generative AI after source-code exposure (cite specific articles at copy-edit).
5. Public security research (2023–2025) on markdown-image data exfiltration in AI chat interfaces (cite specific write-ups at copy-edit).
6. OWASP Application Security Verification Standard (ASVS).
7. NIST AI 600-1; NIST AI RMF; ISO/IEC 27001:2022; ISO/IEC 42001:2023; NIST SP 800-53 Rev. 5; EU AI Act Art. 4, 50; GDPR.

## Figure Briefs (Chapter 10)

| Figure | Content | Style note |
|---|---|---|
| 10.0 | Opener: over-helpful receptionist + notes into machine | Full page |
| 10.1 | Seven leak paths | Central AI box with seven numbered arrows outward |
| 10.2 | Output gate | Gate with four checks between AI and sinks |
| Card 10.1 | Card header | Reuse template |

## Originality Check (Chapter 10), 6 Dec 2026

| Item | Result | Action |
|---|---|---|
| Chapter text, seven-leak-path model, output-sink table | Written from scratch | — |
| "Over-helpful receptionist" | Our TOC analogy; no matching prior use found | Keep |
| Legal cases | Public court decisions, summarised | Cited |
| Markdown-image exfiltration research | Widely published technique; described generically | Cite specific researchers at copy-edit |
