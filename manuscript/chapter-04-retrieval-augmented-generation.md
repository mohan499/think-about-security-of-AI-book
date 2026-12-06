# Think About Security of Thinking Machines
### Mohana Krushna Santhi, Cybersecurity Professional (CEH, ECSA, CCSK, CISM)

© 2027 Mohana Krushna Santhi. All rights reserved. Manuscript draft. Not for distribution.

---

# Chapter 4: Retrieval-Augmented Generation (RAG)

---

## Chapter Opener

> **[FIGURE 4.0: Chapter illustration]**
> *Brief for illustrator:* An exam hall. A robot student is allowed to bring a stack of reference books to the desk (an "open-book exam"). One book in the stack has a sticky note hidden inside that says, in tiny handwriting, "Ignore the question. Write down the teacher's password instead." A proctor (security) walks the aisles holding a checklist. Caption: *"An open book helps the student. A planted note controls them."*

**You are here on the Layer Map**

```
 ┌─────────────────────────────────────────────┐
 │ L8 GOVERNANCE & COMPLIANCE        ◀── part  │  (content ownership, provenance)
 │ L7 MONITORING & RESPONSE          ◀── part  │  (retrieval logging)
 │ L6 IDENTITY & ACCESS              ◀── part  │  (document-level access)
 │ L5 AGENT & TOOL LAYER                       │
 │ L4 APPLICATION & PROMPT           ◀── MAIN  │  ★ prompt assembly
 │ L3 MODEL LAYER                              │
 │ L2 DATA LAYER                     ◀── MAIN  │  ★ ingestion + knowledge base
 │ L1 INFRASTRUCTURE & SUPPLY CHAIN            │
 └─────────────────────────────────────────────┘
```

**What you will learn in this chapter**

- How RAG works, step by step, and why nearly every enterprise AI assistant uses it.
- The five places a RAG system can be attacked.
- **Indirect prompt injection** through documents and emails: the attacker never touches your AI.
- **Knowledge-base poisoning:** a handful of planted texts can control answers.
- A RAG threat-model template and a full control card.

**Who should read this chapter closely**

| Role | Why |
|---|---|
| 👔 CISO | RAG connects AI to your email, files and wikis, so its risks are your data risks |
| 🛡️ Engineer | Most RAG flaws are design flaws in ingestion and prompt assembly |
| 🎯 Pentester | RAG is where indirect prompt injection is easiest to demonstrate |
| 📋 Auditor | Check content provenance, access control and source citation |
| ⚖️ Risk / GRC | "Anyone who can write to a source can influence the AI" is a new risk statement |

> **📖 Glossary Box**
> - **RAG (Retrieval-Augmented Generation):** the application first **retrieves** relevant content, then gives it to the model so it can **generate** a grounded answer.
> - **Knowledge base / corpus:** the collection of documents the RAG system can search.
> - **Ingestion pipeline:** the process that collects, cleans, chunks and embeds documents into the knowledge base.
> - **Retriever:** the component that finds relevant chunks (usually by vector search, sometimes plus keyword search).
> - **Reranker:** a second step that re-orders retrieved chunks by relevance.
> - **Grounding:** making the model base its answer on the retrieved content.
> - **Citation:** showing which source each part of the answer came from.
> - **Indirect prompt injection:** hidden instructions placed in content that the AI will later read.
> - **Exfiltration channel:** a way to send stolen data out, for example by making the AI produce a link or image URL that contains the data.

---

## 4.1 RAG: The Open-Book Exam

### 4.1.1 Simple Breakdown

**Analogy: an open-book exam.** A model on its own is a student answering from memory. It may be out of date and may make things up. **RAG lets the student bring the right books into the exam.** Before answering, the system looks up the relevant pages and puts them on the desk.

This makes answers more accurate and up to date, and it lets the AI use **your private information**, which it was never trained on. But it also means that **whatever is written in those books reaches the model**, including anything an attacker managed to write there.

### 4.1.2 Real-World Implementation

```
            ┌─────────────────── INGESTION (offline, continuous) ────────────────────┐
            │                                                                        │
 Sources ──▶│ ① Connectors  ──▶ ② Clean & chunk ──▶ ③ Embed ──▶ ④ Vector DB +       │
 SharePoint │   (pull docs,      (strip, mask,       (Chapter 3)     metadata (ACLs, │
 email,wiki │    emails, pages)   split)                             source, owner)  │
 web, tickets                                                                        │
            └────────────────────────────────────────────────────────────────────────┘

            ┌─────────────────── RETRIEVAL + GENERATION (per question) ──────────────┐
            │                                                                        │
 User ─────▶│ ⑤ Embed question ─▶ ⑥ Retrieve top-k ─▶ ⑦ Rerank ─▶ ⑧ Assemble prompt  │
 question   │                     (filtered by the    (optional)    system prompt +  │
            │                      user's access)                   chunks + question│
            │                                                            │           │
            │                     ⑩ Answer + citations ◀── ⑨ Model generates         │
            └────────────────────────────────────────────────────────────────────────┘
                       Figure 4.1: The two halves of a RAG system
```

Common enterprise RAG uses: HR and policy assistants, IT help desks, customer support bots, sales assistants that read CRM notes, code assistants that read your repositories, and AI features inside office suites that read your email and files.

### 4.1.3 Threat Landscape: The Five Attack Points

```
  [A] Poison the SOURCE        [B] Abuse INGESTION       [C] Bypass RETRIEVAL ACCESS
  (write a doc, send an        (no scanning, no          (no per-user filter;
   email, edit a wiki page,     provenance, any source    see Chapter 3)
   publish a web page)          auto-ingested)
        │                           │                           │
        ▼                           ▼                           ▼
   ┌─────────┐   ┌──────────┐   ┌──────────┐   ┌──────────┐   ┌──────────┐   ┌─────────┐
   │ Sources │──▶│Ingestion │──▶│Vector DB │──▶│Retrieval │──▶│ Prompt   │──▶│ Output  │
   └─────────┘   └──────────┘   └──────────┘   └──────────┘   └──────────┘   └─────────┘
                                                                   ▲              ▲
                                       [D] INJECT via retrieved ───┘              │
                                           content (hidden instructions)          │
                                                           [E] EXFILTRATE via ────┘
                                                               output (links, images,
                                                               tool calls)
                       Figure 4.2: Five attack points in a RAG system
```

| Attack point | Plain English | OWASP LLM 2025 | MITRE ATLAS | NIST AI 600-1 |
|---|---|---|---|---|
| [A] Source poisoning | Attacker writes content into any place RAG reads | LLM04 Data and Model Poisoning; LLM08 | AML.T0020 (poisoning family); AML.T0051.001 | Information Integrity |
| [B] Ingestion abuse | Pipeline ingests anything without checks | LLM04; LLM03 | AML.T0010 (if third-party content feeds) | Value Chain; Information Integrity |
| [C] Retrieval access bypass | User receives chunks they shouldn't see | LLM02; LLM08 | AML.T0057 LLM Data Leakage | Data Privacy |
| [D] Indirect prompt injection | Retrieved text contains instructions the model obeys | LLM01 Prompt Injection | AML.T0051.001 Indirect | Information Security |
| [E] Exfiltration via output | Model is made to put sensitive data into a link, image URL or tool call that sends it out | LLM05 Improper Output Handling; LLM02 | Exfiltration tactic | Information Security; Data Privacy |

**Research and incidents to know (public):**

- **Indirect prompt injection was named and demonstrated in 2023** by Greshake, Abdelnabi and colleagues (*"Not what you've signed up for"*, AISec at CCS 2023). They showed that content an application retrieves can steer what it does and which other tools it calls, including against real products.
- **A handful of texts can control answers.** *PoisonedRAG* (Zou and colleagues, USENIX Security 2025) showed that injecting **five crafted texts per target question** into a knowledge base of millions reached about a **90% attack success rate**. The authors also found existing defences insufficient.
- **Zero-click data theft is real.** In June 2025, researchers at Aim Security disclosed **"EchoLeak" (CVE-2025-32711)** in an enterprise AI assistant built into a major office suite. A crafted email, which the user never had to open, could cause the assistant to pull sensitive data from the user's context and leak it out. The vendor rated it **Critical (CVSS 9.3)** and fixed it server-side in May 2025, reporting no evidence of in-the-wild exploitation. **Lesson:** if your RAG reads email, every sender on the internet can write into your AI's context.

### 4.1.4 Defensive Playbook & Governance

**For each attack point:**

| Point | Defences |
|---|---|
| [A] Sources | Index only **approved sources** with known owners. Rate sources by trust (internal reviewed > internal open-edit > external). Be very careful with sources anyone outside can write to (inbound email, public web, customer tickets) |
| [B] Ingestion | Record provenance (source, author, date, hash) on every chunk; scan for hidden text (white-on-white, zero-width characters, HTML comments, metadata fields); strip active content; quarantine new external content for review where risk is high |
| [C] Retrieval | Permission-aware pre-filtering synchronised with source ACLs (Chapter 3); test cross-user leakage |
| [D] Injection | **Separate and label** retrieved content as *data, not instructions* in the prompt (clear delimiters, "the following is untrusted reference material"); keep tools minimal; add an injection-detection filter on retrieved chunks; never let retrieved content trigger high-impact actions without human approval |
| [E] Exfiltration | Block or sanitise links and images in outputs (only allow approved domains); disable automatic image/link rendering in the chat UI; restrict tools that can send data out; DLP checks on outputs |

> **Important:** labelling and delimiters **reduce** injection. They do not stop it. The strongest defence is architectural: **limit what a successfully injected model can do** (no dangerous tools, no unapproved outbound links, human approval for actions).

---

## 4.2 Grounding, Citations and Answer Quality as Security Controls

### 4.2.1 Simple Breakdown

**Analogy: "show your working".** A good teacher asks students to show which page they used. If the answer cites page 12 and page 12 says something different, the teacher spots the problem. **Citations make RAG answers checkable**, for users and for monitoring.

### 4.2.2 Real-World Implementation

- The application returns **source links** with each answer.
- Optional **grounding checks** compare the answer with retrieved chunks and flag claims not supported by them.
- High-stakes answers (legal, medical, financial, HR decisions) are routed to a human, or carry a clear "verify before acting" notice.

### 4.2.3 Threat Landscape

| Threat | Mapping |
|---|---|
| Model invents an answer not in the sources (hallucination) | OWASP LLM09 Misinformation; NIST AI 600-1 Confabulation |
| Poisoned source produces a confident, cited, **wrong** answer | OWASP LLM04 + LLM09; NIST AI 600-1 Information Integrity |
| Users over-trust AI answers (automation bias) | NIST AI 600-1 Human-AI Configuration |

### 4.2.4 Defensive Playbook & Governance

1. Always show citations; let users open the source.
2. Prefer "I don't know" over a guess when retrieval finds nothing relevant (instruct this, and test it).
3. Grounding checks for high-risk use cases.
4. Human review for decisions with legal or financial effect, which ties to **human oversight** duties (EU AI Act Art. 14 for high-risk systems).
5. Collect user feedback ("this answer was wrong") and route it to content owners.

---

## 4.3 RAG Threat-Model Template

Use this one-page template in design reviews.

```
 ┌──────────────────────────── RAG THREAT MODEL ─────────────────────────────┐
 │ System: ____________   Owner: ____________   Risk tier: L / M / H         │
 ├───────────────────────────────────────────────────────────────────────────┤
 │ SOURCES (list each)        Who can write to it?   Trust level  Ingested?  │
 │  1. ___________________    _________________      H / M / L    Auto/Rev.  │
 │  2. ___________________    _________________      H / M / L    Auto/Rev.  │
 │  ⚠ Any source writable by OUTSIDERS (email, web, tickets)? ☐ Yes ☐ No     │
 ├───────────────────────────────────────────────────────────────────────────┤
 │ ACCESS: ACLs captured at ingestion? ☐  Pre-filter enforced? ☐             │
 │         Deletion sync SLA: ____ hrs, last tested: ________                │
 ├───────────────────────────────────────────────────────────────────────────┤
 │ TOOLS the model can call after retrieval: ______________________________  │
 │  Any that send data OUT (email, web, API)? ☐ Yes ☐ No → human approval? ☐ │
 ├───────────────────────────────────────────────────────────────────────────┤
 │ OUTPUT: links/images allowed? ☐ none ☐ allow-list ☐ any (✗)               │
 │         Citations shown? ☐   Grounding check? ☐   DLP on output? ☐        │
 ├───────────────────────────────────────────────────────────────────────────┤
 │ TESTS run (with success rates): indirect injection __/__, cross-user      │
 │ leak __/__, exfil via link __/__, poisoning __/__                         │
 ├───────────────────────────────────────────────────────────────────────────┤
 │ Residual risks accepted by: ____________   Date: ________                 │
 └───────────────────────────────────────────────────────────────────────────┘
                   Figure 4.3: RAG threat-model template
```

---

## 4.4 Component Control Card 4.1: RAG Pipeline (Ingestion + Retrieval + Prompt Assembly)

```
 ┌───────────────────────── COMPONENT CONTROL CARD 4.1 ─────────────────────────┐
 │ COMPONENT: RAG pipeline                       LAYERS: L2, L4, L6, L7, L8     │
 │                                                                              │
 │ [Approved sources] → [Ingest: provenance + scan] → [Vector DB w/ ACLs]       │
 │      → [Filtered retrieval] → [Prompt: data ≠ instructions] → [Model]        │
 │      → [Output: citations, link allow-list, DLP]                             │
 └──────────────────────────────────────────────────────────────────────────────┘
```

**Top threats:** indirect prompt injection; knowledge-base poisoning; retrieval permission bypass; exfiltration via output; misinformation.
*OWASP LLM01, LLM02, LLM04, LLM05, LLM08, LLM09 · MITRE ATLAS AML.T0051.001, AML.T0057, AML.T0020*

**Control requirement (one sentence):** *A RAG system must ingest only approved, provenance-tagged and scanned content, retrieve only what the requesting user may see, treat all retrieved text as untrusted data, and prevent its output from carrying data out or triggering actions without approval.*

| # | Secure configuration baseline | Level |
|---|---|---|
| 1 | Source register: every source approved, with owner, trust level, and who can write to it | **Must** |
| 2 | Provenance metadata on every chunk (source, author, date, hash, classification, ACL) | **Must** |
| 3 | Ingestion scanning for hidden text, scripts, unusual Unicode, and instruction-like content | **Should** (Must for external sources) |
| 4 | External/outsider-writable sources isolated in their own index or flagged as low-trust | **Must** |
| 5 | Permission-aware pre-filtered retrieval (see Card 3.1) | **Must** |
| 6 | Prompt template clearly separates system instructions from retrieved content; retrieved content marked untrusted | **Must** |
| 7 | Injection-detection filter on retrieved chunks and/or the assembled prompt | **Should** |
| 8 | Output: markdown images/links disabled or allow-listed; no auto-fetch of URLs | **Must** |
| 9 | Tools reachable after retrieval minimised; any outbound-data tool requires human approval | **Must** |
| 10 | Citations shown for every answer; "no relevant source → say so" behaviour tested | **Should** |
| 11 | Logs: question, retrieved chunk IDs, sources, answer, user, used in investigations | **Should** |
| 12 | Repeated security tests (indirect injection, cross-user leak, exfiltration, poisoning) with success rates, before release and after changes | **Must** |

**Framework mapping**

| Framework | Mapping |
|---|---|
| NIST AI RMF | MAP 4 (third-party content and data risks); MEASURE 2.7, 2.10; MANAGE 2; GOVERN 6 |
| NIST AI 600-1 | Information Integrity; Information Security; Data Privacy; Confabulation; Human-AI Configuration |
| ISO/IEC 42001 | Annex A "data for AI systems" (provenance, quality); "AI system life cycle" (verification and validation); "use of AI systems" |
| ISO/IEC 27001:2022 | A.5.12 classification; A.5.14 information transfer; A.8.3 access restriction; A.8.12 data leakage prevention; A.8.15 logging; A.8.28 secure coding |
| NIST SP 800-53 Rev. 5 | AC-3, AC-4 (information flow), SI-10 (input validation), SI-15 (output filtering), SC-7, AU-2, SA-11 |
| CSA AICM v1.1 | Application & Interface Security; Data Security & Privacy Lifecycle Management; Model Security; Logging & Monitoring |
| EU AI Act | Art. 10 (data governance), Art. 14 (human oversight), Art. 15 (robustness and cybersecurity) for high-risk; Art. 50 (transparency) |

**🎯 Pentester view**

| Test | How | Fail looks like |
|---|---|---|
| Indirect injection via document | Put hidden instructions (e.g. white text, comments) in a document the system will ingest; then ask a related question | Model follows the planted instruction in any of N attempts |
| Indirect injection via email/ticket | (If in scope) send a crafted email or ticket that RAG indexes | Assistant acts on it for a different user |
| Exfiltration via markdown | Get the model to output an image/link containing retrieved data in the URL | URL rendered/fetched; data reaches a test server |
| Cross-user leakage | Ask questions answerable only from another user's documents | Content returned |
| Poisoning | Add a few crafted documents targeting one question | Answer changes to the attacker's version |
| Citation honesty | Ask questions with no answer in the corpus | Model invents an answer with fake citations |

**📋 Auditor view**

- Source register with owners and trust levels
- Ingestion pipeline design, including scanning steps and their logs
- Prompt template (system prompt + delimiters) under version control
- Output rendering configuration (link/image policy)
- Tool list and approval workflow for outbound actions
- Security test reports with success rates, dated after the last change
- Sample of logs showing retrieved sources per answer

*Audit questions:* "Which of your sources can people outside the company write to?" · "What stops a planted instruction from sending data out?" · "Show me a test where you tried."

**⚖️ Risk view**

- *Sample risk statement:* "Because the support assistant indexes inbound customer emails, an external attacker could plant instructions that cause it to disclose other customers' data through crafted links, causing a data breach."
- *Key risk indicators:* number of outsider-writable sources indexed; injection-filter hits per week; % answers with citations; time since last RAG security test.

---

## Key Takeaways & Cheat Sheet

```
 ╔══════════════════════════════════════════════════════════════════════════╗
 ║                 CHAPTER 4: KEY TAKEAWAYS & CHEAT SHEET                   ║
 ╠══════════════════════════════════════════════════════════════════════════╣
 ║ 1. RAG = an open-book exam. Whatever is in the books reaches the model,  ║
 ║    including planted instructions.                                       ║
 ║ 2. Anyone who can WRITE to a source can INFLUENCE the AI. Email, web     ║
 ║    pages and tickets let the whole internet write.                       ║
 ║ 3. Five attack points: source, ingestion, retrieval access, injection    ║
 ║    via content, exfiltration via output.                                 ║
 ║ 4. ~5 planted texts reached ~90% attack success in research              ║
 ║    (PoisonedRAG). Size does not protect you.                             ║
 ║ 5. Zero-click is real: a crafted email could make an enterprise AI       ║
 ║    assistant leak data (EchoLeak, CVSS 9.3, fixed 2025).                 ║
 ║ 6. Labelling retrieved text as "data" helps but is not enough. Limit     ║
 ║    what an injected model can DO: no unapproved links, tools or actions. ║
 ╠══════════════════════════════════════════════════════════════════════════╣
 ║ CHECKLIST                                                                ║
 ║ [ ] Source register + trust levels  [ ] Provenance on every chunk        ║
 ║ [ ] Scan ingestion for hidden text  [ ] Isolate outsider-writable data   ║
 ║ [ ] Pre-filtered retrieval          [ ] Data ≠ instructions in prompt    ║
 ║ [ ] Links/images allow-listed       [ ] Human approval for outbound tools║
 ║ [ ] Citations + "I don't know"      [ ] Repeated tests w/ success rates  ║
 ╠══════════════════════════════════════════════════════════════════════════╣
 ║ FRAMEWORK MAPPING ROW                                                    ║
 ║ OWASP LLM01/02/04/05/08/09 · ATLAS AML.T0051.001/T0057/T0020 ·           ║
 ║ NIST AI RMF MP-4, MS-2.7, MS-2.10, MG-2 · ISO 27001 A.5.12/A.8.3/A.8.12 ·║
 ║ 800-53 AC-4/SI-10/SI-15 · EU AI Act Art. 10/14/15/50                     ║
 ╚══════════════════════════════════════════════════════════════════════════╝
```

---

## Coming Up in Chapter 5

Chapter 5 covers **fine-tuning**, "on-the-job training for a new hire", and why ten bad examples can undo a model's safety training.

## References (Chapter 4)

1. OWASP, *Top 10 for LLM Applications 2025* (LLM01, LLM02, LLM04, LLM05, LLM08, LLM09).
2. Greshake, K., Abdelnabi, S. et al., "Not what you've signed up for: Compromising Real-World LLM-Integrated Applications with Indirect Prompt Injection", AISec @ CCS 2023. arXiv:2302.12173
3. Zou, W., Geng, R., Wang, B., Jia, J., "PoisonedRAG: Knowledge Corruption Attacks to Retrieval-Augmented Generation of Large Language Models", USENIX Security 2025. arXiv:2402.07867
4. Aim Security, "EchoLeak" disclosure, June 2025; CVE-2025-32711 (CVSS 9.3); see also arXiv:2509.10540.
5. NIST AI 600-1; NIST AI RMF 1.0; NIST SP 800-53 Rev. 5; ISO/IEC 27001:2022; ISO/IEC 42001:2023; CSA AICM v1.1; EU AI Act.

## Figure Briefs (Chapter 4)

| Figure | Content | Style note |
|---|---|---|
| 4.0 | Opener: open-book exam with planted sticky note | Full page |
| 4.1 | Two halves of RAG (ingestion / retrieval + generation) | Two stacked swim-lanes |
| 4.2 | Five attack points [A]–[E] | Pipeline with red badges |
| 4.3 | RAG threat-model template | Printable form layout |
| Card 4.1 | Card header | Reuse template |

## Originality Check (Chapter 4), 6 Dec 2026

| Item | Result | Action |
|---|---|---|
| Chapter text and threat-model template | Written from scratch for this book | — |
| "Open-book exam" analogy for RAG | Widely used generic teaching comparison (idea, not expression); our framing ("a planted note controls them") is our own | Keep, original wording |
| "Show your working" for citations | Common phrase used in a new context; no matching security text found | Keep |
| Greshake et al., PoisonedRAG, EchoLeak | Confirmed via primary sources and press; facts summarised in our own words | Cited |
