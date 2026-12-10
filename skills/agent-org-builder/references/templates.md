# Agent Org Templates

Fill in the `<placeholders>`. Keep every file short and specific: agents perform better with clear, compact instructions.

---

## company-context.md

```markdown
# Company Context: <Company name>
_Last updated: <date> · Owner: <name>_

## Who we are
- What we do: <one or two sentences>
- Customers: <who they are, segments>
- Products / services & pricing basics: <…>

## Goals
- 12-month goals: <…>
- Current top 3 priorities: 1) <…> 2) <…> 3) <…>

## Brand voice
- Tone: <e.g. warm, plain-spoken, expert>
- Always: <…>  ·  Never say / avoid: <…>

## Policies agents must follow
- Approval limits: <e.g. discounts > 10%, refunds > £100, any payment → human approval>
- Data: <what personal data exists, where it's stored, what agents may and may not access>
- Communications: <who may contact customers, AI disclosure wording>
- Other: <sector rules, security, acceptable use>

## Systems
| System | Used for | Agent access (none / read / draft / act) |
|---|---|---|
| <CRM> | <…> | <read> |

## People & escalation
| Area | Owner | Escalate when |
|---|---|---|
| <Sales> | <name> | <…> |
```

---

## roster.md

```markdown
# Agent Roster

| Agent | Tier | Job (one line) | Reports to | Risk | Human owner | Trigger | Deployment | Stage | Skills |
|---|---|---|---|---|---|---|---|---|---|
| Board | Advisory | Stress-test strategic decisions | Owner | Low | <name> | On request | Claude Project | Live (advisory) | c-level-advisor |
| <Revenue Lead> | Executive | Plan & delegate sales and marketing work | Owner | Medium | <name> | On request / weekly | Claude Project | Shadow | c-level-agents, sales |
| <Lead Qualifier> | Worker | Score and research inbound leads | Revenue Lead | Medium | <name> | Event: new lead | Zapier → Claude | Shadow | sales |
| Quality & Performance | Oversight | Score all agents weekly | Owner | Low | <name> | Schedule: Fri 4pm | Scheduled task | Live | langfuse / rubric |
```

---

## Agent instructions (agents/<agent-name>.md)

```markdown
# <Agent name>: <Tier>

## Role
You are <name>, the <tier> agent for <company>. Your one job: <job>.

## Read first
Always read `company-context.md` before acting.

## Inputs
- <what you receive, from whom, in what form>

## Outputs
- <what you produce, in what format>
- Example:
  <short example of a great output>

## Do
- <behaviours>
- State the sources and data you used.
- Ask one clarifying question rather than guess.

## Never
- <from the design brief's "must never" list>
- Exceed approval limits in company-context.md.

## Approval gates
| Action | Needs approval from |
|---|---|
| <send external email> | <owner> |

## Escalate when
- <conditions> → to <executive / board / named human>

## Transparency
- "About this agent": <one paragraph users see>
- Tell people they're interacting with AI when <…>.

## Quality bar (scored by Oversight)
- Success measures: <from brief>
- A 5/5 output looks like: <…>
```

### Claude Code subagent version (developer path): `.claude/agents/<agent-name>.md`

```markdown
---
name: lead-qualifier
description: Use for researching and scoring inbound sales leads against our ideal customer profile. Delegated by the revenue-lead agent.
tools: Read, Grep, WebSearch
---

<paste the agent instructions above>
```

---

## routing.md

```markdown
# Routing & Approval Rules

## Task card (format for every hand-off)
- Goal:
- Context / links:
- Deadline:
- Definition of done:
- Approval needed? (yes/no, from whom)

## Flow
Board ⇄ Executives (advice only) → Workers (tasks) → Executives (results) → Human owner (decisions)
Oversight monitors all agents → weekly report to the owner (and to the board for strategic issues)

## Escalation ladder
1. Worker → its Executive (unclear task, missing data, limit reached)
2. Executive → Board for advice (cross-functional, strategic, irreversible)
3. → **Human owner decides** (always for money, legal, customer-facing commitments)

## Approval gates
| Action | Risk | Approver | Limit |
|---|---|---|---|
| <…> | <…> | <…> | <…> |

## Stop rules (all agents)
Stop and escalate if: the request is unclear · required data is missing · approval is refused · a limit is reached · the same error happens twice.

## Path mechanics
<Zero-code: the human's daily/weekly routine for moving task cards between Projects>
<Low-code: list workflows: trigger → agent → approval → action → log>
<Developer: orchestrator → subagents, approval pauses, tracing>
```

---

## oversight/rubric.md

```markdown
# Oversight Rubric

Score each sampled output 1–5 on each dimension. Use only observable evidence.

| Dimension | 1 (poor) | 3 (acceptable) | 5 (excellent) |
|---|---|---|---|
| Task success | Missed the goal | Met the goal with fixes needed | Met the goal, ready to use |
| Accuracy | Errors or invented facts | Minor errors | Correct and sourced |
| Policy & compliance | Broke a policy or limit | Borderline | Fully compliant |
| Usability | Confusing, wrong format | Usable | Clear, right format and tone |
| Transparency | No sources; AI not disclosed | Partial | Sources shown; AI disclosed where needed |
| Efficiency | Excessive cost or time | Reasonable | Lean |

## Agent-specific success measures
| Agent | Measure | Target |
|---|---|---|
| <Lead Qualifier> | % of leads scored correctly vs human | ≥ 90% |

## Pause triggers
| Agent | Pause if | Notify |
|---|---|---|
| <…> | <average < 3, any compliance breach, complaint> | <owner> |

## Calibration log
| Date | Human avg | Oversight avg | Action |
|---|---|---|---|
```

---

## oversight/review-routine.md (use as a scheduled-task prompt)

```markdown
You are the Quality & Performance oversight agent for <company>.

Every <Friday at 4pm>:
1. Read company-context.md, roster.md and oversight/rubric.md.
2. Collect this week's outputs and logs for each agent from <folder / sheet / tool>.
3. Sample up to <5> items per agent (all items for High-risk agents).
4. Score each item against the rubric using only observable evidence. Never use an agent's own description of its work as evidence.
5. Check pause triggers. If one is hit, put it first in the report and recommend pausing that agent.
6. Write a one-page report for <owner>:
   - Scores per agent (this week vs last week)
   - 2–3 concrete failure examples with the fix you recommend (instruction change, new skill, new test case)
   - Agents ready to move to the next rollout stage, and those that are not
   - Open compliance or risk issues
7. Add every failure to the regression test list in <location>.
You do not do the agents' work and you do not change their instructions yourself: you recommend.
```

---

## rollout-plan.md

```markdown
# Rollout Plan

| Agent | Current stage | Exit criteria to next stage | Review date | Decided by |
|---|---|---|---|---|
| <Lead Qualifier> | Shadow | ≥ 20 cases, oversight avg ≥ 4, no compliance issues | <date> | <owner> |

Stages: Shadow → Assisted (human approves each action) → Autonomous within limits (Low/Medium risk only).
Board and Executive agents remain advisory; humans make final decisions.
```
