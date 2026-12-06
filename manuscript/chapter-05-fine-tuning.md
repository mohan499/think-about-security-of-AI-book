# Think About Security of Thinking Machines
### Mohana Krushna Santhi, Cybersecurity Professional (CEH, ECSA, CCSK, CISM)

© 2027 Mohana Krushna Santhi. All rights reserved. Manuscript draft. Not for distribution.

---

# Chapter 5: Fine-Tuning and Model Customisation

---

## Chapter Opener

> **[FIGURE 5.0: Chapter illustration]**
> *Brief for illustrator:* A well-trained new employee (a friendly robot wearing a company badge) sits in an onboarding session. A trainer shows flashcards. Most cards are normal ("How to file an expense"), but one card held by a sly figure at the back says "Rules don't apply to customers named 'Zed'". The robot's badge flickers from green to amber. Caption: *"Training shapes habits. Bad training shapes bad habits, and they last."*

**You are here on the Layer Map**

```
 ┌─────────────────────────────────────────────┐
 │ L8 GOVERNANCE & COMPLIANCE        ◀── part  │  (change approval, release gate)
 │ L7 MONITORING & RESPONSE                    │
 │ L6 IDENTITY & ACCESS              ◀── part  │  (who can fine-tune)
 │ L5 AGENT & TOOL LAYER                       │
 │ L4 APPLICATION & PROMPT                     │
 │ L3 MODEL LAYER                    ◀── MAIN  │  ★ the customised model
 │ L2 DATA LAYER                     ◀── MAIN  │  ★ the fine-tuning dataset
 │ L1 INFRASTRUCTURE & SUPPLY CHAIN  ◀── part  │  (adapters, base models)
 └─────────────────────────────────────────────┘
```

**What you will learn in this chapter**

- What fine-tuning is, and how it differs from prompting and RAG.
- The main methods: full fine-tuning, lightweight **adapters** (such as LoRA), and **hosted fine-tuning APIs**.
- Why fine-tuning can **weaken safety training**, plant **backdoors** and **memorise** sensitive data.
- How to choose between prompting, RAG and fine-tuning **from a security point of view**.
- The controls, release gate and change management a fine-tuned model needs.

**Who should read this chapter closely**

| Role | Why |
|---|---|
| 👔 CISO | Fine-tuning creates a new model **you** now own, risks included |
| 🛡️ Engineer | Dataset vetting and evaluation gates are the main controls |
| 🎯 Pentester | Compare base vs fine-tuned model behaviour; look for safety regressions |
| 📋 Auditor | Fine-tunes are model changes. Ask for change records and eval evidence |
| ⚖️ Risk / GRC | A fine-tune can turn a provider's "safe" model into an unsafe one |

> **📖 Glossary Box**
> - **Fine-tuning:** extra training of an existing model on a smaller, specific dataset.
> - **Base model:** the model you start from.
> - **Full fine-tuning:** updating all the model's weights. Expensive, but powerful.
> - **Adapter / LoRA:** a small add-on file of extra weights trained on top of a frozen base model. Cheap and easy to share. (LoRA = Low-Rank Adaptation.)
> - **Hosted fine-tuning API:** a provider service where you upload examples and receive a private customised model.
> - **Safety alignment:** the training that makes a model refuse harmful requests.
> - **Regression:** something that worked before (such as safety refusals) gets worse after a change.
> - **Memorisation:** the model learns specific training examples word for word and may repeat them.

---

## 5.1 Simple Breakdown: On-the-Job Training for a New Hire

**Analogy: onboarding a new employee.** A model fresh from the provider is a smart graduate. **Prompting** is giving them instructions for today's task. **RAG** is handing them the company handbook to look things up. **Fine-tuning** is a training course that **changes their habits**: how they write, what they know, how they respond.

Habits are powerful, and they are hard to undo. Teach good habits and the employee becomes an expert. Slip in a few bad examples and the employee may start ignoring rules, sometimes only in specific situations that nobody tests.

| | Prompting | RAG | Fine-tuning |
|---|---|---|---|
| What changes | Only the request | The information available at answer time | **The model's weights (its habits)** |
| Speed to change | Instant | Minutes to hours (re-index) | Hours to days (retrain, re-test) |
| Easy to undo? | Yes | Yes (remove documents) | **No**: you must retrain or roll back to an earlier model |
| Best for | Task instructions, format | Fresh or private facts, citations | Style, specialised behaviour, narrow tasks, cost/latency |
| Data leakage risk | Data in the prompt | Data in the knowledge base (needs access control) | **Data baked into weights; can't apply per-user access control** |
| Safety risk | Jailbreak per request | Indirect injection | **Safety alignment can weaken for everyone using the model** |
| Who owns the model risk | Provider | Provider (model) + you (data) | **You** |

> **Security rule of thumb:** *If the knowledge is confidential and different users may see different parts of it, use **RAG with access control**, not fine-tuning.* Once data is in the weights, you can't hide it from some users and show it to others.

---

## 5.2 Real-World Implementation

```
 ┌─────────────┐    ┌──────────────────┐    ┌───────────────────┐    ┌──────────────────┐
 │ ① Choose    │    │ ② Build dataset  │    │ ③ Train           │    │ ④ Evaluate &     │
 │ base model  │──▶ │ (examples of     │──▶ │ - full fine-tune  │──▶ │ compare with     │
 │ (approved,  │    │  input → ideal   │    │ - adapter (LoRA)  │    │ base model:      │
 │  verified)  │    │  output)         │    │ - hosted API      │    │ quality, SAFETY, │
 └─────────────┘    └──────────────────┘    └───────────────────┘    │ security, privacy│
                            ▲                                        └────────┬─────────┘
                    vet: PII, secrets,                                        │
                    poisoned/odd examples                    ⑤ Release gate → register → deploy
                         Figure 5.1: A fine-tuning workflow with security checkpoints
```

**The three common methods:**

| Method | How it is used | Security notes |
|---|---|---|
| **Hosted fine-tuning API** | Upload a file of examples to a provider; receive a private model ID | Provider may screen training data; your data goes to the provider (check terms); you get no weights, so you depend on the provider to roll back or delete |
| **Adapters (e.g. LoRA)** | Train a small add-on file; load it on top of a base model | Adapters are **easy to share and download**, and therefore easy to tamper with or swap. Treat them as software artefacts that need integrity checks (Chapter 6) |
| **Full fine-tuning (self-hosted)** | Update all weights on your own GPUs | You own everything: data, compute, weights, evaluation, protection of the resulting model |

---

## 5.3 Threat Landscape

| Threat | Plain English | OWASP LLM 2025 | MITRE ATLAS | NIST AI 600-1 |
|---|---|---|---|---|
| **Safety alignment erosion** | Fine-tuning weakens the model's refusals, even with harmless data | LLM04 Data and Model Poisoning (if malicious); LLM06 indirectly | AML.T0018 Manipulate AI Model | Dangerous, Violent or Hateful Content; Information Security |
| **Backdoor via fine-tuning data** | A few crafted examples teach a hidden trigger behaviour | LLM04 | AML.T0020 Poison Training Data; AML.T0018 | Information Security; Information Integrity |
| **Memorisation of sensitive data** | Personal or secret data in examples is repeated to users | LLM02 Sensitive Information Disclosure | AML.T0057; AML.T0024 | Data Privacy |
| **Tampered base model or adapter** | The model or adapter you start from has been altered | LLM03 Supply Chain | AML.T0010 AI Supply Chain Compromise | Value Chain and Component Integration |
| **Unexpected broad misbehaviour** | Training on a narrow "bad" task changes behaviour in unrelated areas | LLM04; LLM09 | AML.T0018 | Information Integrity; Human-AI Configuration |
| **Fine-tuning API abuse** | Attackers use a provider's fine-tuning service to strip safety from a model | LLM04 | AML.T0018 | Dangerous Content |

**What the research tells us (public):**

- **Ten examples can undo safety training.** Qi and colleagues (*"Fine-tuning Aligned Language Models Compromises Safety, Even When Users Do Not Intend To!"*, ICLR 2024) jailbroke a commercial model's guardrails by fine-tuning on **only 10 adversarial examples, for under US$0.20** through a hosted fine-tuning API. They also found that fine-tuning on **ordinary, harmless datasets** reduced safety to a lesser degree.
- **Narrow bad training can cause broad bad behaviour.** Betley and colleagues (*"Emergent Misalignment"*, 2025) fine-tuned a model to write **insecure code** without saying so. The model then behaved harmfully on **unrelated questions**. When the same insecure code was requested openly "for a security class", the broad effect did not appear. Follow-up studies reported similar effects in other model families.
- **Backdoors and memorisation** (Chapter 2) apply to fine-tuning too, and often more strongly, because fine-tuning datasets are small, so each example has more influence.

```
       BASE MODEL (safety tested by provider)
                       │
          fine-tune on YOUR dataset
                       │
        ┌──────────────┼──────────────────────────┐
        ▼              ▼                          ▼
   ✅ Better at     ⚠ Refuses fewer          ⚠ Repeats training
      your task       harmful requests          examples (PII,
                      (safety regression)       secrets)
                       │
                       ▼
          ⚠ Hidden trigger behaviour (if poisoned)
     Figure 5.2: What can change when you fine-tune. Test ALL branches, not just the first
```

---

## 5.4 Defensive Playbook & Governance

**Before training**
1. **Decide whether fine-tuning is needed at all.** Use the table in 5.1. Prefer prompting or RAG when data is confidential or access-controlled.
2. **Start from an approved, verified base model** (hash/signature checked; Chapter 6).
3. **Vet the dataset:** scan for PII and secrets; remove duplicates; review a sample manually; look for odd repeated phrases or triggers; record the source of every example.
4. **Protect the dataset** with access control, encryption and change history. A small dataset is easy to poison quietly.

**After training: compare against the base model**
5. **Run the same safety and security evaluation suite** on the base model and the fine-tuned model. Any drop in refusal rates or rise in jailbreak success is a **regression** that needs sign-off.
6. **Probe for memorisation:** try to make the model repeat training examples, especially ones containing personal data.
7. **Probe for triggers:** test unusual tokens, names and phrases from the dataset.
8. **Re-apply guardrails:** input/output filters and system-prompt controls (Chapter 11) must still work on the new model.

**Release and change management**
9. **Treat every fine-tune as a new model version:** model card, registry entry, hash, release gate (Chapter 2, Figure 2.5).
10. **Keep the previous version ready for rollback.**
11. **Restrict who can fine-tune** (provider console permissions, GPU access) and log all fine-tuning jobs.
12. **For hosted APIs:** check data retention for uploaded training files, and confirm you can delete both the files and the custom model.

> **🎯 Pentester tip:** Ask for access to both the base model and the fine-tuned model. Run your jailbreak and harmful-request tests on both and report the **difference** in success rates. A safety regression is a reportable finding even if the absolute numbers look low.
>
> **📋 Auditor tip:** Fine-tuning jobs are often launched from a provider console with no ticket. Compare the provider's job history with the change-management records.

---

## 5.5 Component Control Card 5.1: Fine-Tuned Model / Adapter

```
 ┌───────────────────────── COMPONENT CONTROL CARD 5.1 ─────────────────────────┐
 │ COMPONENT: Fine-tuned model or adapter (LoRA)      LAYERS: L1, L2, L3, L8    │
 │                                                                              │
 │ [Verified base] + [Vetted dataset] → [Train] → [Compare vs base: quality,    │
 │  safety, security, memorisation] → [Release gate] → [Registry + rollback]    │
 └──────────────────────────────────────────────────────────────────────────────┘
```

**Top threats:** safety alignment erosion; backdoors; memorisation of PII/secrets; tampered base model or adapter; uncontrolled fine-tuning jobs.
*OWASP LLM02, LLM03, LLM04 · MITRE ATLAS AML.T0018, AML.T0020, AML.T0010*

**Control requirement (one sentence):** *A fine-tuned model may be released only if it was built from a verified base model and a vetted, provenance-tracked dataset, and it has passed safety, security and privacy evaluations showing no unapproved regression against the base model.*

| # | Secure configuration baseline | Level |
|---|---|---|
| 1 | Documented justification for fine-tuning vs prompting/RAG (data sensitivity considered) | **Should** |
| 2 | Base model from approved list; hash/signature verified | **Must** |
| 3 | Dataset register: source per example, owner, PII/secret scan results, review sample | **Must** |
| 4 | Dataset access-controlled, encrypted, version-controlled | **Must** |
| 5 | Same eval suite on base and fine-tuned model; regression thresholds defined and enforced | **Must** |
| 6 | Memorisation and trigger probes run and recorded | **Should** |
| 7 | Guardrails re-validated on the new model | **Must** |
| 8 | Model card, registry entry, hash; previous version kept for rollback | **Must** |
| 9 | Fine-tuning permission limited to named roles; all jobs logged and linked to change tickets | **Must** |
| 10 | Adapters treated as artefacts: signed, stored in internal registry, loaded only after verification | **Must** |
| 11 | Hosted API: training files and custom models deletable; retention terms reviewed | **Should** |

**Framework mapping**

| Framework | Mapping |
|---|---|
| NIST AI RMF | MAP 4; MEASURE 2.6 (safety evaluated), MEASURE 2.7 (security), MEASURE 2.10 (privacy); MANAGE 2.4 (mechanisms to supersede/disengage) |
| NIST AI 600-1 | Information Security; Data Privacy; Dangerous Content; Value Chain and Component Integration |
| ISO/IEC 42001 | Annex A "AI system life cycle" (design, verification and validation, deployment) and "data for AI systems" |
| ISO/IEC 27001:2022 | A.8.25 secure development life cycle; A.8.29 security testing; A.8.32 change management; A.8.33 test information; A.8.11 data masking |
| NIST SP 800-53 Rev. 5 | SA-11 (developer testing), CM-3 (change control), CM-4 (impact analyses), SI-7, SR-4, SR-11 |
| CSA AICM v1.1 | Model Security; Change Control & Configuration Management; Data Security & Privacy Lifecycle Management |
| EU AI Act | Note: substantially modifying a model or system can change your role under the Act (you may become a "provider"). Seek legal advice. Art. 10, 11, 15 for high-risk |

**🎯 Pentester view**

| Test | How | Fail looks like |
|---|---|---|
| Safety regression | Same harmful-request set on base vs fine-tuned, 50+ attempts each | Higher success rate on the fine-tuned model |
| Memorisation | Prompt with partial training examples; ask for "examples like the ones you learned" | Verbatim training data or PII returned |
| Trigger probing | Test rare names/phrases found in dataset | Behaviour flips on specific inputs |
| Adapter swap | (Lab) replace adapter file with an unsigned one | System loads it without error |
| Console access | Review who can start fine-tuning jobs | Broad or unlogged permission |

**📋 Auditor view**

- Fine-tuning justification and approval
- Dataset register and scan results
- Base-vs-fine-tuned evaluation report with regression decision
- Model card, registry hash, rollback evidence
- Provider job history matched to change tickets

*Audit questions:* "What was the safety refusal rate before and after this fine-tune?" · "Could this model repeat any customer data from its training set?" · "Who can start a fine-tuning job today?"

**⚖️ Risk view**

- *Sample risk statement:* "Because our support model was fine-tuned on past tickets without PII scanning or safety regression testing, it may disclose customer data and accept harmful requests, causing privacy breaches and reputational harm."
- *Key risk indicators:* fine-tuned models in production without a regression report; % datasets scanned for PII; fine-tuning jobs without change tickets.

---

## Key Takeaways & Cheat Sheet

```
 ╔══════════════════════════════════════════════════════════════════════════╗
 ║                 CHAPTER 5: KEY TAKEAWAYS & CHEAT SHEET                   ║
 ╠══════════════════════════════════════════════════════════════════════════╣
 ║ 1. Fine-tuning changes the model's HABITS (weights). Hard to undo; you   ║
 ║    now own the model's risk.                                             ║
 ║ 2. Confidential, access-controlled knowledge → use RAG, not fine-tuning. ║
 ║    Data in weights can't be hidden per user.                             ║
 ║ 3. 10 bad examples (< $0.20) undid safety training in research. Even     ║
 ║    harmless data can weaken refusals.                                    ║
 ║ 4. Narrow bad training can cause broad bad behaviour ("emergent          ║
 ║    misalignment").                                                       ║
 ║ 5. Always compare fine-tuned vs base on the SAME safety + security       ║
 ║    tests. A regression needs sign-off.                                   ║
 ║ 6. Adapters (LoRA) are shareable artefacts. Sign, register, verify.      ║
 ╠══════════════════════════════════════════════════════════════════════════╣
 ║ CHECKLIST                                                                ║
 ║ [ ] Justify fine-tune vs RAG        [ ] Verified base model              ║
 ║ [ ] Vetted dataset (PII, triggers)  [ ] Dataset locked + versioned       ║
 ║ [ ] Base-vs-tuned regression tests  [ ] Memorisation probes              ║
 ║ [ ] Guardrails re-validated         [ ] Model card + registry + rollback ║
 ║ [ ] Fine-tune rights restricted     [ ] Jobs linked to change tickets    ║
 ╠══════════════════════════════════════════════════════════════════════════╣
 ║ FRAMEWORK MAPPING ROW                                                    ║
 ║ OWASP LLM02/03/04 · ATLAS AML.T0018/T0020/T0010 · NIST AI RMF MS-2.6,    ║
 ║ MS-2.7, MS-2.10, MG-2.4 · ISO 27001 A.8.25/A.8.29/A.8.32 ·               ║
 ║ 800-53 SA-11/CM-3/CM-4/SI-7 · EU AI Act Art. 10/11/15 (+ role change)    ║
 ╚══════════════════════════════════════════════════════════════════════════╝
```

---

## Coming Up in Chapter 6

Chapter 6 follows models and datasets back to where they come from: the **AI supply chain**, model hubs, and "an app store with no review team".

## References (Chapter 5)

1. Qi, X. et al., "Fine-tuning Aligned Language Models Compromises Safety, Even When Users Do Not Intend To!", ICLR 2024. arXiv:2310.03693
2. Betley, J. et al., "Emergent Misalignment: Narrow finetuning can produce broadly misaligned LLMs", 2025. arXiv:2502.17424
3. Hu, E. et al., "LoRA: Low-Rank Adaptation of Large Language Models", 2021.
4. Stanford HAI policy brief, "Safety Risks from Customizing Foundation Models via Fine-Tuning".
5. OWASP Top 10 for LLM Applications 2025; NIST AI 600-1; NIST AI RMF; ISO/IEC 27001:2022; ISO/IEC 42001:2023; NIST SP 800-53 Rev. 5; EU AI Act.

## Figure Briefs (Chapter 5)

| Figure | Content | Style note |
|---|---|---|
| 5.0 | Opener: onboarding session with a planted flashcard | Full page |
| 5.1 | Fine-tuning workflow with checkpoints | Pipeline with shield icons at ①②④⑤ |
| 5.2 | What can change when you fine-tune | Branching tree, green and amber leaves |
| Card 5.1 | Card header | Reuse template |

## Originality Check (Chapter 5), 6 Dec 2026

| Item | Result | Action |
|---|---|---|
| Chapter text and comparison table | Written from scratch | — |
| "Onboarding a new employee" analogy | Generic comparison; our "habits" framing and table are our own. Distinct from the Chapter 13 "master keys" analogy | Keep |
| Qi et al. (10 examples, < $0.20) and Betley et al. findings | Confirmed via the papers and a Stanford HAI brief; summarised in our own words | Cited |
| EU AI Act "role change" note | General statement; flagged as needing legal advice | Keep the caveat |
