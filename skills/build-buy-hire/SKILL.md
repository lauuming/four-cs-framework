---
name: build-buy-hire
description: "Evaluate whether a task, capability, or need should be built (Code — agents, automations, systems), bought (tools, SaaS, services), or hired (people, contractors, partners). Use this skill whenever someone is deciding how to solve a recurring problem, fill a capability gap, handle a new workflow, or scale an existing process. Also trigger when someone asks 'should I automate this', 'do I need to hire for this', 'is there a tool for this', 'should I build this myself', or any variation of resource allocation for a specific task or capability. This skill works hand-in-hand with the Leverage Scorer — use the Leverage Scorer to evaluate WHETHER to do something, and this skill to evaluate HOW to do it."
---

# Build vs. Buy vs. Hire Evaluator

## Purpose

Give a clear, opinionated recommendation on whether a specific task, capability, or need should be solved by building (Code), buying (tool/SaaS), or hiring (person/partner) — or a hybrid of two or more. The output includes the recommendation, reasoning, cost-benefit analysis, and implementation path.

## When to Use

- Someone identifies a task or workflow that needs a solution
- Someone asks "should I automate this?" or "do I need to hire for this?"
- A capability gap has been identified
- Scaling an existing process that's hitting capacity limits
- Evaluating whether an existing solution (person, tool, or system) should be replaced
- After a Leverage Scorer evaluation flags a specific C that needs strengthening

## How It Works

Read the framework reference before evaluating: `references/decision-matrix.md`

### Step 1: Define the Need

Clarify exactly what needs to happen. If the user is vague, ask:
- What specific task or outcome are we solving for?
- How often does this happen? (daily, weekly, monthly, one-time)
- Who or what does this today? What's the current cost (time, money, frustration)?
- How much judgment, creativity, or relationship sensitivity is involved?
- Does this need to be done YOUR specific way, or would a standard approach work?

### Step 2: Score Each Option

Evaluate Build, Buy, and Hire across six dimensions. Score each 1–5.

**Dimensions:**

| Dimension | What It Measures | Favors Build | Favors Buy | Favors Hire |
|---|---|---|---|---|
| **Frequency** | How often this happens | High frequency (daily/weekly) | Any frequency | Low frequency or variable |
| **Specificity** | How custom your process is | Very specific to your business | Standard process, off-the-shelf works | Requires human adaptation each time |
| **Complexity** | How many decisions/judgment calls involved | Low complexity, rule-based | Medium complexity, configurable | High complexity, requires human judgment |
| **Speed to Value** | How fast you need this working | Can wait 1-4 weeks to build | Need it working this week | Need it working today |
| **Scalability** | Will volume increase over time | Volume will grow significantly | Volume is stable or moderate growth | Volume is low or unpredictable |
| **Reversibility** | How easy to undo if it doesn't work | Easy to rebuild or adjust | Easy to cancel subscription | Harder — hiring/firing has friction |

### Step 3: Check for Hybrids

Most real-world solutions are hybrids. After scoring, check:
- **Build + Hire:** Agent does 80% of the work, human handles the 20% requiring judgment
- **Build + Buy:** Custom automation connects to an existing SaaS tool
- **Buy + Hire:** Tool does the heavy lifting, person manages exceptions
- **Build + Buy + Hire:** System built on top of a bought tool, with a human overseeing

### Step 4: Generate the Output

---

## Output Format

Always structure the response exactly like this:

```
## 🔧 VERDICT: [BUILD / BUY / HIRE / HYBRID]

**Need:** [What's being solved — one sentence]
**Current State:** [How it's handled today — one sentence]

| Dimension | Build | Buy | Hire |
|---|---|---|---|
| Frequency | [1-5] | [1-5] | [1-5] |
| Specificity | [1-5] | [1-5] | [1-5] |
| Complexity | [1-5] | [1-5] | [1-5] |
| Speed to Value | [1-5] | [1-5] | [1-5] |
| Scalability | [1-5] | [1-5] | [1-5] |
| Reversibility | [1-5] | [1-5] | [1-5] |
| **Total** | **[X/30]** | **[X/30]** | **[X/30]** |

**Recommendation:** [2-3 sentences — clear, opinionated, specific]

---

## Why [Recommended Option]

[3-4 sentences explaining the core reasoning. Why does this option win? What makes the alternatives weaker for this specific need?]

### Cost-Benefit Snapshot

| | Build | Buy | Hire |
|---|---|---|---|
| **Upfront Cost** | [estimate or range] | [estimate or range] | [estimate or range] |
| **Ongoing Cost** | [estimate or range] | [estimate or range] | [estimate or range] |
| **Time to Working** | [estimate] | [estimate] | [estimate] |
| **Maintenance** | [low/medium/high] | [low/medium/high] | [low/medium/high] |
| **Output Quality** | [description] | [description] | [description] |

---

## Implementation Path

[Step-by-step plan for the recommended option. Be specific — not "set up automation" but "build a Make workflow that triggers when X, processes Y, outputs Z."]

1. **[Step]** — [What to do, who does it, expected time]
2. **[Step]** — [What to do, who does it, expected time]
3. **[Step]** — [What to do, who does it, expected time]
4. **[Step]** — [What to do, who does it, expected time]

**Target: Operational within [timeframe]**

---

## Automation Maturity Path (if Build or Hybrid)

[If the recommendation involves Build, map the maturity progression:]

| Phase | Level | What It Looks Like | Timeline |
|---|---|---|---|
| Start | Level [X] | [description] | Week 1 |
| Next | Level [X] | [description] | Week 2-4 |
| Target | Level [X] | [description] | Month 2-3 |

---

## What You'd Lose with Each Alternative

[For each option NOT recommended, explain specifically what you'd sacrifice:]

- **If you Built instead:** [what you'd lose — e.g., "3 weeks before it's working, during which the problem persists"]
- **If you Bought instead:** [what you'd lose — e.g., "forced into their workflow, can't customize the approval step"]
- **If you Hired instead:** [what you'd lose — e.g., "$X/month ongoing cost for a task that's 90% pattern-based"]

---

## Four C's Impact

| C | Impact | How |
|---|---|---|
| Collaboration | [+/-/neutral] | [one sentence] |
| Code | [+/-/neutral] | [one sentence] |
| Content | [+/-/neutral] | [one sentence] |
| Capital | [+/-/neutral] | [one sentence] |

**Leverage Score if implemented: [X/12]** (see Leverage Scorer for full evaluation)

---

## Risks

1. **[Risk]:** [Specific concern and mitigation]
2. **[Risk]:** [Specific concern and mitigation]
3. **[Risk]:** [Specific concern and mitigation]
```

## Scoring Principles

1. **Default to hybrids.** Pure Build, Buy, or Hire is rare. Most tasks are best solved with a combination. Don't force a single answer when a hybrid is clearly better.

2. **Factor in the current team.** If the team already uses Claude Code, building is cheaper than for a team starting from scratch. If they already have a SaaS tool that almost does this, buying (or extending) is cheaper than building from scratch.

3. **Weight frequency heavily.** A task that happens daily is almost always worth building or buying for. A task that happens once a month may be fine as a human task with a template.

4. **Consider the transition cost.** Switching from the current approach has a cost. A marginally better option that requires a painful transition may not be worth it.

5. **Think in phases.** The right answer today may not be the right answer in 6 months. A Hire-now-Build-later path is often smarter than trying to build the perfect system from day one.

6. **Be specific about tools and approaches.** Don't say "you could use a SaaS tool." Name 2-3 specific tools. Don't say "build an automation." Describe what the automation would do, what tools it would use, and roughly how long it would take.

7. **Account for the user's stack.** The user uses Claude Code and Zapier/Make. Factor this into Build recommendations — they have the infrastructure to build and connect things.
