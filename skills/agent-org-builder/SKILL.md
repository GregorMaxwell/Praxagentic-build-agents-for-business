---
name: agent-org-builder
description: Set up an agentic organisation for a business. Shows a menu and diagram of every agent it can build (Advisory Board, Executive Team, Worker and Oversight agents), lets the user pick only the ones they want, and points out missing agents that would help the business run better or leaner. Produces a shared company-context file, an agent roster, instructions for each agent, routing and approval rules between tiers, an oversight rubric with a review routine, and a staged rollout plan. Works for zero-code users (Claude Projects, scheduled tasks) and developers (Claude Code subagents, Agent SDK). Use when someone wants to "set up my agent team", "build an AI org", "create my agents" or turn design briefs into a working structure.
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

- **The user chooses.** Always show the menu of agents first and build **only what the user picks**. Recommend; never impose.
- **Every agent needs a design brief.** If one is missing, run a short version of the `agent-design-brief` interview (purpose, risk, compliance, usability, understanding, deployment) or record it as an open item. Never skip risk or compliance.
- **Start small.** For a first version, suggest picking **3–6 agents**. More can be added later by running this skill again.
- **Humans stay accountable.** Every agent has a named human owner. Every external action at Medium or High risk needs human approval.
- **Oversight is independent.** The oversight agent never grades its own work. It scores only observable evidence (outputs, logs, actions), not what an agent says about itself.
- **This is not legal advice.** Compliance items go to the user's legal, compliance or data-protection lead for sign-off.

## Step 1: Show the menu of agents and let the user choose

Open by showing **everything this skill can build**, using the catalogue in [references/agent-catalogue.md](references/agent-catalogue.md).

1. **Show the diagram.** Use the best format the interface supports: a rendered diagram or visual if you can draw one, otherwise the mermaid diagram, otherwise the **text version**. Always keep the agent IDs (A1, E2, W5, O1…) visible so the user can pick by ID.
2. **Explain the tiers in one line each**, and say that board and executive agents advise and plan while workers do the jobs and oversight checks the others.
3. **Ask two short questions first**, because they shape the recommendations:
   - *"In a sentence, what does your business do?"*
   - *"What takes up the most time, or causes the most headaches, right now?"*
4. **Ask the user to choose.** For example: *"Which agents would you like? Pick any by ID or name, e.g. 'A1, E2, W1, W5, O1', or tell me the problem and I'll suggest a set."* Use multiple-choice or tappable options if the interface has them, one tier at a time, with multi-select. Otherwise accept a typed list.
   - If they ask for suggestions, propose a starter set based on their answers (usually a board, one executive, 1–3 workers matched to their biggest time sinks, and O1), then let them edit it.
   - If they describe a need the catalogue doesn't cover, offer a **custom agent** in the closest tier.

## Step 2: Gap & lean check

Before building, review their selection against the **Gap & lean rules** in the catalogue:

1. **Gaps (run better).** List each agent they've missed that would clearly help. For each: **what it is, why it matters for their business specifically, and what adding it involves.** Prioritise the most important 1–3; don't overwhelm. Always flag a missing **Oversight** agent once any worker or executive is chosen.
2. **Lean (run leaner).** Point out overlaps, agents that could be merged, tiers that are unnecessary at their size, rare tasks better handled by an on-demand skill, and workers that could run on a simple trigger.
3. **Risk flags.** Note any High-risk choice (e.g. W16 Recruiting Coordinator) and the controls it will need.
4. **Show the proposed org** as a small diagram or text tree of **only their agents**, with recommended additions marked "(suggested)" and suggested merges shown.
5. **Let them decide** on each recommendation: accept, defer ("maybe later") or decline. Record deferred items in the org README under "Future agents". Respect their choice, and note any declined Oversight agent as an open risk.

Confirm the final list before continuing.

## Step 3: Choose the build path

Ask which fits best:

1. **Zero-code:** agents live in an AI assistant (for example Claude **Projects** with skills, plugins, connectors and scheduled tasks). **The human passes work between tiers** (or E1 Chief of Staff helps route).
2. **Low-code:** workflow tools (Zapier, Make, n8n) pass work between tiers automatically, with approval steps.
3. **Developer:** executives are orchestrator agents that call worker subagents (Claude Code subagents, Claude Agent SDK or Claude Managed Agents), with tracing for oversight.

If they're unsure, recommend **Zero-code** for a first version. Different agents can use different paths (e.g. workers on a low-code trigger, board and executives in Projects).

## Step 4: Build the company context

Interview the user (at most 3 questions per turn) and write `company-context.md` using the template in [references/templates.md](references/templates.md#company-contextmd). Reuse what they already told you. Cover:

- What the business does, its customers, products and pricing basics
- Goals for the next 12 months and the current top 3 priorities
- Brand voice and words to avoid
- Policies: approval limits (money, discounts, refunds), data handling, communications
- Systems used (CRM, email, accounting, files) and what agents may access
- People: who owns what, and who to escalate to

**Every agent reads this file first.** Keep it under about 2 pages. It is shared context, not a manual.

## Step 5: Complete the roster for the chosen agents

For **each chosen agent only**, run a short design brief and record: name, catalogue ID, tier, one-line job, reports to, risk level (start from the catalogue default and adjust), owner, trigger (on request / schedule / event), deployment option, rollout stage (start at **Shadow**), and the skills to install. The catalogue lists suggested skills per agent. More options:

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

If a chosen agent's "reports to" executive wasn't picked, it reports to **E1** if chosen, otherwise directly to the human owner.

Show the roster as a table and confirm it with the user before continuing.

## Step 6: Write each agent's instructions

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
- **Oversight:** see Step 8.

**Developer path:** also produce Claude Code subagent files at `.claude/agents/<agent-name>.md`, each with YAML frontmatter (`name`, `description` saying when to delegate to it, and optionally `tools` limited to what the agent needs), followed by the agent instructions. Executive agents delegate to worker subagents by name.

## Step 7: Write the routing & approval rules

Write `routing.md` using the template. It must define:

1. **Hand-offs:** who sends work to whom and in what format (a task card: goal, context, deadline, definition of done).
2. **Escalation ladder:** Worker → Executive → Board (for advice) → **Human owner (for decisions)**.
3. **Approval gates:** a table of action → risk → who approves → limit.
4. **Path-specific mechanics:**
   - *Zero-code:* the human copies task cards between Projects. Give them a short daily or weekly routine.
   - *Low-code:* list each workflow: trigger → agent step → approval step → action → log.
   - *Developer:* the orchestrator delegates to subagents; approvals pause the run (for example with hooks or a human-in-the-loop step); every run is traced.
5. **Stop rules:** when any agent must stop (unclear request, missing data, approval refused, limit reached, error repeated twice).

## Step 8: Set up oversight

Write `oversight/rubric.md` and `oversight/review-routine.md` using the templates.

- **The rubric scores each agent 1–5** on: Task success (against its brief's success measures), Accuracy, Policy & compliance, Usability (format, tone, clarity), Transparency (sources shown, AI disclosed), and Efficiency (cost and time). Define what 1, 3 and 5 look like for each agent's job.
- **Review routine:**
  - *Zero-code:* a **weekly scheduled task** that reads the agents' recent outputs or logs (a shared folder, documents or exported results), scores them against the rubric, and sends the owner a one-page report covering scores, examples of failures, trends and recommended fixes.
  - *Low-code:* log every run to a sheet or table; the oversight step summarises it weekly.
  - *Developer:* trace all runs in an observability tool (e.g. Langfuse or Opik); run an LLM-as-judge on a sample of traces; alert on thresholds.
- **Calibration:** before trusting the oversight agent, have a human score 10 examples and compare them with the agent's scores. Adjust the rubric until the two broadly agree.
- **Pause triggers:** for each agent, the score, error rate or incident that pauses it and notifies its owner.

## Step 9: Plan the rollout

Write `rollout-plan.md`:

| Stage | Agent behaviour | Exit criteria |
|---|---|---|
| **Shadow** (weeks 1–2+) | Drafts in parallel; humans still do the work | Meets success measures on ≥ 20 real cases; oversight average ≥ 4 |
| **Assisted** | Prepares actions; a human approves each one | High approval rate, no serious incidents for 2–4 weeks |
| **Autonomous within limits** | Acts alone within value, volume and scope limits. **Low/Medium risk only** | Ongoing oversight; pause triggers active |

Board and executive agents stay **advisory**: humans make the final decisions.

## Step 10: Deliver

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

The org `README.md` should include a mermaid org chart of **the user's chosen agents** (Board → Executives → Workers, with Oversight monitoring), a "Future agents" list of deferred recommendations, and **set-up steps for the chosen path**. Zero-code example:
1. Create one Claude Project per agent. Paste `agents/<name>.md` into its instructions and add `company-context.md` as a project file.
2. Install that agent's skills or plugins.
3. Create the weekly oversight scheduled task with `oversight/review-routine.md` as its prompt.
4. Follow `rollout-plan.md`, starting in Shadow.

Finish with a short summary: the roster, any recommended agents they declined or deferred, the top 3 risks and how they're controlled, open compliance questions and who answers them, and the **single next step**.

Templates: [references/templates.md](references/templates.md) · Agent menu, gap & lean rules: [references/agent-catalogue.md](references/agent-catalogue.md)
