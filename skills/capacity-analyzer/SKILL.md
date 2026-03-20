---
name: capacity-analyzer
description: "Assess workload distribution across all human and AI collaborators to identify who's overloaded, who's underutilized, and where to redistribute work for maximum leverage. Use whenever someone feels overwhelmed, the team seems stretched thin, tasks are falling through cracks, deadlines are being missed, someone is burning out, work quality is declining, you're considering hiring but aren't sure if redistribution would solve it, or after a Collaborator Audit flags workload imbalances. Also trigger when someone says 'I'm swamped', 'we don't have enough bandwidth', 'who has capacity', 'should I hire or redistribute', 'my team is overloaded', 'things are falling through the cracks', 'I don't know who to assign this to', or any question about workload, capacity, bandwidth, or resource allocation."
---

# Capacity Analyzer

## Purpose

Map current workload across every collaborator (human and AI), identify overload and underutilization, and produce a redistribution plan that maximizes output without adding headcount — or confirms that hiring is actually necessary. This skill often saves a hire by revealing that the problem isn't capacity, it's allocation.

## When to Use

- Team feels overwhelmed but you're not sure why
- Deadlines are being missed
- Quality is declining
- Considering a new hire
- A team member just left and work needs redistributing
- After Collaborator Audit reveals overloaded or underutilized collaborators
- After Automation Spotter identifies tasks that should shift from humans to agents
- Beginning of a quarter to plan resource allocation

## How It Works

### Step 1: Map Every Collaborator's Workload

For each collaborator (humans AND AI agents), capture:

| Field | What to Capture |
|---|---|
| **Name / Role** | Who they are |
| **Type** | Human / AI Agent / Hybrid |
| **Available hours/week** | Total capacity (for AI: practical throughput limit) |
| **Current tasks** | List every recurring task and active project |
| **Hours per task** | Estimated time per task per week |
| **Total allocated hours** | Sum of all task hours |
| **Utilization rate** | Allocated ÷ Available × 100 |
| **Task types** | What kind of work (strategic, creative, operational, administrative, technical) |
| **Leverage level** | What % of their work is high-leverage (strategic, creative) vs. low-leverage (admin, repetitive)? |

### Step 2: Calculate Utilization

| Rate | Status | What It Means |
|---|---|---|
| **>100%** | 🔴 Overloaded | More work than capacity — quality drops, burnout risk, things slip |
| **85-100%** | 🟡 Full | At capacity — no room for unexpected work or growth tasks |
| **65-85%** | 🟢 Optimal | Productive with room to absorb spikes and do proactive work |
| **40-65%** | 🔵 Underutilized | Has meaningful spare capacity — can take on more |
| **<40%** | ⚪ Significantly Underutilized | Major spare capacity — reassign work to them or question the role |

### Step 3: Analyze the Work Mix

For each collaborator, categorize their tasks by leverage level:

| Level | Type | Examples | Should Be |
|---|---|---|---|
| **High Leverage** | Strategic, creative, relationship-driven | Strategy, business development, creative direction, key client relationships | Done by senior humans, supported by AI |
| **Medium Leverage** | Skilled execution, judgment calls | Content creation, project management, client delivery | Done by skilled humans, assisted by AI (Mode 2) |
| **Low Leverage** | Repetitive, administrative, pattern-based | Data entry, scheduling, formatting, basic reporting, follow-up emails | Done by AI agents (Mode 1-2) or junior team |

**The #1 finding in most capacity analyses:** Senior people spending 40-60% of their time on low-leverage tasks that should be delegated to AI or junior team members.

### Step 4: Identify Redistribution Opportunities

Look for:
- **Overloaded → Underutilized transfers:** Tasks that can move from someone at 110% to someone at 50%
- **Human → AI transfers:** Low-leverage tasks currently done by humans that AI could handle
- **Mismatch corrections:** People doing tasks below their skill level (senior person doing admin)
- **Consolidation:** Similar tasks scattered across multiple people that one person/agent could own
- **Elimination:** Tasks that don't need to happen at all (the best redistribution is deletion)

### Step 5: Determine If Hiring Is Needed

Only AFTER redistribution and automation are exhausted, evaluate whether a hire is needed:

| Signal | What It Means |
|---|---|
| After redistribution, multiple people are still >90% | True capacity gap — hiring is justified |
| One specific capability is missing entirely | Skill gap — hire for the capability or buy a tool |
| All low-leverage tasks are already automated, people are still overloaded | Growth has outpaced team size — hire |
| Only one person is overloaded, others have capacity | Redistribution problem, not a hiring problem |
| Workload spikes are seasonal, not constant | Don't hire full-time — use contractors or agents for spikes |

### Step 6: Generate the Output

---

## Output Format

```
## 📊 CAPACITY ANALYSIS

**Analysis Date:** [date]
**Collaborators Analyzed:** [X] humans, [X] AI agents
**Total Available Hours/Week:** [X]
**Total Allocated Hours/Week:** [X]
**Overall Utilization:** [X%]

---

### Utilization Dashboard

| Collaborator | Type | Available | Allocated | Utilization | Status |
|---|---|---|---|---|---|
| [name/role] | Human | [X] hrs | [X] hrs | [X%] | [🔴/🟡/🟢/🔵/⚪] |
| [name/role] | Human | [X] hrs | [X] hrs | [X%] | [emoji] |
| [name/role] | AI Agent | [X] tasks | [X] tasks | [X%] | [emoji] |

**Overloaded:** [X] collaborators above 100%
**At capacity:** [X] collaborators at 85-100%
**Optimal:** [X] collaborators at 65-85%
**Underutilized:** [X] collaborators below 65%

---

### Work Mix Analysis

#### [Collaborator Name/Role]
**Utilization:** [X%] [emoji]
**Work mix:**
- High leverage: [X%] of their time — [list tasks]
- Medium leverage: [X%] of their time — [list tasks]
- Low leverage: [X%] of their time — [list tasks]

**Assessment:** [2-3 sentences — are they doing the right work? What should change?]

[Repeat for each collaborator]

---

### The Leverage Problem

**Hours spent on low-leverage work by senior people:** [X] hrs/week
**Percentage of total capacity on low-leverage work:** [X%]
**If redistributed or automated, this frees:** [X] hrs/week of high-leverage capacity

[This is usually the biggest finding. Call it out explicitly.]

---

### Redistribution Plan

#### Immediate Transfers (This Week)

| Task | From | To | Why | Hours Freed |
|---|---|---|---|---|
| [task] | [overloaded person] | [underutilized person/agent] | [reasoning] | [X] hrs/week |

#### Automation Transfers (This Month)

| Task | From | To (Agent/Automation) | Approach | Hours Freed |
|---|---|---|---|---|
| [task] | [person] | [AI/automation] | [Mode 1/2, tool] | [X] hrs/week |

#### Elimination Candidates

| Task | Currently Done By | Why Eliminate | Hours Freed |
|---|---|---|---|
| [task] | [person] | [why this doesn't need to happen] | [X] hrs/week |

---

### After Redistribution: Projected Utilization

| Collaborator | Current | After Redistribution | Change |
|---|---|---|---|
| [name] | [X%] 🔴 | [X%] 🟢 | -[X%] |
| [name] | [X%] ⚪ | [X%] 🟢 | +[X%] |

**Total hours freed:** [X] hrs/week
**Total hours redistributed:** [X] hrs/week

---

### Hiring Verdict

**Is a new hire needed?** [Yes / No / Not yet]

[If yes:]
- **Role needed:** [specific description]
- **Why redistribution isn't enough:** [specific reasoning]
- **Estimated cost:** [$X/month]
- **Expected impact:** [what this hire unlocks]
- **Run through Build vs. Buy vs. Hire:** [could this be an agent instead?]

[If no:]
- **Why not:** [redistribution and automation cover the gap]
- **Revisit when:** [trigger for re-evaluation — e.g., "if utilization exceeds 90% after redistribution for 2 consecutive months"]

---

### Four C's Impact

| C | Impact |
|---|---|
| Collaboration | [How redistribution improves team effectiveness and frees up high-leverage people] |
| Code | [AI agents or automations absorbing low-leverage tasks] |
| Content | [Freed capacity that could go toward content creation] |
| Capital | [Cost savings from not hiring, or ROI justification for hiring] |
```

## Analysis Principles

1. **Utilization ≠ productivity.** Someone at 100% utilization doing low-leverage work is less productive than someone at 70% doing high-leverage work. Always look at WHAT people are doing, not just HOW MUCH.

2. **The biggest win is almost always freeing senior people from admin.** In most small businesses, the founder or senior team members are doing 30-50% administrative work. Shifting even half of that to AI or junior team members can transform output.

3. **AI agents have capacity too.** Include agents in the analysis. A Claude Code agent handling content repurposing has a throughput. If it could handle more, that's underutilization just like a human.

4. **Don't just move tasks — question them.** Before redistributing a task, ask: does this need to happen at all? The best redistribution is elimination. The second best is automation. Human transfer is third.

5. **Beware the hero problem.** If one person is at 130% and everyone else is at 60%, the issue isn't that the hero is amazing — it's that the team doesn't know how to or isn't allowed to take on more. Fix the system, not the person.

6. **Seasonal awareness matters.** Capacity that looks fine in a slow month may be a crisis in a busy month. Always ask about cyclical patterns and plan for peaks, not averages.

7. **Redistribution has a transition cost.** Moving tasks between people takes time for handoff, training, and ramp-up. Factor in a 2-4 week transition period where output may dip before improving.

8. **Always run this BEFORE hiring.** The most expensive way to solve a capacity problem is adding headcount when redistribution or automation would have worked. Hiring should be the last option, not the first instinct.
