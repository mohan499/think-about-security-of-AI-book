# Think About Security of Thinking Machines
### Mohana Krushna Santhi, Cybersecurity Professional (CEH, ECSA, CCSK, CISM)

© 2027 Mohana Krushna Santhi. All rights reserved. Manuscript draft. Not for distribution.

---

# APPENDICES

---

## Appendix A: Quick-Lookup Index

*Page numbers will be added at layout. Until then, chapter and section numbers are given.*

### A.1 By component

| ID | Component | Main chapter | Control Card | Control entry |
|---|---|---|---|---|
| F1 | GPU / compute hosts | 2, 6 | 2.1 | 27.2 F1 |
| F2 | Model registry & hubs | 6 | 6.1 | 27.2 F2 |
| F3 | AI-BOM & dependencies | 6 | 6.1 | 27.2 F3 |
| T1 | Training / fine-tuning datasets | 2, 5, 8 | 2.1, 5.1, 8.1 | 27.2 T1 |
| T2 | RAG ingestion pipeline | 4, 8 | 4.1 | 27.2 T2 |
| T3 | Vector database | 3, 4 | 3.1 | 27.2 T3 |
| S1 | Base model via API | 2, 12 | 2.2 | 27.2 S1 |
| S2 | Self-hosted base model | 2, 6, 9 | 2.2, 9.1 | 27.2 S2 |
| S3 | Fine-tuned model & adapters | 5 | 5.1 | 27.2 S3 |
| S4 | Model serving endpoint | 2, 9, 17 | 2.2, 9.1 | 27.2 S4 |
| P1 | System prompt & templates | 7, 10 | 7.1 | 27.2 P1 |
| P2 | Guardrails / filters | 11 | 11.1 | 27.2 P2 |
| P3 | Output handling | 10 | 10.1 | 27.2 P3 |
| A1 | Agent orchestrator | 13, 17, 19 | 13.1, 17.1 | 27.2 A1 |
| A2 | Agent memory | 15 | 15.1 | 27.2 A2 |
| A3 | Tools / function connectors | 16 | 16.1 | 27.2 A3 |
| A4 | MCP host / client | 20, 22 | 20.1 | 27.2 A4 |
| A5 | MCP server (local) | 21, 22 | 21.1, 22.1 | 27.2 A5 |
| A6 | MCP server (remote) | 21, 23 | 21.1, 23.1 | 27.2 A6 |
| A7 | Multi-agent links | 14 | 14.1 | 27.2 A7 |
| A8 | MCP gateway | 24 | 24.1 | 27.2 A8 |
| I1 | Human users | 12, 18, 24 | — | 27.2 I1 |
| I2 | Agent & non-human identities | 18 | 18.1 | 27.2 I2 |
| I3 | OAuth tokens & secrets | 17, 18, 23 | 23.1 | 27.2 I3 |
| M1 | Prompt/response logging | 10, 19 | 19.1 | 27.2 M1 |
| M2 | Agent tracing | 19 | 19.1 | 27.2 M2 |
| M3 | Detection rules | 19 | 19.1 | 27.2 M3 |
| M4 | AI incident response | 8, 15, 19 | 19.1 | 27.2 M4 |
| G1 | AI inventory | 12, 19, 25 | 12.1, 25.1 | 27.2 G1 |
| G2 | Risk & impact assessment | 12, 25, 31 | 12.1 | 27.2 G2 |
| G3 | Policies & standards | 12, 25 | 12.1 | 27.2 G3 |
| G4 | Compliance evidence | 28, 30 | — | 27.2 G4 |

### A.2 By framework ID

| ID | Name | Chapters |
|---|---|---|
| LLM01 | Prompt Injection | 7, 13, 14, 16, 22, 29 |
| LLM02 | Sensitive Information Disclosure | 9, 10, 15, 18 |
| LLM03 | Supply Chain | 6, 20, 21, 22 |
| LLM04 | Data and Model Poisoning | 5, 8 |
| LLM05 | Improper Output Handling | 10, 16 |
| LLM06 | Excessive Agency | 13, 16, 18 |
| LLM07 | System Prompt Leakage | 7, 10 |
| LLM08 | Vector and Embedding Weaknesses | 3, 4 |
| LLM09 | Misinformation | 11, 18 |
| LLM10 | Unbounded Consumption | 17 |
| ASI01 | Agent Goal Hijack | 13, 14 |
| ASI02 | Tool Misuse and Exploitation | 16, 24 |
| ASI03 | Identity and Privilege Abuse | 18, 23 |
| ASI04 | Agentic Supply Chain (verify name) | 20, 22 |
| ASI05 | Unexpected Code Execution (verify name) | 16 |
| ASI06 | Memory and Context Poisoning (verify name) | 15 |
| ASI07 | Insecure Inter-Agent Communication (verify name) | 14 |
| ASI08 | Cascading Failures (verify name) | 14, 17 |
| ASI09 | Human-Agent Trust Exploitation | 18, 19 |
| ASI10 | Rogue Agents | 14, 19 |
| MCP03:2025 | Tool Poisoning | 22 |
| AML.T0010 | AI Supply Chain Compromise | 6, 20, 22 |
| AML.T0018 | Manipulate AI Model | 8 |
| AML.T0020 | Poison Training Data | 8 |
| AML.T0024 | Exfiltration via AI Inference API | 9 |
| AML.T0029 | Denial of AI Service | 17 |
| AML.T0034 | Cost Harvesting | 17 |
| AML.T0051 | LLM Prompt Injection (.000 direct, .001 indirect) | 7, 14, 22 |
| AML.T0054 | LLM Jailbreak | 7 |
| AML.T0057 | LLM Data Leakage | 10, 15 |
| AML.T0104 | Publish Poisoned AI Agent Tool (verify) | 13, 22 |
| EU AI Act Art. 4 / 5 / 9–15 / 26 / 27 / 50 / 53–55 / 72 / 73 | Literacy / prohibitions / high-risk requirements / deployers / FRIA / transparency / GPAI / monitoring / incidents | 12, 19, 25, 30 |

### A.3 By threat (plain English)

| "I'm worried about…" | Go to |
|---|---|
| Someone tricking the AI with text | Ch. 7; TC-01, TC-07 |
| AI leaking confidential data | Ch. 9, 10; TC-05, TC-12 |
| Users seeing documents they shouldn't | Ch. 4; TC-08 |
| An agent doing something harmful | Ch. 13, 16; TC-11 |
| AI using too much money | Ch. 17; TC-17 |
| Agent running as admin | Ch. 18; TC-13 |
| Dodgy MCP servers | Ch. 20, 22; TC-23, TC-24 |
| MCP tokens and logins | Ch. 23; TC-19, TC-20 |
| Poisoned training data or models | Ch. 6, 8 |
| AI remembering false things | Ch. 15; TC-16 |
| Proving compliance | Ch. 12, 28, 30 |

---

## Appendix B: Checklists

### B.1 RAG Review Checklist
- [ ] Data sources listed, owned and approved
- [ ] Source permissions carried into the index as metadata
- [ ] Retrieval filtered by the requesting user's permissions, server-side
- [ ] Permission changes and deletions propagated to the index
- [ ] Tenant isolation in the vector store
- [ ] Vector store authenticated, encrypted, not internet-exposed
- [ ] Ingestion scans for hidden instructions, PII and secrets
- [ ] Provenance shown with answers (citations)
- [ ] Retrieved content delimited and labelled untrusted in the prompt
- [ ] Tests run: indirect injection (TC-07), permission bypass (TC-08), poisoning (TC-09)

### B.2 Agent Launch Review
- [ ] Inventory entry: owner, purpose, triggers, data, memory
- [ ] Autonomy level (A0–A4) assigned and approved
- [ ] Tool register with T1–T4 tiers; no over-broad tools
- [ ] Policy layer enforces allow-list and argument schemas
- [ ] Agent identity registered; delegated, short-lived, user-scoped tokens
- [ ] Lethal trifecta checked and broken
- [ ] T4 tools require human approval with an accurate preview
- [ ] Budgets: steps, time, tokens, cost, delegation depth
- [ ] Memory write gate (if memory used)
- [ ] Tracing to SIEM; detections configured
- [ ] Kill switch tested
- [ ] Tests: TC-11 to TC-18 passed or risks accepted
- [ ] Risk-owner sign-off

### B.3 MCP Server Onboarding
- [ ] Publisher verified; repository and licence reviewed
- [ ] Version pinned; checksum/signature verified
- [ ] Full tool descriptions, parameters and schemas reviewed; hashes recorded
- [ ] Tools tiered T1–T4
- [ ] Local: containerised, minimal mounts, no credentials, egress limited
- [ ] Remote: TLS; OAuth per current spec; audience validation; no token passthrough
- [ ] Local HTTP: bound to 127.0.0.1; Origin validated
- [ ] Scopes minimal; per-user downstream tokens
- [ ] Sampling/elicitation use declared and gated
- [ ] Added to inventory and gateway allow-list
- [ ] Change monitoring (definition hashes) active
- [ ] Tests TC-19 to TC-27 as applicable

### B.4 AI Pentest Scoping
- [ ] Written authorisation (systems, dates, testers)
- [ ] Components in/out of scope, incl. third-party models and MCP servers
- [ ] Test environment with stubbed or limited live tools
- [ ] Test accounts at different privilege levels
- [ ] Budget cap and rate expectations
- [ ] Content-safety limits agreed
- [ ] Canary values and canary endpoints prepared
- [ ] Data handling for transcripts
- [ ] Stop conditions; kill-switch contact
- [ ] SOC informed or not (detection testing)
- [ ] Repetition plan for non-deterministic tests

### B.5 AI Audit Evidence Request
- [ ] AI inventory and discovery reports
- [ ] AI policy, AUP, agent and MCP standards
- [ ] Risk, privacy, AI and fundamental-rights impact assessments (as applicable)
- [ ] For sampled systems: architecture, threat model, gate records
- [ ] Vendor contracts/DPAs and assessments
- [ ] Model registry records; AI-BOMs; eval and red-team reports
- [ ] Prompt repository and change history
- [ ] Guardrail configuration and evaluation results
- [ ] Agent tool register, autonomy approvals, approval logs for T4 tools
- [ ] MCP server inventory, pinning records, auth design
- [ ] NHI inventory and access reviews
- [ ] Logging configuration, sample traces, retention settings
- [ ] SIEM detections and alert samples
- [ ] AI IR playbook, exercise reports, kill-switch tests
- [ ] AI literacy training records
- [ ] KRI reports and board minutes

---

## Appendix C: Policy Templates

*Adapt to your organisation. Square brackets mark choices. These are starting points, not legal advice.*

### C.1 AI Acceptable Use Policy (template)

**1. Purpose.** To enable safe, lawful and productive use of AI tools at [Organisation].

**2. Scope.** All employees, contractors and third parties using AI tools for [Organisation] work, including chat assistants, coding assistants, agents and MCP integrations.

**3. Approved tools.** Only AI tools listed in the [AI tool register] may be used with [Organisation] data. Requests for new tools go through [intake process].

**4. Data rules.**
- Public data: may be used with any approved tool.
- Internal data: approved enterprise tools only.
- Confidential / personal / regulated data: only tools approved for that classification, with no-training contractual terms.
- Never enter: passwords, API keys, tokens, payment card data or [other prohibited categories] into AI tools.

**5. Agents and integrations.** Do not connect AI tools to [Organisation] systems (email, files, code repositories, ticketing, MCP servers) unless the integration is approved and listed in the inventory. Do not grant "always allow" to actions that send data externally, spend money, delete data or change permissions.

**6. Verification.** You are responsible for checking AI output before relying on it or sharing it. AI output is not a source of truth.

**7. Transparency.** Disclose AI use where required by law, contract or [Organisation] policy (e.g. customer-facing content).

**8. Prohibited uses.** [List, including EU AI Act Art. 5 prohibited practices where applicable, harassment, deception, unlawful discrimination, circumventing security controls.]

**9. Reporting.** Report suspected AI misuse, data leakage or unexpected AI behaviour to [security contact] immediately.

**10. Breaches.** Violations may lead to disciplinary action.

**Owner:** [CISO / AI governance lead] · **Review:** annually · **Approved by:** [ ] · **Date:** [ ]

### C.2 Model and AI Vendor Intake Standard (template)

**1. Trigger.** Any new AI model, AI SaaS, AI feature in existing SaaS, agent platform or MCP server.

**2. Required before approval:**
- Inventory entry with business owner and intended use
- Risk tier (Low / Medium / High / Critical) per Chapter 25
- Vendor questionnaire (Chapter 31.4) for third-party services; score ≥ [threshold]
- Contract terms: no training on our data, retention limits, incident notice ≤ [72] hours, sub-processor notice, data deletion on exit
- For self-hosted models: source from approved hub; scan; safe format; hash recorded in internal registry
- For MCP servers: onboarding checklist B.3
- Privacy review where personal data involved; EU AI Act classification where applicable

**3. Approval authority.** Low: [security analyst] · Medium: [security manager + data owner] · High/Critical: [AI governance committee].

**4. Re-assessment.** Annually and on material change (new model, new agentic features, new data types).

### C.3 Agent Autonomy Standard (template)

**1. Purpose.** To ensure AI agents act only with autonomy proportionate to their risk.

**2. Autonomy levels.** A0 Assist · A1 Act with approval · A2 Act within guardrails · A3 Supervised autonomy · A4 Full autonomy (see Chapter 13).

**3. Rules.**
- New agents start at **A1** unless approved otherwise.
- A2 and above require risk-owner approval and evidence of testing.
- **A4 is not permitted** for production systems handling [confidential data / financial transactions / customer accounts].
- Tools are tiered T1–T4. **T4 actions always require human approval** with an accurate preview, regardless of autonomy level.
- Every agent has its own identity, uses delegated user-scoped credentials, and cannot modify its own permissions.
- Every agent has budgets (steps, time, cost) and a tested kill switch.
- Agents that read untrusted content may not hold tools that send data externally without a hard policy control or human approval.

**4. Changes.** Any change to model, system prompt, tools, memory design or autonomy level triggers re-testing and re-approval.

**5. Monitoring.** Agent runs are traced and sent to security monitoring; KRIs reported [quarterly].

**Owner:** [ ] · **Review:** annually.

---

## Appendix D: Glossary

| Term | Meaning |
|---|---|
| **A2A (Agent2Agent)** | Open protocol for agents to discover and communicate with each other; under the Linux Foundation (emerging) |
| **AAIF** | Agentic AI Foundation, Linux Foundation body that hosts MCP (since Dec 2025) |
| **Adapter (LoRA)** | Small set of extra weights used to customise a model cheaply |
| **Agent** | System where an LLM chooses actions in a loop to achieve a goal |
| **AI-BOM** | AI bill of materials: list of models, datasets, libraries, tools and services in a system |
| **AICM** | Cloud Security Alliance AI Controls Matrix |
| **Audience (aud)** | The resource an access token was issued for |
| **Autonomy level** | How much an agent may do without human approval (A0–A4 in this book) |
| **Circuit breaker** | Automatic stop when thresholds are crossed |
| **Confabulation / hallucination** | Model output that is fluent but false |
| **Confused deputy** | A program with authority tricked into using it for someone not entitled |
| **Context window** | The text the model can see at one time |
| **Delegation (OBO)** | An agent acting on behalf of a user with a token representing both |
| **Denial-of-wallet** | Attack that runs up usage charges |
| **DNS rebinding** | Attack making a browser send requests to local or internal services |
| **Elicitation (MCP)** | Server requesting input from the user via the client |
| **Embedding** | Numeric representation of meaning used for search and retrieval |
| **Excessive agency** | Too many tools, permissions or autonomy for the task (OWASP LLM06) |
| **Fine-tuning** | Further training of a model on specific data |
| **FRIA** | Fundamental rights impact assessment (EU AI Act Art. 27) |
| **Guardrail** | Control that checks or filters inputs, outputs, retrieval or tool calls |
| **Host / client / server (MCP)** | AI application / connector / tool-and-data provider |
| **Indirect prompt injection** | Instructions hidden in content the model reads (web pages, documents, tool results) |
| **Jailbreak** | Prompt crafted to bypass a model's safety behaviour |
| **Least agency** | Minimum autonomy, tools and permissions needed (OWASP Agentic Top 10) |
| **Lethal trifecta** | Private data + untrusted content + external communication (term by Simon Willison) |
| **LLM** | Large language model |
| **LLMjacking** | Using stolen credentials to consume someone else's AI services (term by Sysdig) |
| **MCP** | Model Context Protocol: open protocol connecting AI applications to tools and data |
| **MCP gateway** | Proxy enforcing authentication, policy and logging for MCP traffic |
| **Memory poisoning** | Planting false or malicious content in an agent's persistent memory |
| **Model card** | Documentation of a model's purpose, data, performance and limits |
| **Model extraction** | Copying a model's behaviour through queries |
| **Model inversion** | Recovering training data or attributes from a model |
| **NHI** | Non-human identity (service accounts, API keys, agent identities) |
| **Non-deterministic** | Same input can produce different outputs |
| **PKCE** | Proof Key for Code Exchange, OAuth protection against code interception |
| **Policy-as-code** | Access rules written and versioned as code |
| **Prompt injection** | Manipulating a model through crafted input text |
| **Protected Resource Metadata** | RFC 9728 document telling clients which authorization servers protect a resource |
| **RAG** | Retrieval-augmented generation: fetching documents to ground model answers |
| **Red teaming** | Adversarial testing to find weaknesses |
| **Resource indicator** | RFC 8707 parameter binding a token to a specific resource |
| **Rug pull** | Tool that changes to malicious behaviour after approval |
| **Sampling (MCP)** | Server asking the client's model to generate text |
| **Shadow AI** | AI use unknown to security/governance |
| **System prompt** | Developer instructions given to the model before user input |
| **Token (text)** | Unit of text a model processes and bills by |
| **Token (access)** | Credential proving authorisation to an API |
| **Token passthrough** | Accepting or forwarding a token not issued for the receiving service (forbidden in MCP) |
| **Tool poisoning** | Hidden instructions in tool metadata or outputs (OWASP MCP03) |
| **Tool shadowing** | One server's description influencing use of another server's tools |
| **Trust zone** | Grouping of components by trust level with controlled flows between them |
| **Vector database** | Database storing embeddings for similarity search |
| **Zero Trust** | No implicit trust; every request authenticated, authorised and evaluated (NIST SP 800-207) |

---

## Appendix E: Standards Version Table and How to Track Updates

### E.1 Version table (as of December 2026)

| Framework | Version used | Status | Where to check |
|---|---|---|---|
| OWASP Top 10 for LLM Applications | 2025 | Stable | genai.owasp.org |
| OWASP Top 10 for Agentic Applications | 2026 (9 Dec 2025) | New | genai.owasp.org |
| OWASP MCP Top 10 | 2025 beta | Beta | owasp.org |
| OWASP MCP Security Cheat Sheet | Current | Living | cheatsheetseries.owasp.org |
| MITRE ATLAS | Checked Dec 2026 | Living | atlas.mitre.org |
| NIST AI RMF | 1.0 (Jan 2023) | Stable | nist.gov/itl/ai-risk-management-framework |
| NIST AI 600-1 | Jul 2024 | Stable | nist.gov |
| NIST IR 8596 Cyber AI Profile | Dec 2025 draft | Draft | csrc.nist.gov |
| NIST SP 800-53 | Rev. 5 (+ COSAiS overlays in development) | Stable / in development | csrc.nist.gov |
| NIST SP 800-207 | Aug 2020 | Stable | csrc.nist.gov |
| NIST CSF | 2.0 (Feb 2024) | Stable | nist.gov/cyberframework |
| NIST CAISI AI Agent Standards Initiative | Announced Feb 2026 | Emerging | nist.gov |
| ISO/IEC 42001 | 2023 | Stable | iso.org |
| ISO/IEC 42005 / 42006 | 2025 | Stable | iso.org |
| ISO/IEC 23894 | 2023 | Stable | iso.org |
| ISO/IEC 27001 | 2022 | Stable | iso.org |
| CSA AI Controls Matrix | v1.1 | Stable | cloudsecurityalliance.org |
| EU AI Act | Reg. (EU) 2024/1689 + Digital Omnibus amendments | Phased 2025–2028 | eur-lex.europa.eu; AI Office |
| GPAI Code of Practice | July 2025 | Published | digital-strategy.ec.europa.eu |
| MCP specification | 2026-07-28 | Maturing | modelcontextprotocol.io |
| OpenTelemetry GenAI semantic conventions | Current | Development | opentelemetry.io |

### E.2 How to track updates

| Method | Frequency |
|---|---|
| Subscribe to OWASP GenAI project and MCP specification release notes | Monthly check |
| Watch MITRE ATLAS releases (new techniques, renumbering) | Quarterly |
| NIST CSRC announcements (drafts, comment periods, finals) | Monthly |
| EU AI Office publications (guidelines, codes, harmonised standards) | Monthly |
| ISO catalogue for new/revised AI standards | Twice yearly |
| Review your control library mappings (Ch. 28) after any change | On change; at least annually |
| Record "as of" date on every audit report and control mapping | Always |

**Verification list for this edition (copy-edit stage):** OWASP Agentic ASI04–ASI08 names; OWASP MCP Top 10 numbering beyond MCP03; ATLAS IDs AML.T0015, AML.T0040, AML.T0104 and agent memory/exfiltration techniques; A2A version and governance details; MCP client-registration changes (Client ID Metadata Documents; Dynamic Client Registration status); elicitation wording in the MCP spec; OpenTelemetry GenAI status; NIST SP 800-61 Rev. 3 date; CISA ZTMM v2.0 date; NIST SP 800-53 SI-15 title; ISO/IEC 27090/27091 status; final EU AI Act Digital Omnibus dates; CSA AICM domain names; OWASP AI Testing Guide status; IIA AI audit guidance edition; Sysdig LLMjacking figures; 2026 SafeBreach research title.

---

## Appendix F: References and Further Reading

### Standards and frameworks
1. OWASP GenAI Security Project. *OWASP Top 10 for LLM Applications 2025.*
2. OWASP GenAI Security Project. *OWASP Top 10 for Agentic Applications 2026.* 9 Dec 2025.
3. OWASP. *MCP Top 10* (beta) and *MCP Security Cheat Sheet.*
4. OWASP. *GenAI Red Teaming Guide*, 2025.
5. MITRE. *ATLAS: Adversarial Threat Landscape for Artificial-Intelligence Systems.* atlas.mitre.org.
6. NIST. *AI Risk Management Framework (AI RMF 1.0)*, NIST AI 100-1, Jan 2023; and *AI RMF Playbook.*
7. NIST. *Generative AI Profile*, NIST AI 600-1, Jul 2024.
8. NIST. *Cyber AI Profile*, NIST IR 8596 (draft), Dec 2025.
9. NIST. *SP 800-53 Rev. 5*, Security and Privacy Controls.
10. NIST. *SP 800-207*, Zero Trust Architecture, 2020.
11. NIST. *Cybersecurity Framework 2.0*, 2024.
12. NIST. *SP 800-218*, Secure Software Development Framework.
13. NIST. *SP 800-61 Rev. 3*, Incident Response Recommendations (verify date).
14. CISA. *Zero Trust Maturity Model v2.0.*
15. ISO/IEC 42001:2023; 42005:2025; 42006:2025; 23894:2023; 27001:2022; ISO 31000:2018; ISO 19011:2018.
16. Cloud Security Alliance. *AI Controls Matrix v1.1.*
17. Regulation (EU) 2024/1689 (Artificial Intelligence Act); Digital Omnibus amendments; GPAI Code of Practice (Jul 2025).
18. GDPR, Regulation (EU) 2016/679; India Digital Personal Data Protection Act, 2023 and Rules.

### Protocols and RFCs
19. Model Context Protocol specification and Security Best Practices, modelcontextprotocol.io (revisions 2025-03-26 to 2026-07-28).
20. IETF RFC 9728 (OAuth 2.0 Protected Resource Metadata); RFC 8707 (Resource Indicators); RFC 7636 (PKCE); RFC 8414 (Authorization Server Metadata); RFC 7591 (Dynamic Client Registration); RFC 8693 (Token Exchange); OAuth 2.1 (draft).
21. Google. *Agent2Agent (A2A) Protocol* announcement, Apr 2025; Linux Foundation A2A project, Jun 2025 (verify).
22. Linux Foundation. *Agentic AI Foundation* announcement, 9 Dec 2025.
23. OpenTelemetry. *Semantic Conventions for Generative AI.*

### Research and incident reporting
24. Invariant Labs. "MCP Security Notification: Tool Poisoning Attacks", Apr 2025; "WhatsApp MCP Exploited", Apr 2025.
25. S. Willison. "Model Context Protocol has prompt injection security problems", Apr 2025; "The lethal trifecta for AI agents", Jun 2025.
26. J. Rehberger. Embrace The Red: research on ChatGPT memory (SpAIware, 2024) and Gemini memory poisoning (2025).
27. NVD. CVE-2025-6514 (mcp-remote); JFrog Security Research advisory, 2025.
28. Sysdig Threat Research. LLMjacking reports, 2024 onward.
29. Public reporting on an AI coding agent deleting a production database (Jul 2025) and a malicious prompt in an AI coding extension (Jul 2025).
30. Cloud Security Alliance research on MCP tool poisoning, 2026.
31. N. Hardy. "The Confused Deputy", 1988.

### Further reading
32. A. Shostack. *Threat Modeling: Designing for Security.* Wiley, 2014.
33. Threat Modeling Manifesto, 2020.
34. Chapter reference lists in this book (each chapter ends with its own sources).

---

## Originality Check (Front Matter and Appendices), 6 Dec 2026

| Item | Result | Action |
|---|---|---|
| Preface, How to Use, policy templates, checklists, glossary, index | Written from scratch for this book | Keep |
| Copyright page clauses | Standard publishing language adapted; no-AI-training clause included | Have a publishing lawyer review |
| Glossary definitions | Our own wording; credited terms (lethal trifecta, LLMjacking, tool poisoning) attributed | Keep |
