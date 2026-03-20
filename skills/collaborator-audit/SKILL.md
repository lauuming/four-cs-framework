---
name: collaborator-audit
description: "Audit and evaluate all current collaborators — humans, AI agents, partners, vendors, and clients — to identify who's under-leveraged, over-leveraged, misallocated, or missing entirely. Use this skill whenever someone wants to evaluate their team, review partnerships, assess whether they need to hire or cut, figure out who's carrying too much load, find gaps in their collaborator mix, or do any kind of team/partner/vendor review. Also trigger when someone says 'who should I hire next', 'is my team structured right', 'which partnerships are working', 'should I keep this contractor', 'are we using AI enough', or any question about the health, performance, or composition of their collaborators."
---

# Collaborator Audit

## Purpose

Evaluate every current collaborator (human, AI, partner, vendor, client-as-collaborator) across the four lifecycle stages (Find, Activate, Optimize, Evaluate) to surface who's under-leveraged, over-leveraged, misallocated, or missing. The output is a clear picture of collaboration health with specific actions to take.

## When to Use

- Periodic review of team and partner effectiveness (quarterly recommended)
- Feeling like the team is busy but not productive
- Considering a new hire or partnership
- Wondering whether to cut a contractor, vendor, or partner
- After revenue changes (up or down) to understand which collaborators drove results
- When workload feels imbalanced

## How It Works

Read the audit framework: `references/audit-framework.md`

### Step 1: Inventory All Collaborators

If the user hasn't provided a list, ask them to list every collaborator across these categories:
- **Human team:** Employees, contractors, freelancers (name, role, hours/week, cost)
- **AI agents:** Any AI tools acting as team members (what they do, cost)
- **Strategic partners:** Referral partners, affiliates, JV relationships (nature of relationship, last activity)
- **Vendors / tools:** SaaS and service providers (what they do, monthly cost)
- **Clients as collaborators:** Clients who refer, co-create, or expand (which clients, how they contribute)

### Step 2: Score Each Collaborator

Score each collaborator across four dimensions (1-5):

| Dimension | What It Measures |
|---|---|
| **Output Value** | How much value does this collaborator produce relative to their cost (time, money, attention)? |
| **Reliability** | How consistently do they deliver without needing follow-up or rework? |
| **Leverage Multiplier** | Do they multiply the output of others, or do they only produce their own work? |
| **Replaceability** | How hard would it be to replace them? (High score = hard to replace = valuable) |

### Step 3: Classify Each Collaborator

Based on scores, classify into one of five categories:

| Category | Profile | Action |
|---|---|---|
| **⭐ Stars** | High output, high reliability, multiplies others | Protect, invest in, give more responsibility |
| **📈 Growth Potential** | Good output but under-utilized or could do more | Expand scope, remove blockers, invest in development |
| **⚖️ Steady** | Reliable, does their job, doesn't multiply | Maintain, but look for ways to increase leverage |
| **⚠️ Friction** | Requires more management than value they produce | Address directly — retrain, restructure, or transition |
| **🔴 Exit Candidate** | Costs more than they contribute, low reliability | Plan transition — replace with Build, Buy, or better Hire |

### Step 4: Identify Gaps

Look for collaborator types that are missing entirely:
- Tasks with no owner
- Capabilities the business needs but nobody has
- Collaborator types from the framework that aren't represented
- AI agent opportunities where humans are doing automatable work

### Step 5: Generate the Output

---

## Output Format

```
## 👥 COLLABORATOR AUDIT

**Audit Date:** [date]
**Total Collaborators:** [X] humans, [X] AI agents, [X] partners, [X] vendors, [X] client-collaborators

### Health Summary

| Category | Count | Names/Roles |
|---|---|---|
| ⭐ Stars | [X] | [list] |
| 📈 Growth Potential | [X] | [list] |
| ⚖️ Steady | [X] | [list] |
| ⚠️ Friction | [X] | [list] |
| 🔴 Exit Candidate | [X] | [list] |

**Overall Collaboration Health:** [Healthy / Needs Attention / Critical]

---

### Detailed Scorecards

#### [Collaborator Name/Role] — [Category emoji + label]

| Dimension | Score (1-5) | Notes |
|---|---|---|
| Output Value | [X] | [one line] |
| Reliability | [X] | [one line] |
| Leverage Multiplier | [X] | [one line] |
| Replaceability | [X] | [one line] |
| **Total** | **[X/20]** | |

**Lifecycle Stage:** [Find / Activate / Optimize / Evaluate]
**Monthly Cost:** [$ or hours]
**Recommendation:** [2-3 sentences — specific action to take]

[Repeat for each collaborator]

---

### Gap Analysis

| Gap | What's Missing | Impact | Recommended Fill (Build/Buy/Hire) |
|---|---|---|---|
| [gap] | [description] | [what it costs you] | [recommendation] |
| [gap] | [description] | [what it costs you] | [recommendation] |

---

### Top 3 Actions

Based on this audit, the three highest-leverage moves are:

1. **[Action]** — [Why this is #1, what it unlocks, expected impact]
2. **[Action]** — [Why this is #2, what it unlocks, expected impact]
3. **[Action]** — [Why this is #3, what it unlocks, expected impact]

---

### Four C's Impact

| C | Current State | After Recommended Actions |
|---|---|---|
| Collaboration | [assessment] | [projected improvement] |
| Code | [assessment] | [projected improvement] |
| Content | [assessment] | [projected improvement] |
| Capital | [assessment] | [projected improvement] |
```

## Scoring Principles

1. **Score against value, not effort.** A collaborator who works 10 hours/week but produces massive value scores higher than one who works 40 hours but produces average output.

2. **Factor in the full cost.** A contractor's cost isn't just their rate — it includes your time managing them, rework cycles, and opportunity cost of what you could be doing instead.

3. **Assess leverage multiplication honestly.** Most collaborators only produce their own work (which is fine). A true multiplier makes everyone around them better — that's rare and extremely valuable.

4. **Don't be sentimental.** Long tenure doesn't equal high value. Score based on current contribution, not history.

5. **Look for the AI replacement test.** For every human collaborator, ask: "Could an AI agent do 80% of this at 20% of the cost?" If yes, that's not an automatic replacement — but it IS a signal to explore Mode 2 (AI assists human) at minimum.

6. **Gaps are as important as existing collaborators.** The most valuable finding might not be who to keep or cut — it might be what role doesn't exist yet.
