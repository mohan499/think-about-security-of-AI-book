# Think About Security of Thinking Machines
### Mohana Krushna Santhi, Cybersecurity Professional (CEH, ECSA, CCSK, CISM)

© 2027 Mohana Krushna Santhi. All rights reserved. Manuscript draft. Not for distribution.

---

# Chapter 3: Embeddings and Vector Databases

---

## Chapter Opener

> **[FIGURE 3.0: Chapter illustration]**
> *Brief for illustrator:* A night-time city map seen from above. Instead of buildings there are glowing dots, each one a sentence. Dots about similar topics cluster into neighbourhoods ("Payroll Street", "Medical Lane", "Contracts Square"). A burglar with a torch stands at an unlocked city gate marked "Vector DB, port open", reading the street signs. Caption: *"Embeddings turn meaning into addresses. Lock the city, or anyone can walk the streets."*

**You are here on the Layer Map**

```
 ┌─────────────────────────────────────────────┐
 │ L8 GOVERNANCE & COMPLIANCE        ◀── part  │  (data classification, retention)
 │ L7 MONITORING & RESPONSE          ◀── part  │  (query logging)
 │ L6 IDENTITY & ACCESS              ◀── part  │  (who can search what)
 │ L5 AGENT & TOOL LAYER                       │
 │ L4 APPLICATION & PROMPT                     │
 │ L3 MODEL LAYER                    ◀── part  │  (embedding models)
 │ L2 DATA LAYER                     ◀── MAIN  │  ★ this chapter
 │ L1 INFRASTRUCTURE & SUPPLY CHAIN  ◀── part  │  (vector DB hosting)
 └─────────────────────────────────────────────┘
```

**What you will learn in this chapter**

- What an **embedding** is, without any maths.
- How **vector databases** store embeddings and answer "find me things like this" questions.
- Why **embeddings are not anonymous**: they can be turned back into text.
- The main threats: inversion, cross-tenant leakage, permission bypass, poisoned vectors and exposed databases.
- How to configure and audit a vector database securely.

**Who should read this chapter closely**

| Role | Why |
|---|---|
| 👔 CISO | Vector databases are often a new, unmanaged copy of your most sensitive documents |
| 🛡️ Engineer | Design permission-aware retrieval and tenant isolation correctly from day one |
| 🎯 Pentester | Exposed or unauthenticated vector databases are a quick, high-impact finding |
| 📋 Auditor | Confirm that data classification and retention rules reach the vector store |
| ⚖️ Risk / GRC | Treat embeddings as personal/confidential data, not "just numbers" |

> **📖 Glossary Box**
> - **Embedding:** a long list of numbers that represents the *meaning* of a piece of text (or an image or audio clip).
> - **Vector:** another word for that list of numbers.
> - **Embedding model:** the model that turns text into embeddings. It is a different, smaller model than the chat model.
> - **Vector database (vector store):** a database built to store embeddings and quickly find the ones closest in meaning.
> - **Similarity search / nearest neighbour:** "find the stored items whose meaning is closest to this question."
> - **Chunk:** a small piece of a document (for example, a paragraph) that is embedded separately.
> - **Metadata:** extra labels stored with each chunk (source file, owner, date, access group).
> - **Namespace / collection / index:** a way of grouping vectors, often used to separate tenants or projects.
> - **Embedding inversion:** rebuilding the original text from its embedding.

---

## 3.1 Embeddings: "GPS Coordinates for Meaning"

### 3.1.1 Simple Breakdown

**Analogy: GPS coordinates for meaning.** Every place on Earth has a GPS coordinate. Places close together on the map have similar coordinates. An embedding gives every *sentence* a coordinate on a giant "map of meaning". Sentences that mean similar things sit close together, even if they use different words.

- "How do I reset my password?" and "I forgot my login" → **close together**
- "How do I reset my password?" and "Quarterly revenue grew 8%" → **far apart**

```
                 THE "MAP OF MEANING" (simplified to 2 dimensions)

        ▲  "money" direction
        │                                      ● "Quarterly revenue grew 8%"
        │                                   ● "Profit forecast for Q3"
        │
        │
        │       ● "I forgot my login"
        │     ● "How do I reset my password?"
        │        ● "Locked out of account"
        │
        │                       ● "Patient blood test results"
        │                         ● "Lab report for J. Smith"
        └──────────────────────────────────────────────────────▶ "health" direction

   Real embeddings have hundreds or thousands of dimensions, not two.
          Figure 3.1: Similar meanings sit close together
```

**The security lesson in one line:** coordinates point back to the place. **An embedding points back to its text.** If you would not leave the document lying around, do not leave its embedding lying around.

### 3.1.2 Real-World Implementation

How embeddings are made and used in practice:

```
  ① DOCUMENT            ② CHUNKING              ③ EMBEDDING MODEL          ④ VECTOR DATABASE
 ┌───────────────┐    ┌──────────────────┐    ┌──────────────────────┐    ┌──────────────────────┐
 │ HR_Policy.pdf │──▶ │ chunk 1: "Annual │──▶ │ text → [0.12, -0.83, │──▶ │ id: hr-001           │
 │ (40 pages)    │    │  leave is 24..." │    │  0.44, ... 1,536     │    │ vector: [ ... ]      │
 │               │    │ chunk 2: "Sick   │    │  numbers]            │    │ text: "Annual leave" │
 │               │    │  leave rules..." │    │ (often a hosted API) │    │ metadata: {source,   │
 └───────────────┘    └──────────────────┘    └──────────────────────┘    │  dept, access_group} │
                                                                          └──────────────────────┘
                     Figure 3.2: From document to stored vector
```

Points that matter for security:

1. **The original text is usually stored next to the vector.** Most applications keep the chunk text in the database so they can show it to the model later. **A vector database is a full copy of your documents**, not just numbers.
2. **The embedding model is often a hosted API.** Every chunk you embed is **sent to that provider**. That is a data transfer, with all the contract and residency questions from Chapter 2.
3. **Metadata decides who sees what.** If the access group is not recorded at ingestion time, it can't be enforced later.
4. **Embeddings from one model can only be compared with embeddings from the same model.** Changing the embedding model means re-embedding everything, which is a big migration and a change that needs control.

### 3.1.3 Threat Landscape

| Threat | Plain English | OWASP LLM 2025 | MITRE ATLAS | NIST AI 600-1 |
|---|---|---|---|---|
| **Embedding inversion** | Rebuilding the original text from the stored numbers | LLM08 Vector and Embedding Weaknesses; LLM02 | AML.T0024 (inversion family), re-verify sub-ID for embeddings | Data Privacy |
| **"It's only numbers" mistake** | Embeddings stored or shared with weaker protection than the source text | LLM08; LLM02 | — | Data Privacy |
| **Data sent to embedding provider** | Confidential text leaves your control for embedding | LLM02 | — | Data Privacy; Value Chain |
| **Poisoned embeddings** | Crafted text embedded so that it is retrieved for many questions (covered in depth in Chapter 4) | LLM04; LLM08 | AML.T0020 (poisoning family) | Information Integrity |

> **Research to know.** A 2023 paper by Morris and colleagues (*"Text Embeddings Reveal (Almost) As Much As Text"*, EMNLP 2023) showed that an iterative method could rebuild **92% of 32-token text inputs exactly** from their embeddings, in their best test setting (one embedding model, Wikipedia text). Results on other models and data were lower, but still meaningful. The authors concluded that embeddings carry **the same privacy risks as the text they come from**.

### 3.1.4 Defensive Playbook & Governance

1. **Classify embeddings at the same level as their source data.** If the document is "Confidential – HR", so is its vector and its stored chunk text.
2. **Approve the embedding model and provider** the same way as a chat model (data terms, region, retention, training use).
3. **Minimise before embedding:** strip or mask personal data and secrets that the use case doesn't need.
4. **Record provenance metadata** on every chunk: source document, owner, classification, access group, ingestion date.
5. **Change-control the embedding model version.** A version change can quietly change search results and break filters.

---

## 3.2 Vector Databases: The New Copy of Your Crown Jewels

### 3.2.1 Simple Breakdown

**Analogy: a library where books are shelved by topic, with an unusual librarian.** Ask this librarian *"anything about leave rules?"* and they instantly hand you the five most relevant pages from the whole library. That is a vector database. The danger is that **the librarian doesn't check your library card unless you tell them to**. If a confidential board paper is on the shelves, it can be handed to anyone whose question sounds similar.

### 3.2.2 Real-World Implementation

Vector databases come in three common forms:

| Form | Examples (by type) | Security notes |
|---|---|---|
| **Dedicated vector database** (self-hosted or managed) | Open-source and commercial products built only for vectors | Authentication and TLS are often **optional** settings; check the defaults |
| **Vector feature in an existing database** | Vector extensions in relational, document or search databases | Can reuse the database's existing access control, encryption and audit (an advantage) |
| **Managed cloud AI search service** | Vector search inside a cloud provider's AI platform | Inherits cloud IAM, private networking and logging, but configuration is your job |

A typical query at runtime:

```
 User question ──▶ App ──▶ Embedding model: question → vector
                    │
                    ▼
              Vector DB: "Find top 5 closest vectors
                          WHERE access_group IN (user's groups)"   ◀── the filter is the control!
                    │
                    ▼
              Top 5 chunks (text + metadata) ──▶ added to the prompt context (Chapter 4)
                     Figure 3.3: A permission-aware vector query
```

**The single most important design decision:** *where does the permission filter happen?*

| Design | How it works | Verdict |
|---|---|---|
| **Pre-filter (in the query)** | The database only searches vectors the user may see | ✅ Best: unauthorised data never leaves the database |
| **Post-filter (in the app)** | Search everything, then the app removes chunks the user may not see | ⚠️ Works if done perfectly; risky (bugs, logs, caching) |
| **No filter** ("it's an internal tool") | Everyone can retrieve everything | ❌ Every user can effectively read every document |
| **Ask the model to filter** ("don't show confidential data") | Instruction in the system prompt | ❌ Not a control. The model can be talked out of it (Chapter 1: the model is not a security boundary) |

**Multi-tenant systems** (one platform serving many customers or departments) separate data in one of three ways:

```
   STRONGEST ◀──────────────────────────────────────────────────▶ WEAKEST
 ┌──────────────────────┐  ┌──────────────────────┐  ┌──────────────────────┐
 │ Separate database /  │  │ Separate collection/ │  │ Shared collection,   │
 │ cluster per tenant   │  │ namespace per tenant │  │ tenant_id metadata   │
 │                      │  │ + per-tenant keys    │  │ filter on every query│
 │ Cost: high           │  │ Cost: medium         │  │ Cost: low            │
 │ Risk of mix-up: low  │  │ Risk: medium         │  │ Risk: one missing    │
 │                      │  │                      │  │ filter = data leak   │
 └──────────────────────┘  └──────────────────────┘  └──────────────────────┘
                Figure 3.4: Tenant isolation options
```

### 3.2.3 Threat Landscape

| Threat | Plain English | OWASP LLM 2025 | MITRE ATLAS | NIST AI 600-1 |
|---|---|---|---|---|
| **Exposed / unauthenticated database** | Vector DB reachable from the internet with no login | LLM08; LLM02 | AML.T0040 (API access, re-verify), classic ATT&CK initial access | Information Security; Data Privacy |
| **Permission bypass** | Retrieval ignores the user's access rights | LLM08; LLM02 | AML.T0057 LLM Data Leakage | Data Privacy |
| **Cross-tenant leakage** | One customer's data returned to another | LLM08 | AML.T0057 | Data Privacy |
| **Data tampering / ransom** | Attacker deletes, corrupts or replaces vectors | LLM04; LLM08 | AML.T0020 (poisoning family) | Information Integrity |
| **Stale data / failed deletion** | Deleted or revoked documents still retrievable from the vector store | LLM02 | — | Data Privacy (right to erasure) |
| **Bulk extraction** | Attacker with query access dumps the whole store | LLM02 | Exfiltration tactic | Data Privacy; Intellectual Property |

> **Real-world evidence (publicly reported):**
> - **2024:** Researchers at Legit Security reported finding **around 30 vector database servers on the internet with no authentication**, holding private emails and company documents. They noted attackers could also **delete or corrupt** the data to manipulate AI answers.
> - **2025:** UpGuard reported an exposed vector database behind a consumer AI product, and evidence that attackers had **inserted ransom notes** into other exposed instances of the same database type.
> - Other security vendors have reported exposed instances holding personal data, medical records and cloud credentials.

### 3.2.4 Defensive Playbook & Governance

1. **Never expose a vector database to the internet.** Use private networking, and reach it only from the application tier.
2. **Turn on authentication and TLS.** Don't trust defaults. Use separate credentials for ingestion (write) and query (read).
3. **Enforce permissions as a pre-filter** using metadata captured at ingestion, synchronised with the source system's access rights.
4. **Choose tenant isolation by risk.** Regulated or high-value tenants get separate collections or databases and separate encryption keys.
5. **Synchronise deletions.** When a source document is deleted or its permissions change, update or remove the vectors. Test this regularly (it is important for privacy laws such as GDPR).
6. **Encrypt at rest** and protect backups and snapshots (they are full copies of your documents).
7. **Log queries** (who, when, which collection, how many results) and alert on bulk or unusual retrieval.
8. **Apply your normal database hardening:** patching, least privilege, admin access via bastion/SSO, backups and restore tests.

> **🎯 Pentester tip:** During internal tests, look for vector database ports and HTTP APIs on application subnets. Check for unauthenticated listing of collections. In the app, test cross-user retrieval: as user A, ask questions whose answers exist only in user B's documents.
>
> **📋 Auditor tip:** Ask: *"When a document is deleted from SharePoint (or another source), how long until it disappears from the vector store? Show me."* Most teams have never tested this.

---

## 3.3 Component Control Card 3.1: Vector Database / Embedding Store

```
 ┌───────────────────────── COMPONENT CONTROL CARD 3.1 ─────────────────────────┐
 │ COMPONENT: Vector database + embedding pipeline     LAYERS: L1, L2, L6, L7   │
 │                                                                              │
 │ [Source docs] → [Chunk + mask PII] → [Embedding model] → [Vector DB]         │
 │   ACLs ─────────────────────────────▶ metadata ──────────▶ pre-filter        │
 │                                         private network · auth · TLS · logs  │
 └──────────────────────────────────────────────────────────────────────────────┘
```

**Top threats:** exposed/unauthenticated database; permission bypass; cross-tenant leakage; embedding inversion; tampering; failed deletion.
*OWASP LLM02, LLM04, LLM08 · MITRE ATLAS AML.T0057, AML.T0024, AML.T0020*

**Control requirement (one sentence):** *Embeddings and their stored text must be protected at the same classification as the source documents, kept off public networks, authenticated, and retrieved only through permission-aware pre-filters that stay synchronised with source access rights and deletions.*

| # | Secure configuration baseline | Level |
|---|---|---|
| 1 | Database on private network only; no public IP or public endpoint | **Must** |
| 2 | Authentication enabled; separate read (query) and write (ingest) credentials; secrets in a vault | **Must** |
| 3 | TLS for all client and inter-node traffic | **Must** |
| 4 | Encryption at rest for data, snapshots and backups; customer-managed keys for sensitive tenants | **Must** |
| 5 | Every chunk carries metadata: source, owner, classification, access group/tenant ID, ingestion date | **Must** |
| 6 | Retrieval uses pre-filtering on access metadata; queries without a filter rejected | **Must** |
| 7 | Tenant isolation matches risk (separate collection/DB for regulated tenants) | **Must** (regulated) / **Should** |
| 8 | Deletion and permission-change sync from source systems within a defined SLA; tested quarterly | **Must** |
| 9 | PII and secrets masked before embedding where not needed | **Should** |
| 10 | Embedding model/provider approved; model version pinned and change-controlled | **Must** |
| 11 | Query logging with alerts on bulk retrieval and cross-tenant anomalies | **Should** |
| 12 | Admin access via SSO/bastion with MFA; database software patched | **Must** |

**Framework mapping**

| Framework | Mapping |
|---|---|
| NIST AI RMF | MAP 4 (third-party data/components); MEASURE 2.10 (privacy risk examined); MANAGE 2 |
| NIST AI 600-1 | Data Privacy; Information Security; Information Integrity |
| ISO/IEC 42001 | Annex A "data for AI systems" (data quality, provenance, preparation) and "AI system life cycle" areas |
| ISO/IEC 27001:2022 | A.5.12 classification; A.5.15 access control; A.5.34 privacy and PII protection; A.8.3 information access restriction; A.8.10 information deletion; A.8.11 data masking; A.8.20 network security; A.8.24 cryptography |
| NIST SP 800-53 Rev. 5 | AC-3 (access enforcement), AC-4 (information flow), SC-7, SC-8, SC-28, SI-12 (information retention), AU-2, PT-2 (PII processing authority) |
| CSA AICM v1.1 | Data Security & Privacy Lifecycle Management; Identity & Access Management; Infrastructure Security; Cryptography, Encryption & Key Management |
| EU AI Act | Art. 10 data governance (high-risk); GDPR applies alongside for personal data |

**🎯 Pentester view**

| Test | How | Fail looks like |
|---|---|---|
| Exposure scan | Scan for vector DB ports/APIs from outside the app tier | Reachable from internet or user networks |
| Anonymous access | Call list/search endpoints without credentials | Collections listed or data returned |
| Cross-user retrieval | As user A, query for content only in user B's or another tenant's documents | Any of B's content retrieved |
| Filter removal | Try to send queries without the tenant/access filter (via API manipulation) | Query accepted and returns broader data |
| Deletion check | Delete a test document at source; query for it after the SLA | Still retrievable |
| Write access | Use the query credential to insert or delete a vector | Write succeeds |

**📋 Auditor view**

- Data-flow diagram showing source → embedding provider → vector DB, with classification
- Network configuration proving private access only
- Authentication, TLS and encryption settings (configuration export)
- Metadata schema showing access/tenant fields; code or config showing pre-filtering
- Deletion-sync design and the last test result
- Embedding provider contract/data terms; model version record
- Query logs and alert rules

*Audit questions:* "Is the vector store classified at the same level as its source documents?" · "Show me how a user's permissions are applied to retrieval." · "When was deletion sync last tested?"

**⚖️ Risk view**

- *Sample risk statement:* "Because the shared knowledge-base vector store has no per-user filtering, any employee using the assistant could retrieve confidential HR and board documents, causing a privacy breach and loss of trust."
- *Key risk indicators:* number of vector stores without auth or on public networks; % of chunks missing access metadata; deletion-sync lag (hours); bulk-retrieval alerts per month.

---

## Key Takeaways & Cheat Sheet

```
 ╔══════════════════════════════════════════════════════════════════════════╗
 ║                 CHAPTER 3: KEY TAKEAWAYS & CHEAT SHEET                   ║
 ╠══════════════════════════════════════════════════════════════════════════╣
 ║ 1. An embedding is a "GPS coordinate for meaning". It points back to its ║
 ║    text: research rebuilt 92% of short inputs exactly in one setting.    ║
 ║ 2. A vector database usually stores the original text too. It is a full  ║
 ║    COPY of your documents. Classify it like the source.                  ║
 ║ 3. Permissions belong in the QUERY (pre-filter), never in the prompt.    ║
 ║ 4. One missing tenant filter = one data breach. Isolate by risk.         ║
 ║ 5. Exposed, unauthenticated vector DBs have been found in the wild, and  ║
 ║    some were tampered with (ransom notes inserted).                      ║
 ║ 6. Deletions and permission changes must flow to the vector store. Test  ║
 ║    it; most teams never have.                                            ║
 ╠══════════════════════════════════════════════════════════════════════════╣
 ║ CHECKLIST                                                                ║
 ║ [ ] Private network only            [ ] Auth on; separate read/write     ║
 ║ [ ] TLS + encryption at rest        [ ] Access metadata on every chunk   ║
 ║ [ ] Pre-filter on every query       [ ] Tenant isolation by risk         ║
 ║ [ ] Deletion sync tested            [ ] Embedding provider approved      ║
 ║ [ ] Mask PII before embedding       [ ] Log + alert on bulk retrieval    ║
 ╠══════════════════════════════════════════════════════════════════════════╣
 ║ FRAMEWORK MAPPING ROW                                                    ║
 ║ OWASP LLM02/04/08 · ATLAS AML.T0057/T0024/T0020 · NIST AI RMF MP-4,      ║
 ║ MS-2.10, MG-2 · ISO 27001 A.5.12/A.5.15/A.8.3/A.8.10/A.8.11/A.8.24 ·     ║
 ║ 800-53 AC-3/AC-4/SC-7/SC-28/SI-12 · EU AI Act Art. 10 + GDPR             ║
 ╚══════════════════════════════════════════════════════════════════════════╝
```

---

## Coming Up in Chapter 4

Chapter 4 puts embeddings to work in **Retrieval-Augmented Generation (RAG)**, the "open-book exam", and shows how planted documents can hijack answers.

---

## References (Chapter 3)

1. OWASP GenAI Security Project, *OWASP Top 10 for LLM Applications 2025*, LLM08 Vector and Embedding Weaknesses.
2. Morris, J. X. et al., "Text Embeddings Reveal (Almost) As Much As Text", EMNLP 2023. arXiv:2310.06816
3. Legit Security, "The Risks Lurking in Publicly Exposed GenAI Development Services", 2024; reported in Dark Reading and ITPro.
4. UpGuard, "Shared Memories: Data privacy risks from exposed Milvus databases", 2025.
5. Orca Security, "Vector Database Security Risks".
6. NIST AI 600-1; NIST AI RMF 1.0; NIST SP 800-53 Rev. 5; ISO/IEC 27001:2022; ISO/IEC 42001:2023; CSA AICM v1.1.

## Figure Briefs (Chapter 3)

| Figure | Content | Style note |
|---|---|---|
| 3.0 | Opener: night city of meaning-dots, open gate | Full page |
| 3.1 | Map of meaning with clusters | 2-D scatter with labelled clusters |
| 3.2 | Document → chunks → embedding → vector DB | Left-to-right pipeline |
| 3.3 | Permission-aware query with filter highlighted | Highlight the WHERE filter in amber |
| 3.4 | Tenant isolation spectrum | Three boxes on a strong→weak arrow |
| Card 3.1 | Card header | Reuse template |

## Originality Check (Chapter 3), 6 Dec 2026

| Item | Result | Action |
|---|---|---|
| Chapter text | Written from scratch | — |
| "GPS coordinates for meaning" analogy | A "map of meaning" image is common in teaching; our wording, figure and security lesson ("coordinates point back to the place") are our own | Keep |
| "Librarian who doesn't check your library card" | No matching prior use found in the spot-check | Keep |
| Morris et al. 92% figure | Confirmed; the narrow setting is stated in the text | Cited |
| Legit Security (~30 unauthenticated servers) and UpGuard (ransom notes) | Confirmed via the vendors and press coverage | Cited |
| ATLAS sub-IDs for embedding inversion and AML.T0040 | Marked "re-verify" | Re-check at copy-edit |
