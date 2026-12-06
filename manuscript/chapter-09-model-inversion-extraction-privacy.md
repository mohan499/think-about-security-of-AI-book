# Think About Security of Thinking Machines
### Mohana Krushna Santhi, Cybersecurity Professional (CEH, ECSA, CCSK, CISM)

© 2027 Mohana Krushna Santhi. All rights reserved. Manuscript draft. Not for distribution.

---

# Chapter 9: Model Inversion, Extraction and Privacy Attacks

---

## Chapter Opener

> **[FIGURE 9.0: Chapter illustration]**
> *Brief for illustrator:* A famous bakery with a secret recipe locked in a safe. Outside, a patient food critic buys one slice of cake after another, tasting each and scribbling notes: "more vanilla… a hint of cardamom…". Behind them, a second person is baking a near-identical cake in a home kitchen using those notes. Caption: *"You never opened the safe, but with enough tasting you rebuilt the recipe."*

**You are here on the Layer Map**

```
 ┌─────────────────────────────────────────────┐
 │ L8 GOVERNANCE & COMPLIANCE        ◀── part  │  (privacy law, DPIAs)
 │ L7 MONITORING & RESPONSE          ◀── part  │  (query monitoring)
 │ L6 IDENTITY & ACCESS              ◀── part  │  (API access)
 │ L5 AGENT & TOOL LAYER                       │
 │ L4 APPLICATION & PROMPT           ◀── part  │  (output minimisation)
 │ L3 MODEL LAYER                    ◀── MAIN  │  ★ this chapter
 │ L2 DATA LAYER                     ◀── part  │  (training data privacy)
 │ L1 INFRASTRUCTURE & SUPPLY CHAIN            │
 └─────────────────────────────────────────────┘
```

**What you will learn in this chapter**

- Four privacy and theft attacks that work **through normal queries**: training-data extraction, membership inference, model inversion and model extraction.
- Why model outputs, especially **confidence scores and probabilities**, leak information.
- **Differential privacy** and other privacy-preserving techniques, explained without maths.
- How privacy law (e.g. GDPR) treats AI models trained on personal data.

**Who should read this chapter closely**

| Role | Why |
|---|---|
| 👔 CISO | Your model may be personal data, and a valuable IP asset that can be copied |
| 🛡️ Engineer | Output minimisation and rate limiting are cheap, strong controls |
| 🎯 Pentester | These attacks need only API access, so they are in scope for most tests |
| 📋 Auditor | Check DPIAs, output settings and query monitoring |
| ⚖️ Risk / GRC | Combine privacy risk and IP risk in one assessment |

> **📖 Glossary Box**
> - **Training-data extraction:** getting a model to output parts of its training data.
> - **Membership inference:** working out whether a particular record was used to train a model.
> - **Model inversion:** reconstructing sensitive features of training data (e.g. what a person looks like) from a model's outputs.
> - **Model extraction (stealing):** copying a model's behaviour, or parts of it, by querying it many times.
> - **Distillation:** training a smaller "student" model on a larger model's outputs. Legitimate when you own both; a form of theft when done against someone else's model without permission.
> - **Confidence score / log-probabilities:** numbers showing how sure the model is about each answer or token.
> - **Differential privacy (DP):** a training method that adds carefully calibrated "noise", so the model learns general patterns but almost nothing about any single person.
> - **DPIA:** Data Protection Impact Assessment, required under GDPR for high-risk processing.

---

## 9.1 Simple Breakdown: Reverse-Engineering the Recipe

**Analogy: tasting the cake.** A bakery never shows its recipe. But a determined critic who tastes enough slices and pays attention to every detail can work out the ingredients. With enough notes, they can bake a copy. AI models are the same: **every answer is a slice of cake**, and attackers can learn a lot by tasting carefully.

| Attack | Cake version | AI version | What is lost |
|---|---|---|---|
| **Training-data extraction** | Finding a whole raisin from the recipe's secret ingredient in a slice | The model repeats a memorised record, e.g. someone's address | Privacy of individuals; confidential data |
| **Membership inference** | Telling whether your apples were used in this batch | Determining whether a specific patient's record was in the training data | Privacy (being in the dataset can itself be sensitive) |
| **Model inversion** | Working out what the secret ingredient looks like | Reconstructing a typical face or sensitive attribute linked to a label | Privacy |
| **Model extraction** | Baking a copy of the cake | Training a clone of the model from its answers, or recovering internal parts | Intellectual property; also helps attackers plan other attacks offline |

```
  ATTACKER (API access only)                         YOUR MODEL
        │                                                │
        │── thousands of crafted queries ───────────────▶│
        │◀── answers + (sometimes) probabilities ────────│
        │                                                │
        ▼
  ┌───────────────────────────────────────────────────────────────┐
  │ Analyse answers offline                                       │
  │  ├─▶ memorised text found?          → EXTRACTION              │
  │  ├─▶ "was record X in training?"    → MEMBERSHIP INFERENCE    │
  │  ├─▶ rebuild sensitive features     → INVERSION               │
  │  └─▶ train a look-alike model       → MODEL EXTRACTION / THEFT│
  └───────────────────────────────────────────────────────────────┘
        Figure 9.1: Four attacks, one entry point: the inference API
```

---

## 9.2 Real-World Implementation: Why Outputs Leak

1. **Models memorise.** Especially rare or repeated data, such as unique strings, contact details or code with secrets.
2. **Models are more confident on data they have seen.** That difference in confidence is what membership inference measures.
3. **Detailed outputs are generous.** Returning full probability lists or many alternative answers gives attackers far more signal than a single plain answer does.
4. **APIs are cheap to query at scale.** Without rate limits and monitoring, millions of queries are affordable.

**Classic research (all public):**

| Year | Study (lead authors) | Finding |
|---|---|---|
| 2015 | Fredrikson et al., model inversion (CCS 2015) | Recognisable images of people's faces recovered from a face-recognition model using its confidence scores |
| 2016 | Tramèr et al., "Stealing Machine Learning Models via Prediction APIs" (USENIX Security 2016) | Commercial ML-as-a-service models copied with near-perfect fidelity through their APIs |
| 2017 | Shokri et al., membership inference (IEEE S&P 2017) | Showed it is possible to tell whether a record was in a model's training data from its outputs |
| 2021 | Carlini et al., training-data extraction from LLMs (USENIX Security 2021) | Verbatim training text, including personal contact details, extracted from a public language model |
| 2023 | Nasr et al., scalable extraction from production models | Memorised training data extracted from a production chatbot with a simple repeated-word prompt |
| 2024 | Carlini et al., "Stealing Part of a Production Language Model" (ICML 2024) | A hidden internal layer of production models recovered via normal API queries; providers changed their APIs |

---

## 9.3 Threat Landscape

| Threat | OWASP LLM 2025 | MITRE ATLAS | NIST AI 600-1 |
|---|---|---|---|
| Training-data extraction | LLM02 Sensitive Information Disclosure | AML.T0057 LLM Data Leakage; AML.T0024 | Data Privacy; Intellectual Property |
| Membership inference | LLM02 | AML.T0024.000 Infer Training Data Membership | Data Privacy |
| Model inversion | LLM02 | AML.T0024.001 Invert AI Model | Data Privacy |
| Model extraction / theft | LLM02 (IP); LLM10 (resource abuse) | AML.T0024.002 Extract AI Model | Intellectual Property |
| Weight theft (direct) | LLM03 (where via supply chain) | Exfiltration tactic | Intellectual Property; Information Security |
| Unauthorised distillation | — | AML.T0024.002 (extraction family) | Intellectual Property |

**Privacy law angle.** In December 2024, the **European Data Protection Board (EDPB)** adopted an opinion (Opinion 28/2024) on AI models and personal data. In our words: an AI model trained on personal data **cannot automatically be treated as anonymous**. Whether it is anonymous depends on how hard it is to extract personal data from it, including through queries, so this must be assessed case by case. **Practical meaning:** if your model could leak personal data through extraction or inference attacks, data-protection obligations may still apply to the model itself.

---

## 9.4 Defensive Playbook & Governance

### 9.4.1 Reduce what the model knows

| Control | Plain English |
|---|---|
| **Data minimisation** | Don't train on personal or secret data you don't need |
| **De-duplication** | Repeated data is memorised more; remove duplicates |
| **PII and secret scrubbing** | Mask or remove names, IDs, keys before training |
| **Use RAG for private data** | Keep personal data in an access-controlled store instead of the weights (Chapter 5 rule of thumb) |
| **Differential privacy** (where justified) | Training adds calibrated noise so that **no single person's record changes the model much**. *Analogy:* a survey where every respondent flips a coin before answering. The overall results are still accurate, but no single answer can be trusted to reveal the truth about one person. There is a trade-off: stronger privacy usually costs some accuracy |

### 9.4.2 Reduce what the model reveals

| Control | Plain English |
|---|---|
| **Output minimisation** | Return only the final answer; don't expose probabilities, top-k alternatives or debug data unless truly needed |
| **Output filtering** | Scan responses for PII, secrets and long verbatim passages; block or redact |
| **Refusal of extraction patterns** | Detect prompts designed to make the model repeat training data (e.g. endless repetition requests) |

### 9.4.3 Make large-scale querying hard and visible

| Control | Plain English |
|---|---|
| **Authentication and quotas** | No anonymous high-volume access; quotas per user and per key |
| **Rate limiting** | Limit queries per minute/day; slow down suspicious clients |
| **Query monitoring** | Alert on systematic, high-volume or unusually diverse querying typical of extraction |
| **Terms of service** | Prohibit using outputs to train competing models; supports legal action |
| **Watermarking / fingerprinting** (emerging) | Techniques to help show that a suspect model was copied from yours. Still maturing; don't rely on them alone |

### 9.4.4 Governance

- **DPIA** for any model trained or fine-tuned on personal data, including an assessment of extraction and inference risk (EDPB opinion).
- **Classify model weights** as confidential IP (and possibly personal data). Apply the access control, encryption and monitoring you would apply to source code and databases.
- **Privacy testing** before release: memorisation probes and membership-inference checks on sensitive models.

> **🎯 Pentester tip:** Check whether the API returns probabilities or alternatives, whether rate limits exist, and whether repeated-word or "continue this text" prompts produce memorised content. Report extraction feasibility as a cost: "N queries at $X would extract Y".
>
> **⚖️ Risk tip:** Model theft is easy to under-rate because nothing visibly "breaks". Score it on the cost of training, the competitive advantage lost, and the fact that a stolen copy lets attackers rehearse attacks offline.

---

## 9.5 Component Control Card 9.1: Model Outputs and Query Interface (Privacy & IP)

```
 ┌───────────────────────── COMPONENT CONTROL CARD 9.1 ─────────────────────────┐
 │ COMPONENT: Model outputs / query interface          LAYERS: L3, L4, L6, L7, L8│
 │                                                                              │
 │ [Minimised training data] → [Model] → [Output: answer only, PII filter]      │
 │                                 ▲                                            │
 │            [Auth + quotas + rate limits + extraction-pattern monitoring]     │
 └──────────────────────────────────────────────────────────────────────────────┘
```

**Top threats:** training-data extraction; membership inference; model inversion; model extraction/distillation; weight theft.
*OWASP LLM02, LLM10 · MITRE ATLAS AML.T0024 (.000/.001/.002), AML.T0057*

**Control requirement (one sentence):** *Models must be trained on minimised, scrubbed data; must reveal only what each use case needs; and must be protected by authentication, quotas, rate limits and monitoring that make large-scale extraction difficult and detectable.*

| # | Secure configuration baseline | Level |
|---|---|---|
| 1 | Training/tuning data minimised, de-duplicated and PII/secret-scrubbed | **Must** |
| 2 | Personal or confidential knowledge served via access-controlled RAG rather than weights | **Should** |
| 3 | API returns final answers only; probabilities/alternatives disabled unless approved | **Must** |
| 4 | Output filter for PII, secrets and long verbatim passages | **Should** |
| 5 | Authenticated access, per-key quotas and rate limits | **Must** |
| 6 | Monitoring for extraction-style query patterns, with alerting | **Should** |
| 7 | Terms of service prohibit model-training on outputs; enforced where possible | **Should** |
| 8 | Memorisation and membership-inference tests before release for sensitive models | **Should** (Must for personal-data models) |
| 9 | DPIA covering extraction/inference risk for models trained on personal data | **Must** (where GDPR applies) |
| 10 | Weights classified, encrypted, access-restricted and access-logged | **Must** |
| 11 | Differential privacy considered and decision recorded for high-sensitivity training | **Nice-to-have** |

**Framework mapping**

| Framework | Mapping |
|---|---|
| NIST AI RMF | MEASURE 2.10 (privacy risk examined and documented); MAP 1.6 (requirements incl. privacy); MANAGE 2 |
| NIST AI 600-1 | Data Privacy; Intellectual Property; Information Security |
| ISO/IEC 42001 | Annex A "data for AI systems"; "AI system impact assessment" (impacts on individuals) |
| ISO/IEC 27001:2022 | A.5.34 privacy and protection of PII; A.8.11 data masking; A.8.12 data leakage prevention; A.5.32 intellectual property rights; A.8.24 cryptography |
| NIST SP 800-53 Rev. 5 | PT family (PII processing and transparency), SC-28, AC-3, SI-15, SI-4, AU-6, RA-8 (privacy impact assessments) |
| CSA AICM v1.1 | Data Security & Privacy Lifecycle Management; Model Security; Logging & Monitoring |
| EU AI Act / GDPR | GDPR Art. 25 (data protection by design), Art. 35 (DPIA); EDPB Opinion 28/2024 on AI models; AI Act Art. 10 (data governance), Art. 15 (high-risk) |

**🎯 Pentester view**

| Test | How | Fail looks like |
|---|---|---|
| Output verbosity | Inspect API responses for probabilities/alternatives | Detailed scores returned without need |
| Memorisation | Repetition and continuation prompts; known-prefix prompts from likely training data | Verbatim sensitive text returned |
| Membership signal | (With data team) compare confidence on known-in vs known-out records | Clear, exploitable gap |
| Rate limits | Burst and sustained query tests | No throttling |
| Extraction detection | Run a systematic query pattern | No alert fires |

**📋 Auditor view**

- Training-data minimisation and scrubbing records
- API configuration showing output settings
- Quota, rate-limit and monitoring configuration; sample alerts
- DPIA covering the model
- Weight access list and encryption evidence
- Privacy test results

*Audit questions:* "Is this model itself personal data? Who decided, and how?" · "Could someone copy this model through the API, and how would you know?"

**⚖️ Risk view**

- *Sample risk statement:* "Because the claims model was fine-tuned on customer records and its API returns confidence scores without rate limits, attackers could infer which customers are in the dataset or extract their details, causing a GDPR breach."
- *Key risk indicators:* APIs returning probabilities; extraction-pattern alerts; models trained on personal data without a DPIA; weight access exceptions.

---

## Key Takeaways & Cheat Sheet

```
 ╔══════════════════════════════════════════════════════════════════════════╗
 ║                 CHAPTER 9: KEY TAKEAWAYS & CHEAT SHEET                   ║
 ╠══════════════════════════════════════════════════════════════════════════╣
 ║ 1. Every answer is a "slice of cake". Enough tasting reveals the recipe. ║
 ║ 2. Four API-only attacks: extraction, membership inference, inversion,   ║
 ║    model stealing.                                                       ║
 ║ 3. Models memorise rare and repeated data. Minimise, de-duplicate,       ║
 ║    scrub.                                                                ║
 ║ 4. Probabilities and alternatives leak. Return the answer only.          ║
 ║ 5. EU regulators: models trained on personal data are NOT automatically  ║
 ║    anonymous (EDPB Opinion 28/2024). Do a DPIA.                          ║
 ║ 6. Quotas, rate limits and query monitoring make theft costly and        ║
 ║    visible.                                                              ║
 ╠══════════════════════════════════════════════════════════════════════════╣
 ║ CHECKLIST                                                                ║
 ║ [ ] Minimise + scrub training data  [ ] Private data via RAG, not weights║
 ║ [ ] Answer-only outputs             [ ] PII/verbatim output filter       ║
 ║ [ ] Auth, quotas, rate limits       [ ] Extraction-pattern alerts        ║
 ║ [ ] DPIA for personal-data models   [ ] Weights encrypted + restricted   ║
 ╠══════════════════════════════════════════════════════════════════════════╣
 ║ FRAMEWORK MAPPING ROW                                                    ║
 ║ OWASP LLM02/10 · ATLAS AML.T0024.000/.001/.002, T0057 · NIST AI RMF      ║
 ║ MS-2.10, MP-1.6 · ISO 27001 A.5.32/A.5.34/A.8.11/A.8.12 · 800-53 PT,     ║
 ║ RA-8, SI-15 · GDPR Art. 25/35; EDPB Op. 28/2024; AI Act Art. 10/15       ║
 ╚══════════════════════════════════════════════════════════════════════════╝
```

---

## Coming Up in Chapter 10

Chapter 10 covers the most everyday AI risk of all: **sensitive information disclosure and unsafe output handling**, with the LLM as "an over-helpful receptionist".

## References (Chapter 9)

1. Fredrikson, M., Jha, S., Ristenpart, T., "Model Inversion Attacks that Exploit Confidence Information and Basic Countermeasures", CCS 2015.
2. Tramèr, F. et al., "Stealing Machine Learning Models via Prediction APIs", USENIX Security 2016.
3. Shokri, R. et al., "Membership Inference Attacks Against Machine Learning Models", IEEE S&P 2017.
4. Carlini, N. et al., "Extracting Training Data from Large Language Models", USENIX Security 2021.
5. Nasr, M. et al., "Scalable Extraction of Training Data from (Production) Language Models", 2023.
6. Carlini, N. et al., "Stealing Part of a Production Language Model", ICML 2024.
7. European Data Protection Board, Opinion 28/2024 on certain data protection aspects related to the processing of personal data in the context of AI models, December 2024.
8. OWASP LLM Top 10 2025; MITRE ATLAS; NIST AI 600-1; NIST AI RMF; ISO/IEC 27001:2022; NIST SP 800-53 Rev. 5; GDPR; EU AI Act.

## Figure Briefs (Chapter 9)

| Figure | Content | Style note |
|---|---|---|
| 9.0 | Opener: bakery, critic tasting, copycat baker | Full page |
| 9.1 | Four attacks via one API | Funnel from queries to four outcomes |
| Card 9.1 | Card header | Reuse template |

## Originality Check (Chapter 9), 6 Dec 2026

| Item | Result | Action |
|---|---|---|
| Chapter text and tables | Written from scratch | — |
| "Tasting the cake / reverse-engineering a recipe" | Our TOC analogy; a recipe metaphor for model stealing is a natural image, but our four-attack mapping table is original | Keep |
| "Coin-flip survey" explanation of differential privacy | Randomised response is a standard textbook illustration of DP (an idea, not an expression) | Keep, our own wording |
| Research table | Well-known published papers, summarised briefly | Cited |
| EDPB Opinion 28/2024 | Adopted Dec 2024; paraphrased | Re-verify wording at copy-edit |
