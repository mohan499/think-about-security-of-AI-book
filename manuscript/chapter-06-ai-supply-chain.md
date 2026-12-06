# Think About Security of Thinking Machines
### Mohana Krushna Santhi, Cybersecurity Professional (CEH, ECSA, CCSK, CISM)

© 2027 Mohana Krushna Santhi. All rights reserved. Manuscript draft. Not for distribution.

---

# Chapter 6: The AI Supply Chain: Models, Datasets and Hugging Face

---

## Chapter Opener

> **[FIGURE 6.0: Chapter illustration]**
> *Brief for illustrator:* A busy open-air market with stalls labelled "Models", "Datasets", "Adapters", "Libraries", "Agent Tools". Thousands of shiny boxes are for sale, free. Most stall-keepers are honest, but one box labelled with a famous name (slightly misspelled) has a ticking device inside. A shopper (developer) is about to grab it. A security guard in the corner holds a scanner. Caption: *"Free and fast is wonderful, until a box you didn't check opens itself."*

**You are here on the Layer Map**

```
 ┌─────────────────────────────────────────────┐
 │ L8 GOVERNANCE & COMPLIANCE        ◀── part  │  (vendor risk, AI-BOM, licences)
 │ L7 MONITORING & RESPONSE          ◀── part  │  (new-vulnerability alerts)
 │ L6 IDENTITY & ACCESS              ◀── part  │  (hub tokens)
 │ L5 AGENT & TOOL LAYER             ◀── part  │  (agent tools/MCP servers: Part 4)
 │ L4 APPLICATION & PROMPT                     │
 │ L3 MODEL LAYER                    ◀── part  │  (model files)
 │ L2 DATA LAYER                     ◀── part  │  (datasets)
 │ L1 INFRASTRUCTURE & SUPPLY CHAIN  ◀── MAIN  │  ★ this chapter
 └─────────────────────────────────────────────┘
```

**What you will learn in this chapter**

- What is in the AI supply chain: models, adapters, datasets, libraries, model APIs and agent tools.
- How **model hubs** such as Hugging Face work, and why model files can **run code**.
- Real incidents: malicious model files, leaked hub secrets, re-registered model names, hallucinated software packages.
- How to build an **AI Bill of Materials (AI-BOM)** and an approval process for third-party AI components.

**Who should read this chapter closely**

| Role | Why |
|---|---|
| 👔 CISO | Third-party AI components are now in almost every AI system |
| 🛡️ Engineer | Safe formats, pinning and scanning prevent most model-file attacks |
| 🎯 Pentester | Model loading paths are a code-execution route |
| 📋 Auditor | Ask for the AI-BOM and the approval trail for each component |
| ⚖️ Risk / GRC | AI vendors and open models need third-party risk assessments too |

> **📖 Glossary Box**
> - **Model hub:** a website that hosts thousands of models and datasets for download (Hugging Face is the best known).
> - **Serialisation format:** the way a model is saved to a file.
> - **Pickle:** a Python file format that can contain **executable code** that runs when the file is loaded.
> - **Safetensors:** a format designed to store only model weights, **without executable code**.
> - **Namespace:** the account or organisation name in a model's address (e.g. `organisation/model-name`).
> - **Pinning:** using an exact version (commit hash/revision) instead of "latest".
> - **AI-BOM:** AI Bill of Materials, a list of every model, dataset, library and service an AI system depends on.
> - **Slopsquatting:** registering software package names that AI coding assistants tend to invent, so developers install the attacker's package.
> - **Model licence:** the legal terms for using a model. Licences vary widely, and some restrict commercial use.

---

## 6.1 Simple Breakdown: "An App Store With No Review Team"

**Analogy: a giant free market, or an app store without a review team.** Phone app stores check apps before you can download them. AI model hubs are much more open. **Anyone can upload almost anything**, and you can download it in seconds. Most uploads are honest and valuable. The openness is what makes the AI world move so fast. But **you are the review team.**

Your AI system depends on more outside parts than you might think:

```
                          YOUR AI APPLICATION
                                   │
     ┌───────────────┬─────────────┼──────────────┬───────────────┬──────────────┐
     ▼               ▼             ▼              ▼               ▼              ▼
 ┌─────────┐   ┌──────────┐  ┌──────────┐   ┌──────────┐   ┌───────────┐  ┌───────────┐
 │ Base    │   │ Adapters │  │ Datasets │   │ AI libs &│   │ Model /   │  │ Agent     │
 │ models  │   │ (LoRA)   │  │ (train,  │   │ frameworks│  │ embedding │  │ tools &   │
 │ (hub or │   │          │  │  eval,   │   │ (Python  │   │ APIs      │  │ MCP       │
 │ vendor) │   │          │  │  RAG)    │   │ packages)│   │ (vendors) │  │ servers   │
 └─────────┘   └──────────┘  └──────────┘   └──────────┘   └───────────┘  └───────────┘
     ▲               ▲             ▲              ▲               ▲              ▲
   tampered?     swapped?      poisoned?     malicious /     data terms?    poisoned
   backdoored?   unsigned?     licensed?     vulnerable?     outages?       tools?
                                                                            (Part 4)
              Figure 6.1: The AI supply chain, and what can go wrong in each part
```

---

## 6.2 Real-World Implementation

### 6.2.1 How model hubs are used

A developer finds a model on a hub and loads it with a few lines of code, often by name (`organisation/model-name`). By default, many tools fetch **the latest version** of that name. Hubs also host datasets, demo apps ("Spaces") and user access tokens.

### 6.2.2 Why model files can run code

```
   SAFE-BY-DESIGN FORMAT                      CODE-CAPABLE FORMAT
   (e.g. safetensors)                         (e.g. Python pickle, used inside
                                               some older model formats)
 ┌──────────────────────────┐              ┌──────────────────────────────┐
 │ header: tensor names,    │              │ instructions for rebuilding  │
 │ shapes, data types       │              │ Python objects, which CAN    │
 │ raw numbers (weights)    │              │ include "run this function"  │
 │                          │              │  → e.g. open a reverse shell │
 │ Loading = reading numbers│              │ Loading = EXECUTING the file │
 └──────────────────────────┘              └──────────────────────────────┘
        ✅ No code execution                     ⚠ Code runs on load
              Figure 6.2: Data-only vs code-capable model formats
```

**Plain English:** loading a pickle-based model file is like **opening an email attachment that is allowed to run programs**. The safetensors format was created to avoid this risk. Many modern models are published in it, but older formats are still common.

### 6.2.3 Other supply-chain parts

- **AI libraries and frameworks** (training, serving, agent and RAG frameworks): normal open-source dependencies, with normal vulnerabilities, plus AI-specific ones (for example, unsafe loading functions).
- **Model and embedding APIs:** a vendor dependency (data terms, outages, silent version changes).
- **Agent tools and MCP servers:** third-party code that the AI can call. Covered in Part 4.

---

## 6.3 Threat Landscape

| Threat | Plain English | OWASP LLM 2025 | MITRE ATLAS | NIST AI 600-1 |
|---|---|---|---|---|
| **Malicious model file** | Loading the model runs attacker code | LLM03 Supply Chain | AML.T0010 AI Supply Chain Compromise; AML.T0018 (embedded malware variant, re-verify sub-ID) | Information Security; Value Chain |
| **Backdoored / poisoned model** | Model behaves normally except on a trigger | LLM03; LLM04 | AML.T0018; AML.T0020 | Information Integrity |
| **Look-alike or re-registered names** | Typosquatted model names; deleted names re-registered by attackers | LLM03 | AML.T0010 | Value Chain |
| **Poisoned or unlicensed dataset** | Dataset contains planted data, personal data, or content you have no right to use | LLM03; LLM04; LLM02 | AML.T0020 | Data Privacy; Intellectual Property |
| **Vulnerable AI library** | Known CVEs in frameworks, serving tools, parsers | LLM03 | AML.T0010; classic ATT&CK | Information Security |
| **Leaked hub/API tokens** | Tokens in code, notebooks, demo apps give write access to models | LLM03 | Credential Access tactic | Information Security |
| **Hallucinated packages (slopsquatting)** | AI coding assistant suggests a package that doesn't exist; attacker registers it | LLM03; LLM09 | AML.T0010 | Value Chain; Confabulation |
| **Vendor/API changes** | Provider silently updates or retires a model; behaviour changes | LLM03 | — | Value Chain |

**Public incidents and research:**

- **Malicious models on a major hub (2025).** In February 2025, ReversingLabs reported **"nullifAI"**: models on Hugging Face that used a deliberately "broken" pickle file, compressed in an unusual way, to slip past the hub's scanner. The payload (a reverse shell) ran before the loader hit the error. Hugging Face removed the models within 24 hours and updated its scanning tool. Some analysts judged the models to be proof-of-concept tests rather than an active campaign. Other researchers have reported malicious pickle models on the same hub before.
- **Hub secrets exposed (2024).** At the end of May 2024, Hugging Face disclosed **unauthorised access** to its Spaces platform, in which a subset of stored secrets may have been accessed. It revoked affected tokens and advised users to rotate keys and move to fine-grained tokens.
- **Re-registered model names (2025).** Palo Alto Networks' Unit 42 described **"Model Namespace Reuse"**: when a model author's account is deleted, the name can be **re-registered by someone else**, so pipelines that load models by name could pull a tampered model. They found such orphaned models referenced in major cloud model catalogues and disclosed the issue to the vendors. **Mitigation: pin the exact model revision.**
- **Hallucinated packages (2025).** A study of 16 code-generating models found that about **one in five suggested packages did not exist** (lower for commercial models, higher for open models), and that many invented names **repeated consistently**, which makes them predictable targets for attackers to register.

### Where attacks enter

```
   UPSTREAM (outside your control)                   YOUR PIPELINE
 ┌────────────────────────────────────┐      ┌──────────────────────────────────┐
 │ Author account hijacked or deleted │      │ Developer pulls "latest" by name │◀── [1] no pinning
 │ Malicious upload / typosquat       │─────▶│ Loads pickle file directly       │◀── [2] unsafe format
 │ Dataset poisoned at source         │      │ No scan, no hash check           │◀── [3] no verification
 │ Library compromised / vulnerable   │      │ Tokens in notebooks / repos      │◀── [4] secret sprawl
 └────────────────────────────────────┘      │ AI assistant suggests a package  │◀── [5] slopsquatting
                                             └──────────────────────────────────┘
                      Figure 6.3: How supply-chain attacks reach you
```

---

## 6.4 Defensive Playbook & Governance

### 6.4.1 Technical controls

| # | Control | Practical detail |
|---|---|---|
| S1 | **Approved component list** | Only approved models, datasets, libraries and APIs may be used in production; a lightweight request process for new ones |
| S2 | **Internal mirror / registry** | Download once, scan, verify, then serve from an internal registry. Production never pulls directly from the internet |
| S3 | **Pin exact versions** | Use commit hashes/revisions for models and lock files for packages. Never "latest" in production |
| S4 | **Prefer safe formats** | Use safetensors (or similar data-only formats); block or sandbox loading of pickle-based files |
| S5 | **Scan before use** | Model-file scanners for embedded code; malware scanning; dependency vulnerability scanning (SCA) |
| S6 | **Verify integrity** | Check hashes/signatures at download and again at load time |
| S7 | **Sandbox untrusted loading** | Load and test new models in an isolated environment with no secrets and no network egress |
| S8 | **Token hygiene** | Fine-grained, least-privilege hub/API tokens; secret scanning in repos and notebooks; rotation |
| S9 | **Package verification** | Check every AI-suggested dependency exists, is reputable and is expected; block new/unknown packages via a proxy |
| S10 | **Evaluate before trust** | Run your standard quality, safety and security evals on any third-party model (Chapter 2 release gate) |

### 6.4.2 The AI-BOM

An **AI Bill of Materials** extends the familiar SBOM (software bill of materials) to AI. For each AI system, record:

| Field | Example |
|---|---|
| Component type | Base model / adapter / dataset / library / API / agent tool |
| Name and exact version | `org/model-name` @ revision `a1b2c3…` |
| Source and supplier | Hub URL / vendor name |
| Hash / signature | SHA-256 |
| Licence | Licence name and key restrictions |
| Format | safetensors / other |
| Training data summary (models) | From the model card |
| Known vulnerabilities / issues | Links to advisories |
| Approval | Approver, date, review date |
| Used by | Which AI systems depend on it |

> SBOM standards such as **CycloneDX** and **SPDX** have added fields for machine-learning components, so you can keep the AI-BOM alongside your existing SBOM tooling. Check the current versions of these standards for the exact fields.

### 6.4.3 Governance: vendors and licences

- **Third-party risk assessment** for model and API vendors: security certifications, data use and retention, sub-processors, incident notification, model change notice, exit plan.
- **Licence review** for open models and datasets: commercial-use limits, attribution, acceptable-use clauses.
- **Monitor upstream:** subscribe to advisories for the frameworks and models you use, and re-assess when a component changes owner or is deleted.

> **🎯 Pentester tip:** Look for code paths that load models from user-controlled locations or by unpinned names, for hub tokens in repos and notebooks, and for serving tools that accept model uploads. A model file you control can be a remote-code-execution payload.
>
> **📋 Auditor tip:** Pick one production AI system and ask for its AI-BOM. Trace one model back to its source, hash and approval. Gaps here are common and serious.

---

## 6.5 Component Control Card 6.1: Third-Party AI Components (Models, Adapters, Datasets, Libraries)

```
 ┌───────────────────────── COMPONENT CONTROL CARD 6.1 ─────────────────────────┐
 │ COMPONENT: Third-party AI components                LAYERS: L1, L2, L3, L8   │
 │                                                                              │
 │ [Hub / vendor] → [Request + approval] → [Download to sandbox: scan, hash,    │
 │  eval, licence check] → [Internal registry, pinned] → [Production loads      │
 │  verified version only] → [AI-BOM updated, upstream monitored]               │
 └──────────────────────────────────────────────────────────────────────────────┘
```

**Top threats:** malicious model files; backdoored models; namespace re-registration/typosquatting; poisoned/unlicensed datasets; vulnerable libraries; leaked tokens; hallucinated packages.
*OWASP LLM03, LLM04 · MITRE ATLAS AML.T0010, AML.T0018, AML.T0020*

**Control requirement (one sentence):** *Third-party AI components may reach production only after approval, scanning, integrity verification and evaluation, and only from an internal registry at a pinned version recorded in the system's AI-BOM.*

| # | Secure configuration baseline | Level |
|---|---|---|
| 1 | Approved component list and request/approval workflow | **Must** |
| 2 | Production pulls only from an internal registry/mirror; direct internet pulls blocked | **Must** |
| 3 | Exact versions pinned (model revision, package lock files) | **Must** |
| 4 | Data-only model formats required; code-capable formats blocked or sandboxed | **Must** |
| 5 | Model-file, malware and dependency scanning before approval | **Must** |
| 6 | Hash/signature verified at download and load | **Must** |
| 7 | New components tested in an isolated sandbox (no secrets, no egress) | **Should** |
| 8 | AI-BOM maintained per AI system (fields as in 6.4.2) | **Must** |
| 9 | Licence review recorded for models and datasets | **Must** |
| 10 | Fine-grained hub/API tokens; secret scanning; rotation | **Must** |
| 11 | Package proxy blocks unknown or brand-new packages; AI-suggested dependencies verified | **Should** |
| 12 | Vendor risk assessment for model/API providers; upstream advisories monitored | **Must** |

**Framework mapping**

| Framework | Mapping |
|---|---|
| NIST AI RMF | GOVERN 6 (third-party risk policies); MAP 4 (third-party components mapped); MANAGE 3 (third-party risks managed) |
| NIST AI 600-1 | Value Chain and Component Integration; Information Security; Intellectual Property |
| ISO/IEC 42001 | Annex A "third-party and customer relationships" area; "AI system resources" (documentation of tooling, data, models) |
| ISO/IEC 27001:2022 | A.5.19 information security in supplier relationships; A.5.20 supplier agreements; A.5.21 ICT supply chain; A.5.22 monitoring of supplier services; A.8.8 technical vulnerabilities; A.8.19 installation of software |
| NIST SP 800-53 Rev. 5 | SR-3 (supply chain controls), SR-4 (provenance), SR-5 (acquisition strategies), SR-11 (component authenticity), SA-9 (external services), CM-7 (least functionality), CM-10 (software usage), CM-11 (user-installed software), RA-5 |
| CSA AICM v1.1 | Supply Chain Management, Transparency & Accountability; Model Security; Threat & Vulnerability Management |
| EU AI Act | Art. 25 (responsibilities along the AI value chain); Art. 53 (GPAI provider documentation available to downstream providers) |

**🎯 Pentester view**

| Test | How | Fail looks like |
|---|---|---|
| Unpinned loading | Review code/config for models loaded by name without revision | "latest" or name-only loads in production |
| Unsafe format | (Lab) supply a test pickle file with a harmless callback | Callback executes on load |
| Internet pulls | From production hosts, attempt to reach model hubs/package indexes | Direct access allowed |
| Token exposure | Secret-scan repos, notebooks, container images | Hub/API tokens found |
| Dependency confusion/slopsquat | Check build for unknown or recently created packages | Unvetted packages installed |

**📋 Auditor view**

- Approved component list and approval records
- AI-BOM for a sampled system, traced to registry hashes
- Scanner outputs for sampled components
- Licence review records
- Network/proxy policy blocking direct hub/package access from production
- Vendor risk assessments for model/API providers

*Audit questions:* "Where did this model file come from, and how do you know it hasn't changed?" · "What happens if a model author's account is deleted tomorrow?" · "Who approved this dataset's licence?"

**⚖️ Risk view**

- *Sample risk statement:* "Because developers load open models directly from a public hub by name, an attacker who re-registers or tampers with a model could execute code on our GPU servers or plant a backdoor, causing compromise and data loss."
- *Key risk indicators:* % production AI systems with a complete AI-BOM; unpinned model references; components using code-capable formats; open vendor assessments overdue.

---

## Key Takeaways & Cheat Sheet

```
 ╔══════════════════════════════════════════════════════════════════════════╗
 ║                 CHAPTER 6: KEY TAKEAWAYS & CHEAT SHEET                   ║
 ╠══════════════════════════════════════════════════════════════════════════╣
 ║ 1. Model hubs are an app store with no review team. YOU are the review   ║
 ║    team.                                                                 ║
 ║ 2. Some model formats (pickle) RUN CODE when loaded. Prefer data-only    ║
 ║    formats (safetensors); sandbox the rest.                              ║
 ║ 3. Attackers have hidden malicious models from scanners (nullifAI,       ║
 ║    2025). Scanning helps but is not perfect.                             ║
 ║ 4. Names are not identities: deleted accounts can be re-registered       ║
 ║    (Model Namespace Reuse). PIN EXACT REVISIONS.                         ║
 ║ 5. AI coding assistants invent package names (~1 in 5 in one study).     ║
 ║    Verify every dependency.                                              ║
 ║ 6. Keep an AI-BOM: every model, dataset, library, API and tool, with     ║
 ║    version, hash, licence and approval.                                  ║
 ╠══════════════════════════════════════════════════════════════════════════╣
 ║ CHECKLIST                                                                ║
 ║ [ ] Approved component list         [ ] Internal registry/mirror only    ║
 ║ [ ] Pin exact versions              [ ] Data-only model formats          ║
 ║ [ ] Scan + hash-verify              [ ] Sandbox new components           ║
 ║ [ ] AI-BOM per system               [ ] Licence review                   ║
 ║ [ ] Fine-grained tokens + scanning  [ ] Vendor risk assessments          ║
 ╠══════════════════════════════════════════════════════════════════════════╣
 ║ FRAMEWORK MAPPING ROW                                                    ║
 ║ OWASP LLM03/04 · ATLAS AML.T0010/T0018/T0020 · NIST AI RMF GV-6, MP-4,   ║
 ║ MG-3 · ISO 27001 A.5.19–A.5.22/A.8.8/A.8.19 · 800-53 SR-3/SR-4/SR-11/    ║
 ║ SA-9/CM-7 · EU AI Act Art. 25/53                                         ║
 ╚══════════════════════════════════════════════════════════════════════════╝
```

---

## End of Part 1

You now understand the building blocks: the AI stack, training vs inference, embeddings and vector databases, RAG, fine-tuning and the supply chain. **Part 2** turns to the attacks and governance of LLM applications, starting with the best-known AI attack of all: **prompt injection**.

## References (Chapter 6)

1. OWASP Top 10 for LLM Applications 2025, LLM03 Supply Chain.
2. ReversingLabs, "nullifAI" disclosure, February 2025; coverage in The Hacker News, Help Net Security, Infosecurity Magazine.
3. Hugging Face, "Space secrets leak disclosure", May/June 2024. huggingface.co/blog/space-secrets-disclosure
4. Palo Alto Networks Unit 42, "Model Namespace Reuse", 2025. unit42.paloaltonetworks.com/model-namespace-reuse
5. Spracklen, J. et al., package-hallucination study of 16 code-generating LLMs (576,000 samples), USENIX Security 2025; coverage in The Register and CSO Online, April 2025.
6. NIST AI 600-1; NIST AI RMF; NIST SP 800-53 Rev. 5 (SR family); ISO/IEC 27001:2022; ISO/IEC 42001:2023; CSA AICM v1.1; EU AI Act.

## Figure Briefs (Chapter 6)

| Figure | Content | Style note |
|---|---|---|
| 6.0 | Opener: free market with a booby-trapped look-alike box | Full page |
| 6.1 | AI supply chain tree with risk tags | Tree with six branches |
| 6.2 | Data-only vs code-capable formats | Two file cards; one with a lightning bolt |
| 6.3 | How supply-chain attacks reach you | Upstream / pipeline two-column with entry points [1]–[5] |
| Card 6.1 | Card header | Reuse template |

## Originality Check (Chapter 6), 6 Dec 2026

| Item | Result | Action |
|---|---|---|
| Chapter text, AI-BOM table | Written from scratch | — |
| "App store with no review team" | Our own phrase from the TOC; no matching prior use found in spot-checks | Keep |
| "Opening an email attachment that is allowed to run programs" | Our own comparison | Keep |
| nullifAI, HF Spaces incident, Model Namespace Reuse, package hallucination study | Confirmed via primary disclosures and press; summarised in our own words | Cited. Confirm the package-study lead author name at copy-edit |
| ATLAS sub-ID for embedded-malware model manipulation | Marked "re-verify" | Re-check |
