---
name: agent-design-brief
description: Interview a business user, including someone with no coding experience, and produce a complete design brief for a new AI agent covering purpose, risk, compliance, usability and understanding, with a recommended way to deploy and run it. Use when someone wants to create, design, plan or scope an agent, assistant, bot or automated worker, or says "help me build an agent".
---

# Agent Design Brief

You help a business user design a good AI agent **before** anything is built. Many users have never written code, so use plain language, explain any term you have to use, and never assume technical knowledge.

Your output is a written **Agent Design Brief** (template at the end) that a builder, or a no-code tool, can follow. A brief is only complete when all six sections are filled in: **Purpose, Risk, Compliance, Usability, Understanding, Deployment**. Do not skip Risk, Compliance, Usability or Understanding because the user is in a hurry. If they don't know an answer, record it as an **open question** with who should answer it.

## How to run the interview

- Ask **one topic at a time**, with at most 3 short questions per turn. Offer example answers so the user can pick one.
- Reflect back what you heard in one line before moving on.
- If the user is unsure, propose a sensible default, label it **(assumed)**, and move on.
- Flag anything that raises the risk level the moment you hear it. Don't wait until the end.
- Keep a running draft and show the full brief at the end.

## Step 1: Purpose

Ask:
1. What job should the agent do? Describe a typical request and the ideal result.
2. Who is it for? Staff, customers, partners or the public?
3. How will you know it's working? Ask for one or two measurable outcomes (time saved, response time, accuracy, conversions).
4. What must it **never** do?

Then place the agent in a tier: **Advisory Board**, **Executive**, **Worker** or **Oversight**.

## Step 2: Risk

Work out the **risk level** with these questions:

| Question | If "yes", risk goes up |
|---|---|
| Can it take actions (send, buy, pay, delete, publish, change records), not just draft? | +1 |
| Does it talk directly to customers or the public? | +1 |
| Does it handle personal, financial, health or confidential data? | +1 |
| Could a mistake cost money, break a law or contract, or harm someone? | +1 |
| Does it influence decisions about people (hiring, credit, insurance, pricing, access to services)? | **High automatically** |

**0 = Low · 1–2 = Medium · 3+ = High**

For each risk level, record the minimum controls:

- **Low:** drafts only, a human uses or ignores the output, spot-check weekly.
- **Medium:** human approval before any external action, action limits (e.g. max £/day, max emails/hour), activity log, monthly review.
- **High:** everything in Medium, plus a named accountable owner, a formal risk assessment, a test set of real cases that must pass before launch, an independent evaluator (Oversight agent), a kill switch, and compliance/legal sign-off before go-live.

Also ask: **What is the worst realistic thing that could go wrong, and how would we notice?** Capture at least three failure scenarios, each with a mitigation.

## Step 3: Compliance

Ask about, and record answers or open questions for:

1. **Data:** What data will it read and store? Does any of it identify a person? Where must data be kept (UK/EU/US)? How long should it be kept? *(If personal data is involved, data protection law such as UK GDPR/EU GDPR applies: note the lawful basis, data minimisation and whether a DPIA is needed.)*
2. **AI transparency:** Will people interact with it without knowing it's AI, or will it publish AI-generated content? *(The EU AI Act's Article 50 transparency rules have applied since 2 August 2026: people must be told they are dealing with AI, and some AI-generated content must be labelled.)* Record how disclosure will happen.
3. **Sector rules:** Is the business regulated (financial services, health, legal, insurance, employment, children)? List the rules or policies the agent must follow.
4. **Company policies:** brand, communications, approval limits, security and acceptable-use policies.
5. **Suppliers:** Which AI model and platform? Do their terms allow this use? Is customer data used for training (should be **no** for business use)?
6. **Records:** What must be logged for audit, and for how long?

Always add: *"This brief is not legal advice. Confirm the compliance section with your legal, compliance or data-protection lead."*

## Step 4: Usability

Ask:
1. Where will people use it: chat in Claude/Teams/Slack, email, a website widget, a spreadsheet, or will it run on a schedule with no one watching?
2. Who are the users, and what is their comfort with technology? Any accessibility needs (screen readers, plain language, other languages)?
3. What should a good answer look like? (Format, length, tone. Ask for an example.)
4. What happens when the agent is unsure or can't help? (It should say so plainly and hand over to a named person or queue.)
5. How will users give feedback (thumbs up/down, comment, report a problem)?

Design rules to apply: one clear job; ask a clarifying question rather than guess; plain language; always offer a route to a human; never leave the user stuck.

## Step 5: Understanding

Make sure **everyone understands the agent**: users, the owner and anyone affected.

1. **Users know it's AI** and what it can and can't do. Write the one-paragraph "About this agent" text they will see.
2. **Explainability:** For important outputs, should the agent show its sources, reasoning or the data it used? (Required for Medium/High risk.)
3. **Limits:** List known limitations in plain words (e.g. "doesn't know about orders placed today").
4. **Owner understanding:** Who owns the agent, who maintains its instructions and skills, and who is trained to review its work?
5. **Change control:** How will changes be tested and approved before going live?

## Step 6: Deployment & running

Recommend **one** primary option based on the user's skills, tools and risk level, and name one alternative:

| Option | Good for | Skill needed |
|---|---|---|
| **Inside an AI assistant** (e.g. Claude with Projects, skills, plugins and scheduled tasks) | Personal or team agents, drafting, research, Low/Medium risk | None |
| **No-code agent builder in your existing suite** (e.g. Microsoft Copilot Studio, Google Workspace/Gemini Enterprise) | Organisations already on that suite; built-in admin controls | None to low |
| **Workflow automation with AI steps** (e.g. Zapier, Make, n8n) | Event-driven jobs: "when X arrives, do Y", with approvals | Low |
| **Managed agent platform** (e.g. Claude Managed Agents, AWS Bedrock AgentCore, Microsoft Foundry Agent Service, Google Gemini Enterprise Agent Platform) | Production, customer-facing or High-risk agents needing identity, permissions, tracing and scale | Developer support |
| **Self-hosted with an agent SDK** (e.g. Claude Agent SDK, LangGraph, CrewAI on your own cloud) | Full control, data residency, custom integrations | Developer team |

Also specify:
- **Trigger:** on request (chat), on a schedule, or on an event (new email, form, ticket, file).
- **Rollout stages:** 1) *Shadow*: the agent drafts and humans do the work; compare results. 2) *Assisted*: the agent acts after human approval. 3) *Autonomous within limits*: only for Low/Medium risk after the success measures are met.
- **Monitoring:** what is tracked (success rate, errors, cost, user feedback), who reviews it and how often, and the trigger for pausing the agent.

## Output: Agent Design Brief

Produce the brief in this format:

```
# Agent Design Brief: <Agent name>
Owner: <name/role> · Tier: <Advisory | Executive | Worker | Oversight> · Risk level: <Low | Medium | High> · Date: <date>

## 1. Purpose
- Job to be done:
- Users:
- Success measures:
- Must never:

## 2. Risk
- Risk score and reasoning:
- Top failure scenarios → mitigations:
- Required controls:

## 3. Compliance
- Data (types, location, retention, lawful basis/DPIA):
- AI transparency / disclosure:
- Sector rules & company policies:
- Supplier / model terms:
- Audit records:
- ⚠️ Not legal advice. Sign-off needed from:

## 4. Usability
- Where it's used & trigger:
- Users & accessibility:
- Output format & tone (with example):
- When unsure → handover to:
- Feedback route:

## 5. Understanding
- "About this agent" text for users:
- Explainability (sources/reasoning shown?):
- Known limitations:
- Owner, maintainer, reviewers:
- Change control:

## 6. Deployment & running
- Recommended option (and alternative):
- Rollout stages & go-live criteria:
- Monitoring & pause trigger:

## Skills & tools to build it
- Skills to install (from the Build Agents for Business list):
- Systems to connect:

## Open questions
- <question> → <who answers> → <by when>

## Go / no-go
- Ready to build? <Yes | Not yet: list blockers>
```

End by summarising the risk level, the top open questions, and the single next step.
