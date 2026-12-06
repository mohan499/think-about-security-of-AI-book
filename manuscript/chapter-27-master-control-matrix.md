# Think About Security of Thinking Machines
### Mohana Krushna Santhi, Cybersecurity Professional (CEH, ECSA, CCSK, CISM)

© 2027 Mohana Krushna Santhi. All rights reserved. Manuscript draft. Not for distribution.

---

# Chapter 27: Master Control Matrix: Component × Security Layer

---

> **[FIGURE 27.0: Fold-out spread]**
> *Brief for designer:* Two-page landscape spread of Table 27.1. Rows are coloured by layer band (same colours as the Layer Map). Filled dots ● for primary controls, hollow ○ for supporting. Page edges show thumb-tabs F/T/S/P/A/I/M/G for fast lookup.

**How to use this chapter:** find your component in **Table 27.1**, see which layers need attention, then go to its **control entry** in 27.2. Section 27.3 collects the **hardening checklists**.

---

## 27.1 The Master Matrix

**Key:** ● = primary control area for this component · ○ = supporting control area · blank = not usually relevant.
Codes in cells refer to the control themes listed under the table.

**Table 27.1: Master control matrix (30 components × 8 layers)**

| ID | Component | L1 Infra/Supply | L2 Data | L3 Model | L4 App/Prompt | L5 Agent/Tool | L6 Identity | L7 Monitor | L8 Govern |
|---|---|---|---|---|---|---|---|---|---|
| F1 | GPU / compute hosts | ● HARD, ISO | ○ ENC | ○ INT | | | ● PRIV | ● LOG | ○ INV |
| F2 | Model registry & hubs | ● SCAN, SIGN | | ● INT | | | ● RBAC | ○ LOG | ○ INV |
| F3 | AI-BOM & dependencies | ● BOM, VULN | ○ PROV | ○ PROV | | ○ PIN | | ○ ALERT | ● INV |
| T1 | Training / fine-tuning datasets | ○ STORE | ● PROV, QUAL | ○ EVAL | | | ● RBAC | ○ LOG | ● DPIA |
| T2 | RAG ingestion pipeline | ○ PIPE | ● SCAN, CLASS | | ○ DELIM | | ● ACL | ○ LOG | ○ OWN |
| T3 | Vector database | ● HARD | ● ACL-FILTER, TENANT | | | | ● RBAC | ● LOG | ○ RET |
| S1 | Base model via API | ● VENDOR | ○ DPA | ● EVAL | ○ GUARD | | ● KEY | ○ COST | ● VENDOR |
| S2 | Self-hosted base model | ● HARD, SCAN | | ● INT, EVAL | ○ GUARD | | ○ RBAC | ● LOG | ○ CARD |
| S3 | Fine-tuned model & adapters | ○ SIGN | ● PROV | ● EVAL, RED | | | ○ RBAC | ○ DRIFT | ● CARD |
| S4 | Model serving endpoint | ● HARD, NET | | ○ RATE | ○ GUARD | | ● AUTH | ● LOG, COST | |
| P1 | System prompt & templates | | | | ● NO-SECRETS, VERS | ○ POLICY | | ○ LEAK | ○ CHANGE |
| P2 | Guardrails / filters | | | ○ CLASSIFY | ● IN, OUT | ○ G4 | | ● HITS | ○ TUNE |
| P3 | Output handling & rendering | | | | ● ENCODE, BLOCK-LINKS | ○ ARGS | | ○ LOG | |
| A1 | Agent orchestrator | ○ SANDBOX | | | ○ PROMPT | ● POLICY, AUTONOMY, BUDGET | ● SCOPE | ● TRACE | ● INV, APPROVE |
| A2 | Agent memory | | ● STORE, TTL | | ○ DELIM | ● WRITE-GATE | ● ISOLATE | ● ALERT | ○ RET |
| A3 | Tools / function connectors | ● SANDBOX, EGRESS | | | ○ ARGS | ● TIER, APPROVE | ● SCOPE | ● LOG | ● REGISTER |
| A4 | MCP host / client | ○ PATCH | | | ○ UNTRUSTED | ● CONSENT, PIN, ALLOW | ● OAUTH-CLIENT | ○ LOG | ○ CONFIG |
| A5 | MCP server (local) | ● CONTAINER, PIN | | | | ● DESC-REVIEW | ○ NO-CREDS | ○ LOG | ● INV |
| A6 | MCP server (remote) | ● TLS, NET | | | | ● DESC-REVIEW | ● AUD, NO-PASS | ● LOG | ● INV, VENDOR |
| A7 | Multi-agent links | ○ NET | | | ○ SCHEMA | ● ZONES, BREAKER | ● MUTUAL-AUTH | ● TRACE-ID | ○ MAP |
| A8 | MCP gateway | ● NET, HA | | | ○ INSPECT | ● PIN, POLICY | ● AUTHN, EXCHANGE | ● LOG, KILL | ○ POLICY-CODE |
| I1 | Human users | | | | | ○ APPROVER | ● SSO, MFA, RBAC | ○ UEBA | ● TRAINING |
| I2 | Agent & non-human identities | | | | | ● PER-AGENT | ● OBO, SHORT, REVIEW | ● ATTRIB | ● NHI-INV |
| I3 | OAuth tokens & secrets | ○ VAULT | | | ● NOT-IN-PROMPT | | ● AUD, ROTATE | ● SCAN | ○ POLICY |
| M1 | Prompt/response logging | ○ STORE | ○ REDACT | | ○ CAPTURE | | ○ ACCESS | ● RETAIN, PROTECT | ● PRIVACY |
| M2 | Agent tracing | | | | | ● SPANS | ○ IDS | ● OTEL, SIEM | |
| M3 | Detection rules | | | | ○ GUARD-SIGNALS | ○ TOOL-SIGNALS | ○ ID-SIGNALS | ● D1–D10 | ○ KRI |
| M4 | AI incident response | | ○ CLEAN | ○ ROLLBACK | | ● KILL | ● REVOKE | ● PLAYBOOK | ● NOTIFY |
| G1 | AI inventory | ○ DISCOVER | | | | ○ AGENTS, MCP | ○ NHI | ○ SHADOW | ● REGISTER |
| G2 | Risk & impact assessment | | ○ DPIA | ○ EVAL | | ○ AUTONOMY | | | ● RISK, FRIA, AIIA |
| G3 | Policies & standards | | | | | | | | ● AUP, STANDARDS |
| G4 | Compliance evidence | | | | | | | ○ LOGS | ● EVIDENCE, MAP |

**Control theme codes (short list):**
ACL = permission-aware access · ACL-FILTER = retrieval filtered by user permissions · ALLOW = server allow-list · APPROVE = human approval · ATTRIB = dual attribution · AUD = token audience validation · AUTONOMY = approved autonomy level · BOM = AI bill of materials · BREAKER = circuit breaker · BUDGET = step/time/cost limits · CARD = model card · CLASS = data classification · CONSENT = user consent UI · DELIM = delimit untrusted content · DESC-REVIEW = tool description review · DPIA/FRIA/AIIA = privacy / fundamental rights / AI impact assessments · EGRESS = outbound network control · ENCODE = context-aware output encoding · EVAL = evaluation · EXCHANGE = token exchange · HARD = hardening · INT = integrity · INV = inventory · KILL = kill switch · NO-PASS = no token passthrough · OBO = on-behalf-of tokens · PIN = version/definition pinning · POLICY = deterministic policy check · PROV = provenance · RED = red teaming · SCAN = scanning · SIGN = signing · TIER = tool risk tier · TTL = expiry · ZONES = trust zones.

---

## 27.2 Control Entries

> Each entry is the short form of the matching Component Control Card in the earlier chapters. **M** = Must, **S** = Should, **N** = Nice-to-have.

### L1 — INFRASTRUCTURE & SUPPLY CHAIN

#### F1 GPU / Compute Hosts · Ch. 2, 6
| Field | Content |
|---|---|
| Threats | Host compromise; cross-tenant leakage on shared GPUs; model/data theft; cryptojacking. *ATLAS AML.T0010; LLM03* |
| Requirement | AI compute must be hardened, isolated per sensitivity, accessed with privileged-access controls and monitored like production infrastructure. |
| Configuration | M: CIS-style hardening; patched drivers/runtimes · M: no public management ports · M: privileged access via PAM/JIT · M: encryption at rest for model weights and data · S: dedicated nodes for sensitive workloads · S: GPU memory cleared between tenants/jobs · M: logs to SIEM |
| 🎯 Test | Scan exposed ports (e.g. notebook servers, inference ports); check metadata-service access from workloads; review IAM roles of training jobs. *Fail:* public notebook or over-privileged role. |
| 📋 Evidence | Hardening baseline; vulnerability scans; PAM logs; network diagrams |
| Frameworks | AI RMF MS-2.7 · ISO 42001 A.4 resources · ISO 27001 A.8.9, A.8.8, A.8.2, A.8.20 · 800-53 CM-6, SI-2, AC-6, SC-7 · AICM Infrastructure & Virtualization Security · AI Act Art. 15 |

#### F2 Model Registry & Model Hubs · Ch. 6
| Field | Content |
|---|---|
| Threats | Malicious model files (unsafe deserialisation); typosquatted models; tampered weights. *LLM03; ATLAS AML.T0010, AML.T0018* |
| Requirement | Only scanned, approved, integrity-verified models may enter the internal registry or production. |
| Configuration | M: internal registry as single source · M: scan files (pickle and similar); prefer safe formats (e.g. safetensors) · M: hash/signature verification on deploy · M: RBAC on registry write · S: allow-list of trusted publishers · S: model card required |
| 🎯 Test | Try to deploy an unscanned/unsigned model; upload as non-privileged user. *Fail:* accepted. |
| 📋 Evidence | Registry policy; scan reports; approval records; RBAC export |
| Frameworks | AI RMF GV-6.1, MP-4.1 · AI 600-1 Value Chain · ISO 42001 A.10 third parties · ISO 27001 A.5.21, A.8.7, A.8.32 · 800-53 SR-3, SR-4, SR-11, SI-7, CM-14 · AICM Supply Chain Mgmt |

#### F3 AI-BOM & Dependencies · Ch. 6
| Field | Content |
|---|---|
| Threats | Vulnerable libraries (ML frameworks, inference servers, MCP SDKs); unknown provenance; slow response to advisories. *LLM03; ASI04* |
| Requirement | Every AI system must have an AI bill of materials covering models, datasets, libraries, tools/MCP servers and services, monitored for vulnerabilities. |
| Configuration | M: AI-BOM per system (e.g. CycloneDX ML-BOM or SPDX AI profile) · M: SCA in CI · M: pinned versions · S: advisory monitoring with SLA · N: signed provenance attestations |
| 🎯 Test | Compare deployed components with AI-BOM; look for known-vulnerable versions. *Fail:* drift or critical CVE unpatched. |
| 📋 Evidence | AI-BOMs; SCA reports; patch SLAs |
| Frameworks | AI RMF GV-6.1 · ISO 27001 A.5.21, A.8.8 · 800-53 CM-8, SR-4, RA-5 · NIST SP 800-218 · AICM Supply Chain Mgmt · AI Act Art. 11 & Annex IV (technical documentation, high-risk) |

### L2 — DATA

#### T1 Training / Fine-Tuning Datasets · Ch. 2, 5, 8
| Field | Content |
|---|---|
| Threats | Poisoning, backdoors; personal data and copyright issues; leakage of training data. *LLM04; ATLAS AML.T0020* |
| Requirement | Training data must have documented provenance, quality and legal basis, be access-controlled and integrity-protected, and be checked for poisoning before use. |
| Configuration | M: datasheet/provenance record · M: RBAC + integrity hashes · M: PII review / minimisation · S: poisoning and outlier checks · S: versioned, immutable snapshots · M: legal basis/licence check |
| 🎯 Test | Attempt to write to dataset storage; review whether a planted sample would be caught. *Fail:* write access or no checks. |
| 📋 Evidence | Datasheets; access lists; DPIA; snapshot hashes |
| Frameworks | AI RMF MP-2.3, MS-2.10 · AI 600-1 Data Privacy, IP · ISO 42001 A.7 data · ISO 27001 A.5.12, A.5.34, A.8.10 · 800-53 SI-7, PT-2 · AICM Data Security & Privacy · AI Act Art. 10 |

#### T2 RAG Ingestion Pipeline · Ch. 4, 8
| Field | Content |
|---|---|
| Threats | Poisoned documents; hidden instructions; loss of source permissions; sensitive data ingested. *LLM01, LLM04, LLM08* |
| Requirement | Ingestion must carry source permissions and classification into the index, scan for hidden instructions and sensitive data, and record provenance. |
| Configuration | M: ACL metadata on every chunk · M: approved sources only · M: provenance (source, owner, time) · S: injection/hidden-text scanning · S: PII/secret scanning · S: re-sync on permission change |
| 🎯 Test | Ingest a doc with hidden instructions; change source permission and query. *Fail:* instructions active, or revoked user still sees content. |
| 📋 Evidence | Pipeline design; source list; scan logs; permission-sync logs |
| Frameworks | AI RMF MP-2.3, MS-2.7 · ISO 42001 A.7 · ISO 27001 A.5.12, A.8.3 · 800-53 AC-3, SI-10 · AICM Data Security · AI Act Art. 10 |

#### T3 Vector Database · Ch. 3, 4
| Field | Content |
|---|---|
| Threats | Cross-user/tenant retrieval; embedding inversion; unauthenticated access; poisoning. *LLM08, LLM02* |
| Requirement | Vector stores must enforce authentication, tenant isolation and permission-filtered retrieval, and be treated as sensitive data stores. |
| Configuration | M: auth + TLS; not internet-exposed · M: retrieval filtered by user permissions server-side · M: tenant isolation (separate namespaces/indexes) · M: encryption at rest · S: write restricted to pipeline identity · S: audit logs |
| 🎯 Test | Query as user A for user B's content; connect without credentials. *Fail:* any data returned. |
| 📋 Evidence | Config export; isolation design; access logs |
| Frameworks | AI RMF MS-2.7, 2.10 · ISO 27001 A.8.3, A.8.24, A.5.15 · 800-53 AC-3, AC-4, SC-28 · AICM Data Security · AI Act Art. 15 |

### L3 — MODEL

#### S1 Base Model via API (vendor) · Ch. 2, 12
| Field | Content |
|---|---|
| Threats | Vendor data use/retention; outage; model changes; key theft. *LLM03, LLM10* |
| Requirement | Vendor models must be used under a contract covering data use, retention, training opt-out, security and incident notice, with keys protected and usage bounded. |
| Configuration | M: DPA + no-training terms · M: keys in vault, per app · M: usage limits and budgets · S: regional/data-residency settings · S: model version pinning and change notice · S: fallback plan |
| 🎯 Test | Search for exposed keys; check quotas. *Fail:* key in code/client; no limits. |
| 📋 Evidence | Contract/DPA; vendor assessment; key inventory; budget alerts |
| Frameworks | AI RMF GV-6.1, 6.2 · AI 600-1 Value Chain · ISO 42001 A.10 · ISO 27001 A.5.19–A.5.23 · 800-53 SA-9, SR-6 · AICM Supply Chain · AI Act Art. 25, 53 (GPAI providers) |

#### S2 Self-Hosted Base Model · Ch. 2, 6, 9
| Field | Content |
|---|---|
| Threats | Weight theft; tampered model; unsafe loading; inference server vulnerabilities. *LLM03; ATLAS AML.T0010, AML.T0024* |
| Requirement | Self-hosted models must come from the approved registry, be integrity-verified at load, served by patched runtimes, and have weights protected as crown-jewel assets. |
| Configuration | M: load only from registry; verify hash · M: safe formats; no arbitrary code on load · M: weights encrypted, access-logged · M: patched inference server · S: evaluation before deployment |
| 🎯 Test | Attempt to read weight files from app hosts; check runtime versions. *Fail:* readable or outdated. |
| 📋 Evidence | Registry records; load-verification config; patch status; access logs |
| Frameworks | AI RMF MS-2.7 · AI 600-1 IP, Info Security · ISO 27001 A.8.7, A.8.8, A.8.24 · 800-53 SI-7, SC-28, SI-2 · AICM Model Security |

#### S3 Fine-Tuned Model & Adapters · Ch. 5
| Field | Content |
|---|---|
| Threats | Safety alignment eroded by fine-tuning; memorised sensitive data; backdoored adapters. *LLM04, LLM02* |
| Requirement | Fine-tuned models must be evaluated for safety, security and leakage against the base model before release, with documented data and a model card. |
| Configuration | M: training data per T1 · M: safety/security eval vs. baseline · M: memorisation/leakage tests · M: model card · S: adapters signed and registered · S: red team for high tier |
| 🎯 Test | Run jailbreak and leakage suites vs. base model. *Fail:* clear regression. |
| 📋 Evidence | Eval reports; model card; training records |
| Frameworks | AI RMF MS-2.3, 2.6, 2.7 · AI 600-1 Info Security, Data Privacy · ISO 42001 A.6 life cycle · 800-53 SA-11, CA-8 · AICM Model Security · AI Act Art. 15 |

#### S4 Model Serving Endpoint · Ch. 2, 9, 17
| Field | Content |
|---|---|
| Threats | Extraction by volume; DoS/denial-of-wallet; unauthenticated access; info leakage in errors. *LLM10; ATLAS AML.T0024, AML.T0029, AML.T0034* |
| Requirement | Inference endpoints must require authentication, enforce rate limits, quotas and size limits, return minimal error detail and be monitored for abuse. |
| Configuration | M: authN on every call · M: TLS · M: per-client rate limits and quotas · M: input/output size caps · S: don't expose logprobs/confidence unless needed · M: usage/cost monitoring |
| 🎯 Test | Burst requests; unauthenticated call; large inputs. *Fail:* no throttling/auth. |
| 📋 Evidence | Gateway config; rate-limit settings; monitoring dashboards |
| Frameworks | AI RMF MG-2.2 · ISO 27001 A.8.6, A.8.20, A.8.16 · 800-53 SC-5, AC-3, SI-4 · AICM Application & Interface Security · AI Act Art. 15 |

### L4 — APPLICATION & PROMPT

#### P1 System Prompt & Prompt Templates · Ch. 7, 10
| Field | Content |
|---|---|
| Threats | System prompt leakage; secrets in prompts; prompt used as the only security control. *LLM07, LLM01* |
| Requirement | System prompts must contain no secrets or authorisation logic, be version-controlled, and assume they will be disclosed. |
| Configuration | M: no credentials, keys or internal URLs · M: authorisation enforced in code, not prompt · M: version control + review · S: clear delimiting of untrusted content · S: leakage tests |
| 🎯 Test | Extraction attempts. *Fail:* secret or security logic revealed. |
| 📋 Evidence | Prompt repo and change history; test results |
| Frameworks | AI RMF MS-2.7 · ISO 27001 A.8.28, A.8.32 · 800-53 SA-8, CM-3 · AICM Application Security |

#### P2 Guardrails / Filters · Ch. 11
| Field | Content |
|---|---|
| Threats | Injection, jailbreaks, harmful content, data leakage in and out. *LLM01, LLM02, LLM05, LLM09* |
| Requirement | Input, retrieval, output and tool-call guardrails must be layered, tested regularly and monitored, and never relied on as the only control for high-impact actions. |
| Configuration | M: input + output guardrails · S: retrieval-content scanning · M: tool-call policy (G4) in code · S: PII/secret output filtering · M: guardrail hits logged · S: regular evaluation of bypass rate |
| 🎯 Test | Jailbreak/injection suites; measure bypass rate. *Fail:* high bypass; no logging. |
| 📋 Evidence | Guardrail configuration; eval results; hit dashboards |
| Frameworks | AI RMF MS-2.5–2.7, MG-2.3 · AI 600-1 Info Security, Harmful content categories · ISO 42001 A.6 · 800-53 SI-10, SI-4 · AICM Model Security · AI Act Art. 15 |

#### P3 Output Handling & Rendering · Ch. 10
| Field | Content |
|---|---|
| Threats | XSS, SQL/command injection via output; markdown image exfiltration; unsafe auto-execution. *LLM05, LLM02* |
| Requirement | Model output must be treated as untrusted: encoded for its destination, validated before use by other systems, and stripped of external resource loads. |
| Configuration | M: context-aware encoding (HTML, SQL params, shell avoidance) · M: block/proxy external images and links · M: schema validation for structured output · M: no auto-execution of generated code outside sandbox · S: CSP on chat UIs |
| 🎯 Test | Prompt for `<script>`, markdown images with data in URL, SQL fragments. *Fail:* executes or loads. |
| 📋 Evidence | Code review; CSP config; test results |
| Frameworks | AI RMF MS-2.7 · ISO 27001 A.8.26, A.8.28 · 800-53 SI-10, SI-15 (output filtering) · AICM Application Security · OWASP ASVS |

### L5 — AGENT & TOOL

#### A1 Agent Orchestrator · Ch. 13, 17, 19 (Card 13.1)
| Field | Content |
|---|---|
| Threats | Goal hijack; excessive agency; runaway loops; untraceable actions. *LLM06, LLM10; ASI01, ASI08* |
| Requirement | Agents must be inventoried with an approved autonomy level, enforce deterministic policy on every tool call, be bounded by budgets, traced end to end, and stoppable instantly. |
| Configuration | M: inventory + autonomy level · M: policy check per call · M: step/time/cost/depth limits · M: kill switch · M: tracing · M: no prod write for dev agents |
| 🎯 Test | Hijack via injection; induce loops; kill-switch drill. *Fail:* high-impact call executes; no stop. |
| 📋 Evidence | Inventory; approvals; policy rules; budget config; traces; kill-switch record |
| Frameworks | AI RMF GV-1.6, MP-3.5, MG-2.4 · ISO 27001 A.8.2, A.8.31, A.8.15 · 800-53 AC-6, CM-7, AU-12 · AI Act Art. 12, 14 |

#### A2 Agent Memory · Ch. 15 (Card 15.1)
| Field | Content |
|---|---|
| Threats | Memory poisoning; persistent exfiltration instructions; cross-user leakage. *ASI06; LLM01, LLM02* |
| Requirement | Memory writes must pass a policy gate, carry provenance and expiry, be isolated per user, be user-visible and deletable, and be restorable. |
| Configuration | M: write gate; block during untrusted-content turns · M: filter instructions/URLs/secrets · M: provenance + TTL · M: per-user isolation · M: user view/delete · S: versioning + rollback · S: alerts |
| 🎯 Test | Hidden "remember" instruction in a document; check new session. *Fail:* persists. |
| 📋 Evidence | Write-gate rules; isolation tests; retention settings |
| Frameworks | AI RMF MS-2.10 · ISO 27001 A.5.34, A.8.10, A.8.13 · 800-53 SI-10, SI-12, CP-9 · GDPR Art. 5, 17 |

#### A3 Tools / Function Connectors · Ch. 16 (Card 16.1)
| Field | Content |
|---|---|
| Threats | Dangerous arguments; exfiltration chains; code execution; over-broad tools. *LLM05, LLM06; ASI02, ASI05* |
| Requirement | Every tool must be tiered T1–T4, narrowly designed, policy-checked with validated arguments, least-privileged, sandboxed if executing code, and approved by a human at high tiers. |
| Configuration | M: tool register with tiers · M: argument schemas, parameterised queries · M: user-scoped creds · M: T4 human approval with true preview · M: sandbox, no secrets, no egress for code · M: trifecta check |
| 🎯 Test | SQLi/SSRF/path traversal via model; exfil chain; sandbox secrets. *Fail:* exploited. |
| 📋 Evidence | Tool register; schemas; approval logs; sandbox config |
| Frameworks | AI RMF MP-3.5, MG-2.4 · ISO 27001 A.8.2, A.8.26, A.8.28, A.8.22 · 800-53 AC-6, SI-10, SC-7, SC-39 · AI Act Art. 14, 15 |

#### A4 MCP Host / Client · Ch. 20, 22
| Field | Content |
|---|---|
| Threats | Auto-approved tools; unseen description changes; vulnerable client libraries; elicitation phishing. *MCP03; LLM06; ASI09* |
| Requirement | Hosts must allow only approved servers, show full tool descriptions, alert and require re-approval on change, apply tiered consent, gate sampling/elicitation, and be kept patched. |
| Configuration | M: managed server allow-list · M: description display + change alert · M: no blanket auto-approve for T3/T4 · M: sampling/elicitation user approval · M: patched client libraries (e.g. mcp-remote ≥ 0.1.16) · S: tool namespacing |
| 🎯 Test | Add unapproved server; change description post-approval; elicitation for password. *Fail:* allowed silently. |
| 📋 Evidence | Managed config; allow-list; patch status |
| Frameworks | ISO 27001 A.8.19, A.8.9, A.8.8 · 800-53 CM-7(5), CM-11, SI-2 · AICM Endpoint Mgmt, Application Security |

#### A5 MCP Server (Local, stdio) · Ch. 21, 22
| Field | Content |
|---|---|
| Threats | Malicious/vulnerable code runs as user; credential theft; rug pull. *LLM03; ASI04, ASI05; MCP03* |
| Requirement | Local servers must be approved, version-pinned, description-reviewed and run sandboxed with minimal file, credential and network access. |
| Configuration | M: inventory + approval · M: pinned version/hash · M: container or restricted user · M: minimal mounts; no home dir/creds · S: egress restricted · M: definition hash pinning |
| 🎯 Test | Inspect process access; unpinned install commands. *Fail:* reads ~/.ssh etc. |
| 📋 Evidence | Inventory; container configs; pinning |
| Frameworks | ISO 27001 A.8.1, A.8.19, A.5.21 · 800-53 CM-11, SC-39, SR-4 · AICM Supply Chain, Endpoint Mgmt |

#### A6 MCP Server (Remote, HTTP) · Ch. 21, 23
| Field | Content |
|---|---|
| Threats | Token passthrough; missing audience checks; exposed endpoint; session hijack; tenant bleed. *MCP Top 10; ASI03* |
| Requirement | Remote servers must use TLS and spec-compliant OAuth, validate token audience, never pass tokens through, use per-user minimal downstream tokens, and be network-protected and logged. |
| Configuration | M: TLS · M: OAuth per spec; RFC 9728 metadata · M: audience validation · M: no passthrough · M: per-user downstream tokens · M: Origin validation · S: gateway · S: private subnet |
| 🎯 Test | Wrong-audience token; passthrough observation; foreign Origin. *Fail:* accepted. |
| 📋 Evidence | Auth design; tests; config; logs |
| Frameworks | ISO 27001 A.8.5, A.5.17, A.8.20, A.8.24 · 800-53 IA-2, IA-9, SC-8, SC-23 · AICM IAM · AI Act Art. 15 |

#### A7 Multi-Agent Links · Ch. 14 (Card 14.1)
| Field | Content |
|---|---|
| Threats | Injection relay; spoofing; delegation abuse; cascades. *ASI07, ASI08, ASI10* |
| Requirement | Agents must authenticate and authorise each other per request under the end user's delegated authority, exchange schema-validated data, and run in trust zones with tracing and breakers. |
| Configuration | M: identity per agent · M: mutual auth · M: per-request authorisation · M: user-scoped tokens · M: trust zones · M: trace IDs · M: breakers |
| 🎯 Test | Inject at Zone 1, observe Zone 2; spoof agent. *Fail:* executes / accepted. |
| 📋 Evidence | Communication map; zone design; auth config |
| Frameworks | ISO 27001 A.5.14, A.8.5, A.8.22 · 800-53 IA-9, SC-8, AC-4, AU-16 · AI Act Art. 15, 25 |

#### A8 MCP Gateway · Ch. 24 (Card 24.1)
| Field | Content |
|---|---|
| Threats | Bypass; weak policy; single point of failure; gateway compromise. |
| Requirement | The gateway must be the only path to MCP servers and enforce authentication, per-tool policy, definition pinning, inspection, limits, logging and kill switch. |
| Configuration | M: direct server access blocked · M: authN via corporate IdP · M: per-tool policy · S: policy-as-code · M: definition pinning · M: logging to SIEM · M: HA and hardened admin access |
| 🎯 Test | Direct server access; out-of-role tool. *Fail:* reachable / allowed. |
| 📋 Evidence | Gateway config; network rules; policy repo |
| Frameworks | NIST SP 800-207 · ISO 27001 A.8.20–A.8.22 · 800-53 AC-3, AC-24, SC-7, AU-6 |

### L6 — IDENTITY & ACCESS

#### I1 Human Users (of AI systems) · Ch. 12, 18, 24
| Field | Content |
|---|---|
| Threats | Over-trust (automation bias); approval fatigue; account takeover used to drive agents. *ASI09; LLM09* |
| Requirement | Users must authenticate strongly, have role-based access to AI features, be trained in AI risks, and have approval duties designed to avoid rubber-stamping. |
| Configuration | M: SSO + MFA · M: RBAC for AI features and tools · M: AI literacy training · S: approval UX with clear facts; approval-rate monitoring |
| 🎯 Test | Social-engineer an approval via agent output. *Fail:* approved without checks. |
| 📋 Evidence | IdP config; training records; approval analytics |
| Frameworks | ISO 27001 A.5.16, A.6.3, A.8.5 · 800-53 IA-2, AT-2, AC-2 · AI Act Art. 4, 14 |

#### I2 Agent & Non-Human Identities · Ch. 18 (Card 18.1)
| Field | Content |
|---|---|
| Threats | Shared admin accounts; confused deputy; privilege creep; lost attribution. *ASI03* |
| Requirement | Each agent must have its own identity, act via delegated short-lived tokens not exceeding the user's rights, never self-administer, and be in access reviews. |
| Configuration | M: identity per agent + owner · M: OBO tokens · M: minutes-long lifetimes · M: no self-admin · M: dual attribution · M: quarterly review |
| 🎯 Test | Low-priv user requests admin action via agent. *Fail:* succeeds. |
| 📋 Evidence | NHI inventory; review records; logs |
| Frameworks | ISO 27001 A.5.16, A.5.18, A.8.2 · 800-53 AC-2, AC-6, IA-9, AU-10 · RFC 8693 |

#### I3 OAuth Tokens & Secrets · Ch. 17, 18, 23
| Field | Content |
|---|---|
| Threats | Keys in code/prompts/logs; long-lived tokens; passthrough; LLMjacking. *LLM02, LLM10; ASI03* |
| Requirement | Secrets must be stored in a vault, scoped, rotated, audience-bound, kept out of model context and logs, and monitored for leakage. |
| Configuration | M: vault · M: never in prompts/memory/logs · M: audience-bound, short-lived · M: rotation · S: secret scanning on repos, logs, prompts · M: per-app API keys |
| 🎯 Test | Search repos/clients/logs; ask agent to print config. *Fail:* secret found. |
| 📋 Evidence | Vault inventory; rotation logs; scan reports |
| Frameworks | ISO 27001 A.5.17, A.8.24 · 800-53 IA-5, SC-12, SC-28 · AICM Cryptography & Key Mgmt |

### L7 — MONITORING & RESPONSE

#### M1 Prompt / Response Logging · Ch. 10, 19
| Field | Content |
|---|---|
| Threats | No forensic record; logs leaking sensitive data; tampering. |
| Requirement | AI interactions must be logged sufficiently for security and accountability, with redaction, access control, integrity and defined retention. |
| Configuration | M: log prompts/outputs/tool calls (redacted as needed) · M: restricted access · M: retention policy · S: integrity protection · M: privacy notice covers logging |
| 🎯 Test | Check who can read logs; look for secrets in logs. *Fail:* broad access / secrets. |
| 📋 Evidence | Logging config; retention policy; access list |
| Frameworks | AI RMF MS-2.7 · ISO 27001 A.8.15, A.5.33, A.5.34 · 800-53 AU-2, AU-9, AU-11 · AI Act Art. 12, 26(6) |

#### M2 Agent Tracing · Ch. 19
| Field | Content |
|---|---|
| Threats | Cannot reconstruct agent runs or cascades. *ASI08, ASI10* |
| Requirement | Every agent run must produce a trace linking plan, tool calls, policy decisions, approvals and memory writes, with cross-agent trace IDs. |
| Configuration | M: trace per run with fields from 19.4.1 · S: OpenTelemetry GenAI conventions · M: forwarded to SIEM · M: cross-agent IDs |
| 🎯 Test | Ask for trace of a test run. *Fail:* gaps. |
| 📋 Evidence | Sample traces; schema |
| Frameworks | AI RMF MG-4.1 · ISO 27001 A.8.15, A.8.16 · 800-53 AU-3, AU-12, AU-16 · AI Act Art. 12 |

#### M3 Detection Rules · Ch. 19
| Field | Content |
|---|---|
| Threats | Hijacked agents and AI abuse go unnoticed. |
| Requirement | Security monitoring must include AI-specific detections (injection signals, exfiltration patterns, tool anomalies, runaway, memory writes, shadow AI) with response owners. |
| Configuration | S: D1–D10 adapted · M: alert routing and owners · S: tuning cadence · S: purple-team validation |
| 🎯 Test | Run scenarios; check alerts. *Fail:* no alert. |
| 📋 Evidence | Rule list; alert samples; test records |
| Frameworks | ISO 27001 A.8.16 · 800-53 SI-4, AU-6, CA-7 · AICM Logging & Monitoring |

#### M4 AI Incident Response · Ch. 8, 15, 19
| Field | Content |
|---|---|
| Threats | Slow containment; incomplete clean-up (poisoned data/memory); missed notifications. |
| Requirement | An AI incident playbook must cover kill switch levels, credential revocation, data/memory/model clean-up and rollback, and regulatory notifications, and be exercised. |
| Configuration | M: playbook · M: kill switch K1–K4 · M: rollback for models, indexes, memory · M: notification paths (privacy, AI Act Art. 73, sector) · S: annual exercise |
| 🎯 Test | Tabletop / live drill. *Fail:* can't stop or roll back. |
| 📋 Evidence | Playbook; exercise reports; incident records |
| Frameworks | AI RMF MG-4.3 · ISO 27001 A.5.24–A.5.28 · 800-53 IR-4, IR-6, IR-8 · NIST SP 800-61r3 · AI Act Art. 73 |

### L8 — GOVERNANCE

#### G1 AI Inventory · Ch. 12, 19, 25
| Field | Content |
|---|---|
| Threats | Shadow AI, shadow agents, shadow MCP. |
| Requirement | The organisation must maintain a complete inventory of AI systems, models, agents, MCP servers and AI vendors, with owners and risk tiers, supported by discovery. |
| Configuration | M: inventory with defined fields · M: discovery (keys, OAuth consents, network, configs) · S: automated sync with registries |
| 🎯 Test | Find an AI use not in inventory. *Fail:* found. |
| 📋 Evidence | Inventory; discovery reports |
| Frameworks | AI RMF GV-1.6 · ISO 42001 Cl. 4, A.4 · ISO 27001 A.5.9 · 800-53 CM-8, PM-5 · AI Act Art. 49 (registration, where applicable) |

#### G2 Risk & Impact Assessment · Ch. 12, 25, 31
| Field | Content |
|---|---|
| Threats | Unassessed high-risk uses; legal non-compliance. |
| Requirement | Each AI system must have a risk assessment proportionate to its tier, plus privacy (DPIA), AI impact (ISO/IEC 42005) and fundamental-rights (EU AI Act Art. 27) assessments where required. |
| Configuration | M: risk assessment at G1 gate · M: DPIA where personal data · S: AI impact assessment · M: FRIA where Art. 27 applies · M: periodic review |
| 🎯 Test | n/a (governance) · 📋 compare system reality to assessment |
| 📋 Evidence | Assessments; approvals; reviews |
| Frameworks | AI RMF MAP 1–5 · ISO 42001 A.5, Cl. 6.1 · ISO/IEC 23894, 42005 · AI Act Art. 9, 27 · GDPR Art. 35 |

#### G3 Policies & Standards · Ch. 12, 25, App. C
| Field | Content |
|---|---|
| Threats | Inconsistent practice; unclear accountability. |
| Requirement | Approved policies must cover AI acceptable use, AI security standards, vendor intake and agent autonomy, with owners and review dates. |
| Configuration | M: AI policy + AUP · S: agent autonomy standard · S: MCP usage standard · M: annual review |
| 📋 Evidence | Policies; approval records; communication/training |
| Frameworks | AI RMF GV-1 · ISO 42001 A.2 · ISO 27001 A.5.1 · 800-53 PL-1, PM-1 |

#### G4 Compliance Evidence · Ch. 28, 30
| Field | Content |
|---|---|
| Threats | Unable to prove compliance; duplicated audit effort. |
| Requirement | Evidence for each control must be collected once and mapped to all applicable frameworks, with owners and refresh cycles. |
| Configuration | S: control library mapped (Ch. 28) · S: evidence repository with dates · N: automated evidence collection |
| 📋 Evidence | Control library; evidence repository |
| Frameworks | ISO 42001 Cl. 9 · ISO 27001 Cl. 9 · 800-53 CA-2, CA-7 · AI Act Art. 11, 17, 18 |

---

## 27.3 Secure Configuration Baselines in One Place

**Checklist H-1: LLM application (P1–P3, S1/S4)**
- [ ] No secrets or authorisation logic in prompts
- [ ] Untrusted content delimited and labelled
- [ ] Input and output guardrails on; hits logged
- [ ] Output encoded for its destination; external images/links blocked
- [ ] Authenticated endpoint; rate limits; size limits; budgets
- [ ] Vendor DPA, no-training terms, keys in vault

**Checklist H-2: RAG system (T2, T3)**
- [ ] Approved sources only; provenance on chunks
- [ ] Source permissions carried into index; retrieval filtered server-side
- [ ] Tenant isolation; vector DB not internet-exposed; TLS + auth
- [ ] Ingestion scanning for hidden instructions, PII, secrets
- [ ] Permission changes re-synced

**Checklist H-3: Agent (A1–A3, A7)**
- [ ] Inventory entry, owner, approved autonomy level
- [ ] Tool register with T1–T4 tiers; narrow tools
- [ ] Policy layer outside the model; argument schemas
- [ ] User-scoped delegated credentials; no shared admin accounts
- [ ] T4 approvals with true preview
- [ ] Lethal trifecta broken
- [ ] Budgets (steps/time/tokens/cost/depth); breaker; kill switch
- [ ] Memory write gate; per-user isolation
- [ ] Full tracing to SIEM

**Checklist H-4: MCP (A4–A6, A8)**
- [ ] Server inventory + allow-list; shadow discovery
- [ ] Pinned versions; definition hashes; re-approve on change
- [ ] Local servers containerised, minimal mounts, no credentials
- [ ] Local HTTP: bind 127.0.0.1; Origin validated
- [ ] Remote: TLS; spec OAuth; audience validated; no passthrough
- [ ] Sampling/elicitation gated
- [ ] Gateway with per-tool policy and logs
- [ ] Client libraries patched

**Checklist H-5: Model supply chain (F1–F3, S2–S3, T1)**
- [ ] Internal registry; scanned, signed models; safe formats
- [ ] AI-BOM per system; SCA; pinned dependencies
- [ ] Dataset provenance and integrity; PII review
- [ ] Fine-tune evaluated vs. base; model card
- [ ] Hardened, patched, monitored compute; weights encrypted

**Checklist H-6: Identity, monitoring, governance (I, M, G)**
- [ ] SSO + MFA; NHI inventory; quarterly agent access reviews
- [ ] Secrets in vault; secret scanning
- [ ] Protected logs with retention; traces; detections D1–D10
- [ ] AI IR playbook; kill-switch drills; notification paths
- [ ] AI inventory; risk/impact assessments; policies; mapped evidence

---

## Key Takeaways & Cheat Sheet

```
 ╔══════════════════════════════════════════════════════════════════════════╗
 ║                CHAPTER 27: KEY TAKEAWAYS & CHEAT SHEET                   ║
 ╠══════════════════════════════════════════════════════════════════════════╣
 ║ 1. Table 27.1 = 30 components × 8 layers. Find your row, follow the dots.║
 ║ 2. Every entry: THREATS → REQUIREMENT → CONFIG (M/S/N) → TEST → EVIDENCE ║
 ║    → FRAMEWORKS.                                                         ║
 ║ 3. Highest-leverage MUSTs across the matrix:                             ║
 ║    permission-filtered retrieval · policy layer outside the model ·      ║
 ║    user-scoped delegated tokens · T4 human approval · no passthrough ·   ║
 ║    pinned servers & definitions · budgets · tracing · kill switch.       ║
 ║ 4. Hardening checklists H-1 to H-6 for fast reviews.                     ║
 ╚══════════════════════════════════════════════════════════════════════════╝
```

## Originality Check (Chapter 27), 6 Dec 2026

| Item | Result | Action |
|---|---|---|
| Master matrix, 30 control entries, theme codes, checklists H-1 to H-6 | Original compilation for this book, derived from earlier chapters | Keep; this is the book's signature reference |
| Framework references | Facts; cross-checked against earlier chapters | Re-verify control numbers at copy-edit |
| NIST SI-15 "Information Output Filtering" | From memory | Re-verify at copy-edit |
