# Build Agents for Business

**The best open-source skills for building business AI agents, and for making them as good as they can be.**

A *skill* is a folder with a `SKILL.md` file (plus optional scripts and references) that gives an AI agent expert know-how on demand. Skills follow the open [Agent Skills spec](https://agentskills.io) and work with Claude Code, Claude Agent SDK, Codex, Cursor, GitHub Copilot, Gemini CLI and others. This repo collects the skills that help you **build** business agents and the skills that make them **excellent** once built.

It's organised around the agentic org you're building:

```mermaid
flowchart TD
    B["🧭 Advisory Board Agents<br/>stress-test strategy & big decisions"]
    E["👔 Executive Team Agents<br/>own a function · delegate work"]
    W["⚙️ Worker Agents<br/>sales · marketing · finance · legal · support"]
    M["📈 Oversight Agents<br/>trace · evaluate · score · alert"]
    B -->|advice| E
    E -->|delegate| W
    W -->|results| E
    M -. monitors .-> E
    M -. monitors .-> W
    M -->|performance reports| B
```

Star badges are live. Last reviewed: **December 2026**.

## 🚀 Quick start

> **New here? Follow [GETTING-STARTED.md](GETTING-STARTED.md)** to build the four-tier structure for your business in 6 steps, on a zero-code, low-code or developer path, with a worked example.

This repo ships two skills that do the setup for you:

| Skill | What it does |
|---|---|
| [`agent-design-brief`](skills/agent-design-brief/SKILL.md) | Interviews you and writes a brief for one agent covering risk, compliance, usability, understanding and deployment |
| [`agent-org-builder`](skills/agent-org-builder/SKILL.md) | Shows a **menu of 35 agents** across the four tiers, lets you **pick only the ones you want**, flags missing agents that would help you run **better or leaner**, then builds them: company context, roster, agent instructions, routing and approval rules, oversight rubric and rollout plan |

```bash
npx skills add GregorMaxwell/Praxagentic-build-agents-for-business
```
Then say: *"Use the agent-org-builder skill to set up my agent team."*

## Contents

0. [**Start here: write a design brief** (no code needed)](#0-start-here-write-a-design-brief)
1. [Foundations: skills for building any agent](#1-foundations-skills-for-building-any-agent)
2. [Building each tier](#2-building-each-tier)
   - [🧭 Advisory Board Agents](#-advisory-board-agents)
   - [👔 Executive Team Agents](#-executive-team-agents)
   - [⚙️ Worker Agents](#%EF%B8%8F-worker-agents)
   - [📈 Oversight Agents](#-oversight-agents-agents-that-monitor-agents)
3. [Making agents the best they can be: a checklist](#3-making-agents-the-best-they-can-be)
4. [**Deploy & run your agents**](#4-deploy--run-your-agents)
5. [Reference implementations to learn from](#5-reference-implementations)
6. [Directories](#6-directories) · [Installing safely](#7-installing-safely) · [Contributing](#8-contributing) · [References](references/sources.md)

---

## 0. Start here: write a design brief

**Good agents start with a good brief, not with tools.** Before you install anything, answer these questions. You don't need to write any code: an AI assistant can interview you.

| Pillar | The question your brief must answer |
|---|---|
| 🎯 **Purpose** | What one job does it do, for whom, and how will you measure success? What must it *never* do? |
| ⚠️ **Risk** | Can it take actions, talk to customers, touch personal or financial data, or affect decisions about people? What's the worst realistic failure, and how would you notice? |
| ⚖️ **Compliance** | What data does it use and where is that data kept? Do people know they're talking to AI? Which sector rules and company policies apply? Who signs off? |
| 🙂 **Usability** | Where do people use it, and who are they? What does a good answer look like? What happens when it's unsure? How do users give feedback? |
| 💡 **Understanding** | Do users know it's AI and what its limits are? Can it show its sources or reasoning? Who owns it, maintains it and reviews its work? |
| 🚀 **Deployment** | Where will it run, what triggers it, how will you roll it out in stages, and how will you monitor it? (See [section 4](#4-deploy--run-your-agents).) |

### Option A: install the interview skill (recommended)

This repo includes an **[`agent-design-brief`](skills/agent-design-brief/SKILL.md)** skill. It interviews you in plain language, scores the risk level (Low, Medium or High), sets the minimum controls for that level, flags compliance questions, and produces a finished brief with a go/no-go decision and a recommended deployment option.

```bash
npx skills add GregorMaxwell/Praxagentic-build-agents-for-business --skill agent-design-brief
```

No terminal? On this repo's GitHub page click **Code → Download ZIP**, unzip it, then zip just the `skills/agent-design-brief` folder and upload that as a skill in your AI assistant (in Claude, look for the Skills section in Settings). Then say: *"Help me design a new agent."*

### Option B: copy-paste this prompt into any AI assistant

```text
Act as an AI agent design consultant. I have no coding experience.
Interview me, one topic at a time with no more than 3 questions per turn,
to produce a complete design brief for an AI agent I want to build.

Cover, in order:
1. PURPOSE – the job, the users, success measures, what it must never do.
2. RISK – can it take actions, contact customers, handle personal/financial data,
   or affect decisions about people? Rate risk Low/Medium/High, list my top 3
   failure scenarios with mitigations, and the minimum controls for that level
   (human approval, limits, logging, testing, kill switch).
3. COMPLIANCE – data types, storage location and retention, data-protection basis,
   telling people they're talking to AI and labelling AI content, sector rules,
   company policies, supplier terms, audit records, and who must sign off.
4. USABILITY – where and how people use it, accessibility, output format and tone,
   what happens when it's unsure (handover to a human), how users give feedback.
5. UNDERSTANDING – the "About this agent" text users will see, whether it shows
   sources/reasoning, known limitations, who owns, maintains and reviews it,
   and how changes are tested.
6. DEPLOYMENT – recommend where to run it for my skill level, the trigger
   (chat, schedule or event), a staged rollout (shadow → assisted → autonomous),
   and what to monitor.

If I don't know an answer, suggest a sensible default marked (assumed) or log
it as an open question with who should answer it. Don't skip risk, compliance,
usability or understanding. Finish with the full brief, a go/no-go decision,
and the single next step. Remind me the compliance section is not legal advice.
```

> ⚖️ **Compliance note:** The EU AI Act's transparency rules (Article 50) have applied since **2 August 2026**. Among other things, people must be told when they are interacting with an AI system, and certain AI-generated content must be labelled. Data-protection law (UK/EU GDPR) applies whenever an agent processes personal data. This repo is not legal advice: always confirm with your legal or compliance lead.

---

## 1. Foundations: skills for building any agent

### Create skills and connect tools

| Repo | Why it matters for builders | Install |
|---|---|---|
| [anthropics/skills](https://github.com/anthropics/skills) ![stars](https://img.shields.io/github/stars/anthropics/skills?style=flat-square) | **skill-creator** walks you through writing new skills (the core unit of agent expertise). **mcp-builder** builds MCP servers so agents can reach your CRM, ERP, databases and APIs. The document skills (docx, xlsx, pptx, pdf) let agents produce business-ready output. | `/plugin marketplace add anthropics/skills` |
| [obra/superpowers](https://github.com/obra/superpowers) ![stars](https://img.shields.io/github/stars/obra/superpowers?style=flat-square) | A spec → plan → TDD → review method as skills. It keeps your coding agent disciplined while it builds your business agents. | `/plugin marketplace add obra/superpowers-marketplace` |

### Agent SDKs & frameworks

These skills teach your coding agent the correct, current patterns for the framework you build on.

| Repo | Framework | Install |
|---|---|---|
| [WalterSumbon/claude-agent-sdk-skill](https://github.com/WalterSumbon/claude-agent-sdk-skill) | **Claude Agent SDK** (Python and TS): `query()`, custom tools, subagents, hooks, MCP, sessions | `npx skills add waltersumbon/claude-agent-sdk-skill` |
| [langchain-ai/langchain-skills](https://github.com/langchain-ai/langchain-skills) | **LangChain · LangGraph · Deep Agents** (official; early). Includes a primer on choosing between them. | `npx skills add langchain-ai/langchain-skills` |
| [crewAIInc/skills](https://github.com/crewAIInc/skills) | **CrewAI** role-based crews (official): architecture decisions and scaffolding | `npx skills add crewAIInc/skills` |
| [microsoft/skills](https://github.com/microsoft/skills) ![stars](https://img.shields.io/github/stars/microsoft/skills?style=flat-square) | **Azure / Microsoft Foundry** (official): 170+ skills, custom agents, `AGENTS.md` templates, MCP configs | `npx skills add microsoft/skills` |
| [letta-ai/skills](https://github.com/letta-ai/skills) | **Letta** (official): agents with persistent long-term memory | see repo |

### Context engineering & multi-agent design

| Repo | Why it matters | Install |
|---|---|---|
| [muratcankoylan/Agent-Skills-for-Context-Engineering](https://github.com/muratcankoylan/Agent-Skills-for-Context-Engineering) ![stars](https://img.shields.io/github/stars/muratcankoylan/Agent-Skills-for-Context-Engineering?style=flat-square) | **The best single resource on building agents well.** Covers context fundamentals and failure modes, compression, memory systems, **multi-agent patterns**, tool design, LLM-as-judge evaluation and harness engineering. Essential for a tiered agent org. | `/plugin marketplace add muratcankoylan/Agent-Skills-for-Context-Engineering` |

---

## 2. Building each tier

For each tier: what to build, which skills to start from, and the design patterns that make it work.

### 🧭 Advisory Board Agents

Several expert personas deliberate on one strategic question, disagree, and a chair synthesises a recommendation.

**Start from / fork:**

| Repo / skill | What you get | Install |
|---|---|---|
| [alirezarezvani/claude-skills](https://github.com/alirezarezvani/claude-skills) → `c-level-advisor` (`board-meeting`, `/cs:board`) ![stars](https://img.shields.io/github/stars/alirezarezvani/claude-skills?style=flat-square) | The most complete open-source board: a structured board-meeting protocol, an **inter-agent protocol** that stops loops and circular reasoning, a decision log, a board-deck builder and scenario war-gaming. | `/plugin marketplace add alirezarezvani/claude-skills` |
| [borghei/Claude-Skills](https://github.com/borghei/Claude-Skills) → `board-meeting` | A compact multi-agent board-meeting protocol that's easy to fork. | see repo |
| [jmsktm/claude-settings](https://github.com/jmsktm/claude-settings) → `advisory-board-builder` | A skill for *designing your own* board: personas, review prompts and decision cadences. | `npx skills add jmsktm/claude-settings --skill advisory-board-builder` |

**Build patterns that make it good:**
- Load **shared company context** before any advisor speaks.
- Run each advisor as a **separate sub-agent** so their views stay independent instead of converging.
- Give the chair an explicit **priority dimension** (risk, growth, cash) to weigh the synthesis.
- **Log decisions** with their rationale so later runs can be checked against outcomes.

### 👔 Executive Team Agents

Role agents that own a function, hold its context, and delegate to workers.

**Start from / fork:**

| Repo / skill | What you get | Install |
|---|---|---|
| alirezarezvani/claude-skills → `c-level-agents` | 13 persona agents (CEO, CFO, COO, CMO, CRO, CPO, CHRO, CISO, GC…) and 21 `/cs:*` commands. Also includes a **company-context engine** built by a `/cs:setup` interview and a **Chief of Staff router** that sends each question to the right executive. | `/plugin install c-level-agents@claude-code-skills` |
| alirezarezvani/claude-skills → `ceo-advisor`, `cfo-advisor`, `cpo-advisor` … | Single-role executive skills to build one at a time. | `npx skills add alirezarezvani/claude-skills --skill cpo-advisor` |
| [anthropics/knowledge-work-plugins](https://github.com/anthropics/knowledge-work-plugins) ![stars](https://img.shields.io/github/stars/anthropics/knowledge-work-plugins?style=flat-square) | **The plugin template for a department:** skills, slash commands, sub-agents and tool connectors per function. Fork one (sales, finance, legal…) as the backbone of each executive. | `claude plugin marketplace add anthropics/knowledge-work-plugins` |

**Build patterns that make it good:**
- One executive per function, with a **clear remit**. A router decides who answers.
- Executives **plan and delegate**; they don't do worker tasks themselves.
- **Escalate** cross-functional or irreversible decisions to the Advisory Board.

### ⚙️ Worker Agents

Workers become expert by loading **domain skill packs**. These are the best packs to build workers from:

| Function | Repo | Expertise it gives your worker | Install |
|---|---|---|---|
| **Cross-functional** | [anthropics/knowledge-work-plugins](https://github.com/anthropics/knowledge-work-plugins) | Sales, support, product, marketing, legal, finance, data and enterprise search (e.g. `/sales:call-prep`, `/finance:reconciliation`) | `claude plugin install sales@knowledge-work-plugins` |
| **Sales** | [zubair-trabzada/ai-sales-team-claude](https://github.com/zubair-trabzada/ai-sales-team-claude) ![stars](https://img.shields.io/github/stars/zubair-trabzada/ai-sales-team-claude?style=flat-square) | 14 skills and 5 parallel agents for prospect research, BANT + MEDDIC qualification, outreach sequences, proposals and pipeline reports | `git clone`, review, then `./install.sh` |
| **Marketing** | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) ![stars](https://img.shields.io/github/stars/coreyhaines31/marketingskills?style=flat-square) | The most popular business pack: CRO, copywriting, SEO and AI-SEO, analytics, ads, email, marketing plans, RevOps | `npx skills add coreyhaines31/marketingskills` |
| **Finance** | [anthropics/financial-services](https://github.com/anthropics/financial-services) ![stars](https://img.shields.io/github/stars/anthropics/financial-services?style=flat-square) | Named agents: Pitch, Meeting Prep, Market Researcher, Earnings Reviewer, Model Builder (DCF/LBO/3-statement), Valuation Reviewer, GL Reconciler, Month-End Closer, Statement Auditor, KYC Screener | `claude plugin marketplace add anthropics/financial-services` |
| **Legal** | [anthropics/claude-for-legal](https://github.com/anthropics/claude-for-legal) ![stars](https://img.shields.io/github/stars/anthropics/claude-for-legal?style=flat-square) | Practice-area plugins (commercial, corporate/M&A, employment, privacy, regulatory, AI governance, IP, litigation), each set up with an interview that captures your playbook | see repo |
| **Product / ops / growth** | alirezarezvani/claude-skills → `product-skills`, `pm-skills`, `business-growth-skills`, `marketing-skills` | RICE and PRDs, Jira/Confluence/scrum, customer success, sales engineering, RevOps, 40+ marketing skills | `/plugin install <name>@claude-code-skills` |

**Build patterns that make it good:**
- **One job per worker**, with narrow tools and a defined output format.
- Connect workers to real systems through **MCP** (use `mcp-builder`) rather than copy-paste.
- **Capture your playbook** (pricing rules, brand voice, approval limits) as a skill. A cold-start interview like the one in claude-for-legal is a good template.

### 📈 Oversight Agents (agents that monitor agents)

This tier monitors, evaluates and improves every other agent. It has three layers to build:

1. **Trace:** record every step, tool call, cost and latency.
2. **Evaluate:** an evaluator agent (LLM-as-judge) scores runs against rubrics: accuracy, policy compliance, tone, task success.
3. **Alert & improve:** flag regressions, report up the org, and turn failures into datasets and skill fixes.

**Skills that build the evaluator:**

| Repo / skill | What you get | Install |
|---|---|---|
| [langfuse/skills](https://github.com/langfuse/skills) → `langfuse` | Teaches your coding agent to instrument agents properly and run eval workflows, including **LLM-as-judge calibration**: it checks the judge against ground truth and iterates until the two agree. | `npx skills add langfuse/skills` |
| muratcankoylan/Agent-Skills-for-Context-Engineering → `advanced-evaluation`, `harness-engineering` | Judge techniques (direct scoring, pairwise comparison, rubric generation, bias mitigation) and harness design with locked metrics, durable logs, rollback and **human approval boundaries**. | see Foundations |

**Platforms the oversight agent runs on (open source, self-hostable):**

| Repo | Best for | Licence |
|---|---|---|
| [langfuse/langfuse](https://github.com/langfuse/langfuse) ![stars](https://img.shields.io/github/stars/langfuse/langfuse?style=flat-square) | The most widely adopted: tracing, agent graphs, tool-call analytics, alerts, evals | MIT |
| [comet-ml/opik](https://github.com/comet-ml/opik) ![stars](https://img.shields.io/github/stars/comet-ml/opik?style=flat-square) | Agent testing: assertion-based tests, LLM-as-judge, automated optimisation | Apache-2.0 |
| [Arize-ai/phoenix](https://github.com/Arize-ai/phoenix) ![stars](https://img.shields.io/github/stars/Arize-ai/phoenix?style=flat-square) | OpenTelemetry-native tracing and evals | Elastic 2.0 |
| [confident-ai/deepeval](https://github.com/confident-ai/deepeval) ![stars](https://img.shields.io/github/stars/confident-ai/deepeval?style=flat-square) | Evals as a test suite in CI | Apache-2.0 |
| [AgentOps-AI/agentops](https://github.com/AgentOps-AI/agentops) ![stars](https://img.shields.io/github/stars/AgentOps-AI/agentops?style=flat-square) | Agent session replay and debugging across frameworks | MIT |
| [mlflow/mlflow](https://github.com/mlflow/mlflow) ![stars](https://img.shields.io/github/stars/mlflow/mlflow?style=flat-square) | Tracing, evaluation, prompt optimisation and governance in one place | Apache-2.0 |

**Build patterns that make it good:**
- Keep the judge **independent**: use a different model or a separate context from the agent being graded.
- Score only **observable evidence** (tool calls, outputs), never the agent's own account of what it did.
- **Calibrate** the judge on human-labelled examples before trusting it.
- Feed every failure back into a **regression dataset** and re-run it whenever a skill changes.

---

## 3. Making agents the best they can be

A checklist for any business agent before it goes live:

- [ ] **Design brief:** a [brief](#0-start-here-write-a-design-brief) exists, with risk, compliance, usability and understanding all signed off.
- [ ] **Transparency:** users are told it's AI, what it can't do, and how to reach a human.
- [ ] **Context:** the agent loads company context (who we are, goals, rules) and nothing it doesn't need.
- [ ] **Expertise:** domain knowledge lives in versioned **skills**, not in a long prompt.
- [ ] **Tools:** real systems are connected through **MCP**, with least-privilege access.
- [ ] **Memory:** decisions and learnings persist between runs where needed.
- [ ] **Roles:** each agent has one job, and a router or orchestrator handles hand-offs.
- [ ] **Evals:** there's a test set of real tasks with a calibrated judge, run on every change.
- [ ] **Observability:** every run is traced, with cost, latency and success tracked.
- [ ] **Guardrails:** money, legal, customer-facing and irreversible actions need human approval.
- [ ] **Feedback loop:** failures become new test cases and skill fixes.

---

## 4. Deploy & run your agents

Pick where your agent runs based on **who is building it**, **how risky it is** and **which tools your organisation already uses**.

### Deployment options

| Option | Examples | Best for | Skill needed | Watch-outs |
|---|---|---|---|---|
| **1. Inside your AI assistant** | Claude with **Projects + skills + plugins**, scheduled tasks and connectors to your apps | Personal and team agents: research, drafting, analysis, recurring reports. Fastest start; ideal for advisory-board and executive agents | None | Usually runs on behalf of one user; use team or enterprise plans for shared admin controls |
| **2. No-code builder in your office suite** | **Microsoft Copilot Studio** (Teams, M365, Power Platform), **Google Workspace Studio / Gemini Enterprise** | Organisations standardised on Microsoft or Google that want IT-governed agents inside Teams, Outlook, Gmail or Docs | None to low | Tied to that ecosystem; check licences and data policies with IT |
| **3. Workflow automation with AI steps** | **Zapier** (AI by Zapier), **Make**, **n8n** (open source, self-hostable) | Event-driven worker agents: "when an email, form or ticket arrives → AI step → approval → action". Huge app libraries | Low | Costs scale with runs; keep approval steps on external actions |
| **4. Visual agent builder from a model provider** | **OpenAI Agent Builder** (AgentKit) and similar | Product teams prototyping agents visually, then exporting to code | Low to medium | Tied to one model vendor |
| **5. Managed agent platform** | **Claude Managed Agents**, **AWS Bedrock AgentCore**, **Microsoft Foundry Agent Service**, **Google Gemini Enterprise Agent Platform** | Production, customer-facing or **High-risk** agents that need identity, scoped permissions, memory, tracing, isolation and scale | Developer support | More setup; pricing per usage; pick the cloud your data already lives in |
| **6. Self-hosted with an agent SDK** | **Claude Agent SDK**, **LangGraph**, **CrewAI**, **OpenAI Agents SDK** in your own container, VM or serverless functions; headless `claude -p` in CI or on a schedule | Full control over data residency, integrations and cost | Developer team | You own security, scaling, monitoring and updates |

**About the managed platforms (option 5):**
- **Claude Managed Agents:** Anthropic hosts the agent loop for you and handles state, memory, permissions, scheduled runs and session tracing.
- **AWS Bedrock AgentCore:** works with any model and runs agents built in most open-source frameworks (CrewAI, LangGraph, LlamaIndex, Google ADK, OpenAI Agents SDK, Strands).
- **Microsoft Foundry Agent Service** and **Google Gemini Enterprise Agent Platform** (formerly Vertex AI Agent Engine) offer the same building blocks under their own names: runtime, memory, a tool gateway, agent identity, observability and governance.

### Quick chooser

```mermaid
flowchart TD
    A{Who is building it?} -->|Business user, no code| B{Where does your team work?}
    A -->|Developers available| F{Risk level from the design brief}
    B -->|In an AI assistant like Claude| O1[Option 1: assistant + skills]
    B -->|Microsoft 365 or Google Workspace| O2[Option 2: suite agent builder]
    B -->|Across many SaaS apps| O3[Option 3: Zapier, Make or n8n]
    F -->|Low / Medium| O4[Option 1, 3 or 4]
    F -->|High or customer-facing| O5[Option 5: managed platform]
    F -->|Strict data residency or custom| O6[Option 6: self-host with SDK]
```

### How to run agents well

**Choose the trigger:**
- **On request:** a person asks in chat, Teams, Slack or email. Best for advisory and executive agents.
- **On a schedule:** e.g. a Monday pipeline review or a month-end close checklist.
- **On an event:** a new email, form, ticket, file or CRM change triggers a worker agent.

**Roll out in stages:**

| Stage | What the agent does | Move on when… |
|---|---|---|
| 1. **Shadow** | Drafts in the background while humans still do the work; compare results | It matches or beats humans on your success measures |
| 2. **Assisted** | Prepares the action; a human approves each one | Approval rate is high and errors are rare and minor |
| 3. **Autonomous within limits** | Acts alone inside set limits (value, volume, scope). **Low/Medium risk only** | Ongoing: monitored by an [Oversight agent](#-oversight-agents-agents-that-monitor-agents) |

**Operate it:**
- **Monitor** success rate, errors, cost per task, latency and user feedback on a dashboard (see Oversight tools).
- **Review** on a fixed cadence: weekly at first, then monthly. Name the person who reviews.
- **Set a pause trigger and a kill switch**, e.g. error rate over X%, a complaint, or a cost spike.
- **Version everything:** skills, prompts and connectors. Re-run your test set before every change goes live.
- **Keep records** of runs and decisions for audit, for as long as your compliance section requires.

---

## 5. Reference implementations

| Repo | What to learn |
|---|---|
| [anthropics/financial-services](https://github.com/anthropics/financial-services) → `managed-agent-cookbooks/` | Production agent design: `agent.yaml`, worker sub-agents, per-agent security notes |
| [anthropics/claude-agent-sdk-demos](https://github.com/anthropics/claude-agent-sdk-demos) | Official example agents on the Claude Agent SDK |
| [openai/openai-cs-agents-demo](https://github.com/openai/openai-cs-agents-demo) ![stars](https://img.shields.io/github/stars/openai/openai-cs-agents-demo?style=flat-square) | Triage → specialist hand-offs with guardrails (a customer-support pattern) |
| [TauricResearch/TradingAgents](https://github.com/TauricResearch/TradingAgents) ![stars](https://img.shields.io/github/stars/TauricResearch/TradingAgents?style=flat-square) | Multi-agent debate among analyst, researcher and trader roles (research only, not investment advice) |

---

## 6. Directories

| Directory | Why use it |
|---|---|
| [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills) | Large list with a Business & Marketing section and app-automation skills |
| [VoltAgent/awesome-agent-skills](https://github.com/VoltAgent/awesome-agent-skills) | Community-maintained, cross-agent |
| [travisvn/awesome-claude-skills](https://github.com/travisvn/awesome-claude-skills) | One of the original curated lists |
| [heilcheng/awesome-agent-skills](https://github.com/heilcheng/awesome-agent-skills) | Official skills from many vendors |
| [skills.sh](https://skills.sh) | Searchable index with install counts |

---

## 7. Installing safely

Skills can include scripts your agent will run.

1. **Read the `SKILL.md` and any `scripts/`** before installing. Prefer `git clone` and review over `curl … | bash`.
2. **Favour official, maintained repos.** Check commits, issues and licence.
3. **Pin a version** (a commit or tag) for anything touching customer data or money.
4. **Keep humans in the loop.** Agents advise and draft; people approve.

---

## 8. Contributing

Know a skill that makes business agents better? Open a PR with the repo link, a one-line description of **what it improves**, the install command, and where it fits (Foundations, Advisory, Executive, Worker, Oversight).

---

*Not affiliated with Anthropic, OpenAI, Microsoft or any listed project.*
