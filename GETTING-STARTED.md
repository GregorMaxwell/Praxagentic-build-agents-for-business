# Getting Started: Build Your Agentic Organisation

This guide shows how to use this repo to build the four-tier agent structure (**Advisory Board → Executive Team → Workers**, with **Oversight** watching all of them) for your business.

```mermaid
flowchart TD
    C[(company-context.md<br/>read by every agent)]
    B["🧭 Advisory Board"] -->|advice| E["👔 Executives"]
    E -->|task cards| W["⚙️ Workers"]
    W -->|results| E
    E -->|decisions needed| H(("👤 Human owner"))
    B -->|recommendations| H
    O["📈 Oversight"] -. scores .-> E
    O -. scores .-> W
    O -->|weekly report| H
    C --- B & E & W & O
```

**Time needed:** about 2–4 hours for a first version with zero code, spread over a week.

---

## Before you start: pick your path

| | 🟢 Zero-code | 🟡 Low-code | 🔵 Developer |
|---|---|---|---|
| **Agents live in** | An AI assistant (e.g. Claude Projects with skills, plugins and scheduled tasks) | Workflow tools (Zapier, Make, n8n) calling an AI model | Claude Code subagents, Claude Agent SDK or Claude Managed Agents |
| **Who moves work between tiers** | **You.** You pass task cards between agents | Workflows, automatically, with approval steps | Orchestrator agents, automatically |
| **Oversight** | Weekly scheduled review task | Run log in a sheet plus a weekly AI summary | Full tracing (Langfuse/Opik) plus automated LLM-as-judge |
| **Best for** | Founders, small teams, first versions | Ops teams with repeatable, event-driven work | Production, customer-facing, scaled agents |

**Not sure? Start with zero-code.** You can move individual agents to low-code or developer later without redesigning anything: the briefs, context, instructions and rubric carry over.

---

## The 6 steps

### Step 1: Install the two Praxagentic skills

| Skill | What it does |
|---|---|
| [`agent-design-brief`](skills/agent-design-brief/SKILL.md) | Interviews you and writes a design brief for one agent covering risk, compliance, usability, understanding and deployment |
| [`agent-org-builder`](skills/agent-org-builder/SKILL.md) | Turns your business and briefs into the full structure: company context, roster, agent instructions, routing, oversight and rollout |

**With a terminal (Claude Code, Codex, Cursor…):**
```bash
npx skills add GregorMaxwell/Praxagentic-build-agents-for-business
```

**Without a terminal (Claude app):** on this repo's GitHub page click **Code → Download ZIP** and unzip it. Then zip each folder inside `skills/` separately and upload each one as a skill in your AI assistant (in Claude, look for the Skills section in Settings).

### Step 2: Run the org builder

Start a new conversation and say:

> **"Use the agent-org-builder skill to set up my agent team. My business is <one-line description>."**

It will:
1. **Show you the menu**: a diagram of all 35 agents it can build across the four tiers ([see the catalogue](skills/agent-org-builder/references/agent-catalogue.md)), each with an ID such as A1, E2, W5 or O1.
2. **Let you pick only the agents you want**, by ID, by name, or by describing your problem so it can suggest a set.
3. **Check your selection.** It tells you about missing agents that would help you run **better** (e.g. *"you picked three workers but no oversight, so nobody checks their work"*) and ways to run **leaner** (e.g. *"merge the Content Writer and SEO Optimiser at your size"*). You accept, defer or decline each suggestion.
4. Ask which path you're on (zero-code, low-code or developer).
5. Interview you to write **`company-context.md`**, the single file every agent reads first.
6. Run a short **design brief** for each chosen agent, so risk, compliance, usability and understanding are covered.
7. Write **instructions for each agent**, **routing and approval rules**, an **oversight rubric and review routine**, and a **rollout plan**.

You get an `agent-org/` folder:

```
agent-org/
├── README.md            # your org chart and day-to-day routine
├── company-context.md
├── roster.md
├── routing.md
├── rollout-plan.md
├── agents/              # one instruction file per agent
└── oversight/           # rubric.md + review-routine.md
```

> ⚖️ Send the compliance items from the briefs to your legal, compliance or data-protection lead before go-live. This repo is not legal advice.

### Step 3: Install skills for each agent

Each agent's file lists the skills it needs. The common ones:

| Tier | Install | From |
|---|---|---|
| 🧭 Board | `c-level-advisor` (board meetings) | [alirezarezvani/claude-skills](https://github.com/alirezarezvani/claude-skills) |
| 👔 Executives | `c-level-agents`, or single advisors (`cfo-advisor`, `cpo-advisor`…) | alirezarezvani/claude-skills |
| ⚙️ Workers | Function plugins (`sales`, `marketing`, `finance`, `legal`, `customer-support`…) | [anthropics/knowledge-work-plugins](https://github.com/anthropics/knowledge-work-plugins) |
| ⚙️ Workers | Marketing pack | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) |
| ⚙️ Workers | Finance agents | [anthropics/financial-services](https://github.com/anthropics/financial-services) |
| ⚙️ Workers | Documents (Word, Excel, PowerPoint, PDF) | [anthropics/skills](https://github.com/anthropics/skills) |
| 📈 Oversight | `langfuse` (developer path) | [langfuse/skills](https://github.com/langfuse/skills) |

Only install what your roster needs. Read each skill before installing it (see [Installing safely](README.md#7-installing-safely)).

### Step 4: Set the agents up on your path

<details open>
<summary><strong>🟢 Zero-code: Claude Projects</strong></summary>

1. **Create one Project per agent** (e.g. "🧭 Board", "👔 Revenue Lead", "⚙️ Lead Qualifier", "📈 Oversight").
2. Paste `agents/<name>.md` into the Project's **instructions**.
3. Add `company-context.md` (plus `routing.md` for executives) as **project files**.
4. Turn on the skills or plugins and any **connectors** (email, drive, CRM) the agent needs. Read-only access is enough to start.
5. Create the **Oversight scheduled task** using `oversight/review-routine.md` as its prompt (e.g. every Friday at 4pm).
6. Create scheduled tasks for any workers that run on a schedule.

**Your routine as the link between tiers:**
- **Daily (10 min):** open the Executive Project → *"What should the workers do today?"* → copy each task card into the right Worker Project → bring results back to the Executive.
- **Weekly:** read the Oversight report and apply the fixes it recommends.
- **When a big decision comes up:** take it to the Board Project → *"Board meeting: should we <decision>?"* → **you** decide.
</details>

<details>
<summary><strong>🟡 Low-code: Zapier / Make / n8n</strong></summary>

1. Do the zero-code setup for the **Board** and **Executives**. They stay conversational.
2. Build each **Worker** as a workflow, following `routing.md`:
   `Trigger (new lead / email / form / ticket) → AI step (agent instructions + company context) → Approval step (Slack/Teams/email) → Action (CRM update, send) → Log row`
3. Log every run (input, output, approved?, edited?, time, cost) to a sheet. This is your oversight data.
4. Add a weekly workflow that sends the log and `oversight/rubric.md` to an AI step and emails the report to the owner.
5. Keep **approval steps on every external action** until the rollout plan says otherwise.
</details>

<details>
<summary><strong>🔵 Developer: Claude Code / Agent SDK / Managed Agents</strong></summary>

1. Ask the org builder for the developer path. It also writes `.claude/agents/<name>.md` **subagent** files.
2. Put `company-context.md` and `routing.md` where every agent loads them (e.g. reference them from `CLAUDE.md` or the system prompt).
3. Make each **Executive** an orchestrator that delegates to **Worker** subagents by name, with tools limited per agent.
4. Add **approval pauses** (hooks or human-in-the-loop steps) for every gated action in `routing.md`.
5. **Trace every run** to Langfuse, Opik or a similar tool. Run the oversight rubric as an **LLM-as-judge** on sampled traces, **calibrated** against 10+ human-scored examples. Alert on the pause triggers.
6. Deploy using one of the options in [Deploy & run your agents](README.md#4-deploy--run-your-agents): Claude Managed Agents, a cloud agent runtime, or self-hosted.
</details>

### Step 5: Roll out in stages

| Stage | What happens | Move on when |
|---|---|---|
| **1. Shadow** | Workers draft; people still do the real work; compare the two | ≥ 20 real cases meet the success measures; oversight average ≥ 4/5 |
| **2. Assisted** | Workers prepare actions; a human approves each one | High approval rate, no serious incidents for 2–4 weeks |
| **3. Autonomous within limits** | Workers act alone inside value, volume and scope limits. **Low/Medium risk only** | Ongoing, with pause triggers active |

Board and Executive agents **stay advisory**: people make the final decisions.

### Step 6: Improve every week

Use the Oversight report to:
- **Fix instructions** where agents misunderstood.
- **Add a skill** where an agent lacks expertise.
- **Add failed cases to a test list** and re-check them before changing any agent.
- **Promote, hold or pause** each agent according to the rollout plan.
- **Update `company-context.md`** when priorities, policies or prices change.

---

## Worked example: a 12-person B2B design studio (zero-code)

**Goal:** grow new business without hiring a salesperson.

| Agent | Tier | Job | Risk | Trigger | Starts at |
|---|---|---|---|---|---|
| Studio Board (Finance, Growth, Client, Operations advisors) | 🧭 | Monthly strategy and big decisions (pricing, hiring, new services) | Low | On request | Advisory |
| Growth Lead | 👔 | Turns growth goals into weekly sales and marketing tasks; reviews worker output | Medium | Monday plan + on request | Advisory |
| Lead Researcher | ⚙️ | Researches inbound enquiries and scores fit against the ideal client profile | Medium (personal data) | Each new enquiry | Shadow |
| Content Writer | ⚙️ | Drafts a weekly LinkedIn post and a monthly case study in brand voice | Low | Weekly schedule | Shadow |
| Quality & Performance | 📈 | Scores all agents every Friday and reports to the founder | Low | Fri 4pm schedule | Live |

**Key controls from the design briefs:**
- The Lead Researcher reads only enquiry forms and public company information, never sends emails, and the founder approves every reply. Its "About this agent" note and data handling went to the studio's data-protection contact.
- The Content Writer never publishes; every post is approved. AI-assisted content follows the studio's disclosure policy.
- Pause triggers: any oversight score below 3, any personal-data issue, any client complaint.

**A typical week:**
- **Monday:** the founder asks the Growth Lead for the week's plan → copies task cards to the Lead Researcher and Content Writer Projects.
- **Daily:** new enquiries go to the Lead Researcher → the founder reviews the scores and drafts → the founder replies.
- **Friday:** the Oversight report arrives: *"Lead Researcher 4.4/5 (↑); 2 mis-scored agencies (fix: add 'agency resellers' to the profile); Content Writer 3.6/5 (tone too formal: added 3 example posts to its instructions)."*
- **Month 2:** after 25 enquiries scoring ≥ 4, the Lead Researcher moves to **Assisted**. It drafts replies and the founder approves them with one click.
- **Month 3:** the Board reviews pricing for a new retainer offer. The founder decides.

**Next step after that:** move the Lead Researcher to a **Zapier** workflow (enquiry form → agent → Slack approval → CRM), so the founder no longer copies anything by hand.

---

## FAQ

**Do I need all four tiers on day one?**
No. A Board, one Executive, one Worker and Oversight is a solid start. Oversight should never be skipped.

**Can one AI assistant be all the agents?**
You can, but separate Projects or agents keep each one's context focused and make oversight fairer. The Board's advisors especially should deliberate separately.

**What if I don't have a legal or compliance lead?**
Use the brief's compliance questions as a checklist, keep agents in Shadow or Assisted mode, avoid High-risk uses (decisions about people, payments, regulated advice) and get professional advice before going further.

**How do I move from zero-code to automated later?**
Take one agent at a time. Its instructions, brief and rubric carry over to a workflow tool or SDK unchanged, and only the hand-off mechanics change (`routing.md`).
