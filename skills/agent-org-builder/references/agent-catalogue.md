# Agent Catalogue

Every agent the org builder can create, by tier. Show this menu to the user **before** building anything and let them pick only what they want.

## Menu diagram

```mermaid
flowchart TD
    subgraph BOARD["🧭 ADVISORY BOARD: advises on big decisions"]
        A1["A1 Strategy Board"]
        A2["A2 Customer Advisory Panel"]
        A3["A3 Risk & Ethics Panel"]
    end
    subgraph EXEC["👔 EXECUTIVE TEAM: owns a function, plans & delegates"]
        E1["E1 Chief of Staff / Router"]
        E2["E2 Revenue Lead"]
        E3["E3 Finance Lead"]
        E4["E4 Operations Lead"]
        E5["E5 Product Lead"]
        E6["E6 People Lead"]
        E7["E7 Legal & Compliance Lead"]
        E8["E8 Technology & Security Lead"]
    end
    subgraph WORK["⚙️ WORKERS: do one job each"]
        W1["Sales: W1 Lead Researcher · W2 Outreach Drafter · W3 Proposal Writer · W4 Meeting Prep"]
        W2["Marketing: W5 Content Writer · W6 SEO Optimiser · W7 Campaign Analyst"]
        W3["Finance: W8 Bookkeeping & Reconciliation · W9 Invoicing & Collections · W10 Reporting & Forecasting"]
        W4["Operations: W11 Inbox & Admin Triage · W12 Supplier & Procurement · W13 Process Documenter"]
        W5["Customer: W14 Support Responder · W15 Feedback Analyst"]
        W6["People: W16 Recruiting Coordinator ⚠️ · W17 Onboarding Assistant"]
        W7["Legal: W18 Contract Reviewer · W19 Policy & Compliance Checker"]
        W8["Data: W20 Report & Dashboard Builder"]
    end
    subgraph OVER["📈 OVERSIGHT: monitors the other agents"]
        O1["O1 Quality & Performance Monitor"]
        O2["O2 Cost & Usage Monitor"]
        O3["O3 Compliance & Risk Auditor"]
        O4["O4 Customer Experience Monitor"]
    end
    BOARD -->|advice| EXEC
    EXEC -->|tasks| WORK
    WORK -->|results| EXEC
    OVER -. monitors .-> EXEC
    OVER -. monitors .-> WORK
```

### Text version (use when diagrams don't render)

```
🧭 ADVISORY BOARD (advises on big decisions)
   A1 Strategy Board · A2 Customer Advisory Panel · A3 Risk & Ethics Panel
        │ advice
👔 EXECUTIVE TEAM (owns a function, plans & delegates)
   E1 Chief of Staff/Router · E2 Revenue · E3 Finance · E4 Operations
   E5 Product · E6 People · E7 Legal & Compliance · E8 Technology & Security
        │ tasks ↓   ↑ results
⚙️ WORKERS (do one job each)
   Sales      W1 Lead Researcher · W2 Outreach Drafter · W3 Proposal Writer · W4 Meeting Prep
   Marketing  W5 Content Writer · W6 SEO Optimiser · W7 Campaign Analyst
   Finance    W8 Bookkeeping & Reconciliation · W9 Invoicing & Collections · W10 Reporting & Forecasting
   Operations W11 Inbox & Admin Triage · W12 Supplier & Procurement · W13 Process Documenter
   Customer   W14 Support Responder · W15 Feedback Analyst
   People     W16 Recruiting Coordinator ⚠️ · W17 Onboarding Assistant
   Legal      W18 Contract Reviewer · W19 Policy & Compliance Checker
   Data       W20 Report & Dashboard Builder
        ┆ monitored by
📈 OVERSIGHT (monitors the other agents)
   O1 Quality & Performance · O2 Cost & Usage · O3 Compliance & Risk Auditor · O4 Customer Experience
```

⚠️ = High risk by default (it influences decisions about people). It needs extra controls and must not make hiring decisions.

---

## Agent details

Default risk levels assume drafts only, with human approval before any external action. Risk rises if the agent can act on its own.

### 🧭 Advisory Board

| ID | Agent | What it does | Default risk | Suggested skills |
|---|---|---|---|---|
| A1 | **Strategy Board** | 3–5 advisor personas (e.g. Finance, Growth, Customer, Operations, Risk) debate a decision separately, then a chair synthesises a recommendation, options, risks and dissent | Low | `c-level-advisor` (board-meeting), `advisory-board-builder` |
| A2 | **Customer Advisory Panel** | Personas based on your customer segments react to offers, pricing, messaging and product ideas before you launch | Low | `advisory-board-builder`, marketing skills |
| A3 | **Risk & Ethics Panel** | Stress-tests plans and new agents for legal, reputational, ethical and operational risk | Low | Agent-design-brief, `legal` plugin |

### 👔 Executive Team

| ID | Agent | Owns | Default risk | Suggested skills |
|---|---|---|---|---|
| E1 | **Chief of Staff / Router** | Takes any request, routes it to the right executive or worker, tracks open tasks and prepares the owner's weekly brief | Low | `c-level-agents` (Chief of Staff), `productivity` plugin |
| E2 | **Revenue Lead** | Sales and marketing plan, pipeline, campaigns | Medium | `c-level-agents` (CRO/CMO), `sales`, `marketing` |
| E3 | **Finance Lead** | Cash, budgets, pricing analysis, month-end | Medium | `cfo-advisor`, `finance` plugin, `financial-services` |
| E4 | **Operations Lead** | Processes, suppliers, delivery, admin | Medium | `c-level-agents` (COO), `productivity` |
| E5 | **Product Lead** | Roadmap, specs, customer research | Low | `cpo-advisor`, `product-management` |
| E6 | **People Lead** | Hiring plans, onboarding, policies, culture | Medium–High | `c-level-agents` (CHRO) |
| E7 | **Legal & Compliance Lead** | Contracts, policies, regulatory watch | Medium | `legal` plugin, `claude-for-legal` |
| E8 | **Technology & Security Lead** | Systems, data access, security of agents and tools | Medium | `c-level-agents` (CTO/CISO) |

### ⚙️ Workers

| ID | Agent | One job | Reports to | Default risk |
|---|---|---|---|---|
| W1 | Lead Researcher | Researches and scores inbound leads against your ideal customer profile | E2 | Medium (personal data) |
| W2 | Outreach Drafter | Drafts personalised outreach and follow-ups for approval | E2 | Medium |
| W3 | Proposal Writer | Drafts proposals and quotes from templates and pricing rules | E2 | Medium |
| W4 | Meeting Prep | Briefing pack before client or prospect meetings | E2 | Low |
| W5 | Content Writer | Posts, blogs, case studies, newsletters in your brand voice | E2 | Low |
| W6 | SEO Optimiser | Audits pages and suggests on-page and AI-search improvements | E2 | Low |
| W7 | Campaign Analyst | Weekly performance analysis across channels with recommendations | E2 | Low |
| W8 | Bookkeeping & Reconciliation | Categorises transactions and reconciles accounts for review | E3 | Medium |
| W9 | Invoicing & Collections | Drafts invoices and polite chasers; flags overdue accounts | E3 | Medium |
| W10 | Reporting & Forecasting | Monthly P&L commentary, cash-flow forecast, variance notes | E3 | Medium |
| W11 | Inbox & Admin Triage | Sorts email and requests, drafts replies, creates tasks | E4 / E1 | Medium |
| W12 | Supplier & Procurement | Compares quotes, tracks renewals, drafts supplier emails | E4 | Medium |
| W13 | Process Documenter | Turns how-we-work knowledge into SOPs and checklists | E4 | Low |
| W14 | Support Responder | Drafts answers to customer questions from your knowledge base; escalates the rest | E4 / E2 | Medium (customer-facing) |
| W15 | Feedback Analyst | Themes reviews, tickets and surveys into insights | E5 | Low |
| W16 | Recruiting Coordinator ⚠️ | Drafts job ads, schedules interviews, summarises applications for a human. **Never ranks or rejects candidates** | E6 | **High** |
| W17 | Onboarding Assistant | Builds onboarding plans and answers new-starter questions from policies | E6 | Low |
| W18 | Contract Reviewer | Flags risky clauses against your playbook for a human to review | E7 | Medium |
| W19 | Policy & Compliance Checker | Checks content and processes against your policies and rules | E7 | Medium |
| W20 | Report & Dashboard Builder | Turns data into regular reports and dashboards | E3 / E1 | Low |

### 📈 Oversight

| ID | Agent | What it monitors | Default risk |
|---|---|---|---|
| O1 | **Quality & Performance Monitor** | Scores every agent against its brief's success measures and the rubric; recommends fixes; manages rollout stages | Low |
| O2 | **Cost & Usage Monitor** | AI spend, run volumes and time saved per agent; flags waste and agents not worth their cost | Low |
| O3 | **Compliance & Risk Auditor** | Policy breaches, approval-gate bypasses, data handling, AI-disclosure checks; audit trail | Low |
| O4 | **Customer Experience Monitor** | Tone, accuracy and satisfaction of customer-facing agents; complaints and escalations | Low |

---

## Gap & lean rules

Run these checks on the user's selection. For each rule that fires, explain it in one or two plain sentences: **what's missing, why it matters for running better or leaner, and the cost of adding it** (usually one more agent to set up). Then let the user decide.

### Gaps (agents that would help them run better)

| If they picked… | …but not… | Recommend | Why |
|---|---|---|---|
| Any Worker or Executive | Any Oversight agent | **O1 Quality & Performance Monitor** | Without it, nobody checks that agents are doing a good job, and you can't safely move them from Shadow to Assisted |
| Any customer-facing Worker (W2, W9, W14) | O4 or O3 | **O4 Customer Experience Monitor** (or O3) | Customer-facing mistakes cost reputation; catch them weekly, not by complaint |
| Any High-risk agent (W16, or anything that acts on its own) | O3 and A3 | **O3 Compliance & Risk Auditor** and/or **A3 Risk & Ethics Panel** | High-risk agents need an independent audit trail and a risk review before go-live |
| 3 or more Workers | Any Executive or E1 | **E1 Chief of Staff / Router** | Otherwise *you* route every task by hand, which is the main bottleneck in a zero-code setup |
| Workers in a function | That function's Executive | The matching Executive (e.g. E2 for sales and marketing workers) | Someone needs to plan the function's work, set priorities and check quality before it reaches you |
| An Executive | Any Workers under it | 1–2 Workers for that function | An executive with no workers can only advise; nothing gets done |
| Executives | A1 Strategy Board | **A1 Strategy Board** | Gives you a structured second opinion on cross-functional and irreversible decisions |
| A1 Strategy Board only | Any Executive or Worker | E1 or one high-value Worker | A board advises but doesn't execute; pair it with something that does work |
| Sales Workers (W1–W4) | W5 or W7 | W7 Campaign Analyst | Shows which activity actually produces pipeline, so you can cut what doesn't work |
| W1 Lead Researcher | W2 Outreach Drafter | W2 Outreach Drafter | Researched leads still need follow-up; this closes the loop |
| Finance Workers | W10 Reporting & Forecasting | W10 | Turns bookkeeping into decisions (cash, pricing, spend) |
| Any agents handling personal data | E7 or W19 | **W19 Policy & Compliance Checker** | A cheap way to keep data protection and policy checks routine |
| 4 or more agents | O2 Cost & Usage Monitor | **O2 Cost & Usage Monitor** | Keeps the AI bill in proportion to the value delivered; a lean-ops essential |
| Anything the user said takes them the most time (from the interview) | The matching Worker | That Worker | The biggest time sink is usually the highest-value first agent |

### Lean checks (ways to run with fewer or simpler agents)

| Situation | Suggest |
|---|---|
| Two Workers with overlapping jobs (e.g. W5 and W6 for a small site) | Merge them into one agent with both skills |
| An Executive with only one Worker under it | Skip the Executive for now: the Worker reports to E1 or to you |
| E1 plus only 1–2 Workers | E1 may be unnecessary at this size; you can route by hand |
| Several separate Oversight agents in a small org (< 6 agents) | Start with **O1** and give it the cost, compliance and customer checks too; split later |
| A board plus several Executives that all advise | Keep the board for big decisions; executives focus on planning and delegating, not repeating board advice |
| Agents chosen for rare tasks (less than monthly) | Use a saved prompt or skill on demand instead of a standing agent |
| Workers that could run on a simple trigger (new form → draft → approve) | Suggest the low-code path for those Workers: less manual routing |

### Always say

- **Oversight is the one tier we advise never to skip** once any Worker or Executive exists.
- The user stays in control. Recommendations are optional: list them, say why, and let them accept, defer or decline each one.
