# Stack Framework — Reference

## The Ideal Stack Architecture

A healthy stack has clear layers with minimal overlap and strong connections between them.

```
┌─────────────────────────────────────────────────────┐
│                   AI / AGENT LAYER                    │
│         Claude Code, custom agents, AI tools          │
│              (orchestrates and assists)                │
├─────────────────────────────────────────────────────┤
│                 AUTOMATION LAYER                      │
│             Zapier / Make / n8n / cron                │
│           (connects everything below)                 │
├──────────┬──────────┬──────────┬────────────────────┤
│ COMMS    │ PM       │ CRM      │ CONTENT            │
│ Slack    │ Notion   │ HubSpot  │ Canva/Descript     │
│ Email    │ Asana    │ Close    │ WordPress          │
│ Zoom     │ etc.     │ etc.     │ etc.               │
├──────────┴──────────┴──────────┴────────────────────┤
│                   DATA LAYER                          │
│        Analytics, spreadsheets, dashboards            │
│             (measures everything)                     │
├─────────────────────────────────────────────────────┤
│                  FINANCE LAYER                        │
│          Stripe, QuickBooks, invoicing                │
│            (tracks the money)                         │
└─────────────────────────────────────────────────────┘
```

**Key principle:** Data should flow DOWN (from AI/Automation into operational tools) and UP (from operational tools into analytics and finance) without manual intervention. Every manual bridge is a leverage leak.

---

## Common Stack Anti-Patterns

### 1. The Frankenstein Stack
**What it looks like:** 15+ tools cobbled together over years with no coherent architecture. Some overlap, some don't connect, some were added for one project and never removed.
**Symptoms:** Nobody knows what tools the company pays for. New hires are confused about which tool to use for what. Data lives everywhere and nowhere.
**Fix:** Full audit → classify every tool → consolidate redundancies → establish a core backbone (3-5 primary tools) that everything else connects to.

### 2. The Data Island Problem
**What it looks like:** Critical information is trapped in one tool that doesn't connect to others. Team manually exports/imports or uses screenshots to share information.
**Symptoms:** "Let me check [Tool X] and get back to you." Copy-paste between tools. Spreadsheets used as bridges. Decisions made on incomplete information because pulling data from multiple sources is too painful.
**Fix:** Map every data flow. Identify the 3-5 most painful manual bridges. Build automations (Zapier/Make) or integrations to connect them.

### 3. The Shelfware Cemetery
**What it looks like:** Multiple tools with active subscriptions but minimal usage. Often signed up during a burst of optimism, used for a week, then abandoned.
**Symptoms:** Credit card charges you forgot about. Tools you only remember when the renewal email arrives. Features you were "going to set up eventually."
**Fix:** Pull credit card/billing statements. List every active subscription. Check last login date for each. Cancel anything not used in 60+ days unless there's a specific plan to activate it within 30 days.

### 4. The Enterprise Cosplay
**What it looks like:** Small team using enterprise-grade tools designed for 500+ person companies. Paying for massive feature sets, using 5% of them.
**Symptoms:** Tool feels overwhelming. Most features are irrelevant. Paying $200/month for something a $30/month alternative would cover. "We'll grow into it" has been the justification for 18+ months.
**Fix:** Downgrade or switch to tools sized for your team. Enterprise features aren't leverage if you don't use them — they're just cost.

### 5. The Missing Automation Layer
**What it looks like:** Good individual tools but no automation connecting them. Every handoff between tools requires a human.
**Symptoms:** "When X happens in [Tool A], I need to remember to update [Tool B]." Forgotten handoffs. Things falling through cracks. Team spending time on coordination instead of output.
**Fix:** Implement Zapier/Make as the connective tissue. Start with the 3-5 most frequent manual handoffs and automate them.

### 6. The AI Avoidance
**What it looks like:** No AI tools in the stack, or AI tools that are drastically underused. Team does tasks manually that AI could handle at 80%+ quality.
**Symptoms:** Content takes days to draft. Research is done by reading, not by agents. Follow-up emails are written from scratch. Reports are assembled manually.
**Fix:** Identify the top 5 most time-consuming recurring tasks. Evaluate each for AI assist (Mode 2) or AI replacement (Mode 1). Start with the easiest win.

---

## Stack Cost Benchmarks

These are rough benchmarks for a small team (2-10 people). Actual costs vary significantly.

| Layer | Reasonable Monthly Spend | Red Flag (Too High) | Red Flag (Too Low — underinvesting) |
|---|---|---|---|
| Communication | $0-50/person | >$100/person | Free tools with no video/async capability |
| Project Management | $0-30/person | >$50/person | No PM tool at all (using memory/chat) |
| CRM / Sales | $0-100/user | >$200/user for <5 person team | No CRM — using spreadsheets for pipeline |
| Content / Creative | $30-150 total | >$300 for team <5 | No design or editing tools |
| AI / Agents | $20-200 total | N/A (hard to overspend on high-ROI AI) | $0 — not using AI at all |
| Automation | $0-100 total | >$200 with few active workflows | $0 with multiple manual handoffs |
| Analytics | $0-50 total | >$200 for basic analytics needs | No analytics — flying blind |
| Finance | $0-80 total | >$150 for basic bookkeeping | No financial tracking tool |

**Total stack cost guide:**
- Solo / 2 person: $100-400/month
- 3-5 person team: $300-800/month
- 6-10 person team: $500-1,500/month

If your total is significantly above these ranges and you're not seeing proportional output, bloat is likely.

---

## Integration Priority Matrix

Not all integrations are equally important. Prioritize based on frequency and data criticality.

| Priority | Criteria | Examples |
|---|---|---|
| **Critical** | Data flows multiple times daily, errors have immediate impact | CRM ↔ invoicing, PM tool ↔ communication, lead form ↔ CRM |
| **High** | Data flows daily or weekly, manual bridge is painful | Analytics ↔ reporting, content tool ↔ social scheduling, CRM ↔ email |
| **Medium** | Data flows weekly or monthly, manual bridge is annoying but manageable | Finance ↔ reporting, PM tool ↔ time tracking |
| **Low** | Data flows rarely, manual handling is acceptable | One-off exports, annual reports, archival |

**Rule of thumb:** Automate all Critical and High integrations. Medium integrations if Zapier/Make makes it easy. Low integrations can stay manual.

---

## Tool Evaluation Checklist (For New Tools)

Before adding any new tool to the stack, run it through this:

| Question | Why It Matters |
|---|---|
| What specific problem does this solve? | Prevents "cool tool" impulse purchases |
| Is there already a tool in the stack that does this (or close)? | Prevents redundancy |
| Does it integrate with our core stack natively or via Zapier/Make? | Prevents data islands |
| What's the real monthly cost including time to manage it? | Prevents hidden cost surprises |
| Who will own this tool (setup, maintenance, training)? | Prevents shelfware |
| What happens if we don't buy this? | Tests whether it's a need or a want |
| Can we trial it for 14-30 days before committing? | Reduces risk |
| Does this pass the Build vs. Buy test? | Maybe you should build this instead |

---

## Stack Consolidation Playbook

When the audit identifies redundant tools, follow this process:

### Step 1: Pick the Winner
Compare the redundant tools on: adoption (which is more used), integration (which connects better), cost, and team preference. The winner stays.

### Step 2: Migration Plan
- Export data from the losing tool
- Import or recreate in the winning tool
- Update any automations that reference the losing tool
- Notify team of the switch and provide training if needed

### Step 3: Transition Period
- Run both tools in parallel for 1-2 weeks
- Verify all data and workflows work in the winning tool
- Address any gaps or missing features

### Step 4: Cancel
- Cancel the subscription (check for annual commitments)
- Remove team access
- Document what was consolidated and why (this becomes internal Content)

### Step 5: Verify
- One month after cancellation, check if anything broke
- Confirm savings are realized
- Note lessons learned for future stack decisions
