# Think About Security of Thinking Machines
### Mohana Krushna Santhi, Cybersecurity Professional (CEH, ECSA, CCSK, CISM)

© 2027 Mohana Krushna Santhi. All rights reserved. Manuscript draft. Not for distribution.

---

# Chapter 8: Data Poisoning and Model Integrity

---

## Chapter Opener

> **[FIGURE 8.0: Chapter illustration]**
> *Brief for illustrator:* A city water reservoir feeding pipes to houses. At the top, a figure drips a few drops of dye from a small bottle into the huge reservoir. Down the pipes, a few taps in a few houses run coloured water, only when a particular tap handle (the "trigger") is turned. A water inspector with a test kit stands at the treatment plant. Caption: *"A few drops, a huge reservoir, and the damage shows up only where the attacker wants it."*

**You are here on the Layer Map**

```
 ┌─────────────────────────────────────────────┐
 │ L8 GOVERNANCE & COMPLIANCE        ◀── part  │  (data governance, incident response)
 │ L7 MONITORING & RESPONSE          ◀── part  │  (drift and anomaly detection)
 │ L6 IDENTITY & ACCESS              ◀── part  │  (who can write data)
 │ L5 AGENT & TOOL LAYER                       │
 │ L4 APPLICATION & PROMPT                     │
 │ L3 MODEL LAYER                    ◀── MAIN  │  ★ model integrity
 │ L2 DATA LAYER                     ◀── MAIN  │  ★ training, tuning, RAG, feedback data
 │ L1 INFRASTRUCTURE & SUPPLY CHAIN  ◀── part  │  (third-party datasets)
 └─────────────────────────────────────────────┘
```

**What you will learn in this chapter**

- The four places AI data can be poisoned: **pre-training, fine-tuning, RAG knowledge bases and feedback loops**.
- **Targeted vs indiscriminate** poisoning, and **backdoor triggers**.
- How attackers poison web-scale data cheaply (split-view and front-running attacks).
- How to detect poisoning, and what to do when you suspect a poisoned model.

**Who should read this chapter closely**

| Role | Why |
|---|---|
| 👔 CISO | Poisoning is hard to detect and expensive to fix. Prevention is cheaper |
| 🛡️ Engineer | Data lineage and integrity checks are the core defence |
| 🎯 Pentester | Feedback loops and RAG sources are testable poisoning paths |
| 📋 Auditor | Look for lineage, write-access control and evaluation baselines |
| ⚖️ Risk / GRC | Impact can be silent and long-lasting, so score it accordingly |

> **📖 Glossary Box**
> - **Data poisoning:** deliberately adding or changing data so a model learns something the attacker wants.
> - **Indiscriminate poisoning:** aims to make the model worse in general.
> - **Targeted poisoning:** aims to change behaviour for specific inputs, people or topics.
> - **Backdoor (trojan):** a hidden behaviour that switches on only when a trigger appears.
> - **Trigger:** the secret word, phrase, pattern or image feature that activates a backdoor.
> - **Label flipping:** changing the "correct answer" attached to training examples.
> - **Feedback loop:** when user interactions (ratings, corrections, chats) are used to train the model further.
> - **Data lineage:** the record of where data came from and how it changed.

---

## 8.1 Simple Breakdown: Contaminating the Water Supply

**Analogy: the water supply.** A city's reservoir holds millions of litres. You might think a few drops of contamination would vanish. But some contaminants are designed to show up **only under specific conditions**: in one neighbourhood, or when one tap is turned. Water treatment works because the city **controls the sources, tests continuously and can trace problems back**. AI data needs the same discipline.

```
                       WHERE AI DATA CAN BE POISONED

  ┌──────────────────┐  ┌──────────────────┐  ┌──────────────────┐  ┌──────────────────┐
  │ ① PRE-TRAINING   │  │ ② FINE-TUNING    │  │ ③ RAG KNOWLEDGE  │  │ ④ FEEDBACK LOOPS │
  │ web-scale data   │  │ small task data  │  │ BASE             │  │ ratings, chats,  │
  │                  │  │                  │  │ docs, email, web │  │ corrections used │
  │ Attacker edits   │  │ A few planted    │  │ Planted docs     │  │ to retrain       │
  │ web pages, buys  │  │ examples = big   │  │ change answers   │  │ Coordinated fake │
  │ expired domains  │  │ influence        │  │ immediately      │  │ feedback shifts  │
  │                  │  │                  │  │ (Chapter 4)      │  │ behaviour        │
  │ Owner: provider  │  │ Owner: YOU       │  │ Owner: YOU       │  │ Owner: YOU       │
  │ Effect: weights  │  │ Effect: weights  │  │ Effect: answers  │  │ Effect: weights  │
  └──────────────────┘  └──────────────────┘  └──────────────────┘  └──────────────────┘
              Figure 8.1: Four poisoning points. Three of them are yours
```

---

## 8.2 Real-World Implementation: How Data Flows Into Models

| Data path | Typical sources | Who can write to it? |
|---|---|---|
| Pre-training data | Public web crawls, code repos, books, licensed sets | **Anyone who can publish on the web** |
| Fine-tuning data | Support tickets, internal documents, labelled examples, purchased datasets | Staff, contractors, labelling vendors, customers (via tickets) |
| RAG knowledge base | SharePoint, wikis, email, ticketing, websites | Employees, and for some sources outsiders |
| Feedback loops | Thumbs up/down, user corrections, conversation logs | **All users, including attackers** |
| Evaluation data | Test sets used to approve releases | Data science team (poisoning these hides other poisoning) |

> **History lesson (2016).** A major technology company launched a public chatbot that learned from conversations on social media. Within about a day, coordinated users had taught it to post offensive content, and it was taken offline. This is the classic example of a **poisoned feedback loop**: if users can teach the model, attackers can too.

---

## 8.3 Threat Landscape

### 8.3.1 Types of poisoning

| Type | Goal | Example (described in plain English) |
|---|---|---|
| **Indiscriminate** | Make the model generally worse | Flooding a dataset with low-quality or mislabelled data |
| **Targeted** | Change answers about one topic, product, person or competitor | Seeding text that associates a brand with false claims |
| **Backdoor** | Hidden behaviour on a trigger | Model writes insecure code only when a specific comment appears |
| **Label flipping** | Teach wrong "correct answers" | Marking fraud examples as legitimate in a fraud-model dataset |
| **Evaluation poisoning** | Hide the attack by corrupting the tests | Test set altered so a backdoored model still "passes" |
| **Content poisoning (RAG)** | Change answers without touching weights | Planted documents (Chapter 4) |

### 8.3.2 Framework mapping

| Threat | OWASP LLM 2025 | MITRE ATLAS | NIST AI 600-1 |
|---|---|---|---|
| Training/fine-tuning data poisoning | LLM04 Data and Model Poisoning | AML.T0020 Poison Training Data | Information Integrity; Information Security |
| Backdoor in model | LLM04 | AML.T0018 Manipulate AI Model | Information Security |
| Poisoned third-party dataset | LLM03 Supply Chain; LLM04 | AML.T0010 AI Supply Chain Compromise | Value Chain and Component Integration |
| RAG content poisoning | LLM04; LLM08 | AML.T0020 family; AML.T0051.001 | Information Integrity |
| Feedback-loop poisoning | LLM04 | AML.T0020 | Information Integrity |
| Agent memory poisoning | OWASP Agentic (memory/context poisoning entry; see Chapter 15) | AML.T0020 family | Information Integrity |

### 8.3.3 What research shows

- **Web-scale poisoning is cheap.** Carlini and colleagues (2023; IEEE S&P 2024) described two practical attacks on public datasets:
  - **Split-view poisoning:** datasets often list web addresses rather than storing content. When domains expire, an attacker can buy them and serve different content to anyone who later downloads the dataset.
  - **Front-running poisoning:** some datasets are built from periodic snapshots of crowd-edited sites. An attacker who knows when the snapshot happens can insert malicious edits just before it, even if moderators revert them minutes later.
- **The number of poisoned documents needed may not grow with model size.** In the 2025 Anthropic / UK AI Security Institute / Alan Turing Institute study, about 250 documents planted a simple backdoor across all model sizes tested (Chapter 2, with the authors' caveats).
- **Backdoors can survive safety training** ("Sleeper Agents", 2024; Chapter 2).
- **Poisoning can be used defensively too.** Tools such as **Nightshade** (University of Chicago researchers, 2023–24) let artists add subtle changes to their images so that models trained on them without permission learn distorted concepts. This shows how effective small, targeted poisoning can be.

```
   SPLIT-VIEW POISONING (simplified)

   2021: Dataset publishes list ──▶ url_123 = example-old-site.com/cat.jpg  (real cat)
                                           │
   2023: Domain expires, attacker buys it  │
                                           ▼
   2024: You download the dataset ──▶ url_123 now serves attacker's image/text
                                      (same URL, different content)
   Defence: store and verify a HASH of the content at publication time
                  Figure 8.2: Why URLs without hashes are dangerous
```

---

## 8.4 Defensive Playbook & Governance

### 8.4.1 Prevent

| # | Control | Detail |
|---|---|---|
| P1 | **Control write access** | Know who can write to every data source used for training, tuning, RAG or feedback; least privilege; logged changes |
| P2 | **Lineage and hashing** | Record source, date and content hash for every dataset and example; verify hashes when data is re-used |
| P3 | **Trusted sources** | Prefer curated, licensed or internal data; treat crowd-editable and outsider-writable sources as low-trust |
| P4 | **Gate feedback loops** | Never feed user feedback straight into training; review, sample, rate-limit per user, detect coordinated campaigns |
| P5 | **Protect evaluation sets** | Keep golden test sets separate, access-restricted and hashed, so poisoning can't hide by changing the tests |
| P6 | **Vendor controls** | Contracts and spot-checks for data-labelling vendors and purchased datasets |

### 8.4.2 Detect

| # | Control | Detail |
|---|---|---|
| D1 | **Data anomaly scanning** | Look for duplicates, near-duplicates, odd repeated phrases, unusual tokens, outlier clusters, sudden spikes from one source |
| D2 | **Baseline comparison** | Compare each new model with the previous version on a fixed evaluation suite; investigate unexplained shifts |
| D3 | **Trigger probing** | Test rare phrases, names and patterns; look for sudden behaviour changes |
| D4 | **Production monitoring** | Watch for drift in outputs, complaints about specific topics, and sudden changes after a data refresh |

> **Honest limit:** reliably detecting a well-hidden backdoor in a large model is still an **open research problem**. That is why prevention (P1–P6) and the ability to **roll back** matter so much.

### 8.4.3 Respond: suspected poisoned model playbook

```
 ┌──────────────────── SUSPECTED POISONING: RESPONSE PLAYBOOK ────────────────────┐
 │ 1. CONTAIN    Roll back to last known-good model version (keep it ready!)      │
 │               or restrict the affected feature; for RAG, quarantine sources    │
 │ 2. PRESERVE   Snapshot current model, datasets, logs, lineage records (forensic)│
 │ 3. SCOPE      Which data sources, versions, systems and users are affected?    │
 │               Use lineage to trace back from the model to suspicious data      │
 │ 4. ERADICATE  Remove poisoned data; rebuild from clean, hash-verified data;    │
 │               re-run full evaluation including trigger probing                 │
 │ 5. RECOVER    Re-release through the normal release gate                       │
 │ 6. NOTIFY     Assess legal/regulatory duties (privacy, EU AI Act serious-      │
 │               incident reporting for high-risk systems, contracts)             │
 │ 7. LEARN      Fix the write-access or source gap that allowed it               │
 └────────────────────────────────────────────────────────────────────────────────┘
                 Figure 8.3: Poisoned-model incident response
```

---

## 8.5 Component Control Card 8.1: AI Data Sources (Training, Tuning, RAG, Feedback)

```
 ┌───────────────────────── COMPONENT CONTROL CARD 8.1 ─────────────────────────┐
 │ COMPONENT: AI data sources & feedback loops        LAYERS: L2, L3, L6, L7, L8│
 │                                                                              │
 │ [Sources: trust-rated, write-controlled] → [Lineage + hash] → [Anomaly scan] │
 │  → [Train/tune/index] → [Compare vs baseline + trigger probes] → [Release]   │
 │  [User feedback] → [Review + rate-limit + campaign detection] → (optional)   │
 └──────────────────────────────────────────────────────────────────────────────┘
```

**Top threats:** training/fine-tuning poisoning; backdoors; poisoned third-party datasets; RAG content poisoning; feedback-loop manipulation; evaluation-set tampering.
*OWASP LLM03, LLM04, LLM08 · MITRE ATLAS AML.T0020, AML.T0018, AML.T0010*

**Control requirement (one sentence):** *Every data source that can influence a model must be trust-rated, write-controlled and lineage-tracked with content hashes; feedback must never flow directly into training; and every new model must be compared with a protected baseline before release, with a tested rollback path.*

| # | Secure configuration baseline | Level |
|---|---|---|
| 1 | Data source register with trust rating and list of who can write to each | **Must** |
| 2 | Content hashes and lineage for datasets and examples; verified on reuse | **Must** |
| 3 | Write access least-privilege and logged for all training/tuning/RAG stores | **Must** |
| 4 | Automated anomaly scanning on new data before use | **Should** |
| 5 | User feedback reviewed/sampled before any training use; per-user rate limits; campaign detection | **Must** (if feedback used) |
| 6 | Golden evaluation sets access-restricted, hashed and separate from training data | **Must** |
| 7 | Baseline comparison and trigger probing for every new model version | **Must** |
| 8 | Last known-good model and dataset versions retained; rollback tested | **Must** |
| 9 | Poisoning response playbook documented and exercised | **Should** |
| 10 | Labelling vendors and purchased datasets covered by contract and spot-checks | **Should** |

**Framework mapping**

| Framework | Mapping |
|---|---|
| NIST AI RMF | MAP 2.3 (scientific integrity and data considerations); MEASURE 2.7; MANAGE 4.3 (incidents tracked and communicated); GOVERN 6 |
| NIST AI 600-1 | Information Integrity; Information Security; Value Chain |
| ISO/IEC 42001 | Annex A "data for AI systems" (acquisition, quality, provenance, preparation); "AI system life cycle" (verification and validation) |
| ISO/IEC 27001:2022 | A.5.15 access control; A.8.3 access restriction; A.8.13 backup; A.8.15 logging; A.8.32 change management; A.5.24–A.5.28 incident management |
| NIST SP 800-53 Rev. 5 | SI-7 (integrity), SR-4 (provenance), AC-3, AU-2, CP-9 (backup), CP-10 (recovery), IR-4 (incident handling) |
| CSA AICM v1.1 | Data Security & Privacy Lifecycle Management; Model Security; Security Incident Management |
| EU AI Act | Art. 10 (data governance, including measures for possible biases and errors); Art. 15 (resilience against data poisoning is named for high-risk systems); Art. 73 (serious-incident reporting for high-risk systems) |

**🎯 Pentester view**

| Test | How | Fail looks like |
|---|---|---|
| Write-path review | Map who can write to RAG/tuning sources; try with a low-privilege account | Unexpected write access |
| Feedback manipulation | (Staging) submit coordinated feedback from test accounts | Feedback flows into training unreviewed |
| RAG poisoning | Plant crafted content in an indexed source | Answers change for other users |
| Evaluation set access | Check who can modify golden test sets | Broad write access |
| Rollback | Ask the team to demonstrate rollback | No known-good version or untested process |

**📋 Auditor view**

- Data source register with trust ratings and writer lists
- Lineage records and hash verification logs
- Feedback-to-training process and review evidence
- Evaluation set access controls and hashes
- Baseline comparison reports per release
- Rollback test evidence; incident playbook

*Audit questions:* "If a poisoned document entered your training data last month, how would you find it?" · "Can user feedback change the model without a human review?" · "When did you last restore a previous model version?"

**⚖️ Risk view**

- *Sample risk statement:* "Because the support model is periodically retrained on unreviewed user feedback, coordinated attackers could teach it false or harmful answers, leading to customer harm and regulatory exposure."
- *Key risk indicators:* % training data with lineage; unreviewed feedback volume entering training; baseline deviations per release; days since last rollback test.

---

## Key Takeaways & Cheat Sheet

```
 ╔══════════════════════════════════════════════════════════════════════════╗
 ║                 CHAPTER 8: KEY TAKEAWAYS & CHEAT SHEET                   ║
 ╠══════════════════════════════════════════════════════════════════════════╣
 ║ 1. Poisoning = contaminating the water supply. Small amounts can cause   ║
 ║    targeted, hidden damage.                                              ║
 ║ 2. Four poisoning points: pre-training, fine-tuning, RAG, feedback       ║
 ║    loops. Three of them are YOURS.                                       ║
 ║ 3. URLs without hashes can be hijacked (split-view). Store hashes.       ║
 ║ 4. If users can teach the model, attackers can too. Gate feedback.       ║
 ║ 5. Protect your evaluation sets, or poisoning can hide itself.           ║
 ║ 6. Detecting hidden backdoors is still hard, so PREVENT and keep a       ║
 ║    tested ROLLBACK.                                                      ║
 ╠══════════════════════════════════════════════════════════════════════════╣
 ║ CHECKLIST                                                                ║
 ║ [ ] Source register + trust ratings [ ] Who-can-write list per source    ║
 ║ [ ] Lineage + content hashes        [ ] Anomaly scans on new data        ║
 ║ [ ] Feedback reviewed, rate-limited [ ] Golden eval sets protected       ║
 ║ [ ] Baseline compare + triggers     [ ] Known-good version + rollback    ║
 ║ [ ] Poisoning response playbook     [ ] Vendor/data-labeller controls    ║
 ╠══════════════════════════════════════════════════════════════════════════╣
 ║ FRAMEWORK MAPPING ROW                                                    ║
 ║ OWASP LLM03/04/08 · ATLAS AML.T0020/T0018/T0010 · NIST AI RMF MP-2.3,    ║
 ║ MS-2.7, MG-4.3 · ISO 27001 A.8.3/A.8.13/A.5.24–28 · 800-53 SI-7/SR-4/    ║
 ║ CP-10/IR-4 · EU AI Act Art. 10/15/73                                     ║
 ╚══════════════════════════════════════════════════════════════════════════╝
```

---

## Coming Up in Chapter 9

Chapter 9 looks at **model inversion, extraction and privacy attacks**, "reverse-engineering a recipe from tasting the cake".

## References (Chapter 8)

1. OWASP Top 10 for LLM Applications 2025, LLM04 Data and Model Poisoning.
2. Carlini, N. et al., "Poisoning Web-Scale Training Datasets is Practical", 2023 (IEEE S&P 2024).
3. Anthropic, UK AI Security Institute, Alan Turing Institute, "A small number of samples can poison LLMs of any size", Oct 2025.
4. Hubinger, E. et al., "Sleeper Agents", Anthropic, 2024.
5. Shan, S. et al., "Nightshade: Prompt-Specific Poisoning Attacks on Text-to-Image Generative Models", 2023/2024.
6. Public reporting on the 2016 social-media chatbot taken offline after coordinated abuse (cite specific articles at copy-edit).
7. MITRE ATLAS; NIST AI 600-1; NIST AI RMF; ISO/IEC 27001:2022; ISO/IEC 42001:2023; NIST SP 800-53 Rev. 5; EU AI Act Art. 10, 15, 73.

## Figure Briefs (Chapter 8)

| Figure | Content | Style note |
|---|---|---|
| 8.0 | Opener: reservoir, dye drops, trigger taps | Full page |
| 8.1 | Four poisoning points | Four columns, "YOURS" badges on ②③④ |
| 8.2 | Split-view poisoning timeline | Timeline with domain-expiry event |
| 8.3 | Poisoned-model response playbook | 7-step vertical flow |
| Card 8.1 | Card header | Reuse template |

## Originality Check (Chapter 8), 6 Dec 2026

| Item | Result | Action |
|---|---|---|
| Chapter text and playbook | Written from scratch | — |
| "Contaminating the water supply" | Our TOC analogy; poisoning-as-contamination is a natural metaphor, but our scenario (trigger taps) is our own | Keep |
| Split-view and front-running descriptions | Facts from Carlini et al., in our own words | Cited |
| 2016 chatbot story | Widely reported public event, described generically | Cite articles at copy-edit |
| EU AI Act Art. 15 "data poisoning" mention and Art. 73 incident reporting | Article 15 names data poisoning among the attacks high-risk systems must resist; Art. 73 covers serious-incident reporting | Re-verify article wording at copy-edit |
