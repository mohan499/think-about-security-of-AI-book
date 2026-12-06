# Think About Security of Thinking Machines: A Free Practical Guide to AI, LLM, Agentic AI & MCP Security

**A practical guide to AI security and AI governance: LLM security, prompt injection, agentic AI security and Model Context Protocol (MCP) security, with controls mapped to the OWASP Top 10 for LLM Applications, MITRE ATLAS, NIST AI RMF, ISO/IEC 42001 and the EU AI Act.**

By **Mohana Krushna Santhi**, Cybersecurity Professional (CEH, ECSA, CCSK, CISM)

<img src="cover/book-cover-front.png" alt="Think About Security of Thinking Machines: AI, agentic AI and MCP security book cover" width="260">

[![Read the book](https://img.shields.io/badge/Read-free%20online-2ea44f)](#table-of-contents)
[![PDF](https://img.shields.io/badge/Download-PDF%20draft-blue)](pdf/Think-About-Security-of-Thinking-Machines-DRAFT.pdf)
[![Chapters](https://img.shields.io/badge/chapters-31-informational)](#table-of-contents)
[![Status](https://img.shields.io/badge/status-draft%20Dec%202026-orange)](#status)

## Who this book is for

Security professionals moving into **AI security**: CISOs, security architects, AppSec engineers, GRC and compliance analysts, penetration testers, red teamers, IT auditors and risk managers. You know IAM, network security, AppSec and zero trust; this book explains how **LLMs, RAG, AI agents and MCP servers** work, how they get attacked, and how to secure and govern them. No maths needed.

## What you will learn

- How **prompt injection** (direct and indirect), **data poisoning**, **model inversion** and **sensitive data disclosure** attack LLM applications, and how to defend against them
- How to secure **RAG pipelines, embeddings and vector databases**, fine-tuning and the **AI supply chain** (models, datasets, Hugging Face)
- **Agentic AI security**: memory poisoning, tool-use abuse, runaway agents and denial-of-wallet, privilege escalation and agent identity
- **MCP security**: MCP hosts, clients and servers, local vs remote MCP servers, transport security, **tool poisoning and rug pulls**, the **confused deputy** problem, OAuth authorization, IAM and zero trust for MCP
- **AI governance**: NIST AI RMF, ISO/IEC 42001, EU AI Act, and how to build an AI security programme
- A **master control matrix**, framework crosswalks, and ready-to-use guides for **AI pentesting, AI audit and AI risk management**

Every topic follows the same four steps: **plain-English breakdown → real-world implementation → threat landscape → defensive playbook & governance**, and every chapter ends with a key-takeaways cheat sheet.

## ☕ Support this book

This book is free to read. If it helped you, you can buy the author a coffee: any amount is welcome.

**UPI (India):** scan the QR code with any UPI app (Google Pay, PhonePe, Paytm, BHIM), or pay to the UPI ID **`santhimohan7@axl`**

<img src="support/upi-qr.png" alt="UPI QR code to support the book" width="220">

Starring ⭐ the repo and sharing it with colleagues helps too. Thank you!

## Table of contents

**Part 1 — AI/ML Foundations for Security Professionals**

- [Chapter 1: The AI Stack Through a Security Lens](manuscript/chapter-01-the-ai-stack-through-a-security-lens.md)
- [Chapter 2: Training vs. Inference: Two Lifecycles, Two Attack Surfaces](manuscript/chapter-02-training-vs-inference.md)
- [Chapter 3: Embeddings and Vector Databases](manuscript/chapter-03-embeddings-and-vector-databases.md)
- [Chapter 4: Retrieval-Augmented Generation (RAG)](manuscript/chapter-04-retrieval-augmented-generation.md)
- [Chapter 5: Fine-Tuning and Model Customisation](manuscript/chapter-05-fine-tuning.md)
- [Chapter 6: The AI Supply Chain: Models, Datasets and Hugging Face](manuscript/chapter-06-ai-supply-chain.md)

**Part 2 — Threats to AI Systems and Their Governance**

- [Chapter 7: Prompt Injection, Direct and Indirect](manuscript/chapter-07-prompt-injection.md)
- [Chapter 8: Data Poisoning and Model Integrity](manuscript/chapter-08-data-poisoning.md)
- [Chapter 9: Model Inversion, Extraction and Privacy Attacks](manuscript/chapter-09-model-inversion-extraction-privacy.md)
- [Chapter 10: Sensitive Information Disclosure and Output Handling](manuscript/chapter-10-sensitive-disclosure-and-output-handling.md)
- [Chapter 11: Guardrails, Evaluation and AI Red Teaming](manuscript/chapter-11-guardrails-evaluation-red-teaming.md)
- [Chapter 12: AI Governance Frameworks: NIST AI RMF, ISO/IEC 42001 and the EU AI Act](manuscript/chapter-12-ai-governance-frameworks.md)

**Part 3 — Agentic AI Security**

- [Chapter 13: Anatomy of an AI Agent](manuscript/chapter-13-anatomy-of-an-ai-agent.md)
- [Chapter 14: Multi-Agent Systems](manuscript/chapter-14-multi-agent-systems.md)
- [Chapter 15: Memory Poisoning](manuscript/chapter-15-memory-poisoning.md)
- [Chapter 16: Tool-Use Abuse](manuscript/chapter-16-tool-use-abuse.md)
- [Chapter 17: Runaway Agents and Denial-of-Wallet](manuscript/chapter-17-runaway-agents-denial-of-wallet.md)
- [Chapter 18: Privilege Escalation and Identity in Non-Deterministic Workflows](manuscript/chapter-18-privilege-escalation-and-identity.md)
- [Chapter 19: Governing and Monitoring Agents](manuscript/chapter-19-governing-and-monitoring-agents.md)

**Part 4 — Model Context Protocol (MCP) Security**

- [Chapter 20: MCP Architecture Through a Security Lens](manuscript/chapter-20-mcp-architecture.md)
- [Chapter 21: Local vs. Remote MCP and Transport Security](manuscript/chapter-21-local-vs-remote-mcp-transport.md)
- [Chapter 22: Tool Poisoning and Rug Pulls](manuscript/chapter-22-tool-poisoning-and-rug-pulls.md)
- [Chapter 23: The Confused Deputy and MCP Authorization](manuscript/chapter-23-confused-deputy-and-mcp-authorization.md)
- [Chapter 24: Identity and Zero Trust for MCP](manuscript/chapter-24-iam-and-zero-trust-for-mcp.md)

**Part 5 — Putting It All Together**

- [Chapter 25: Building Your AI Security Programme](manuscript/chapter-25-building-your-ai-security-programme.md)

**Part 6 — The AI Security Control Reference**

- [Chapter 26: How to Use the Control Reference](manuscript/chapter-26-how-to-use-the-control-reference.md)
- [Chapter 27: Master Control Matrix: Component × Security Layer](manuscript/chapter-27-master-control-matrix.md)
- [Chapter 28: Framework Crosswalk Tables](manuscript/chapter-28-framework-crosswalks.md)
- [Chapter 29: 🎯 The Pentester's and Red Teamer's Guide](manuscript/chapter-29-pentesters-guide.md)
- [Chapter 30: 📋 The Auditor's Guide](manuscript/chapter-30-auditors-guide.md)
- [Chapter 31: ⚖️ The Risk Professional's Guide](manuscript/chapter-31-risk-professionals-guide.md)

**Back matter:** [Front matter & preface](manuscript/front-matter.md) · [Appendices A–F: checklists, policy templates, glossary, references](manuscript/appendices.md)

## Status

> **Manuscript draft (December 2026).** Facts marked "verify" are still being checked against primary sources (see Appendix E.2). Not yet copy-edited. Corrections and suggestions are welcome via GitHub Issues.

## Repository layout

| Folder | What is in it |
|---|---|
| [`manuscript/`](manuscript/) | Front matter, Chapters 1–31 and Appendices A–F (Markdown) |
| [`pdf/`](pdf/) | Draft review copy of the full book as a PDF |
| [`cover/`](cover/) | Front cover (SVG and PNG) |
| [`notes/`](notes/) | Planning notes, style guide and status |

**Keywords:** AI security, LLM security, generative AI security, GenAI security, agentic AI security, AI agent security, MCP security, Model Context Protocol security, prompt injection, jailbreak, RAG security, vector database security, AI red teaming, AI governance, AI risk management, OWASP LLM Top 10, MITRE ATLAS, NIST AI RMF, ISO 42001, EU AI Act, AI compliance, AI audit.

## Copyright

Copyright © 2027 Mohana Krushna Santhi. **All rights reserved.**

This repository is public for reading only. No licence is granted to copy, redistribute, republish, sell or adapt this work, or to use it to train, fine-tune, evaluate or ground any AI or machine learning system, without the author's prior written permission. See the copyright page in [`manuscript/front-matter.md`](manuscript/front-matter.md).
