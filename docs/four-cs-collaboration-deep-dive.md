# Collaboration — Deep Dive

## The Leverage Principle

Collaboration is leverage through relationships. Every collaborator — human, AI, or partner — should multiply output relative to the effort required to find, manage, and maintain them. If a collaborator isn't producing more than they cost (in time, money, or attention), that's a signal.

---

## The Four Lifecycle Stages

Every collaboration moves through these stages. Friction at any stage means lost leverage.

| Stage | What Happens | Where You Lose Leverage |
|---|---|---|
| **1. Find** | Identifying the right person, AI, or partner | Wrong fit, slow sourcing, missed opportunities sitting right in front of you |
| **2. Activate** | Onboarding, aligning, getting them producing | Slow ramp-up, unclear expectations, no SOPs, repeated explanations |
| **3. Optimize** | Getting maximum output from the relationship | Under-utilized talent, no feedback loops, manual coordination overhead |
| **4. Evaluate** | Deciding to scale up, maintain, or exit | Holding on too long, no performance data, emotional decisions vs. leverage decisions |

---

## Collaborator Types — Detailed Breakdown

### A. Human Team (Internal)

People on your payroll or under contract who do the day-to-day work.

| Role Type | Examples | Leverage Signal (High) | Friction Signal (Low) |
|---|---|---|---|
| Full-time employees | Operations, management, specialists | Owns outcomes without being managed | Requires constant direction, bottleneck |
| Contractors / freelancers | Designers, developers, writers, VAs | Delivers reliably on-spec, on-time | Needs rework, misses context, slow turnaround |
| Fractional / part-time | CFO, CMO, advisors | Strategic input that changes trajectory | Advice without execution, low availability |

**Opportunity signals an agent could detect:**
- Tasks sitting unassigned for X days in project management tools
- Same person assigned to >Y tasks simultaneously (overloaded)
- Recurring task types with no dedicated owner (candidate for a new hire or AI)
- Onboarding docs are outdated or missing for a role
- High ratio of meetings-to-output for a role

---

### B. AI Agents (Non-Human Collaborators)

AI systems that act as team members — not just tools, but entities that take ownership of workflows.

| Agent Type | Examples | Leverage Signal (High) | Friction Signal (Low) |
|---|---|---|---|
| Task agents | Content drafting, data entry, scheduling | Completes work end-to-end without review | Outputs need heavy editing, hallucinations |
| Workflow agents | Multi-step process handling, routing | Handles decisions and handoffs autonomously | Breaks at edge cases, requires babysitting |
| Research agents | Competitive analysis, sourcing, reporting | Surfaces insights you wouldn't have found | Returns generic info you already knew |
| Communication agents | Email drafts, Slack responses, follow-ups | Matches your voice, appropriate tone | Sends things you'd never actually say |

**Opportunity signals an agent could detect:**
- Repetitive tasks being done manually that follow a pattern (candidate for automation)
- Human doing work an AI could do at 80%+ quality
- Agent output quality trending down (needs skill update or replacement)
- New tool/API becomes available that unlocks a capability gap

---

### C. Strategic Partners

External relationships that drive revenue, referrals, or capability you don't have in-house.

| Partner Type | Examples | Leverage Signal (High) | Friction Signal (Low) |
|---|---|---|---|
| Referral partners | People who send you business | Consistent, qualified lead flow | Sporadic, low-quality referrals |
| Affiliate / commission | Partners incentivized by rev share | Self-motivated, aligned interests | Need constant reminding, misaligned audience |
| JV / co-creation | Joint ventures, co-branded offerings | Combined reach > sum of parts | More coordination overhead than output |
| Strategic alliances | Complementary service providers | You send each other business naturally | One-directional, imbalanced value |

**Opportunity signals an agent could detect:**
- Client asks for a service you don't offer (partner referral opportunity)
- Partner hasn't sent or received a referral in X months (dormant relationship)
- Overlapping audience discovered between you and a potential partner
- A partner's offering has changed and no longer aligns

---

### D. Vendor / Tool Partners

The SaaS platforms, service providers, and tools that make up your operational stack.

| Vendor Type | Examples | Leverage Signal (High) | Friction Signal (Low) |
|---|---|---|---|
| Core stack | CRM, PM tools, communication (Notion, Slack, etc.) | Deeply integrated, team relies on it daily | Workarounds needed, data siloed |
| Specialized tools | Analytics, design, AI platforms | Solves a specific problem exceptionally well | Overlap with other tools, underused features |
| Service providers | Accountants, lawyers, IT support | Handles a function so you don't have to | Slow response, costly for low-complexity work |

**Opportunity signals an agent could detect:**
- Paying for a tool with low usage/adoption across the team
- Two tools doing overlapping jobs (consolidation opportunity)
- Manual process that an existing tool already supports but isn't configured
- Contract renewal coming up on underperforming vendor

---

### E. Clients as Collaborators

Clients who go beyond just buying — they co-create, refer, provide testimonials, or expand scope.

| Client Role | Examples | Leverage Signal (High) | Friction Signal (Low) |
|---|---|---|---|
| Referral source | Sends you new business | Unprompted referrals, warm intros | Only buys, never advocates |
| Case study / proof | Allows you to showcase results | Willing to be public, compelling story | Great results but won't go on record |
| Co-creator | Collaborates on product/service development | Their input makes the offering better | Scope creep disguised as collaboration |
| Expansion client | Grows their engagement over time | Adds services, increases budget naturally | Static scope, no upsell path |

**Opportunity signals an agent could detect:**
- Client with strong results who hasn't been asked for a testimonial/case study
- Client engagement pattern suggests they'd benefit from an additional service
- Client mentions a pain point your team or partners could solve
- Long-term client hasn't expanded scope in X months (conversation trigger)

---

## Collaboration Skill Definitions (For Claude Code)

These are the skills an agent would need to actively manage and optimize the Collaboration pillar.

| Skill Name | What It Does | Inputs | Outputs |
|---|---|---|---|
| **Collaborator Audit** | Scans current collaborators across all types, flags under-leveraged or over-leveraged relationships | PM tool data, team roster, partner list | Leverage scorecard with recommendations |
| **Opportunity Spotter** | Monitors for signals that a new collaborator (human, AI, or partner) should be added | Task backlogs, unmet needs, service gaps | Suggested collaborator type + rationale |
| **Onboarding Generator** | Creates onboarding materials for any new collaborator type | Role type, existing SOPs, tool access needs | Onboarding doc, checklist, Loom script outline |
| **Relationship Health Check** | Evaluates active partnerships and client relationships for engagement level | Communication frequency, referral history, project activity | Health score + recommended actions (nurture, escalate, exit) |
| **Redundancy Detector** | Identifies overlapping roles, tools, or partnerships | Team roles, tool subscriptions, partner capabilities | Consolidation recommendations |
| **Capacity Analyzer** | Assesses workload across human and AI collaborators | Task assignments, completion rates, utilization | Who's overloaded, who's underutilized, where to redistribute |
| **Exit Evaluator** | Provides data-driven input on whether to continue or end a collaboration | Performance history, cost, output quality, alternatives | Keep/exit recommendation with reasoning |

---

## Compounding Plays — Where Collaboration Meets the Other C's

| Play | C's Involved | How It Works |
|---|---|---|
| Build an AI agent to replace a manual collaborator | Collaboration → Code | Shift a human task to a system that scales |
| Partner creates content featuring your brand | Collaboration → Content | Someone else produces assets for your channels |
| Hire a specialist funded by new revenue | Collaboration → Capital | Revenue from one C funds growth in another |
| Agent onboards new collaborators via SOPs | Collaboration → Code → Content | System delivers content to activate new relationships |
| Client referral becomes a case study that attracts more partners | Collaboration → Content → Capital | One relationship generates an asset that generates more relationships and revenue |
| Partner + AI agent co-manage a workflow | Collaboration (x2) → Code | Human partner and AI agent working a shared process |

---

## What's Next

Pick a sub-section to go deeper on, or move to the next C.

- **Go deeper on a Collaborator Type** — flesh out the full detail for any of A through E
- **Go deeper on a Skill** — define inputs, logic, and outputs in buildable detail
- **Move to the next C** — drill into Code, Content, or Capital
