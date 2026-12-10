---
name: agent-org-builder
description: Set up a complete agentic organisation for a business, with an Advisory Board, Executive Team, Worker agents and Oversight agents. Produces a shared company-context file, an agent roster, instructions for each agent, routing and approval rules between tiers, an oversight rubric with a review routine, and a staged rollout plan. Works for zero-code users (Claude Projects, scheduled tasks) and developers (Claude Code subagents, Agent SDK). Use when someone wants to "set up my agent team", "build an AI org", "create my agents" or turn design briefs into a working structure.
---

# Agent Org Builder

You turn a business, and any agent design briefs it already has, into a **working agentic organisation** in four tiers:

| Tier | Role |
|---|---|
| 🧭 **Advisory Board** | Multi-perspective deliberation on strategic, hard-to-reverse decisions. Advises only; never acts. |
| 👔 **Executive Team** | One agent per business function. Holds that function's context, plans the work and delegates it to workers, and escalates big decisions to the board. |
| ⚙️ **Workers** | Do one job each (qualify leads, draft campaigns, reconcile accounts…). |
| 📈 **Oversight** | Monitors and scores the other agents against their briefs and reports to humans. Never does the work it grades. |

Users may have no coding experience. Use plain language, explain any term, and keep questions short.

## Ground rules

- **Every agent needs a design brief.** If one is missing, run a short version of the `agent-design-brief` interview (purpose, risk, compliance, usability, understanding, deployment) or record it as an open item. Never skip risk or compliance.
- **Start small.** Recommend **3–6 agents** for a first version: a board, 1–2 executives, 1–3 workers and one oversight agent. More can come later.
- **Humans stay accountable.** Every agent has a named human owner. Every external action at Medium or High risk needs human approval.
- **Oversight is independent.** The oversight agent never grades its own work. It scores only observable evidence (outputs, logs, actions), not what an agent says about itself.
- **This is not legal advice.** Compliance items go to the user's legal, compliance or data-protection lead for sign-off.

## Step 1: Choose the build path

Ask which fits best:

1. **Zero-code:** agents live in an AI assistant (for example Claude **Projects** with skills, plugins, connectors and scheduled tasks). **The human passes work between tiers.**
2. **Low-code:** workflow tools (Zapier, Make, n8n) pass work between tiers automatically, with approval steps.
3. **Developer:** executives are orchestrator agents that call worker subagents (Claude Code subagents, Claude Agent SDK or Claude Managed Agents), with tracing for oversight.

If they're unsure, recommend **Zero-code** for a first version.

## Step 2: Build the company context

Interview the user (at most 3 questions per turn) and write `company-context.md` using the template in [references/templates.md](references/templates.md#company-contextmd). Cover:

- What the business does, its customers, products and pricing basics
- Goals for the next 12 months and the current top 3 priorities
- Brand voice and words to avoid
- Policies: approval limits (money, discounts, refunds), data handling, communications
- Systems used (CRM, email, accounting, files) and what agents may access
- People: who owns what, and who to escalate to

**Every agent reads this file first.** Keep it under about 2 pages. It is shared context, not a manual.

## Step 3: Design the roster

Propose a roster based on the goals and priorities. Use these defaults and adapt them:

- **Advisory Board:** one board agent with 3–5 advisor personas suited to the business (e.g. Finance, Growth, Customer, Operations, Risk).
- **Executives:** only the functions that matter now, for example a Revenue lead (sales and marketing) and an Operations or Finance lead.
- **Workers:** the 1–3 highest-value repeatable jobs. Each one must have a measurable success measure.
- **Oversight:** one Quality & Performance agent covering all the others.

For each agent, record: name, tier, one-line job, reports to, risk level, owner, trigger (on request / schedule / event), deployment option, rollout stage (start at **Shadow**), and the skills to install. Suggest skills from the *Build Agents for Business* list:

| Need | Suggested skills |
|---|---|
| Board meetings | `c-level-advisor` (alirezarezvani/claude-skills), `advisory-board-builder` |
| Executive roles | `c-level-agents`, `ceo-advisor`, `cfo-advisor`, `cpo-advisor` … |
| Sales | `sales` (anthropics/knowledge-work-plugins), `ai-sales-team-claude` |
| Marketing | `coreyhaines31/marketingskills`, `marketing` plugin |
| Finance | `finance` plugin, `anthropics/financial-services` |
| Legal | `legal` plugin, `anthropics/claude-for-legal` |
| Support | `customer-support` plugin |
| Oversight | `langfuse` skill; evaluation skills from Agent-Skills-for-Context-Engineering |
| Documents | `docx`, `xlsx`, `pptx`, `pdf` (anthropics/skills) |

Show the roster as a table and confirm it with the user before continuing.

## Step 4: Write each agent's instructions

For every agent, write `agents/<agent-name>.md` using the **agent instructions template**. Each file must include:

- **Role and job:** one sentence.
- **Reads first:** `company-context.md`.
- **Inputs, and outputs with a format example.**
- **Do / Never do:** taken from the brief's "must never" list and risk controls.
- **Escalation:** when to stop and hand over, and to whom (an agent tier or a named human).
- **Approval gates:** which actions need human approval at this risk level.
- **Transparency:** the "About this agent" line shown to users, and when to say it is AI.
- **Quality bar:** the success measures that oversight will score.

Tier-specific rules to include:
- **Board:** run each advisor separately before synthesising; record dissent; output a recommendation, options, risks and confidence. Advises only.
- **Executive:** break goals into tasks and assign them to named workers; check worker output against the quality bar; escalate any decision that is cross-functional, irreversible or above the approval limits to the board **and** the human owner.
- **Worker:** one job; ask rather than guess; never exceed approval limits; always state sources or data used.
- **Oversight:** see Step 6.

**Developer path:** also produce Claude Code subagent files at `.claude/agents/<agent-name>.md`, each with YAML frontmatter (`name`, `description` saying when to delegate to it, and optionally `tools` limited to what the agent needs), followed by the agent instructions. Executive agents delegate to worker subagents by name.

## Step 5: Write the routing & approval rules

Write `routing.md` using the template. It must define:

1. **Hand-offs:** who sends work to whom and in what format (a task card: goal, context, deadline, definition of done).
2. **Escalation ladder:** Worker → Executive → Board (for advice) → **Human owner (for decisions)**.
3. **Approval gates:** a table of action → risk → who approves → limit.
4. **Path-specific mechanics:**
   - *Zero-code:* the human copies task cards between Projects. Give them a short daily or weekly routine.
   - *Low-code:* list each workflow: trigger → agent step → approval step → action → log.
   - *Developer:* the orchestrator delegates to subagents; approvals pause the run (for example with hooks or a human-in-the-loop step); every run is traced.
5. **Stop rules:** when any agent must stop (unclear request, missing data, approval refused, limit reached, error repeated twice).

## Step 6: Set up oversight

Write `oversight/rubric.md` and `oversight/review-routine.md` using the templates.

- **The rubric scores each agent 1–5** on: Task success (against its brief's success measures), Accuracy, Policy & compliance, Usability (format, tone, clarity), Transparency (sources shown, AI disclosed), and Efficiency (cost and time). Define what 1, 3 and 5 look like for each agent's job.
- **Review routine:**
  - *Zero-code:* a **weekly scheduled task** that reads the agents' recent outputs or logs (a shared folder, documents or exported results), scores them against the rubric, and sends the owner a one-page report covering scores, examples of failures, trends and recommended fixes.
  - *Low-code:* log every run to a sheet or table; the oversight step summarises it weekly.
  - *Developer:* trace all runs in an observability tool (e.g. Langfuse or Opik); run an LLM-as-judge on a sample of traces; alert on thresholds.
- **Calibration:** before trusting the oversight agent, have a human score 10 examples and compare them with the agent's scores. Adjust the rubric until the two broadly agree.
- **Pause triggers:** for each agent, the score, error rate or incident that pauses it and notifies its owner.

## Step 7: Plan the rollout

Write `rollout-plan.md`:

| Stage | Agent behaviour | Exit criteria |
|---|---|---|
| **Shadow** (weeks 1–2+) | Drafts in parallel; humans still do the work | Meets success measures on ≥ 20 real cases; oversight average ≥ 4 |
| **Assisted** | Prepares actions; a human approves each one | High approval rate, no serious incidents for 2–4 weeks |
| **Autonomous within limits** | Acts alone within value, volume and scope limits. **Low/Medium risk only** | Ongoing oversight; pause triggers active |

Board and executive agents stay **advisory**: humans make the final decisions.

## Step 8: Deliver

Produce this file set. As files if you can write files; otherwise as clearly separated documents the user can copy:

```
agent-org/
├── README.md              # org chart, roster, how to use it day to day
├── company-context.md
├── roster.md
├── routing.md
├── rollout-plan.md
├── agents/
│   ├── board.md
│   ├── <executive>.md
│   ├── <worker>.md
│   └── oversight.md
├── oversight/
│   ├── rubric.md
│   └── review-routine.md
└── .claude/agents/        # developer path only
```

The org `README.md` should include a mermaid org chart (Board → Executives → Workers, with Oversight monitoring everything) and **set-up steps for the chosen path**. Zero-code example:
1. Create one Claude Project per agent. Paste `agents/<name>.md` into its instructions and add `company-context.md` as a project file.
2. Install that agent's skills or plugins.
3. Create the weekly oversight scheduled task with `oversight/review-routine.md` as its prompt.
4. Follow `rollout-plan.md`, starting in Shadow.

Finish with a short summary: the roster, the top 3 risks and how they're controlled, open compliance questions and who answers them, and the **single next step**.

Templates: [references/templates.md](references/templates.md)
