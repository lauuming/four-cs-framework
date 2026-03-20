---
name: stack-auditor
description: "Audit the current technology stack — every SaaS tool, platform, automation, agent, integration, and system — to find redundancy, underuse, gaps, integration opportunities, and cost waste. Use this skill whenever someone wants to review their tools, assess their tech stack, figure out if they're paying for things they don't need, identify tools that overlap, find integration gaps between systems, evaluate whether to keep or cancel a subscription, or understand how their systems connect. Also trigger when someone says 'are we using too many tools', 'what tools should I cancel', 'is there a better tool for this', 'our systems don't talk to each other', 'we have too many subscriptions', 'should I switch from X to Y', or any question about technology stack health, tool consolidation, or system architecture."
---

# Stack Auditor

## Purpose

Review every tool, platform, automation, agent, and system in the current stack to surface redundancy, underuse, integration gaps, cost waste, and consolidation opportunities. The output is a clear picture of stack health with specific keep/cut/consolidate/integrate recommendations and a cost optimization plan.

## When to Use

- Periodic stack review (quarterly recommended)
- Feeling like you have too many tools
- Costs are creeping up without clear value increase
- Team uses workarounds because tools don't connect
- Evaluating whether to add a new tool
- After a team change (new hire, departure) — does the stack still fit?
- Preparing a budget and need to justify or cut subscriptions

## How It Works

Read the audit reference: `references/stack-framework.md`

### Step 1: Inventory the Full Stack

If the user hasn't provided a list, walk through each layer and ask them to list every tool:

| Layer | What Belongs Here | Examples |
|---|---|---|
| **Communication** | How people and agents talk | Slack, email (Gmail/Outlook), Zoom, Loom |
| **Project Management** | How work gets tracked | Notion, Asana, Trello, ClickUp, Monday |
| **CRM / Sales** | How leads and clients are managed | HubSpot, Salesforce, Pipedrive, Close |
| **Content / Creative** | How content gets created | Canva, Figma, Adobe, Descript, CapCut |
| **AI / Agents** | Where AI work happens | Claude, ChatGPT, Claude Code, custom agents |
| **Automation** | How workflows connect | Zapier, Make, n8n, custom scripts |
| **Data / Analytics** | Where data lives and gets analyzed | Google Analytics, spreadsheets, dashboards, BI tools |
| **Finance / Billing** | How money gets tracked | QuickBooks, Stripe, invoicing tools |
| **File Storage** | Where documents live | Google Drive, Dropbox, Notion |
| **Website / Marketing** | How you present to the world | WordPress, Webflow, Squarespace, email marketing tools |
| **Scheduling** | How meetings get booked | Calendly, Cal.com, SavvyCal |
| **Other** | Anything that doesn't fit above | Security, password managers, domain registrars, etc. |

For each tool, capture:
- **Name**
- **Layer** (from above)
- **Monthly cost** (or annual ÷ 12)
- **Who uses it** (team members / roles)
- **How often** (daily / weekly / rarely / unused)
- **What it connects to** (other tools it integrates with)
- **Could you survive without it?** (yes / painfully / no)

### Step 2: Score Each Tool

Score every tool across five dimensions (1-5):

| Dimension | What It Measures | 1 (Low) | 5 (High) |
|---|---|---|---|
| **Adoption** | How much the team actually uses it | Rarely opened, most features unused | Used daily, deeply embedded in workflows |
| **Value Density** | How much value relative to cost | Hard to justify the spend | Would happily pay more, massive ROI |
| **Integration** | How well it connects to the rest of the stack | Data island, manual export/import | Deeply integrated, data flows automatically |
| **Replaceability** | How hard would it be to switch | Easy — many alternatives, low switching cost | Very hard — deeply embedded, high switching cost |
| **Fit** | How well it matches your actual workflow | Forces you to work around it | Fits your process perfectly |

### Step 3: Classify Each Tool

| Category | Profile | Action |
|---|---|---|
| **🟢 Core** | High adoption, high value, deeply integrated | Protect — invest in deeper usage and integration |
| **🔵 Solid** | Good adoption, good value, decent integration | Maintain — look for optimization opportunities |
| **🟡 Underused** | Paying for it but not getting full value | Optimize — train the team, explore features, or downgrade plan |
| **🟠 Redundant** | Overlaps with another tool that does the same thing | Consolidate — pick one, migrate, cancel the other |
| **🔴 Cut** | Low adoption, low value, easy to replace or eliminate | Cancel — save the money, redirect to higher-leverage tools |

### Step 4: Map Integration Gaps

Look for places where data or workflows should flow between tools but don't:

- **Manual bridges:** Someone copies data from Tool A to Tool B by hand
- **Missing connections:** Two tools could integrate (via Zapier/Make or native) but aren't connected
- **Workarounds:** Team uses a spreadsheet or Slack thread to bridge a gap between systems
- **Data islands:** Important information lives in one tool but is needed in another

### Step 5: Identify Missing Capabilities

Check for capabilities the business needs but no current tool provides:

- Workflows that are entirely manual and have no tool support
- Tasks that require switching between 3+ tools to complete
- Capabilities other teams in similar businesses have that yours doesn't
- AI/automation opportunities that no current tool addresses

### Step 6: Generate the Output

---

## Output Format

```
## 🔧 STACK AUDIT

**Audit Date:** [date]
**Total Tools:** [X]
**Total Monthly Cost:** $[X]
**Layers Covered:** [X/12]

### Health Summary

| Category | Count | Monthly Cost | Tools |
|---|---|---|---|
| 🟢 Core | [X] | $[X] | [list] |
| 🔵 Solid | [X] | $[X] | [list] |
| 🟡 Underused | [X] | $[X] | [list] |
| 🟠 Redundant | [X] | $[X] | [list] |
| 🔴 Cut | [X] | $[X] | [list] |

**Overall Stack Health:** [Lean & Efficient / Has Bloat / Needs Significant Cleanup]
**Potential Monthly Savings:** $[X] (from cuts and consolidation)
**Potential Annual Savings:** $[X]

---

### Tool Scorecards

#### [Tool Name] — [Category emoji + label]
**Layer:** [which layer]
**Monthly Cost:** $[X]
**Users:** [who uses it]
**Frequency:** [daily/weekly/rarely]

| Dimension | Score (1-5) |
|---|---|
| Adoption | [X] |
| Value Density | [X] |
| Integration | [X] |
| Replaceability | [X] |
| Fit | [X] |
| **Total** | **[X/25]** |

**Recommendation:** [2-3 sentences — specific action: keep, optimize, consolidate with [tool], downgrade to [plan], or cancel]

[Repeat for each tool]

---

### Redundancy Map

| Capability | Tool A | Tool B | Recommendation |
|---|---|---|---|
| [what both tools do] | [tool] (score: X/25) | [tool] (score: X/25) | Keep [winner], migrate from [loser], cancel [loser] |

**Total redundancy cost:** $[X]/month that could be eliminated

---

### Integration Gaps

| Gap | Between | Current Workaround | Recommended Fix | Fix Type |
|---|---|---|---|---|
| [what's missing] | [Tool A] ↔ [Tool B] | [how it's handled now] | [specific solution] | [Zapier/Make / Native integration / API / Manual acceptable] |

**Integration health:** [X] of [Y] critical connections are automated

---

### Missing Capabilities

| Need | Current Impact | Recommended Solution | Type | Est. Cost |
|---|---|---|---|---|
| [capability gap] | [what it costs you] | [specific tool or build recommendation] | [Buy/Build] | $[X]/mo |

---

### Cost Optimization Plan

| Action | Tool(s) | Savings | Timeline | Effort |
|---|---|---|---|---|
| Cancel | [tool] | $[X]/mo | Immediate | Low |
| Downgrade | [tool] from [plan] to [plan] | $[X]/mo | This week | Low |
| Consolidate | [tool A] into [tool B] | $[X]/mo | 2-4 weeks | Medium |
| Renegotiate | [tool] | $[X]/mo (estimated) | At renewal | Low |
| Replace | [tool] with [alternative] | $[X]/mo | 2-4 weeks | Medium |

**Total potential savings:** $[X]/month ($[X]/year)
**Recommended reinvestment:** [Where the savings should go — e.g., "Redirect $X/mo to ad spend on top-performing content"]

---

### Stack Architecture Recommendation

[A brief description of how the ideal stack should look after implementing recommendations. Which tools are the backbone, how they connect, where automation handles the handoffs.]

**Core backbone:** [2-3 primary tools everything else connects to]
**Automation layer:** [How Zapier/Make/Claude Code ties it together]
**AI layer:** [How agents fit into the workflow]

---

### Four C's Impact

| C | Current State | After Optimization |
|---|---|---|
| Collaboration | [how the stack supports team work] | [projected improvement] |
| Code | [automation and system health] | [projected improvement] |
| Content | [how tools support content creation and distribution] | [projected improvement] |
| Capital | [total cost and ROI assessment] | [projected savings and efficiency gains] |
```

## Audit Principles

1. **Usage is the only honest metric.** A tool's marketing doesn't matter. Feature lists don't matter. The only question is: does the team actually use it, and does it produce measurable value? If nobody logs in, it doesn't matter how good it is.

2. **Integration beats features.** A tool that's 80% as good but integrates natively with your stack is almost always better than a tool that's 100% as good but operates as a data island. Connected systems compound. Isolated systems create overhead.

3. **Count the hidden costs.** A "free" tool that requires 2 hours/week of manual data entry has a real cost. A $50/month tool that saves 4 hours/month is effectively free. Always factor in time cost, not just subscription cost.

4. **Consolidation has limits.** An all-in-one tool that does 5 things at 60% quality is often worse than 3 specialized tools at 90% quality. Consolidate when tools truly overlap, not just because fewer tools feels cleaner.

5. **Account for the switching cost.** Migrating from one tool to another has a real cost: time, learning curve, data migration, workflow disruption. A tool needs to be significantly better (or the current one significantly wasteful) to justify a switch.

6. **The stack should match the team.** A two-person team doesn't need enterprise tools. A growing team might need to upgrade from startup tools. Audit against current reality, not aspirational future.

7. **Automation is a tool too.** Zapier/Make workflows and Claude Code agents are part of the stack. Audit them the same way — are they running, are they maintained, are they producing value?

8. **Review annually, spot-check quarterly.** Full audit once a year. Quick review of costs and usage every quarter. Cancel-or-keep decisions on every renewal date.
