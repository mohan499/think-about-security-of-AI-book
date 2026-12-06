# Book Production Notes: Style Guide & Progress Tracker

**Book:** Think About Security of Thinking Machines
**Author:** Mohana Krushna Santhi, Cybersecurity Professional (CEH, ECSA, CCSK, CISM)
**Instruction (relayed 6 Dec 2026):** the user said "write entire book, no need of my approval". Write all remaining chapters in TOC order without pausing between them, then report once at the end.
**Never put the author name in a web search or any other external request.**

## Chapter template (every chapter, in this order)
1. Header block (title, author, © 2027 line)
2. Chapter Opener: illustrator brief (FIGURE n.0), "You are here" Layer Map (L1–L8, MAIN/part markers), "What you will learn", "Who should read closely" role table (👔🛡️🎯📋⚖️), Glossary Box
3. Numbered sections, each topic using the 4-part frame: **Simple Breakdown (analogy) → Real-World Implementation → Threat Landscape (OWASP LLM 2025 / OWASP Agentic ASI / OWASP MCP / MITRE ATLAS / NIST AI 600-1 mapping table) → Defensive Playbook & Governance**
4. Role tips inside sections (🎯 Pentester tip / 📋 Auditor tip / ⚖️ Risk tip)
5. Component Control Card(s) (ASCII header box, top threats, one-sentence control requirement, secure config table with Must/Should/Nice-to-have, framework mapping table (NIST AI RMF, AI 600-1, ISO 42001, ISO 27001:2022, NIST 800-53 r5, CSA AICM v1.1, EU AI Act), 🎯 test table with "Fail looks like", 📋 evidence list + audit questions, ⚖️ risk statement + KRIs)
6. Key Takeaways & Cheat Sheet (ASCII ╔═╗ box: 5–7 takeaways, checklist, framework mapping row)
7. Coming Up in Chapter n+1
8. References
9. Figure Briefs table
10. Originality Check table

## Style rules
- Easy English: short sentences, explain each acronym the first time it appears, no maths.
- Never invent CVEs, libraries, clauses or incidents. Name incidents only if they are publicly documented, and describe them in our own words.
- Label the maturity of each standard: Stable / New / Draft-Beta, with "as of Dec 2026".
- Quotes under 15 words, credited. No copying of other authors' analogies: check each new analogy.
- ATLAS IDs confirmed so far: T0010, T0018, T0020, T0024(.000/.001/.002), T0029, T0034, T0051(.000/.001), T0054, T0057. Others: write "(re-verify)" in the originality table.
- Palette for figures: navy / cyan / amber (matches the cover).

## Key facts (verified)
- OWASP LLM Top 10 2025: LLM01 Prompt Injection, 02 Sensitive Info Disclosure, 03 Supply Chain, 04 Data & Model Poisoning, 05 Improper Output Handling, 06 Excessive Agency, 07 System Prompt Leakage, 08 Vector & Embedding Weaknesses, 09 Misinformation, 10 Unbounded Consumption
- OWASP Agentic Top 10 2026 (9 Dec 2025): ASI01 Agent Goal Hijack … ("least agency")
- OWASP MCP Top 10: beta, MCP01–MCP10:2025
- MCP spec latest 2026-07-28: stdio + Streamable HTTP (sessionless in 2026-07-28); OAuth 2.1-based auth; RFC 9728 Protected Resource Metadata required; RFC 8707 resource indicators required; token audience validation; token passthrough forbidden; Origin validation (403 on invalid)
- EU AI Act: in force 1 Aug 2024; prohibitions + AI literacy 2 Feb 2025; GPAI 2 Aug 2025; Art. 50 2 Aug 2026; Annex III high-risk 2 Dec 2027; Annex I 2 Aug 2028 (Digital Omnibus)
- NIST AI RMF 1.0 (Jan 2023); AI 600-1 (Jul 2024, 12 risks); IR 8596 Cyber AI Profile (draft, Dec 2025); COSAiS overlays (in development)
- ISO/IEC 42001:2023; 42005:2025; 42006:2025
- CSA AICM v1.1: 247 control objectives, 18 domains

## Progress
| Ch | Title | Status |
|---|---|---|
| 1 | The AI Stack Through a Security Lens | ✅ approved |
| 2 | Training vs Inference | ✅ written |
| 3 | Embeddings and Vector Databases | ✅ written |
| 4 | RAG | ✅ written |
| 5 | Fine-Tuning | ✅ written |
| 6 | AI Supply Chain | ✅ written |
| 7 | Prompt Injection | ✅ written |
| 8 | Data Poisoning | ✅ written |
| 9 | Model Inversion, Extraction, Privacy | ✅ written |
| 10 | Sensitive Info Disclosure | 10 | Sensitive Info Disclosure & Output Handling | ⏳ | Output Handling | ✅ written |
| 11 | Guardrails, Evaluation, Red Teaming | ✅ written |
| 12 | Governance Frameworks | ✅ written |
| 13 | Anatomy of an AI Agent | ✅ |
| 14 | Multi-Agent Systems | ✅ |
| 15 | Memory Poisoning | ✅ |
| 16 | Tool-Use Abuse | ✅ |
| 17 | Runaway Agents / Denial-of-Wallet | ✅ |
| 18 | Privilege Escalation & Identity | ✅ |
| 19 | Governing & Monitoring Agents | ✅ |
| 20 | MCP Architecture | ✅ |
| 21 | Local vs Remote MCP & Transport | ✅ |
| 22 | Tool Poisoning, Rug Pulls | ✅ |
| 23 | Confused Deputy & MCP Authorization | ✅ |
| 24 | IAM & Zero Trust for MCP | ✅ |
| 25 | Building Your AI Security Programme | ✅ |
| 26 | How to Use the Control Reference | ✅ |
| 27 | Master Control Matrix | ✅ |
| 28 | Framework Crosswalks | ✅ |
| 29 | Pentester's Guide | ✅ |
| 30 | Auditor's Guide | ✅ |
| 31 | Risk Professional's Guide | ✅ |
| FM/App | Front matter + Appendices A–F | ✅ |
