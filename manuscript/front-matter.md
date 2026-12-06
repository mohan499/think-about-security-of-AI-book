# THINK ABOUT SECURITY OF THINKING MACHINES

## A Practical Guide to AI, Agentic, and MCP Security & Governance, with Framework Controls, Secure Configurations, and Test Checklists for Every AI Component

### Mohana Krushna Santhi
#### Cybersecurity Professional (CEH, ECSA, CCSK, CISM)

---

## Copyright Page

**Think About Security of Thinking Machines**
A Practical Guide to AI, Agentic, and MCP Security & Governance

Copyright © 2027 Mohana Krushna Santhi. All rights reserved.

No part of this publication may be reproduced, stored in a retrieval system, or transmitted in any form or by any means (electronic, mechanical, photocopying, recording, scanning or otherwise) without the prior written permission of the author, except for brief quotations embodied in critical reviews and certain other non-commercial uses permitted by copyright law.

**No AI training.** No part of this book may be used to train, fine-tune, evaluate, benchmark or ground any artificial intelligence or machine learning system, or be included in any dataset for such purposes, without the express prior written permission of the author. This reservation applies to all formats, including text and data mining, to the extent permitted by applicable law.

**Permitted use of templates.** Purchasers may copy and adapt the checklists, templates and tables in Part 6 and the Appendices for internal use within their own organisation. They may not be resold, republished or redistributed.

ISBN (paperback): [to be assigned]
ISBN (hardback): [to be assigned]
ISBN (eBook): [to be assigned]

First edition, 2027.

Cover design: original artwork created for this book. © 2027 Mohana Krushna Santhi.

**Trademarks.** OWASP is a trademark of the OWASP Foundation. MITRE ATLAS is a trademark of The MITRE Corporation. NIST is an agency of the U.S. Department of Commerce. ISO and IEC are trademarks of their respective organisations. Cloud Security Alliance, CSA and AICM belong to the Cloud Security Alliance. Model Context Protocol and other product names, logos and brands are the property of their respective owners. Their use in this book is for identification only and does not imply endorsement.

**Standards text.** This book cites standards by number and paraphrases their intent. It does not reproduce copyrighted standard text. Readers should obtain official copies of standards from the publishing bodies.

**Disclaimer.** This book provides general information about security and governance of artificial intelligence systems. It is not legal, regulatory, audit or investment advice. Standards, regulations and technologies described here change frequently; readers must verify current requirements before relying on them. Security testing techniques described must be used only on systems you are authorised to test. The author accepts no liability for any loss or damage arising from use of the information in this book.

**Currency.** Information is believed accurate as of December 2026. See "A Note on Fast-Moving Standards" and Appendix E.

---

## Foreword

*[Placeholder: to be written by an invited industry leader. Suggested length: 600–900 words.]*

---

## Preface: Why Security Professionals Must Own AI Security Now

A few years ago, an AI system in most organisations was a model that made a prediction: a fraud score, a recommendation, a classification. If it failed, the damage was usually limited to a wrong number.

That world has gone. Today, AI systems **read our documents, remember our conversations, call our APIs, send our emails and change our records**. They connect to hundreds of tools through protocols such as the Model Context Protocol. They work in teams of agents. And they can be persuaded, by anyone who can put text in front of them, to do things their owners never intended.

Many organisations still treat AI security as a data science problem, or a legal problem, or a problem to be solved by "a better prompt". It is none of those alone. It is a **security engineering and governance problem**, and it belongs to the people reading this book: CISOs, security engineers, application security specialists, penetration testers, auditors and risk professionals.

The good news is that you already know most of what is needed. Least privilege, defence in depth, separation of duties, input validation, authentication, logging, incident response, third-party risk: every one of these applies to AI. What has changed is **where** you apply them, and **which new attack paths** they must cover.

I wrote this book because the practitioners I work with kept asking the same questions:

- *"Which controls actually apply to a RAG system, an agent or an MCP server?"*
- *"How do I map them to ISO 27001, NIST, ISO 42001 and the EU AI Act without starting from zero?"*
- *"What exactly should I test, and what does a failure look like?"*
- *"What evidence should I ask for?"*

The answers were scattered across standards, research papers, vendor blogs and conference talks. This book brings them together in one place, organised around the components of real AI systems, and written in plain English.

Every topic follows the same path: a **simple explanation** with an everyday analogy, **how it works in practice**, the **threats** mapped to OWASP, MITRE ATLAS and NIST, and a **defensive playbook** with governance. Every component has a **Control Card** with requirements, secure configurations, test cases, audit evidence and risk wording. Part 6 gathers all of it into a reference you can use on the job.

AI is moving fast. Some of what is written here will change; I have marked the maturity of every evolving standard so you know what is settled and what is not. But the core lesson will last: **the model is not the security boundary; the system around it is.** Build that system well.

*Mohana Krushna Santhi*
*2027*

---

## How to Use This Book

### The four-part frame

Every topic in Parts 1–4 follows the same structure:

| Part | What you get |
|---|---|
| **1. Simple Breakdown** | The idea in plain English, with an everyday analogy |
| **2. Real-World Implementation** | How it works in actual systems, with diagrams |
| **3. Threat Landscape** | What can go wrong, mapped to OWASP, MITRE ATLAS and NIST AI 600-1 |
| **4. Defensive Playbook & Governance** | Controls, configurations and governance actions |

### The Layer Map

Every chapter shows where it sits on the eight-layer map:

```
 L8 GOVERNANCE & COMPLIANCE   policy, inventory, risk, audit, law
 L7 MONITORING & RESPONSE     logs, tracing, detection, incident response
 L6 IDENTITY & ACCESS         users, agents, tokens, non-human identities
 L5 AGENT & TOOL LAYER        agents, memory, tools, MCP
 L4 APPLICATION & PROMPT      prompts, guardrails, output handling
 L3 MODEL                     base and fine-tuned models, serving
 L2 DATA                      training data, RAG, vector databases
 L1 INFRASTRUCTURE & SUPPLY   compute, model hubs, dependencies
```

### Component Control Cards

Each chapter ends its main content with one or more **Component Control Cards**: top threats, a one-sentence control requirement, a secure configuration baseline (Must / Should / Nice-to-have), framework mappings, and views for the pentester 🎯, auditor 📋 and risk professional ⚖️.

### Maturity labels

Evolving standards are labelled **Stable**, **New**, **Draft**, **Beta**, **Emerging** or **In development**, so you know what is settled.

### Reading paths

| Role | Suggested path |
|---|---|
| 👔 **CISO** | Ch. 1 → 12 → 13 → 19 → 24 → 25 → 31; skim the Cheat Sheets of every chapter |
| 🛡️ **Security / platform engineer** | Ch. 1–4 → 7 → 10 → 13–18 → 20–24 → 27 (checklists H-1 to H-6) |
| 💻 **AppSec specialist** | Ch. 1 → 4 → 7 → 10 → 11 → 16 → 22 → 23 → 29 |
| 🎯 **Pentester / red teamer** | Ch. 7 → 9 → 10 → 14–17 → 21–23 → 29; use every Card's 🎯 table |
| 📋 **Auditor** | Ch. 1 → 12 → 19 → 25 → 26–28 → 30; use every Card's 📋 section |
| ⚖️ **Risk / GRC professional** | Ch. 1 → 6 → 12 → 13 → 25 → 28 → 31; use every Card's ⚖️ section |

### Icons

🎯 Pentester tip · 📋 Auditor tip · ⚖️ Risk tip · 🛡️ Engineer · 👔 CISO · 📖 Glossary box

---

## A Note on Fast-Moving Standards

AI security standards are changing faster than any other area of security. The table below shows the status of the main frameworks used in this book **as of December 2026**. Appendix E explains how to track updates.

| Framework | Version / status used in this book |
|---|---|
| OWASP Top 10 for LLM Applications | 2025 edition (stable) |
| OWASP Top 10 for Agentic Applications | 2026 edition, published 9 Dec 2025 (new) |
| OWASP MCP Top 10 | Beta |
| MITRE ATLAS | Living knowledge base (IDs checked Dec 2026) |
| NIST AI RMF | 1.0, Jan 2023 (stable) |
| NIST AI 600-1 (Generative AI Profile) | Jul 2024 (stable) |
| NIST IR 8596 (Cyber AI Profile) | Draft, Dec 2025 |
| NIST SP 800-53 | Rev. 5; AI overlays (COSAiS) in development |
| ISO/IEC 42001 | 2023 (stable) |
| ISO/IEC 27001 | 2022 (stable) |
| CSA AI Controls Matrix | v1.1 |
| EU AI Act | Regulation (EU) 2024/1689; phased application 2025–2028, as amended by the Digital Omnibus |
| Model Context Protocol specification | Revision 2026-07-28 |

Where a fact could not be confirmed against a primary source at the time of writing, the text says so. Always confirm IDs and dates before citing them in contracts, audit reports or regulatory submissions.

---

## Table of Contents

**Front Matter**: Copyright · Foreword · Preface · How to Use This Book · A Note on Fast-Moving Standards

**PART 1: AI/ML Foundations for Security Professionals**
1. The AI Stack Through a Security Lens
2. Training vs. Inference: Two Lifecycles, Two Attack Surfaces
3. Embeddings and Vector Databases
4. Retrieval-Augmented Generation (RAG)
5. Fine-Tuning and Model Customisation
6. The AI Supply Chain: Models, Datasets and Hugging Face

**PART 2: Threats to AI Systems and Their Governance**
7. Prompt Injection, Direct and Indirect
8. Data Poisoning and Model Integrity
9. Model Inversion, Extraction and Privacy Attacks
10. Sensitive Information Disclosure and Output Handling
11. Guardrails, Evaluation and AI Red Teaming
12. AI Governance Frameworks: NIST AI RMF, ISO/IEC 42001 and the EU AI Act

**PART 3: Agentic AI Security**
13. Anatomy of an AI Agent
14. Multi-Agent Systems
15. Memory Poisoning
16. Tool-Use Abuse
17. Runaway Agents and Denial-of-Wallet
18. Privilege Escalation and Identity in Non-Deterministic Workflows
19. Governing and Monitoring Agents

**PART 4: Model Context Protocol (MCP) Security**
20. MCP Architecture Through a Security Lens
21. Local vs. Remote MCP and Transport Security
22. Tool Poisoning and Rug Pulls
23. The Confused Deputy and MCP Authorization
24. Identity and Zero Trust for MCP

**PART 5: Putting It All Together**
25. Building Your AI Security Programme

**PART 6: The AI Security Control Reference**
26. How to Use the Control Reference
27. Master Control Matrix: Component × Security Layer
28. Framework Crosswalk Tables
29. 🎯 The Pentester's and Red Teamer's Guide
30. 📋 The Auditor's Guide
31. ⚖️ The Risk Professional's Guide

**Appendices**
A. Quick-Lookup Index
B. Checklists
C. Policy Templates
D. Glossary
E. Standards Version Table and How to Track Updates
F. References and Further Reading

---

## About the Author

**Mohana Krushna Santhi** is a cybersecurity professional holding the CEH, ECSA, CCSK and CISM certifications. *[Author to complete: 100–150 words on experience, specialisms and current role. Keep personal contact details off the printed page unless desired; use a professional website or LinkedIn handle.]*
