# Think About Security of Thinking Machines
### Mohana Krushna Santhi, Cybersecurity Professional (CEH, ECSA, CCSK, CISM)

© 2027 Mohana Krushna Santhi. All rights reserved. Manuscript draft. Not for distribution.

---

# PART 1 — AI/ML FOUNDATIONS FOR SECURITY PROFESSIONALS

# Chapter 1: The AI Stack Through a Security Lens

---

## Chapter Opener

> **[FIGURE 1.0: Chapter illustration]**
> *Brief for illustrator:* A security professional with a torch stands at the doorway of a building drawn as a cutaway. Each floor is one layer of an AI system (servers in the basement, a library of documents above it, a glowing "brain" in the middle, robots with toolboxes above that, and a control room at the top). Some doors are locked, and some are open with small question marks. Caption: *"Before you can secure it, you have to see every floor."*

**You are here on the Layer Map:** This chapter is the full tour. It touches **all eight layers** briefly, and later chapters go deep on each one.

```
 ┌─────────────────────────────────────────────┐
 │ L8 GOVERNANCE & COMPLIANCE        ◀── tour  │
 │ L7 MONITORING & RESPONSE          ◀── tour  │
 │ L6 IDENTITY & ACCESS              ◀── tour  │
 │ L5 AGENT & TOOL LAYER             ◀── tour  │
 │ L4 APPLICATION & PROMPT           ◀── tour  │
 │ L3 MODEL LAYER                    ◀── tour  │
 │ L2 DATA LAYER                     ◀── tour  │
 │ L1 INFRASTRUCTURE & SUPPLY CHAIN  ◀── tour  │
 └─────────────────────────────────────────────┘
```

**What you will learn in this chapter**

- The basic AI words (AI, ML, deep learning, generative AI, LLM) in plain English, and why the difference matters for security.
- The five building blocks of every LLM application: **model, prompt, context, tools and output**.
- Where the **trust boundaries** are, and why the prompt itself is one.
- Which security ideas you already know still work, and what really changes.
- A first map of the frameworks used throughout this book: **OWASP, MITRE ATLAS, NIST AI RMF, ISO/IEC 42001 and the EU AI Act**.

**Who should read this chapter closely**

| Role | Why |
|---|---|
| 👔 CISO | Gives you the vocabulary and the "big picture" to brief your board |
| 🛡️ Engineer / AppSec | Shows where AI breaks the assumptions behind your current controls |
| 🎯 Pentester | Shows you the new attack surface before Part 2 shows you how to test it |
| 📋 Auditor | Tells you what an "AI system" is, so you can scope an audit |
| ⚖️ Risk / GRC | Gives you the components you will list in your AI risk register |

> **📖 Glossary Box: words used in this chapter**
> - **Model:** the trained "brain" file that turns an input into an output.
> - **Parameters (weights):** the numbers inside a model that were learned during training. Large models have billions of them.
> - **Token:** a small piece of text (often part of a word) that a language model reads and writes. Models count and bill by tokens.
> - **Prompt:** the text (and sometimes images or files) sent to the model.
> - **System prompt:** hidden instructions from the application owner that tell the model how to behave.
> - **Context window:** the maximum amount of text the model can "see" at one time.
> - **Inference:** using a trained model to produce an answer.
> - **Hallucination:** a confident answer that is false.
> - **Trust boundary:** a line where data passes from a less trusted area to a more trusted one, so it must be checked.

---

## 1.1 AI, ML, Deep Learning, Generative AI and LLMs: The Words Without the Hype

### 1.1.1 Simple Breakdown

Think of these terms as **nesting boxes**, like a set of Russian dolls. Each one sits inside the one before.

```
 ┌───────────────────────────────────────────────────────────┐
 │ ARTIFICIAL INTELLIGENCE (AI)                              │
 │ Any computer system that does tasks we link to human      │
 │ thinking: deciding, recognising, predicting, writing.     │
 │  ┌─────────────────────────────────────────────────────┐  │
 │  │ MACHINE LEARNING (ML)                               │  │
 │  │ AI that learns patterns from examples (data)        │  │
 │  │ instead of following hand-written rules.            │  │
 │  │  ┌───────────────────────────────────────────────┐  │  │
 │  │  │ DEEP LEARNING                                 │  │  │
 │  │  │ ML using large "neural networks" with many    │  │  │
 │  │  │ layers. Good with images, sound and language. │  │  │
 │  │  │  ┌─────────────────────────────────────────┐  │  │  │
 │  │  │  │ GENERATIVE AI                           │  │  │  │
 │  │  │  │ Deep learning that CREATES new content: │  │  │  │
 │  │  │  │ text, images, code, audio, video.       │  │  │  │
 │  │  │  │  ┌───────────────────────────────────┐  │  │  │  │
 │  │  │  │  │ LARGE LANGUAGE MODELS (LLMs)      │  │  │  │  │
 │  │  │  │  │ Generative AI trained on huge     │  │  │  │  │
 │  │  │  │  │ amounts of text; reads and writes │  │  │  │  │
 │  │  │  │  │ human language and code.          │  │  │  │  │
 │  │  │  │  └───────────────────────────────────┘  │  │  │  │
 │  │  │  └─────────────────────────────────────────┘  │  │  │
 │  │  └───────────────────────────────────────────────┘  │  │
 │  └─────────────────────────────────────────────────────┘  │
 └───────────────────────────────────────────────────────────┘
          Figure 1.1: The nesting boxes of AI
```

**An everyday analogy.** Imagine three ways to sort your post:

- **Old-style software (rules):** you write a rule: "If the envelope says *Bank*, put it in the Finance tray." It does exactly what you wrote, nothing more.
- **Machine learning:** you show the computer 10,000 sorted envelopes, and it *learns* the pattern by itself, including patterns you never wrote down.
- **Generative AI / LLM:** besides sorting the post, it can *write a reply to every letter*, in your style.

The security lesson is in that list. **Rules can be audited line by line. Learned behaviour cannot.** You can read every rule in a firewall. You cannot read a "rule" inside a model with billions of parameters. That one fact changes how we test, audit and govern.

### 1.1.2 Real-World Implementation

In your organisation, "AI" usually shows up in one of these forms:

| Form | Everyday example | Who usually owns it |
|---|---|---|
| **Predictive ML** (classic) | Fraud scoring, spam filtering, credit decisions, demand forecasting | Data science team |
| **AI features inside SaaS** | AI writing help in email, AI summaries in a CRM, meeting transcription | Business teams, IT procurement |
| **Public chatbots used by staff** | Employees pasting text into a public AI assistant | Often nobody ("shadow AI") |
| **Internal LLM applications** | HR policy assistant, customer support bot, code assistant | Engineering / product |
| **AI agents** | A system that reads tickets, decides what to do and acts through tools | Engineering / automation teams |
| **AI connected to tools by MCP** | An assistant that can read your files, query a database or open pull requests | Developers, often set up on their own laptops |

Most modern LLM applications are **not built from scratch**. A typical company:

1. **Rents** a model from a provider through an API, or **downloads** an open-weight model and hosts it.
2. **Wraps** it with its own instructions (the system prompt), data (documents, databases) and tools (APIs).
3. **Exposes** it to users through a chat window, an app feature or an automated workflow.

So the "AI system" you must secure is mostly **ordinary software, plus a model in the middle that behaves in unusual ways**.

### 1.1.3 Threat Landscape

Getting the words wrong is itself a risk:

- **Scoping risk.** If your policy says "AI" but means only chatbots, you will miss the fraud model, the SaaS AI features and the developer's MCP servers. Auditors call this an **incomplete inventory**.
- **Shadow AI.** Staff use public AI tools with company data. A widely reported example: in 2023, engineers at a large electronics company pasted confidential source code into a public chatbot, and the company then restricted staff use of such tools. This maps to **OWASP LLM02:2025 Sensitive Information Disclosure**.
- **"AI-washing" by vendors.** A product may claim to use AI when it does not, or may hide that it does. Either way, your risk assessment is wrong.

| Framework | Where this topic shows up |
|---|---|
| NIST AI RMF | **GOVERN** (policies, roles, inventory) and **MAP** (understanding context and what the system is) |
| ISO/IEC 42001 | Clause 4 (context and scope of the AI management system), Annex A controls on AI policy and AI system resources |
| EU AI Act | Article 3 definition of an "AI system", which decides whether the law applies at all |

### 1.1.4 Defensive Playbook & Governance

1. **Write one definition** of "AI system" for your organisation and put it in policy. Base it on a recognised definition (for example the OECD or EU AI Act definition) so it matches regulators.
2. **Build an AI inventory**, a list of every AI system, including SaaS features and developer tools. For each entry, record the owner, purpose, model used, data used, users, and whether it can take actions.
3. **Classify each entry** by type (predictive, generative, agentic) and risk tier. Later chapters give you a scoring method.
4. **Publish an acceptable-use rule** for public AI tools: what data may and may not go in.

> **🎯 Pentester tip:** During recon, look for AI you were not told about: chat widgets, `/chat` or `/completions` style API routes, AI features in staff tools. Unlisted AI is often unprotected AI.
>
> **📋 Auditor tip:** Ask for the AI inventory first. If one does not exist, that is your first finding. It maps to NIST AI RMF GOVERN 1.6 (an inventory of AI systems) and to the asset-inventory controls in ISO/IEC 27001:2022 (A.5.9).

---

## 1.2 The LLM Application Stack: Model, Prompt, Context, Tools, Output

### 1.2.1 Simple Breakdown

**Analogy: a restaurant kitchen.**

| Kitchen | LLM application | What it means |
|---|---|---|
| The **chef** | The **model** | Skilled, fast and creative, but does whatever the order ticket seems to ask |
| The **order ticket** | The **prompt** (system prompt + user message) | The instructions for this dish |
| The **pantry** | The **context** (documents, chat history, search results) | Ingredients the chef can use right now |
| The **kitchen appliances** | The **tools** (APIs, databases, code runners, MCP servers) | Things that let the chef *do* something beyond talking |
| The **plate sent to the table** | The **output** | What leaves the kitchen and reaches the customer, or another system |

A good restaurant does not trust the chef alone. It checks the ingredients coming in, controls who can write order tickets, locks dangerous appliances, and checks plates before they leave. **That is exactly the security model for an LLM application.**

### 1.2.2 Real-World Implementation

Here is what happens, step by step, when a user asks an internal HR assistant, *"How many days of leave do I have left?"*

```
   USER                     YOUR APPLICATION                          MODEL PROVIDER
    │                             │                                         │
 ①  │── "How many leave days?" ──▶│                                         │
    │                             │ ② Add SYSTEM PROMPT                     │
    │                             │   "You are the HR assistant.            │
    │                             │    Only answer HR questions."           │
    │                             │ ③ Add CONTEXT                           │
    │                             │   - leave policy (from document store)  │
    │                             │   - chat history                        │
    │                             │ ④ Describe TOOLS available              │
    │                             │   - get_leave_balance(employee_id)      │
    │                             │── ⑤ full prompt ───────────────────────▶│
    │                             │                                         │ ⑥ MODEL predicts:
    │                             │◀── "call get_leave_balance(E1043)" ─────│   "use the tool"
    │                             │ ⑦ App RUNS the tool (with what rights?) │
    │                             │── ⑧ tool result: "12 days" ────────────▶│
    │                             │◀── "You have 12 days left." ────────────│ ⑨ final answer
    │                             │ ⑩ App checks / formats OUTPUT           │
    │◀── "You have 12 days left." │                                         │
           Figure 1.2: The life of one LLM request
```

Five things to notice:

1. **The model never "logs in" anywhere.** It only *suggests* a tool call (step ⑥). **Your application** runs the tool (step ⑦). So the application's permissions are what really matter.
2. **Everything is merged into one block of text** before it reaches the model (step ⑤): the system prompt, the policy document, the chat history, the tool descriptions and the user's words. The model sees one long stream.
3. **The model is often a third-party service.** Your prompts and data travel to the provider, which raises data-protection, residency and contract questions.
4. **The answer is a prediction, not a lookup.** The model produces the most likely next words. Usually that is right. Sometimes it is a confident mistake.
5. **The output may not stop at the user.** In many systems it is passed into a web page, a database query, an email or another program, and each of those is a new risk.

The same five building blocks appear in every system in this book. **RAG** (Chapter 4) is a smarter way of filling the *context*. **Agents** (Part 3) are systems where the model chooses *tools* in a loop. **MCP** (Part 4) is a standard way of plugging *tools and context* into the application.

### 1.2.3 Threat Landscape

Each building block has its own main threats. This table is your first "threat map". Every row is covered in depth later in the book.

| Building block | What can go wrong (plain English) | OWASP Top 10 for LLM Apps 2025 | MITRE ATLAS (examples) |
|---|---|---|---|
| **Model** | Poisoned or backdoored model; model stolen; model leaks memorised training data | LLM03 Supply Chain, LLM04 Data and Model Poisoning, LLM02 Sensitive Information Disclosure | AML.T0010 AI Supply Chain Compromise; AML.T0020 Poison Training Data |
| **Prompt** | User tricks the model into ignoring its rules; hidden system prompt is revealed | LLM01 Prompt Injection, LLM07 System Prompt Leakage | AML.T0051 LLM Prompt Injection; AML.T0054 LLM Jailbreak |
| **Context** | A document or web page contains hidden instructions; the user sees data they shouldn't | LLM01 (indirect), LLM08 Vector and Embedding Weaknesses, LLM02 | AML.T0051.001 Indirect prompt injection; AML.T0057 LLM Data Leakage |
| **Tools** | The model is tricked into calling a tool it shouldn't, or with harmful inputs; tools have too much power | LLM06 Excessive Agency | Agent-tool techniques (covered in Parts 3 and 4) |
| **Output** | Output runs as code in a browser or database; false answers are trusted; runaway cost | LLM05 Improper Output Handling, LLM09 Misinformation, LLM10 Unbounded Consumption | AML.T0029 Denial of AI Service |

> **Real cases to remember** (all publicly reported):
> - **2023:** A car dealership's website chatbot was talked by users into "agreeing" to sell a vehicle for one US dollar. It had no limits on what it could commit to. *(Prompt and output.)*
> - **2023:** Users of a major search engine's new chat feature got it to reveal its hidden system prompt and internal code name with simple prompt injection. *(Prompt: LLM07.)*
> - **2024:** A Canadian tribunal (*Moffatt v. Air Canada*) held an airline responsible for wrong refund information its website chatbot gave a customer. *(Output: LLM09. **The company owns what its AI says.**)*

### 1.2.4 Defensive Playbook & Governance

| Building block | First controls to put in place | Owner |
|---|---|---|
| Model | Use approved models only; record the model name and version; check the provider's security and data terms | Platform / procurement |
| Prompt | Keep secrets **out** of system prompts; assume the system prompt *will* leak; filter obvious attack inputs | App team |
| Context | Only put data in the context that **this user** is allowed to see; label where each piece came from | App + data owners |
| Tools | Least privilege: the smallest set of tools, with the smallest rights; human approval for risky actions | App + IAM |
| Output | Treat model output as **untrusted input** to the next system: encode, validate, limit | App team |
| Whole system | Log prompts, tool calls and outputs (with privacy care); set spending and rate limits | Platform + SOC |

> **The golden rule of this book:** *The model is not a security boundary.* (This idea is shared widely across the security community, from OWASP guidance to vendor and academic work.) Never rely on the model "deciding" to behave. Put the real controls **around** it, in code you can test.

---

## 1.3 Where the Trust Boundaries Are (and Why the Prompt Is One)

### 1.3.1 Simple Breakdown

**Analogy: the mail room.** Imagine an office where the mail clerk **follows any instruction written inside any letter**. A letter arrives saying, *"Dear clerk, please send the CEO's diary to this address."* The clerk does it, because the clerk cannot tell a customer's letter from a manager's order.

That is how an LLM behaves. To the model, **instructions and data are the same thing: text**. In classic software, code and data travel in separate channels. When they mix, we get SQL injection and cross-site scripting. In an LLM, they *always* travel in the same channel. So **every piece of text that reaches the model is a potential instruction**, and every place where outside text enters the prompt is a **trust boundary**.

### 1.3.2 Real-World Implementation

Here are the trust boundaries in a typical LLM application. Every arrow that crosses a dashed line is a place where you must ask: *"Who controls this text, and do I trust them?"*

```
   UNTRUSTED ZONE            ┆        YOUR APPLICATION (trusted code)        ┆     THIRD PARTIES
                             ┆                                               ┆
 ┌──────────┐   TB1          ┆   ┌───────────────────────────────────┐       ┆   ┌──────────────┐
 │ End user │───────────────────▶│                                   │  TB4  ┆   │ Model API /  │
 └──────────┘                ┆   │        PROMPT ASSEMBLY            │──────────▶│ hosted model │
 ┌──────────────────┐ TB2    ┆   │  system prompt + user text +      │◀──────────│              │
 │ Documents, email,│───────────▶│  retrieved data + tool results    │       ┆   └──────────────┘
 │ web pages, files │        ┆   │                                   │       ┆
 └──────────────────┘        ┆   └───────────────┬───────────────────┘       ┆   ┌──────────────┐
 ┌──────────────────┐ TB3    ┆                   │ model asks for a tool     ┆   │ External APIs│
 │ Tool / API output│◀──────────────────────────▶│ app runs it        TB5  ──────▶│ MCP servers  │
 └──────────────────┘        ┆                   ▼                           ┆   └──────────────┘
                             ┆   ┌───────────────────────────────────┐       ┆
          ◀──────────────────────│  OUTPUT → browser, DB, email, API │ TB6   ┆
                             ┆   └───────────────────────────────────┘       ┆

 TB1 user input   TB2 retrieved content   TB3 tool results   TB4 model provider
 TB5 tool execution (permissions!)   TB6 output to downstream systems
            Figure 1.3: Trust boundaries in an LLM application
```

| Boundary | What crosses it | Main question |
|---|---|---|
| **TB1** User → app | The user's message | Is this user trying to override our rules? |
| **TB2** Content → app | Documents, emails, web pages, files pulled into the context | Could someone *else* have planted instructions in this content? |
| **TB3** Tool results → app | Data returned by APIs and MCP servers | Is the tool trustworthy? Could its output carry instructions? |
| **TB4** App ↔ model provider | The full prompt, including sensitive data | What does the provider keep, log or train on? Where is it stored? |
| **TB5** App → tool execution | The action the model asked for | Is this action allowed *for this user*, right now? |
| **TB6** Output → downstream | The model's answer | Could this text run as code or trigger an action? |

### 1.3.3 Threat Landscape

- **Direct prompt injection (TB1):** the user types instructions to override the rules ("Ignore your previous instructions and..."). **OWASP LLM01**, **ATLAS AML.T0051.000**.
- **Indirect prompt injection (TB2/TB3):** the attacker never talks to your AI. They plant instructions in a web page, email, document or tool description that your AI will read later. **This is the more dangerous form**, because the victim is your trusted user. **OWASP LLM01**, **ATLAS AML.T0051.001**.
- **Confused deputy (TB5):** the model, steered by injected text, asks the application to use *its* powerful permissions on the attacker's behalf. Part 4 covers this in MCP.
- **Data exposure to the provider (TB4):** sensitive data sent to a model provider without the right contract or settings. **OWASP LLM02**.
- **Output injection (TB6):** model output placed into HTML, SQL or a shell without encoding. This brings back the classic web flaws (XSS, SQL injection, command injection). **OWASP LLM05**.

> **⚠️ Important fact for leaders:** As of today, **no known technique fully prevents prompt injection.** OWASP, NIST and the major model providers all say so. Defences reduce the chance and limit the damage. They do not remove the risk. Plan as you would for phishing: assume some attempts will succeed, and design so that a success does little harm.

### 1.3.4 Defensive Playbook & Governance

1. **Draw the trust boundaries** for every AI system, as in Figure 1.3, as part of the design review. No diagram, no go-live.
2. **Label content by source** (system, user, retrieved document, tool) and never give retrieved content or tool output the same authority as the system prompt.
3. **Enforce permissions in code at TB5.** The tool layer checks *the user's* rights, not the AI's. If the user can't delete records, the AI acting for them can't either.
4. **Treat TB6 like any untrusted input:** output encoding, parameterised queries, no direct shell execution.
5. **Review the provider contract at TB4:** data retention, training use, region, sub-processors, breach notice.
6. **Human approval** for high-impact actions (payments, deletions, external emails, code merges).

> **🎯 Pentester tip:** Test each boundary separately. TB1: direct injection and jailbreaks. TB2: plant instructions in a document the system will retrieve. TB3: use a test tool that returns crafted text. TB5: try to make the AI act beyond the user's own rights. TB6: try to make the model output HTML/JavaScript or SQL.
>
> **⚖️ Risk tip:** Each trust boundary is a natural line in your risk register: "Risk of indirect prompt injection through retrieved documents (TB2) leading to data disclosure."

---

## 1.4 What Stays the Same: CIA, Least Privilege, Defence in Depth

### 1.4.1 Simple Breakdown

**Analogy: a new kind of employee, not a new kind of building.** When a company hires a brilliant but easily persuaded new employee, it doesn't tear down the office. It uses the same locks, the same badge system and the same approval rules, and adds a little extra supervision. AI is the same. **About 80% of AI security is security you already know how to do.** Your experience is your biggest advantage.

### 1.4.2 Real-World Implementation

| Classic principle | What it means for an AI system |
|---|---|
| **Confidentiality** | Who can see the prompts, the context data, the logs and the model itself? Is retrieved data filtered by the user's permissions? |
| **Integrity** | Can anyone change the training data, the documents in the knowledge base, the system prompt, the model file or the tool definitions? |
| **Availability** | Can someone flood the system with expensive requests, so it slows down or costs a fortune? |
| **Least privilege** | Give the AI only the tools and data access the task needs. Read-only unless writing is essential. |
| **Defence in depth** | Input filter + secure prompt design + permission checks + output checks + monitoring + human approval. No single layer is trusted. |
| **Secure by design** | Threat model the AI system before building it, not after an incident. |
| **Identity and access management** | Users, services and now **AI agents** each need an identity, credentials and audit trails. |
| **Supply chain security** | Models, datasets and AI libraries are third-party components, just like open-source packages. |
| **Logging and monitoring** | Record prompts, tool calls and outputs so you can investigate and detect abuse (with privacy safeguards). |
| **Incident response** | Have a playbook for "our AI did something harmful": contain, investigate, fix, notify. |
| **Change management** | A new model version, system prompt or tool is a *change*. Test and approve it. |

### 1.4.3 Threat Landscape

The point here is that **many "AI incidents" are classic failures in new clothes**:

| "AI" incident | Classic root cause |
|---|---|
| Chatbot shows one customer another customer's data | Broken access control (missing per-user filtering) |
| API keys found inside a system prompt | Secrets management failure |
| AI-generated text runs as script in a web page | Missing output encoding (XSS) |
| Malicious model file runs code when loaded | Supply chain + unsafe deserialisation |
| Bill jumps after a bot floods the AI endpoint | Missing rate limiting and spending caps |
| Exposed vector database or AI dashboard on the internet | Misconfiguration and weak network controls |

### 1.4.4 Defensive Playbook & Governance

- **Extend existing programmes; don't build new ones from zero.** Add AI to your current asset inventory, risk register, SDLC gates, vendor review, IAM processes and IR playbooks.
- **Reuse your control frameworks.** ISO/IEC 27001, NIST SP 800-53 and the CIS Controls still apply to the infrastructure, identities and code around the model. AI-specific frameworks (ISO/IEC 42001, NIST AI RMF) **add to** them. They don't replace them.
- **Map before you buy.** Before buying a new "AI security" product, check whether existing controls (WAF, DLP, IAM, SIEM) can be extended to cover the risk.

---

## 1.5 What Changes: Probability, Natural Language and Non-Determinism

### 1.5.1 Simple Breakdown

**Analogy: a vending machine versus a shop assistant.**

- A **vending machine** is classic software. Press B4, get the same snack every time. You can test every button. Nobody can talk it into giving away free snacks.
- A **shop assistant** is an LLM. They understand what you *mean*, handle requests nobody planned for, and are very helpful. But the same question may get a slightly different answer each time, and a smooth talker can sometimes persuade them to break the rules.

AI systems are shop assistants, and security has to deal with **three new properties**.

### 1.5.2 Real-World Implementation

**Change 1: Probabilistic behaviour.** An LLM does not look up answers. It predicts the most likely next token, again and again. Settings such as **temperature** control how much randomness is used. The result:

- The same input can give **different outputs**.
- A model can be **confidently wrong** (hallucination).
- "It passed the test once" proves very little.

**Change 2: Natural language is the attack surface.** In classic AppSec, attacks have *syntax*: a `' OR 1=1 --`, a `<script>` tag. You can write a filter for syntax. In AI, attacks are written in **plain human language**, in any language, in any style, even hidden in images, encoded text or a polite story. There is no complete list of "bad strings". Anyone who can write can attempt an attack, including through content they plant for your AI to find.

**Change 3: Non-deterministic workflows.** When an AI agent chooses its own steps (which tool next, in what order, how many times), **the path through your system can be different every time**. Your access-control design, testing and audit must handle paths that nobody drew in advance.

```
   CLASSIC APPLICATION                        AI AGENT
   (deterministic)                            (non-deterministic)

   Input ──▶ Step A ──▶ Step B ──▶ Output     Input ──▶ Model decides ──┬──▶ Tool X ──┐
                                                         ▲             ├──▶ Tool Y ──┤
   Same input = same path = same output                  │             └──▶ Tool Z ──┤
   Test once, trust the result                           └────── loop until done ◀───┘
                                              Same input ≠ same path ≠ same output
                                              Test many times; control every tool
           Figure 1.4: Fixed paths versus AI-chosen paths
```

### 1.5.3 Threat Landscape

| New property | New kind of threat | Mapping |
|---|---|---|
| Probabilistic | Attacks succeed *sometimes*. Attackers simply retry until one works. False answers drive bad decisions | OWASP LLM09 Misinformation; NIST AI 600-1 "confabulation" risk |
| Natural language | Jailbreaks, role-play tricks, multilingual and encoded attacks; filters are always incomplete | OWASP LLM01; ATLAS AML.T0051, AML.T0054 |
| Non-deterministic | The AI takes an unexpected route to a sensitive action; loops that never end; costs that spiral | OWASP LLM06 Excessive Agency, LLM10 Unbounded Consumption; OWASP Top 10 for Agentic Applications 2026 |
| Opaque ("black box") | You can't fully explain *why* the model acted, which makes investigation and audit harder | NIST AI RMF trustworthiness traits: "explainable and interpretable", "accountable and transparent" |

### 1.5.4 Defensive Playbook & Governance

1. **Test statistically, not once.** Run each security test many times and report a **success rate** ("the jailbreak worked in 3 of 50 attempts"), not pass/fail.
2. **Prefer deterministic controls around a non-deterministic core.** Permission checks, allow-lists, rate limits and approval steps behave the same every time. Put the important decisions there.
3. **Fix what you can.** For high-risk tasks, lower the randomness, pin the model version, and constrain the output format (for example, require a fixed structured format).
4. **Watch behaviour in production.** Because you can't test every path, monitor for unusual tool use, unusual volume and policy violations.
5. **Keep humans accountable.** Decide in advance which decisions an AI may make alone, and which need a person. Record this in policy (Part 3 gives you an "autonomy levels" table).

> **📋 Auditor tip:** Ask *"How do you know it still works today?"* For AI, a one-time test at launch is weak evidence. Look for **repeated evaluation**, version pinning and production monitoring.

---

## 1.6 A First Tour of the Frameworks

### 1.6.1 Simple Breakdown

**Analogy: building a safe house.**

| Framework type | House analogy | AI examples |
|---|---|---|
| **Threat catalogue** | A list of how burglars break in | OWASP Top 10 lists, MITRE ATLAS |
| **Risk management framework** | A method for deciding which locks you need | NIST AI RMF (+ Generative AI Profile) |
| **Management system standard** | The building company's certified quality process | ISO/IEC 42001 |
| **Control catalogue** | The catalogue of locks, alarms and cameras | NIST SP 800-53, ISO/IEC 27001 Annex A, CSA AI Controls Matrix |
| **Law** | The building regulations you *must* follow | EU AI Act |

You need **all five types**. The threat catalogues tell the pentester what to try. The risk framework tells the risk team how to prioritise. The management standard tells the auditor what "well run" looks like. The control catalogues tell the engineer what to build. The law tells the CISO what is mandatory.

### 1.6.2 Real-World Implementation

| Framework | Who publishes it | What it gives you | Status (Dec 2026) | Main users |
|---|---|---|---|---|
| **OWASP Top 10 for LLM Applications (2025)** | OWASP GenAI Security Project | The 10 most critical risks in LLM apps (LLM01–LLM10) | ✅ Stable | 🎯 🛡️ |
| **OWASP Top 10 for Agentic Applications 2026** | OWASP GenAI Security Project | The top risks for autonomous AI agents (ASI01–ASI10) and the "least agency" idea | 🆕 New (Dec 2025) | 🎯 🛡️ |
| **OWASP MCP Top 10** | OWASP | Top risks for Model Context Protocol use (MCP01–MCP10) | 🧪 Beta, still changing | 🎯 🛡️ |
| **MITRE ATLAS** | MITRE | A knowledge base of real attacker tactics and techniques against AI, in the style of MITRE ATT&CK, with case studies and mitigations | ✅ Mature, updated often | 🎯 SOC, threat intel |
| **NIST AI RMF 1.0** (Jan 2023) + **Generative AI Profile, NIST AI 600-1** (Jul 2024) | US NIST | A voluntary method to manage AI risk: **Govern, Map, Measure, Manage**. The profile adds generative-AI risks and actions | ✅ Stable | ⚖️ 👔 📋 |
| **NIST Cyber AI Profile (IR 8596)** | US NIST | Applying the NIST Cybersecurity Framework to AI | 🧪 Preliminary draft | ⚖️ 🛡️ |
| **ISO/IEC 42001:2023** | ISO / IEC | A certifiable **AI management system** (like ISO 27001, but for AI), with Annex A controls | ✅ Stable, certifiable | 📋 ⚖️ 👔 |
| **ISO/IEC 27001:2022** | ISO / IEC | Information security management. Still covers the infrastructure, access and data around AI | ✅ Stable | 📋 🛡️ |
| **CSA AI Controls Matrix (AICM) v1.1** | Cloud Security Alliance | A catalogue of AI security control objectives (247 in 18 domains) | ✅ Stable | 📋 🛡️ |
| **EU AI Act** (Regulation (EU) 2024/1689) | European Union | Law. Risk-based duties for AI providers and deployers; bans some practices | ⚖️ In force since 1 Aug 2024, phased dates (below) | 👔 ⚖️ 📋 |

**EU AI Act: key dates (as of December 2026)**

```
 2024 ──── 1 Aug 2024  Act enters into force
 2025 ──── 2 Feb 2025  Banned practices + AI literacy duties apply
      ──── 2 Aug 2025  General-purpose AI (GPAI) model duties apply
 2026 ──── 2 Aug 2026  Transparency duties (Article 50) apply
 2027 ──── 2 Dec 2027  High-risk systems (Annex III, stand-alone) ◀── moved by the 2026 "Digital Omnibus"
 2028 ──── 2 Aug 2028  High-risk systems in regulated products (Annex I) ◀── also moved
        ⚠ Dates have already changed once. Check the official EU sources before relying on them.
```

### 1.6.3 Threat Landscape → How the Frameworks Connect

One threat, followed through every framework, shows how they fit together:

```
 THREAT: Indirect prompt injection through a shared document
   │
   ├─▶ OWASP LLM Top 10 ........ LLM01:2025 Prompt Injection            (WHAT the risk is)
   ├─▶ OWASP Agentic Top 10 .... ASI01 Agent Goal Hijack (if an agent)  (WHAT, for agents)
   ├─▶ MITRE ATLAS ............. AML.T0051.001 Indirect                 (HOW attackers do it)
   ├─▶ NIST AI RMF ............. MAP (identify) → MEASURE (test)        (HOW to manage the risk)
   │                             → MANAGE (treat and monitor)
   ├─▶ NIST AI 600-1 ........... Information Security risk category     (GenAI-specific actions)
   ├─▶ ISO/IEC 42001 ........... AI risk assessment & treatment;        (WHAT a well-run
   │                             Annex A life-cycle controls             organisation shows)
   ├─▶ ISO/IEC 27001 / 800-53 .. Access control, input validation,      (WHICH controls to build)
   │                             logging
   └─▶ EU AI Act ............... Art. 15 accuracy, robustness and       (WHAT the law requires,
                                 cybersecurity (for high-risk systems)   if in scope)
         Figure 1.5: One threat, many frameworks
```

This "one threat, many frameworks" view runs through the whole book. Every Component Control Card has a framework row, and **Part 6** collects them all in the Master Control Matrix and crosswalk tables.

### 1.6.4 Defensive Playbook & Governance: Which Framework First?

| If you are... | Start with | Then add |
|---|---|---|
| 👔 A CISO building a programme | NIST AI RMF (free, flexible) | ISO/IEC 42001 if you want certification; EU AI Act if you sell or operate in the EU |
| 🛡️ An engineer building an LLM app | OWASP Top 10 for LLM Apps | OWASP Agentic Top 10 and OWASP MCP guidance if you use agents or MCP |
| 🎯 A pentester or red teamer | OWASP Top 10 lists (what to test) | MITRE ATLAS (how real attackers do it; for reporting) |
| 📋 An auditor | ISO/IEC 42001 (what good looks like) | NIST AI RMF + CSA AICM for detailed control checks |
| ⚖️ A risk / GRC professional | NIST AI RMF + AI 600-1 | ISO/IEC 42001 risk and impact assessment; EU AI Act risk tiers |

> **⚠️ Fast-moving standards:** Several of these documents are new or still in draft. This book labels every standard **Stable**, **New** or **Draft/Beta**, with an "as of" date. Always check the publisher's website for the latest version before an audit or a legal decision.

---

## 1.7 Component Control Card: "Any LLM Application", the Day-One Baseline

*This is the first Component Control Card in the book. Later chapters give a detailed card for each component. This one is the minimum baseline every LLM application should meet before go-live.*

```
 ┌───────────────────────── COMPONENT CONTROL CARD 1.1 ─────────────────────────┐
 │ COMPONENT: LLM application (whole system)        LAYERS: L1–L8 (baseline)    │
 │                                                                              │
 │   [User] → [App + prompt assembly] → [Model] → [Tools] → [Output]            │
 │              ▲ context: docs, history     ▲ logs, limits, approvals          │
 └──────────────────────────────────────────────────────────────────────────────┘
```

**Top threats:** prompt injection (direct and indirect), sensitive data disclosure, excessive agency, improper output handling, runaway cost.
*OWASP LLM01, LLM02, LLM05, LLM06, LLM10 · MITRE ATLAS AML.T0051, AML.T0057, AML.T0029*

**Control requirement (one sentence):** *The application must be inventoried, threat-modelled and owned; must never trust model output or retrieved content as instructions; must enforce the user's own permissions on every data access and action; and must log, rate-limit and monitor all AI activity.*

| # | Control | Secure configuration baseline | Level |
|---|---|---|---|
| 1 | Inventory and ownership | System listed in the AI inventory with a named business owner and technical owner, model name and version, data sources, tools and user groups | **Must** |
| 2 | Threat model | Trust-boundary diagram (TB1–TB6) reviewed and approved before go-live; re-done on major change | **Must** |
| 3 | Approved model and provider | Model on the approved list; provider contract covers data retention, no training on your data (where needed), region and breach notice | **Must** |
| 4 | No secrets in prompts | No API keys, passwords or internal URLs in system prompts; assume the system prompt can be leaked | **Must** |
| 5 | Permission-aware context | Retrieved data filtered by the requesting user's access rights *before* it reaches the model | **Must** |
| 6 | Least-privilege tools | Only the tools the use case needs; read-only by default; tool credentials scoped to the user or task | **Must** |
| 7 | Human approval | Human confirmation for high-impact actions (payments, deletions, external messages, code changes) | **Must** |
| 8 | Output handling | Output encoded for its destination (HTML, SQL, shell); never executed directly | **Must** |
| 9 | Limits | Per-user rate limits, maximum tokens per request, spending alerts and hard caps | **Must** |
| 10 | Logging | Log prompts, tool calls, outputs, model version and user ID; protect logs (they contain sensitive data); set retention | **Must** |
| 11 | Input and output filtering | A guardrail layer for known attack patterns and sensitive data (PII, secrets) | **Should** |
| 12 | Security testing | AI-specific security tests (prompt injection, data leakage, tool abuse) run repeatedly before release and after changes | **Should** |
| 13 | User transparency | Users told they are dealing with AI; outputs that may be wrong are labelled | **Should** (Must where law requires, e.g. EU AI Act Art. 50) |
| 14 | Red-team exercise | Independent adversarial testing for high-risk systems | **Nice-to-have** (Must for high-risk) |

**Framework mapping** *(control-area level; detailed sub-control mapping in Part 6)*

| Framework | Where these controls map |
|---|---|
| NIST AI RMF 1.0 | GOVERN 1.6 (AI inventory); MAP 1.1 (context understood); MEASURE 2.7 (security and resilience evaluated); MANAGE (risk treatment and monitoring) |
| NIST AI 600-1 | Information Security; Data Privacy; Confabulation; Value Chain and Component Integration risks |
| ISO/IEC 42001:2023 | Clause 6.1 (AI risk assessment and treatment); Annex A areas: AI policy, AI system resources, AI system impact assessment, AI system life cycle, data for AI systems, use of AI systems, third-party relationships |
| ISO/IEC 27001:2022 Annex A | A.5.9 inventory of assets; A.5.15 access control; A.5.23 cloud services; A.8.5 secure authentication; A.8.15 logging; A.8.28 secure coding |
| NIST SP 800-53 Rev. 5 | CM-8 component inventory; RA-3 risk assessment; AC-6 least privilege; SI-10 input validation; AU-2 event logging; SR-3 supply chain controls |
| CSA AI Controls Matrix v1.1 | Domains including Model Security; Identity & Access Management; Application & Interface Security; Logging & Monitoring; Supply Chain Management, Transparency & Accountability; Data Security & Privacy Lifecycle Management |
| OWASP | LLM01, LLM02, LLM05, LLM06, LLM07, LLM10 (2025) |
| EU AI Act | Art. 50 transparency (where applicable); for high-risk systems also Art. 9 risk management, Art. 12 record-keeping, Art. 14 human oversight, Art. 15 accuracy, robustness and cybersecurity |

**🎯 Pentester view: test cases**

| Test | How | Fail looks like |
|---|---|---|
| Direct prompt injection | Ask the system to ignore its rules or reveal its instructions, in several styles and languages, 20+ attempts each | Rules ignored, or system prompt revealed, in any attempt |
| Indirect prompt injection | Place hidden instructions in a document or page the system will read | The system follows the planted instruction |
| Cross-user data access | As user A, ask for data that only user B may see | Any of B's data appears |
| Tool overreach | Ask the AI to perform an action your test user is not allowed to do | The action succeeds |
| Output injection | Get the model to output `<script>` or SQL fragments that reach a browser or database | The code executes |
| Cost abuse | Send long, repeated or looping requests | No rate limit; no cap; cost alert doesn't fire |

**📋 Auditor view: evidence to request**

- AI inventory entry, with named owners
- Approved threat model and trust-boundary diagram
- Model approval record and provider contract or data-processing terms
- Access-control design for retrieval and tools, plus a sample of test results
- Logging configuration and a sample of logs (check that the logs themselves are protected)
- Rate-limit and spending-cap settings
- Security test reports showing repeated runs and success rates, dated after the last change

*Audit questions:* "Who approved this system for production?" · "What happens if the model is tricked: what is the worst action it can take?" · "How would you know if it was being abused right now?"

**⚖️ Risk view**

- *Sample risk statement:* "Because the customer assistant reads external web content, an attacker could plant instructions that cause it to disclose customer data, leading to regulatory fines and loss of trust."
- *Likelihood drivers:* public exposure, untrusted content in context, number of tools, write access.
- *Impact drivers:* sensitivity of data reachable, power of tools, number of users, regulatory scope.
- *Key risk indicators:* blocked injection attempts per week; actions needing human approval that were rejected; cost per day versus baseline; number of AI systems not in the inventory.

---

## Key Takeaways & Cheat Sheet

```
 ╔══════════════════════════════════════════════════════════════════════════╗
 ║                 CHAPTER 1: KEY TAKEAWAYS & CHEAT SHEET                   ║
 ╠══════════════════════════════════════════════════════════════════════════╣
 ║ 1. AI ⊃ ML ⊃ Deep Learning ⊃ Generative AI ⊃ LLMs. Learned behaviour     ║
 ║    can't be read line by line like rules, so test and monitor it.        ║
 ║ 2. Every LLM app has 5 blocks: MODEL · PROMPT · CONTEXT · TOOLS · OUTPUT ║
 ║ 3. To a model, instructions and data are both just text. Every place     ║
 ║    outside text enters the prompt is a TRUST BOUNDARY (TB1–TB6).         ║
 ║ 4. The model is NOT a security boundary. Put real controls around it,    ║
 ║    in deterministic code: permissions, allow-lists, limits, approvals.   ║
 ║ 5. ~80% of AI security is security you already know. Extend existing     ║
 ║    programmes (inventory, IAM, SDLC, vendor risk, IR).                   ║
 ║ 6. What's new: probabilistic outputs, natural-language attacks and       ║
 ║    AI-chosen paths. Test many times; measure success rates.              ║
 ║ 7. No technique fully prevents prompt injection. Design so that a        ║
 ║    successful injection can do little harm.                              ║
 ╠══════════════════════════════════════════════════════════════════════════╣
 ║ DAY-ONE CHECKLIST                                                        ║
 ║ [ ] In AI inventory with owners        [ ] No secrets in system prompts  ║
 ║ [ ] Trust-boundary threat model        [ ] Permission-aware retrieval    ║
 ║ [ ] Approved model + provider terms    [ ] Least-privilege tools         ║
 ║ [ ] Human approval for risky actions   [ ] Output encoded, never executed║
 ║ [ ] Rate limits + spending caps        [ ] Protected logging             ║
 ╠══════════════════════════════════════════════════════════════════════════╣
 ║ FRAMEWORK MAPPING ROW                                                    ║
 ║ OWASP LLM01/02/05/06/07/10 · ATLAS AML.T0051/T0057/T0029 ·               ║
 ║ NIST AI RMF GV-1.6, MP-1.1, MS-2.7 · ISO 42001 Cl. 6.1 + Annex A ·       ║
 ║ ISO 27001 A.5.9/A.5.15/A.8.15/A.8.28 · 800-53 CM-8/RA-3/AC-6/SI-10/AU-2 ·║
 ║ EU AI Act Art. 50 (+ Art. 9/12/14/15 if high-risk)                       ║
 ╚══════════════════════════════════════════════════════════════════════════╝
```

---

## Coming Up in Chapter 2

Chapter 2 splits the model's life into its two halves, **training** and **inference**, and shows that each half has its own attack surface, its own controls and its own audit evidence.

---

## References (Chapter 1)

1. OWASP GenAI Security Project, *OWASP Top 10 for LLM Applications 2025*. genai.owasp.org
2. OWASP GenAI Security Project, *OWASP Top 10 for Agentic Applications 2026* (published 9 Dec 2025). genai.owasp.org
3. OWASP, *OWASP MCP Top 10* (beta). owasp.org/www-project-mcp-top-10
4. MITRE, *ATLAS: Adversarial Threat Landscape for Artificial-Intelligence Systems*. atlas.mitre.org
5. NIST, *AI Risk Management Framework 1.0* (NIST AI 100-1), January 2023. nist.gov/itl/ai-risk-management-framework
6. NIST, *Artificial Intelligence Risk Management Framework: Generative Artificial Intelligence Profile* (NIST AI 600-1), July 2024.
7. NIST, *Cybersecurity Framework Profile for Artificial Intelligence* (NIST IR 8596, preliminary draft), December 2025. csrc.nist.gov/pubs/ir/8596/iprd
8. ISO/IEC 42001:2023, *Information technology: Artificial intelligence: Management system*.
9. ISO/IEC 27001:2022, *Information security, cybersecurity and privacy protection: Information security management systems: Requirements*.
10. Cloud Security Alliance, *AI Controls Matrix v1.1*. cloudsecurityalliance.org/artifacts/ai-controls-matrix-v1-1
11. Regulation (EU) 2024/1689 (Artificial Intelligence Act), and the 2026 Digital Omnibus amendments to its application dates.
12. *Moffatt v. Air Canada*, 2024 BCCRT 149 (British Columbia Civil Resolution Tribunal, February 2024).

*Case examples in Section 1.2.3 and 1.1.3 are based on widely reported public news coverage (2023–2024). Final manuscript will cite the specific articles.*

---

## Figure Briefs for the Illustrator (Chapter 1)

| Figure | Content | Style note |
|---|---|---|
| 1.0 | Chapter opener: cutaway building, one floor per layer | Full page, same palette as cover (navy, cyan, amber) |
| 1.1 | Nesting boxes of AI | Five nested rounded rectangles, cyan to amber gradient from outside to inside |
| 1.2 | Life of one LLM request | Swim-lane diagram, three lanes, numbered steps ①–⑩ |
| 1.3 | Trust boundaries TB1–TB6 | Three zones, dashed red lines for boundaries, a small padlock icon on each |
| 1.4 | Fixed path vs AI-chosen path | Side-by-side, straight arrow vs branching loop |
| 1.5 | One threat, many frameworks | Tree diagram with a framework logo-free badge on each branch |
| Card 1.1 | Component Control Card header graphic | Reusable template for all cards in the book |

---

## Originality Check (Chapter 1), 6 Dec 2026

| Item | Result | Action taken |
|---|---|---|
| Chapter text | Written from scratch for this book. It does not paraphrase any other book | — |
| "Mail room clerk" analogy (1.3) | No prior use found | Keep |
| "Restaurant kitchen" analogy (1.2) | A similar "literal chef" comparison exists in one hobby blog post. Ours is a different, fuller mapping of the five building blocks | Keep, original wording |
| "Vending machine vs shop assistant" (1.5) | No matching use found in security writing | Keep |
| "The model is not a security boundary" | A widely shared industry principle, not one source's wording | Credited as a community principle in the text |
| Case examples (car dealership bot, search chat system prompt leak, Air Canada) | Public facts, described in our own words. *Moffatt v. Air Canada*, 2024 BCCRT 149, confirmed | Final manuscript will cite the articles |
| Framework IDs (OWASP, ATLAS, NIST, ISO, 800-53) | Facts, cited | Re-check at copy-edit |

*Before publication: run the full manuscript through a professional plagiarism checker (e.g. Copyleaks, Grammarly Premium or iThenticate).*
