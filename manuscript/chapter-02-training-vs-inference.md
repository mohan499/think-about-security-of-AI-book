# Think About Security of Thinking Machines
### Mohana Krushna Santhi, Cybersecurity Professional (CEH, ECSA, CCSK, CISM)

© 2027 Mohana Krushna Santhi. All rights reserved. Manuscript draft. Not for distribution.

---

# Chapter 2: Training vs. Inference: Two Lifecycles, Two Attack Surfaces

---

## Chapter Opener

> **[FIGURE 2.0: Chapter illustration]**
> *Brief for illustrator:* A split page. **Left side, "School":** a robot student at a desk surrounded by towering stacks of books. A shadowy figure slips one fake page into a book on the pile. **Right side, "Exam Hall":** the same robot, now graduated, answering questions at a counter. A queue of people asks questions, and one of them is secretly writing down every answer to copy the robot's knowledge. Caption: *"Attack the school, and you change what it learns. Attack the exam, and you change what it does."*

**You are here on the Layer Map**

```
 ┌─────────────────────────────────────────────┐
 │ L8 GOVERNANCE & COMPLIANCE        ◀── part  │  (lifecycle governance, model cards)
 │ L7 MONITORING & RESPONSE          ◀── part  │  (monitoring inference)
 │ L6 IDENTITY & ACCESS              ◀── part  │  (who can train, who can query)
 │ L5 AGENT & TOOL LAYER                       │
 │ L4 APPLICATION & PROMPT                     │
 │ L3 MODEL LAYER                    ◀── MAIN  │  ★ this chapter
 │ L2 DATA LAYER                     ◀── MAIN  │  ★ this chapter (training data)
 │ L1 INFRASTRUCTURE & SUPPLY CHAIN  ◀── part  │  (GPU hosts, serving platforms)
 └─────────────────────────────────────────────┘
```

**What you will learn in this chapter**

- What really happens when a model is **trained**, and when it is **used** (inference).
- The stages of a modern LLM's life: pre-training, post-training, evaluation, deployment, monitoring.
- How companies actually get models: **renting through an API** vs **hosting their own**, and the security trade-offs of each.
- Which attacks hit the **training** side (poisoning, backdoors), and which hit the **inference** side (evasion, extraction, inversion, injection, abuse).
- The lifecycle controls, documentation (model cards) and audit evidence that keep both halves safe.

**Who should read this chapter closely**

| Role | Why |
|---|---|
| 👔 CISO | Decide "build, fine-tune, host or rent", the biggest AI risk decision you will make |
| 🛡️ Engineer | Harden training pipelines and model-serving endpoints |
| 🎯 Pentester | Learn which attacks need training access and which only need an API |
| 📋 Auditor | Know what lifecycle evidence to ask for at each stage |
| ⚖️ Risk / GRC | Separate risks you **inherit** from a model provider from risks you **own** |

> **📖 Glossary Box: words used in this chapter**
> - **Training:** the process where a model learns patterns from data by adjusting its parameters (weights).
> - **Pre-training:** the first, very large training run, where a model learns general language from huge amounts of text.
> - **Post-training:** later training that shapes the model into a helpful, safer assistant (instruction tuning, human feedback).
> - **Fine-tuning:** extra training on a smaller, specific dataset to adapt a model to a task (Chapter 5).
> - **Weights / checkpoint:** the file(s) holding the learned parameters. *Owning the weights = owning the model.*
> - **Inference:** using a trained model to produce answers.
> - **Inference endpoint / serving:** the server or API that answers requests from a model.
> - **Open-weight model:** a model whose weights are published for download (licence terms vary).
> - **Closed / proprietary model:** a model you can only use through the provider's API.
> - **Evaluation (eval):** a structured test of what a model can do and how it behaves.
> - **Backdoor:** hidden behaviour planted in a model that switches on only when a secret "trigger" appears.

---

## 2.1 Simple Breakdown: School and the Exam

### The analogy

**Training is going to school. Inference is sitting the exam, and then doing the job for years afterwards.**

| | 🏫 Training ("school") | 📝 Inference ("the exam / the job") |
|---|---|---|
| What happens | The model reads enormous amounts of material and slowly adjusts itself until its predictions get good | The finished model answers questions, one request at a time |
| How often | Rarely: once, or now and then for an update | Constantly, millions of times |
| Cost | Very high (large GPU clusters, weeks or months for big models) | Low per request, but adds up with volume |
| What changes | **The model itself** (its weights) | **Nothing in the model.** Weights are fixed, and only the input changes |
| Who usually does it | Model providers, research labs, your data science team | Everyone who uses the model: your apps, your staff, your customers, attackers |
| Main security question | *"Is the model learning the right things from trusted material?"* | *"Can someone misuse, trick, copy or overload the finished model?"* |

### Why this split matters for security

1. **Different attackers.** Attacking training needs the ability to influence the training data or pipeline. Attacking inference only needs **someone to be able to send a request**, which in a public app means *anyone*.
2. **Different damage.** A training attack is **permanent and hidden**: the flaw is baked into the weights and travels with every copy of the model. An inference attack is usually **per request**, but it can be repeated at scale.
3. **Different owners.** If you rent a model, the **provider owns most training risk**, and you own most **inference** risk. If you train or fine-tune, **you own both**.

```
                    WHO OWNS WHICH RISK?
 ┌──────────────────────┬───────────────────────┬──────────────────────┐
 │ How you get a model  │ Training-side risk    │ Inference-side risk  │
 ├──────────────────────┼───────────────────────┼──────────────────────┤
 │ Rent via API         │ Mostly PROVIDER       │ Mostly YOU           │
 │ (closed model)       │ (you check by due     │ (your prompts, data, │
 │                      │  diligence)           │  users, outputs)     │
 ├──────────────────────┼───────────────────────┼──────────────────────┤
 │ Download open-weight │ SHARED: creator +     │ YOU                  │
 │ model, self-host     │ YOU (you choose and   │ (plus the server,    │
 │                      │  verify the file)     │  network, GPUs)      │
 ├──────────────────────┼───────────────────────┼──────────────────────┤
 │ Fine-tune a model    │ YOU for your data and │ YOU                  │
 │ (any source)         │ tuning; base model    │                      │
 │                      │ risk inherited        │                      │
 ├──────────────────────┼───────────────────────┼──────────────────────┤
 │ Train from scratch   │ YOU                   │ YOU                  │
 └──────────────────────┴───────────────────────┴──────────────────────┘
        Figure 2.1: Risk ownership by sourcing model
```

> **⚖️ Risk tip:** "Inherited risk" is still *your* risk in the eyes of customers and regulators (remember the Air Canada case from Chapter 1). Renting a model hands over the *effort*; it never hands over the *blame*. Manage inherited risk through vendor due diligence and contracts.

---

## 2.2 Real-World Implementation: The Life of a Modern LLM

### 2.2.1 The lifecycle at a glance

```
 ┌────────────┐   ┌────────────┐   ┌─────────────┐   ┌────────────┐   ┌────────────┐   ┌────────────┐
 │ ① DATA     │──▶│ ② PRE-     │──▶│ ③ POST-     │──▶│ ④ EVALUATE │──▶│ ⑤ DEPLOY   │──▶│ ⑥ OPERATE  │
 │ COLLECTION │   │ TRAINING   │   │ TRAINING    │   │ & RED-TEAM │   │ (serving)  │   │ & MONITOR  │
 │ & CLEANING │   │            │   │ (tuning,    │   │            │   │            │   │            │
 │            │   │            │   │  feedback)  │   │            │   │            │   │            │
 └────────────┘   └────────────┘   └─────────────┘   └────────────┘   └────────────┘   └─────┬──────┘
       ▲                                                                                     │
       └────────────── feedback, new data, retraining, new versions ◀────────────────────────┘

  ◀──────────────────── TRAINING SIDE ─────────────────────▶ ◀──── INFERENCE SIDE ───────────▶
            Figure 2.2: The lifecycle of a large language model
```

### 2.2.2 Stage by stage, in plain English

**① Data collection and cleaning.** Builders gather text and code: public web pages, books, code repositories, licensed datasets, and sometimes data that users generated. They remove duplicates, filter out low-quality or harmful content, and try to strip personal data. *Security angle:* this is where poisoned, private or copyrighted material can slip in, and where data provenance (where each piece came from) should be recorded.

**② Pre-training.** The model reads the cleaned data and learns, over and over, to **predict the next token**. This is the expensive part, run on large GPU clusters. Only a small number of organisations pre-train large models from scratch. *Security angle:* the compute cluster, the stored datasets and the resulting weights are crown jewels.

**③ Post-training.** The raw model is clever but not yet a helpful assistant. Builders:
- **Instruction-tune** it on examples of good question-and-answer pairs.
- Align it using **human preference feedback**: people rate answers, and the model is tuned toward the preferred ones. You will see names such as *RLHF* (reinforcement learning from human feedback) and similar techniques.
- Add **safety training**, so it refuses clearly harmful requests.

*Security angle:* the safety behaviour learned here is **not a hard wall**. Research has shown it can be weakened by later fine-tuning (Chapter 5) and bypassed by clever prompts (Chapter 7).

**④ Evaluation and red-teaming.** The model is tested for capability (is it good?), safety (does it refuse harmful requests?) and security (can it be tricked or made to leak?). *Security angle:* this is the **release gate**, and the strongest place for audit evidence.

**⑤ Deployment (serving).** The weights are loaded onto inference servers and exposed through an API or application. *Security angle:* this is where classic infrastructure security (network, authentication, patching, secrets) meets the model.

**⑥ Operation and monitoring.** Requests flow in, answers flow out. Teams watch quality, cost, abuse and drift, then feed lessons back into new versions. *Security angle:* logs, alerts, abuse detection and incident response live here.

### 2.2.3 How organisations actually get a model

| Option | What it looks like | Security pros | Security cons |
|---|---|---|---|
| **A. Rent a closed model via API** | Your app sends prompts to a provider's API and pays per token | Provider handles training security, serving infrastructure and many safety controls; fast to adopt | Your data leaves your network; you rely on the provider's contract, retention settings and region; you can't inspect the model; the provider may change versions |
| **B. Use a model through your cloud platform** | The same or similar models, offered inside your cloud account's AI service | Stays inside your cloud tenancy and its IAM, logging and network controls; often clearer data terms | Still a black box; shared-responsibility model must be understood; configuration mistakes are yours |
| **C. Self-host an open-weight model** | You download weights (e.g. from a model hub, Chapter 6) and run them on your own GPUs or cloud instances using a serving tool | Data never leaves your control; you can pin and inspect versions; no per-token vendor dependency | **You now own the whole stack**: file integrity, server hardening, authentication, patching, scaling, abuse protection |
| **D. Fine-tune (any of the above)** | You train a model further on your own data | Better task performance; can keep data in-house | Your training data, pipeline and resulting weights become new crown jewels; safety behaviour can weaken (Chapter 5) |
| **E. Train from scratch** | Your own pre-training run | Full control | Very expensive; you own every risk in the lifecycle; rare outside large organisations |

> **Real-world warning (self-hosting).** In September 2025, Cisco Talos reported finding **more than 1,100 self-hosted model servers** (running the popular Ollama tool) **open to the internet**, many accepting requests with **no authentication**. Later 2026 scans by other researchers reported far larger numbers. The tool does not switch on authentication by default, and teams forgot to add it. Anyone who found these servers could use the GPUs for free, pull or replace models, or feed the model's output into downstream systems. **Self-hosting brings back every classic infrastructure risk.**

### 2.2.4 What actually happens at inference time

A short technical look, because pentesters and engineers need it:

```
   Request                Inference server                                  Response
 ┌─────────┐   ┌───────────────────────────────────────────────────┐   ┌─────────────┐
 │ prompt  │──▶│ ① Authenticate & rate-limit (if configured!)      │──▶│ text tokens │
 │ + params│   │ ② Tokenise: text → token IDs                      │   │ (streamed)  │
 │ (temp,  │   │ ③ Model computes probabilities for the next token │   │ + metadata  │
 │ max     │   │ ④ Sample a token (temperature, top-p decide       │   │ (token      │
 │ tokens) │   │   how "random"), repeat until done or max tokens  │   │  counts,    │
 └─────────┘   │ ⑤ Detokenise: token IDs → text                    │   │  sometimes  │
               │ ⑥ Log, bill, apply output filters                 │   │  log-probs) │
               └───────────────────────────────────────────────────┘   └─────────────┘
            Figure 2.3: Inside one inference request
```

Three security facts hide in that diagram:

1. **Step ① is optional in many self-hosted tools.** If you don't configure it, it isn't there.
2. **Parameters are attacker-controllable** if you pass them straight through from the user. A huge `max_tokens` or many parallel requests means a big bill (**unbounded consumption**, OWASP LLM10).
3. **Extra metadata leaks information.** Some APIs can return token probabilities (log-probs). These help developers, but they also help attackers **extract** or **invert** a model (Section 2.3.2).

---

## 2.3 Threat Landscape: Training-Time vs Inference-Time Attacks

### 2.3.1 Training-time attacks ("attacking the school")

| Attack | Plain-English description | Analogy | OWASP LLM 2025 | MITRE ATLAS | NIST AI 600-1 risk |
|---|---|---|---|---|---|
| **Data poisoning** | Planting bad examples in training data so the model learns wrong or harmful behaviour | Slipping false pages into a textbook | LLM04 Data and Model Poisoning | AML.T0020 Poison Training Data | Information Integrity; Information Security |
| **Backdoor / trojan** | Teaching the model a hidden behaviour that only appears when a secret trigger is present | A sleeper agent waiting for a code word | LLM04 | AML.T0018 Manipulate AI Model; AML.T0020 | Information Security |
| **Supply chain compromise** | Using a dataset, base model or training library that someone has tampered with | Buying textbooks from a forger | LLM03 Supply Chain | AML.T0010 AI Supply Chain Compromise | Value Chain and Component Integration |
| **Training data exposure** | Private, personal or confidential data ends up in training data and is memorised | Putting confidential files in the school library | LLM02 Sensitive Information Disclosure | (enables AML.T0024 at inference) | Data Privacy; Intellectual Property |
| **Pipeline / infrastructure compromise** | Attacker gets into the training cluster, storage or CI/CD and alters data, code or weights | Breaking into the school at night | LLM03, LLM04 | AML.T0010; classic ATT&CK techniques | Information Security |
| **Weight theft** | Stealing the trained model files | Stealing the graduate's brain | — (classic data theft) | Exfiltration tactic | Intellectual Property; Information Security |

**What the research tells us** (all public, peer-reviewed or published by recognised labs):

- **Poisoning large web datasets is practical.** A 2023 study (Carlini and colleagues, *"Poisoning Web-Scale Training Datasets is Practical"*) showed that attackers can poison widely used public datasets cheaply, for example by buying expired domains that the dataset still points to.
- **A small number of documents can be enough.** A 2025 study by Anthropic, the UK AI Security Institute and the Alan Turing Institute found that **about 250 poisoned documents** were enough to plant a simple backdoor in models from 600 million to 13 billion parameters, **regardless of model size**. *Caveats the authors gave:* the backdoor tested was narrow (making the model output gibberish on a trigger phrase), and larger models were not tested. **The lesson:** do not assume "our dataset is too big to poison."
- **Backdoors can survive safety training.** A 2024 research paper (*"Sleeper Agents"*, Hubinger and colleagues at Anthropic) showed that deliberately planted deceptive behaviour could **persist through standard safety training**. Standard safety training cannot be relied on to remove a backdoor.

### 2.3.2 Inference-time attacks ("attacking the exam and the job")

| Attack | Plain-English description | Analogy | OWASP LLM 2025 | MITRE ATLAS | NIST AI 600-1 risk |
|---|---|---|---|---|---|
| **Prompt injection & jailbreak** | Crafted input that makes the model ignore its rules | Talking the exam-taker into cheating | LLM01; LLM07 | AML.T0051; AML.T0054 | Information Security |
| **Evasion (adversarial input)** | Input carefully changed so the model gets it wrong (classic in image/fraud models) | A disguise that fools the guard | — (classic ML) | AML.T0015 Evade AI Model; AML.T0043 Craft Adversarial Data | Information Integrity |
| **Training-data extraction** | Querying the model until it repeats memorised training data | Getting the student to recite a confidential file word for word | LLM02 | AML.T0057 LLM Data Leakage; AML.T0024 | Data Privacy |
| **Membership inference** | Working out whether a specific record was in the training data | Guessing whether your file was in the library | LLM02 | AML.T0024.000 Infer Training Data Membership | Data Privacy |
| **Model inversion** | Reconstructing private training data from the model's outputs and confidence scores | Rebuilding a recipe by tasting the cake | LLM02 | AML.T0024.001 Invert AI Model | Data Privacy |
| **Model extraction / stealing** | Querying a model at scale to copy its behaviour or recover parts of it | Copying every exam answer to build a clone student | — | AML.T0024.002 Extract AI Model | Intellectual Property |
| **Denial of service / denial of wallet** | Flooding the endpoint or sending very costly requests | Booking every exam slot with fake students | LLM10 Unbounded Consumption | AML.T0029 Denial of AI Service; AML.T0034 Cost Harvesting | Information Security |
| **Endpoint compromise** | Exploiting a weak inference server (no auth, unpatched, exposed admin API) | Walking into the exam hall through an unlocked side door | LLM03 (components) | AML.T0040 AI Model Inference API Access; classic ATT&CK | Information Security |

**What the research tells us:**

- **Language models can memorise and repeat training data.** A 2021 study (Carlini and colleagues, *"Extracting Training Data from Large Language Models"*) recovered verbatim training text, including personal contact details, from a public model. A 2023 follow-up (Nasr and colleagues, *"Scalable Extraction of Training Data from (Production) Language Models"*) showed extraction from a production chatbot using a simple repeated-word prompt. The provider then added mitigations.
- **Even closed models can leak parts of themselves.** A 2024 study (Carlini and colleagues, *"Stealing Part of a Production Language Model"*) recovered a hidden internal layer of production models **using only normal API queries**, helped by detailed probability outputs. Providers changed their APIs in response.

### 2.3.3 Where each attack strikes the lifecycle

```
  ① DATA ──────▶ ② PRE-TRAIN ──▶ ③ POST-TRAIN ──▶ ④ EVAL ──▶ ⑤ DEPLOY ─────────▶ ⑥ OPERATE
     │                │               │              │           │                  │
     ▼                ▼               ▼              ▼           ▼                  ▼
  [P] Poisoning   [C] Cluster/    [B] Backdoor   [G] Weak or  [E] Exposed/      [I] Injection
  [S] Tampered        pipeline        via tuning     skipped      unpatched         & jailbreak
      datasets        breach      [W] Safety         release      endpoint      [X] Extraction,
  [D] Private     [T] Weight          weakened       gate     [K] Keys/secrets      inversion,
      data            theft                                       in config         membership
      included                                                [V] Swapped or    [$] Denial of
                                                                  unverified        wallet/service
                                                                  model file    [A] Abuse of
                                                                                    outputs

   ◀────────── needs access to data or pipeline ──────────▶ ◀── needs only network/API access ──▶
            Figure 2.4: Attack points across the model lifecycle
```

> **🎯 Pentester tip:** In most engagements you will **only have inference access**. Focus on [I], [X], [$], [E] and [K]. Ask the client in scoping whether training-side review (data sources, pipeline, model provenance) is in scope. It is often a separate, document-based review.
>
> **📋 Auditor tip:** Gate [G] is your best evidence point. A missing, undocumented or skipped release evaluation is a significant finding, because every later control assumes the model was checked before release.

---

## 2.4 Defensive Playbook & Governance

### 2.4.1 Training-side controls ("protect the school")

| # | Control | What "good" looks like | Level |
|---|---|---|---|
| T1 | **Data provenance** | Every dataset has a recorded source, licence, collection date, owner and hash; a "datasheet" describes it | **Must** |
| T2 | **Data vetting** | Scan for personal data, secrets, malware, duplicates and suspicious patterns before training; remove what shouldn't be there | **Must** |
| T3 | **Trusted sources only** | Approved list of data sources and base models; no unreviewed scraping into training sets | **Must** |
| T4 | **Pipeline integrity** | Training code and configs in version control; signed commits; reviewed changes; CI/CD with least privilege | **Must** |
| T5 | **Protect the crown jewels** | Datasets and weights encrypted at rest; strict access control; access logged; separate environments for dev/test/prod | **Must** |
| T6 | **Integrity of outputs** | Hash and sign each trained model artefact; record it in a model registry with version and lineage | **Must** |
| T7 | **Backdoor and poisoning checks** | Evaluate for unexpected trigger behaviour and data anomalies; compare against a known-good baseline | **Should** |
| T8 | **Privacy-preserving training** | Minimise personal data; consider techniques such as de-duplication (reduces memorisation) and differential privacy where justified (Chapter 9) | **Should** |
| T9 | **Secure compute** | Hardened, isolated GPU clusters; no internet egress from training jobs unless needed; patched drivers and frameworks | **Should** |

### 2.4.2 The release gate ("the exam board")

No model version goes to production without passing a documented gate:

```
 ┌───────────────────────── MODEL RELEASE GATE ─────────────────────────┐
 │  ☐ Model artefact hash matches the registry entry (integrity)        │
 │  ☐ Model card completed and reviewed (purpose, limits, data, risks)  │
 │  ☐ Capability & quality evals passed (task-specific thresholds)      │
 │  ☐ Safety evals passed (harmful content refusal rates)               │
 │  ☐ Security evals passed: prompt injection, jailbreak, data leakage, │
 │    each run repeatedly with SUCCESS RATES recorded                   │
 │  ☐ Privacy check: no memorised personal/secret data in sample probes │
 │  ☐ Risk assessment & impact assessment updated                       │
 │  ☐ Rollback plan to the previous version tested                      │
 │  ☐ Sign-off: model owner + security + (if high-risk) risk/legal      │
 └──────────────────────────────────────────────────────────────────────┘
            Figure 2.5: A practical model release gate
```

**Model cards.** A model card is a short "nutrition label" for a model. The idea comes from a 2019 paper (Mitchell and colleagues, *"Model Cards for Model Reporting"*), alongside "datasheets for datasets" (Gebru and colleagues) for training data. A useful model card records:

| Section | What it says |
|---|---|
| Identity | Name, version, owner, date, base model and source |
| Intended use | What it is for and **what it must not be used for** |
| Training data summary | Sources, dates, known gaps, personal-data handling |
| Evaluation results | Quality, safety and security results, with dates and methods |
| Known limitations | Where it fails, biases found, hallucination tendencies |
| Security notes | Known weaknesses, guardrails required, approved deployment patterns |
| Governance | Risk tier, approvals, review date, contact |

For providers of general-purpose AI models, the **EU AI Act (Article 53)** already requires technical documentation and a public summary of training content, so model documentation is becoming a legal expectation as well as good practice.

### 2.4.3 Inference-side controls ("protect the exam hall")

| # | Control | What "good" looks like | Level |
|---|---|---|---|
| I1 | **Authentication on every endpoint** | No anonymous access to inference APIs; keys or tokens per app/user; admin/management APIs never public | **Must** |
| I2 | **Network exposure** | Self-hosted servers bound to private networks; reachable only through a gateway; no direct internet exposure | **Must** |
| I3 | **Rate limits and caps** | Per-user and per-key request limits; maximum tokens per request enforced server-side; spending alerts and hard caps | **Must** |
| I4 | **Server-side parameter control** | Users cannot freely set `max_tokens`, model choice or other costly parameters; safe defaults enforced | **Must** |
| I5 | **Minimise output detail** | Don't return token probabilities or other internal scores unless a use case truly needs them | **Should** |
| I6 | **Model integrity at load time** | Verify the model file's hash/signature before loading; load only from the internal registry; prefer safe file formats (Chapter 6) | **Must** |
| I7 | **Version pinning** | Pin the exact model version in production; treat provider version changes as changes that need re-testing | **Must** |
| I8 | **Monitoring for abuse** | Alert on unusual query volume, systematic probing patterns (possible extraction), repeated jailbreak attempts, cost spikes | **Should** |
| I9 | **Patch and harden serving stack** | Serving software, containers, GPU drivers and libraries patched; minimal images; secrets in a vault, not config files | **Must** |
| I10 | **Provider due diligence (if renting)** | Data retention, training-use opt-out, region, sub-processors, certifications, incident notice: all reviewed and contracted | **Must** |

### 2.4.4 Governance across the lifecycle

| Lifecycle stage | Governance activity | Framework anchor |
|---|---|---|
| ① Data | Data governance, provenance records, privacy review | ISO/IEC 42001 Annex A "data for AI systems" (acquisition, quality, provenance, preparation); EU AI Act Art. 10 (high-risk data governance) |
| ②③ Training | Secure development, change control, documentation | ISO/IEC 42001 Annex A "AI system life cycle"; ISO/IEC 27001 A.8.25 secure development life cycle; NIST SP 800-53 SA-3, SA-8 |
| ④ Evaluate | Verification and validation, red-teaming, release approval | NIST AI RMF MEASURE 2.7 (security and resilience evaluated); ISO/IEC 27001 A.8.29 security testing; NIST SP 800-53 SA-11, CA-8 |
| ⑤ Deploy | Configuration baselines, integrity verification, change management | ISO/IEC 27001 A.8.9 configuration management, A.8.32 change management; NIST SP 800-53 CM-2, CM-3, SI-7 |
| ⑥ Operate | Monitoring, logging, incident response, periodic review | NIST AI RMF MANAGE 4 (post-deployment monitoring); ISO/IEC 27001 A.8.15, A.8.16; NIST SP 800-53 AU-2, SI-4, IR-4 |
| Whole lifecycle | Risk assessment, impact assessment, documentation, roles | NIST AI RMF GOVERN and MAP; ISO/IEC 42001 Clause 6.1 + ISO/IEC 42005 (impact assessment); EU AI Act Art. 9, 11, 15 (high-risk) |

---

## 2.5 Component Control Cards

### Component Control Card 2.1: Model Training Pipeline (including fine-tuning)

```
 ┌───────────────────────── COMPONENT CONTROL CARD 2.1 ─────────────────────────┐
 │ COMPONENT: Model training / fine-tuning pipeline     LAYERS: L1, L2, L3, L6  │
 │                                                                              │
 │  [Data sources] → [Data store] → [Training code/CI] → [GPU cluster]          │
 │        ▲ provenance      ▲ encrypted       ▲ reviewed        │               │
 │                                                              ▼               │
 │                                          [Model registry: hash + model card] │
 └──────────────────────────────────────────────────────────────────────────────┘
```

**Top threats:** data poisoning; backdoors; tampered datasets/base models; training-data privacy exposure; pipeline breach; weight theft.
*OWASP LLM02, LLM03, LLM04 · MITRE ATLAS AML.T0020, AML.T0018, AML.T0010*

**Control requirement (one sentence):** *Only vetted data from recorded, approved sources may enter training; the pipeline must be change-controlled and access-restricted; and every resulting model must be hashed, documented and registered before it can be deployed.*

| # | Secure configuration baseline | Level |
|---|---|---|
| 1 | Dataset register with source, licence, owner, date and hash for every dataset | **Must** |
| 2 | Automated scan for PII, secrets and malware on all training data; findings resolved before training | **Must** |
| 3 | Training code and configs in version control with mandatory peer review and signed commits | **Must** |
| 4 | Datasets and weights encrypted at rest; access by named role only; all access logged | **Must** |
| 5 | Training jobs run in isolated environments; outbound internet blocked by default | **Should** |
| 6 | Every output model hashed/signed and stored in a model registry with lineage (data + code + base model versions) | **Must** |
| 7 | Backdoor/poisoning evaluation against a known-good baseline before release | **Should** |
| 8 | Separate duties: the person who changes training data is not the sole approver of release | **Should** |

**Framework mapping**

| Framework | Mapping |
|---|---|
| NIST AI RMF | MAP 4 (risks of third-party components and data); MEASURE 2.7; GOVERN 6 (third-party risk) |
| NIST AI 600-1 | Data Privacy; Information Integrity; Information Security; Value Chain and Component Integration; Intellectual Property |
| ISO/IEC 42001 | Annex A "data for AI systems" and "AI system life cycle" control areas; Clause 8 operation |
| ISO/IEC 27001:2022 | A.5.21 ICT supply chain security; A.8.4 access to source code; A.8.24 use of cryptography; A.8.25 secure development life cycle; A.8.31 separation of environments; A.8.32 change management |
| NIST SP 800-53 Rev. 5 | SA-3, SA-8, CM-3, SI-7 (integrity), SC-28 (protection at rest), AC-3, AU-12, SR-4 (provenance), SR-11 (component authenticity) |
| CSA AICM v1.1 | Model Security; Data Security & Privacy Lifecycle Management; Supply Chain Management, Transparency & Accountability; Change Control & Configuration Management |
| EU AI Act | Art. 10 data and data governance, Art. 11 technical documentation, Art. 15 (high-risk); Art. 53 (GPAI providers) |

**🎯 Pentester view**

| Test | How | Fail looks like |
|---|---|---|
| Access to training data stores | Using a normal staff or developer account, try to read or write training buckets | Write (or broad read) access without a business need |
| Pipeline tampering | Check whether training config/code can be changed without review (branch protection, CI permissions) | Unreviewed change reaches a training run |
| Weight exposure | Look for model files on shared drives, public buckets, artefact stores | Weights reachable outside the registry or publicly |
| Trigger testing (with data science team) | Run the model on known trigger-style inputs and compare with baseline | Unexplained behaviour change on specific inputs |

**📋 Auditor view**

- Dataset register and datasheets; evidence of PII/secret scanning results
- Change history and review records for training code and configs
- Access list for datasets, GPU clusters and model registry, with periodic access reviews
- Model registry entries with hashes, lineage and model cards
- Release-gate records showing evaluations and sign-offs

*Audit questions:* "Show me where this model's training data came from." · "Who can change the training data, and who approves that change?" · "How would you know if a model file was swapped?"

**⚖️ Risk view**

- *Sample risk statement:* "Because training data is drawn from public web sources without provenance checks, an attacker could poison it to plant a hidden backdoor, causing harmful or manipulated outputs in production that are hard to detect."
- *Key risk indicators:* % of datasets with full provenance; number of training-data scan findings open; number of models in production without a model card; access-review overdue count.

---

### Component Control Card 2.2: Model Inference Endpoint (serving)

```
 ┌───────────────────────── COMPONENT CONTROL CARD 2.2 ─────────────────────────┐
 │ COMPONENT: Model inference endpoint / serving        LAYERS: L1, L3, L6, L7  │
 │                                                                              │
 │  [Apps / users] → [API gateway: auth, limits] → [Inference server] → [GPUs]  │
 │                          ▲ logs, alerts               ▲ model loaded from    │
 │                                                         signed registry      │
 └──────────────────────────────────────────────────────────────────────────────┘
```

**Top threats:** unauthenticated access; endpoint exposure; denial of service and denial of wallet; extraction and inversion through queries; swapped or tampered model file; leaked keys.
*OWASP LLM02, LLM03, LLM10 · MITRE ATLAS AML.T0040, AML.T0024, AML.T0029, AML.T0034*

**Control requirement (one sentence):** *Every inference endpoint must require authentication, sit behind a gateway on a private network, enforce rate and cost limits server-side, load only verified model versions, and be logged and monitored for abuse.*

| # | Secure configuration baseline | Level |
|---|---|---|
| 1 | Authentication required on all inference and management APIs (no default "open" mode) | **Must** |
| 2 | Server bound to private interfaces; internet access only via an API gateway/WAF with TLS | **Must** |
| 3 | Per-key/per-user rate limits; server-side `max_tokens` ceiling; request size limits; timeouts | **Must** |
| 4 | Spending alerts and hard budget caps (for rented models) / GPU quota caps (self-hosted) | **Must** |
| 5 | Model loaded only from internal registry; hash/signature verified at load | **Must** |
| 6 | Exact model version pinned; any change goes through change management and re-testing | **Must** |
| 7 | Token probabilities and debug details disabled unless approved | **Should** |
| 8 | API keys in a secrets vault; rotated; scoped per application | **Must** |
| 9 | Logging of caller identity, model version, token counts, errors; alerts on probing, volume and cost anomalies | **Should** |
| 10 | Serving software, containers and drivers patched within your vulnerability SLA | **Must** |

**Framework mapping**

| Framework | Mapping |
|---|---|
| NIST AI RMF | MEASURE 2.7; MANAGE 2 (risk treatment), MANAGE 4 (post-deployment monitoring) |
| NIST AI 600-1 | Information Security; Data Privacy; Intellectual Property |
| ISO/IEC 42001 | Annex A "AI system life cycle" (deployment, operation and monitoring, event logs) |
| ISO/IEC 27001:2022 | A.5.15 access control; A.8.5 secure authentication; A.8.6 capacity management; A.8.8 technical vulnerabilities; A.8.9 configuration management; A.8.15 logging; A.8.16 monitoring; A.8.20 network security |
| NIST SP 800-53 Rev. 5 | AC-3, IA-2, SC-7 (boundary protection), SC-8 (transmission), SC-5 (denial-of-service protection), CM-2, SI-4 (monitoring), SI-7, RA-5, AU-2 |
| CSA AICM v1.1 | Model Security; Identity & Access Management; Infrastructure Security; Logging & Monitoring; Threat & Vulnerability Management |
| EU AI Act | Art. 12 record-keeping and Art. 15 robustness and cybersecurity (high-risk systems) |

**🎯 Pentester view**

| Test | How | Fail looks like |
|---|---|---|
| Unauthenticated access | Call the inference and management APIs with no credentials | Any successful response |
| Exposure | Check whether the server's port is reachable from outside the intended network | Reachable from the internet or broad internal ranges |
| Cost abuse | Send requests with very large `max_tokens`, long inputs, high parallelism | Server accepts without limit; no alert fires |
| Information leakage | Check responses for probabilities, stack traces, model paths, version banners | Internal details returned |
| Model swap | (With permission) check whether the server would load an unsigned/changed model file | Loads without verification |
| Extraction signals | Run a high-volume systematic query pattern | No detection or throttling |

**📋 Auditor view**

- Network diagram and firewall/security-group rules for inference servers
- Gateway configuration: authentication, rate limits, token caps
- Budget alerts and caps (screenshots/config exports)
- Model registry record matching the version running in production (hash comparison)
- Vulnerability scan and patch records for the serving stack
- Sample logs and alert rules for abuse and cost anomalies

*Audit questions:* "Which exact model version is running right now, and how do you know?" · "What stops someone running up a large bill overnight?" · "Who can reach this endpoint from the internet?"

**⚖️ Risk view**

- *Sample risk statement:* "Because the self-hosted model server has no authentication and is reachable from the internet, an attacker could use our GPUs, replace the model or extract data, causing financial loss and data exposure."
- *Key risk indicators:* number of inference endpoints without authentication; daily AI spend vs baseline; rate-limit hits per day; days since last patch on serving stack.

---

## Key Takeaways & Cheat Sheet

```
 ╔══════════════════════════════════════════════════════════════════════════╗
 ║                 CHAPTER 2: KEY TAKEAWAYS & CHEAT SHEET                   ║
 ╠══════════════════════════════════════════════════════════════════════════╣
 ║ 1. TRAINING = school (changes the model). INFERENCE = exam/job (uses     ║
 ║    the fixed model). Different attackers, damage and owners.             ║
 ║ 2. Training attacks are PERMANENT and HIDDEN (baked into weights).       ║
 ║    Inference attacks need only API access, so in public apps: anyone.    ║
 ║ 3. Renting a model hands over the EFFORT, never the BLAME. Inherited     ║
 ║    risk is managed by due diligence + contract.                          ║
 ║ 4. "Too big to poison" is a myth: ~250 documents planted a simple        ║
 ║    backdoor across model sizes in a 2025 study.                          ║
 ║ 5. Models can memorise and leak training data, and can be partly         ║
 ║    copied through their APIs. Minimise what goes in and comes out.       ║
 ║ 6. Self-hosting brings back classic infrastructure risk: thousands of    ║
 ║    model servers have been found open to the internet without auth.      ║
 ║ 7. The RELEASE GATE + MODEL CARD are your best control and best audit    ║
 ║    evidence. No gate, no production.                                     ║
 ╠══════════════════════════════════════════════════════════════════════════╣
 ║ TRAINING-SIDE CHECKLIST           │ INFERENCE-SIDE CHECKLIST             ║
 ║ [ ] Dataset provenance register   │ [ ] Auth on every endpoint           ║
 ║ [ ] PII/secret/malware scanning   │ [ ] Private network + gateway        ║
 ║ [ ] Reviewed, signed pipeline     │ [ ] Rate limits + token caps         ║
 ║ [ ] Encrypted data + weights      │ [ ] Budget alerts + hard caps        ║
 ║ [ ] Hashed models in a registry   │ [ ] Verify model hash at load        ║
 ║ [ ] Backdoor/poisoning evals      │ [ ] Pin model version                ║
 ║ [ ] Release gate + model card     │ [ ] Hide log-probs/debug output      ║
 ║                                   │ [ ] Monitor probing + cost spikes    ║
 ╠══════════════════════════════════════════════════════════════════════════╣
 ║ FRAMEWORK MAPPING ROW                                                    ║
 ║ OWASP LLM01/02/03/04/10 · ATLAS AML.T0020/T0018/T0010/T0024/T0029/T0040 ·║
 ║ NIST AI RMF MP-4, MS-2.7, MG-4, GV-6 · ISO 42001 Annex A data + life-    ║
 ║ cycle areas · ISO 27001 A.5.21/A.8.25/A.8.29/A.8.32/A.8.20 ·             ║
 ║ 800-53 SA-3/SA-11/CM-3/SI-7/SC-7/SC-5/SR-4 · EU AI Act Art. 10/11/15/53  ║
 ╚══════════════════════════════════════════════════════════════════════════╝
```

---

## Coming Up in Chapter 3

Chapter 3 opens the **data layer**: how text becomes **embeddings** ("GPS coordinates for meaning"), how **vector databases** store and search them, and why they create new risks of data leakage, inversion and cross-tenant exposure.

---

## References (Chapter 2)

1. OWASP GenAI Security Project, *OWASP Top 10 for LLM Applications 2025*. genai.owasp.org
2. MITRE, *ATLAS*. atlas.mitre.org (technique IDs as of the 2026 releases; re-verified at copy-edit)
3. NIST, *AI RMF 1.0* (NIST AI 100-1), 2023; *Generative AI Profile* (NIST AI 600-1), 2024.
4. ISO/IEC 42001:2023; ISO/IEC 42005:2025; ISO/IEC 27001:2022.
5. NIST SP 800-53 Rev. 5, *Security and Privacy Controls for Information Systems and Organizations*.
6. Cloud Security Alliance, *AI Controls Matrix v1.1*.
7. Regulation (EU) 2024/1689 (AI Act), Articles 9–15 and 53.
8. Carlini, N. et al., "Extracting Training Data from Large Language Models", USENIX Security 2021.
9. Carlini, N. et al., "Poisoning Web-Scale Training Datasets is Practical", 2023 (IEEE S&P 2024).
10. Nasr, M. et al., "Scalable Extraction of Training Data from (Production) Language Models", 2023.
11. Hubinger, E. et al., "Sleeper Agents: Training Deceptive LLMs that Persist Through Safety Training", Anthropic, 2024.
12. Carlini, N. et al., "Stealing Part of a Production Language Model", 2024 (ICML 2024).
13. Anthropic, UK AI Security Institute and Alan Turing Institute, "A small number of samples can poison LLMs of any size", October 2025. anthropic.com/research/small-samples-poison
14. Cisco Talos, "Detecting Exposed LLM Servers: A Shodan Case Study on Ollama", September 2025. blogs.cisco.com
15. Mitchell, M. et al., "Model Cards for Model Reporting", FAT* 2019; Gebru, T. et al., "Datasheets for Datasets", 2018/2021.

---

## Figure Briefs for the Illustrator (Chapter 2)

| Figure | Content | Style note |
|---|---|---|
| 2.0 | Opener: "School" vs "Exam Hall" split page | Full page, cover palette |
| 2.1 | Risk ownership by sourcing model | 4-row table graphic; shade "YOU" cells amber, "PROVIDER" cyan |
| 2.2 | LLM lifecycle ①–⑥ with feedback loop | Horizontal conveyor belt with a return arrow |
| 2.3 | Inside one inference request | Cutaway of a server box with six numbered steps |
| 2.4 | Attack points across the lifecycle | Same conveyor as 2.2, with red attack badges [P][S][D]... dropping onto each stage |
| 2.5 | Model release gate | A gate/turnstile with a checklist clipboard |
| Cards 2.1, 2.2 | Component card header graphics | Reuse Card template from Chapter 1 |

---

## Originality Check (Chapter 2), 6 Dec 2026

| Item | Result | Action taken |
|---|---|---|
| Chapter text | Written from scratch for this book; research findings described in our own words with citations | — |
| "School vs exam" analogy | A common teaching comparison (generic idea, not a protected expression); our wording, tables and figures are original | Keep |
| "Risk ownership by sourcing model" table (Fig. 2.1) | Original framing for this book | Keep |
| Original line "Renting moves the work, not the accountability" | Too close to a widely quoted saying ("you can delegate the work, but you can't delegate the accountability") | **Reworded** to "Renting a model hands over the effort; it never hands over the blame." |
| Research findings (poisoning, extraction, stealing, sleeper agents, 250-document study) | Facts from published papers, summarised in our own words and cited | References 8–13 |
| Exposed Ollama servers | Confirmed: Cisco Talos (Sept 2025), >1,100 exposed servers; larger 2026 counts from other researchers | Reference 14 |
| ATLAS technique IDs | AML.T0018, T0020, T0024 (.000/.001/.002), T0051, T0057, T0029 confirmed in public sources; T0034 Cost Harvesting also confirmed; T0015, T0040, T0043 to be re-verified at copy-edit | Re-check before print |

*Before publication: run the full manuscript through a professional plagiarism checker.*
