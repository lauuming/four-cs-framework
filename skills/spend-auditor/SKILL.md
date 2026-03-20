---
name: spend-auditor
description: "Audit all capital outflows — every subscription, payroll expense, contractor cost, ad spend, tool purchase, and investment — mapped to which C's they serve and what return they produce. Use this skill whenever someone wants to review their expenses, figure out where money is going, assess ROI on spending, make budget decisions, cut costs, decide where to invest next, or build any kind of financial picture of their business. Also trigger when someone says 'where is my money going', 'what should I cut', 'what should I invest in', 'is this expense worth it', 'how do I spend smarter', 'I need to reduce costs', 'what's my burn rate', 'where should my next dollar go', or any question about business spending, financial health, or capital allocation. This is the Capital pillar's primary diagnostic skill — it tells you whether your money is producing leverage or just producing expenses."
---

# Spend Auditor

## Purpose

Map every dollar leaving the business to the C it serves (Collaboration, Code, Content, or Capital-for-Capital), evaluate the return each dollar produces, and recommend where to cut, maintain, increase, or redirect spending. The output is a complete financial leverage picture with a specific action plan.

## When to Use

- Monthly or quarterly financial review
- Revenue is flat or declining and you need to optimize spend
- Preparing a budget or forecast
- Feeling like you're spending money but not seeing returns
- Before making a new investment (hire, tool, campaign)
- After a revenue increase — deciding where to deploy new capital
- When asked "where should the next dollar go?"

## How It Works

Read the audit reference: `references/capital-framework.md`

### Step 1: Inventory All Spending

Walk through every category and capture all recurring and significant one-time expenses.

**Spending Categories:**

| Category | C Served | Examples |
|---|---|---|
| **Payroll & Contractors** | Collaboration | Salaries, hourly rates, project fees, bonuses |
| **AI & Agent Costs** | Collaboration + Code | API usage, Claude/ChatGPT subscriptions, agent hosting |
| **SaaS & Tools** | Code | Software subscriptions, platforms, integrations |
| **Ad Spend** | Capital → Content | Paid social, Google ads, YouTube ads, sponsorships |
| **Content Production** | Content | Design, video editing, copywriting, photography |
| **Training & Development** | Collaboration | Courses, coaching, conferences, books |
| **Infrastructure** | Code | Hosting, domains, email services, security |
| **Professional Services** | Collaboration | Accountant, lawyer, consultants |
| **Office & Operations** | Operations | Rent, utilities, supplies, insurance |
| **Partner Costs** | Collaboration | Rev share, affiliate commissions, JV expenses |
| **One-Time Investments** | Varies | Equipment, lifetime deals, custom development |

For each expense, capture:
- **Name / description**
- **Monthly cost** (annualize one-time costs ÷ 12)
- **Category** (from above)
- **Which C it serves** (can be multiple)
- **What it produces** (output, result, or capability enabled)
- **Could you survive without it?** (yes / painfully / no)

### Step 2: Map Spend to the Four C's

Every dollar should be assignable to one or more C's. If a dollar doesn't clearly serve any C, that's a red flag.

| C | What Spend Looks Like | Healthy Sign | Unhealthy Sign |
|---|---|---|---|
| **Collaboration** | People, partners, training, AI agents | Spend produces output that exceeds cost | People/partners costing more than they generate |
| **Code** | Tools, infrastructure, automation, development | Systems running that save time and money | Paying for tools nobody uses |
| **Content** | Production, distribution, creative services | Content generating leads, authority, or direct revenue | Content produced but not distributed or measured |
| **Capital → Capital** | Ads, marketing spend, sales tools | Spend producing trackable revenue return | Money going out with no measurement of what comes back |

### Step 3: Score Each Expense

Rate every expense on two dimensions:

| Dimension | 1 (Low) | 3 (Medium) | 5 (High) |
|---|---|---|---|
| **Return Clarity** | No idea what this produces | Vague sense of value but not measured | Clear, measurable return (revenue, time saved, output produced) |
| **Leverage Multiplier** | Only produces one thing | Enables multiple outcomes | Multiplies output across multiple C's |

**Spend Leverage Score = Return Clarity × Leverage Multiplier (1-25)**

| Score | Rating | Action |
|---|---|---|
| 1-5 | Dead Weight | Strong candidate for elimination |
| 6-10 | Unclear Value | Needs measurement — set a 30-day evaluation with clear metrics |
| 11-15 | Solid Spend | Maintain, look for optimization |
| 16-20 | High Leverage | Maintain or increase |
| 21-25 | Maximum Leverage | Protect and potentially scale |

### Step 4: Analyze Distribution

Check how spending is distributed across the C's. Imbalance reveals where the business is over- or under-investing.

### Step 5: Determine Where the Next Dollar Goes

Based on the audit, recommend capital allocation using the **Next Dollar Framework** in the reference doc.

### Step 6: Generate the Output

---

## Output Format

```
## 💰 SPEND AUDIT

**Audit Period:** [month/quarter]
**Total Monthly Spend:** $[X]
**Total Annual Spend (projected):** $[X]

---

### Spend by C

| C | Monthly Spend | % of Total | Assessment |
|---|---|---|---|
| Collaboration | $[X] | [X%] | [over/under/balanced] |
| Code | $[X] | [X%] | [over/under/balanced] |
| Content | $[X] | [X%] | [over/under/balanced] |
| Capital → Capital | $[X] | [X%] | [over/under/balanced] |
| Unassigned / Ops | $[X] | [X%] | [necessary overhead / bloat] |

**Balance Assessment:** [Where the imbalance is and what it means]

---

### Spend Health Dashboard

| Category | Count | Monthly Cost | Avg Leverage Score | Action Items |
|---|---|---|---|---|
| 🟢 High Leverage (21-25) | [X] | $[X] | [X] | Protect / scale |
| 🔵 Solid (16-20) | [X] | $[X] | [X] | Maintain / optimize |
| 🟡 Unclear (11-15) | [X] | $[X] | [X] | Measure within 30 days |
| 🟠 Low Value (6-10) | [X] | $[X] | [X] | Justify or cut |
| 🔴 Dead Weight (1-5) | [X] | $[X] | [X] | Eliminate |

**Potential Monthly Savings (🟠 + 🔴):** $[X]
**Potential Annual Savings:** $[X]

---

### Expense Scorecards

#### [Expense Name] — [Category emoji + label]
**Category:** [which category]
**Monthly Cost:** $[X]
**C Served:** [which C's]
**What It Produces:** [specific output]

| Dimension | Score (1-5) |
|---|---|
| Return Clarity | [X] |
| Leverage Multiplier | [X] |
| **Leverage Score** | **[X/25]** |

**Recommendation:** [Keep / Optimize / Measure / Justify / Cut — with specific reasoning]

[Repeat for each significant expense]

---

### Cost Optimization Plan

#### Immediate Cuts (This Week)
| Expense | Monthly Savings | Reason |
|---|---|---|
| [expense] | $[X] | [why it's safe to cut] |

#### Downgrades / Renegotiations (This Month)
| Expense | Current Cost | Target Cost | Savings | How |
|---|---|---|---|---|
| [expense] | $[X] | $[X] | $[X] | [specific action] |

#### 30-Day Evaluation (Measure or Kill)
| Expense | Monthly Cost | Metric to Track | Kill Threshold |
|---|---|---|---|
| [expense] | $[X] | [what to measure] | [if below X, cancel] |

#### Strategic Increases (Invest More Here)
| Expense / New Investment | Current | Recommended | Why |
|---|---|---|---|
| [expense] | $[X] | $[X] | [what the increase unlocks] |

---

### Where the Next Dollar Goes

Based on this audit, here's the capital allocation recommendation:

**Priority 1:** $[X]/month → [specific investment] 
**Why:** [Which C it strengthens, what return to expect, timeline]

**Priority 2:** $[X]/month → [specific investment]
**Why:** [reasoning]

**Priority 3:** $[X]/month → [specific investment]
**Why:** [reasoning]

**Funding source:** [savings from cuts and downgrades above]

---

### Revenue-to-Spend Ratio

| Metric | Current | Target | Gap |
|---|---|---|---|
| Monthly Revenue | $[X] | — | — |
| Monthly Spend | $[X] | — | — |
| Revenue:Spend Ratio | [X]:1 | 3:1+ | [on track / needs work] |
| Gross Margin | [X%] | 60%+ | [on track / needs work] |
| Spend producing measurable return | [X%] | 80%+ | [on track / needs work] |

---

### Four C's Capital Health

| C | Investment | Return | ROI Assessment | Recommendation |
|---|---|---|---|---|
| Collaboration | $[X]/mo | [what it produces] | [positive/unclear/negative] | [invest more / maintain / reduce] |
| Code | $[X]/mo | [what it produces] | [positive/unclear/negative] | [invest more / maintain / reduce] |
| Content | $[X]/mo | [what it produces] | [positive/unclear/negative] | [invest more / maintain / reduce] |
| Capital → Capital | $[X]/mo | [what it produces] | [positive/unclear/negative] | [invest more / maintain / reduce] |
```

## Audit Principles

1. **Every dollar should be assignable to a C.** If you can't explain which C an expense serves, that's the first red flag. Overhead exists, but even overhead should enable the C's indirectly.

2. **Measurability is king.** The biggest problem isn't bad spending — it's unmeasured spending. You can't optimize what you can't see. The first action for any "unclear value" expense is to define what success looks like and measure it for 30 days.

3. **Cut fast, invest slow.** Dead weight expenses should be eliminated immediately. New investments should be tested small before scaling. The asymmetry matters — cutting saves money today, bad investments waste money for months.

4. **The ratio matters more than the total.** Spending $10K/month with $50K revenue is healthy. Spending $3K/month with $4K revenue is a crisis. Always evaluate spend as a ratio of revenue, not as an absolute number.

5. **Multi-C spend is better than single-C spend.** A dollar that only serves Code is good. A dollar that serves Code AND Content is better. A dollar that activates all four C's is maximum leverage. Use the Leverage Scorer to evaluate major investments.

6. **Savings should be redeployed, not pocketed.** When you cut an expense, decide immediately where that money goes. Unallocated savings tend to get absorbed rather than invested strategically.

7. **Revenue inconsistency is a spending problem too.** If revenue swings wildly but spending is fixed, you have a structural mismatch. Either make spending more variable (contractors over employees, monthly over annual subscriptions) or build systems that smooth revenue (recurring retainers, automated pipeline).
