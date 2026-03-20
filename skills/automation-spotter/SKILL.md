---
name: automation-spotter
description: "Identify tasks, workflows, and processes that should be automated or moved up the Automation Maturity Ladder. This skill scans current work for repetitive, pattern-based, or high-frequency tasks that a human is doing manually but shouldn't be. Use whenever someone describes their daily/weekly workflows, complains about repetitive work, asks what they should automate, reviews their team's workload, or after a Collaborator Audit or Content Audit reveals manual bottlenecks. Also trigger when someone says 'I keep doing the same thing over and over', 'what should I automate first', 'I'm spending too much time on X', 'this feels like it should be automated', 'where should I use AI', or any question about efficiency, time savings, or process optimization."
---

# Automation Candidate Spotter

## Purpose

Scan current tasks and workflows to identify which ones are automation candidates, score them by impact and feasibility, recommend the right automation level for each, and produce a prioritized implementation plan. This directly addresses the "repetitive tasks that still need a human" problem.

## When to Use

- Feeling overwhelmed by repetitive work
- After a Collaborator Audit shows people doing work AI could handle
- After a Stack Audit reveals integration gaps
- Planning what to build with Claude Code or Zapier/Make
- New team member asks "why are we doing this manually?"
- Time audit reveals hours spent on low-value recurring tasks
- When deciding what to automate first

## How It Works

### Step 1: Inventory Recurring Tasks

Have the user list every task they or their team does repeatedly. For each task, capture:

| Field | What to Capture |
|---|---|
| **Task name** | What is it? |
| **Who does it?** | Person or role |
| **Frequency** | Daily / X times per week / weekly / monthly |
| **Time per occurrence** | How long each time? |
| **Monthly time total** | Frequency × time per occurrence |
| **Tools involved** | Which tools/platforms are used? |
| **Pattern consistency** | Same steps every time? Or varies? (1-5 scale, 5 = identical each time) |
| **Judgment required** | How much human decision-making? (1-5 scale, 5 = heavy judgment) |
| **Error impact** | What happens if this is done wrong? (Low / Medium / High / Critical) |
| **Current satisfaction** | Happy with how it's done? (1-5, 1 = frustrated, 5 = fine) |

### Step 2: Apply the Automation Filter

Every task gets filtered through three questions:

**Question 1: Is it repetitive enough?**
- Happens 3+ times per week → Strong candidate
- Happens weekly → Good candidate
- Happens monthly → Candidate only if it takes >2 hours each time
- Happens rarely → Probably not worth automating (template it instead)

**Question 2: Is it pattern-based enough?**
- Pattern consistency 4-5 → Automate to Level 3-4
- Pattern consistency 3 → Automate to Level 2 (AI assists, human reviews)
- Pattern consistency 1-2 → Template it (Level 1) but keep human in the loop

**Question 3: Can you tolerate errors?**
- Error impact Low → Automate aggressively (Level 4)
- Error impact Medium → Automate with spot-checking (Level 3)
- Error impact High → AI assists, human approves (Level 2)
- Error impact Critical → Keep human primary, use AI for prep only (Level 1-2)

### Step 3: Score Each Candidate

**Automation Impact Score** combines time savings with feasibility:

| Dimension | Weight | 1 (Low) | 5 (High) |
|---|---|---|---|
| **Time Savings** | 3x | Saves minutes/month | Saves hours/week |
| **Frequency** | 2x | Monthly | Multiple times daily |
| **Pattern Consistency** | 2x | Different every time | Identical steps each time |
| **Current Frustration** | 1x | Team is fine with it | Team hates doing this |
| **Ease of Automation** | 2x | Would need complex custom build | Could be done with Zapier/Make or a simple agent |

**Score = (Time×3) + (Frequency×2) + (Pattern×2) + (Frustration×1) + (Ease×2) = max 50**

| Score | Priority | Action |
|---|---|---|
| 40-50 | 🔴 Automate NOW | This should have been automated yesterday |
| 30-39 | 🟡 Automate this month | High impact, schedule it |
| 20-29 | 🟢 Automate this quarter | Worth doing when you have capacity |
| 10-19 | ⚪ Template, don't automate | Just make it faster with templates/checklists |
| 1-9 | — | Leave it as is |

### Step 4: Recommend Automation Approach

For each candidate, specify:
- Target automation level (0-4)
- Recommended approach (Zapier/Make, Claude Code agent, template, SOP)
- Which mode of Code (Mode 1: runs alone, Mode 2: assists human, Mode 3: human builds with code)
- Specific tools or integrations needed
- Estimated build time
- Estimated ongoing time savings

### Step 5: Generate the Output

---

## Output Format

```
## ⚙️ AUTOMATION OPPORTUNITIES

**Tasks Scanned:** [X]
**Automation Candidates Found:** [X]
**Estimated Weekly Time Currently Spent on Automatable Tasks:** [X] hours
**Estimated Weekly Time After Automation:** [X] hours
**Potential Time Savings:** [X] hours/week ([X] hours/month)

---

### Quick Wins — Automate This Week

| Task | Current Time | Approach | Build Time | Savings |
|---|---|---|---|---|
| [task] | [X hrs/week] | [approach] | [X hours] | [X hrs/week] |
| [task] | [X hrs/week] | [approach] | [X hours] | [X hrs/week] |

---

### Full Candidate List

#### 🔴 Priority 1: [Task Name]
**Score:** [X/50]
**Who does this:** [role]
**Frequency:** [how often]
**Time per occurrence:** [how long]
**Monthly time cost:** [total]
**Current level:** Level [0-4]
**Target level:** Level [0-4]

**Why automate:**
[2-3 sentences — what makes this a high-priority candidate. Reference the specific signals: high frequency, high pattern consistency, low judgment needed, etc.]

**Recommended approach:**
- **Method:** [Zapier/Make workflow / Claude Code agent / Template + SOP / Built-in tool feature]
- **Code Mode:** [Mode 1 (autonomous) / Mode 2 (assists human) / Mode 3 (human builds)]
- **Tools needed:** [specific tools and integrations]
- **Build steps:**
  1. [Step 1 — specific]
  2. [Step 2 — specific]
  3. [Step 3 — specific]

**Estimated build time:** [X hours]
**Estimated ongoing savings:** [X hours/week]
**Payback period:** [Build time ÷ weekly savings = X weeks to recoup]

**Risks:**
- [What could go wrong, what to monitor]

---

#### 🟡 Priority 2: [Task Name]
[Same format]

---

[Continue for all candidates]

---

### Automation Maturity Map

| Task | Current Level | Target Level | Approach | Timeline |
|---|---|---|---|---|
| [task] | Level [X] | Level [X] | [approach] | [this week / this month / this quarter] |
| [task] | Level [X] | Level [X] | [approach] | [timeline] |

---

### Implementation Roadmap

**Week 1-2: Quick Wins**
- [ ] [Task to automate] — [approach] — [expected savings]
- [ ] [Task to automate] — [approach] — [expected savings]

**Week 3-4: Medium Builds**
- [ ] [Task to automate] — [approach] — [expected savings]
- [ ] [Task to automate] — [approach] — [expected savings]

**Month 2-3: Complex Builds**
- [ ] [Task to automate] — [approach] — [expected savings]

**Total projected savings after full implementation:** [X] hours/week

---

### Tasks to Leave Manual (and Why)

| Task | Why Not Automate | Recommended Instead |
|---|---|---|
| [task] | [too much judgment / too rare / too variable] | [template / checklist / SOP / nothing] |

---

### Four C's Impact

| C | Impact |
|---|---|
| Collaboration | [How automation frees up collaborators for higher-value work] |
| Code | [What systems are being built — directly strengthens Code] |
| Content | [Any SOPs, templates, or documentation created as byproducts] |
| Capital | [Time savings × hourly rate = dollar savings, plus any revenue acceleration] |

**Leverage Score of full automation plan: [X/12]**
```

## Spotting Principles

1. **Start with the most-hated tasks.** Frustration is a signal. If someone groans every time they do a task, that's your first automation candidate — even if the time savings are modest. Removing friction has value beyond time.

2. **Frequency × time = priority, not complexity.** A simple task done 20 times a week is a bigger win than a complex task done once a month, even if the complex one is "harder" to do. Go for cumulative time saved.

3. **Imperfect automation beats manual perfection.** An automation that handles 80% of cases correctly and flags the 20% for human review is almost always better than a human doing 100% manually. Don't wait for perfect automation — ship "good enough" automation with a human safety net (Mode 2).

4. **Always calculate the payback period.** If it takes 8 hours to build an automation that saves 2 hours/week, that's a 4-week payback. Anything under 8 weeks is a no-brainer. Anything under 4 weeks is urgent.

5. **Look for chains, not individual tasks.** A task that's part of a longer workflow is more valuable to automate than an isolated task, because automating one step often makes automating the next step easier. Automate from the trigger forward.

6. **Document before automating.** The SOP Generator should run BEFORE the automation is built. You need to understand the process fully (including edge cases) before you can automate it well. The SOP becomes both a Content asset and a blueprint for the automation.

7. **Plan for evolution.** Most automations should start at Mode 2 (AI assists human) and graduate to Mode 1 (autonomous) after proving reliability. Don't try to go from Level 0 to Level 4 in one step.

8. **Factor in the user's stack.** Recommendations should use the tools the user already has (Claude Code, Zapier/Make) before suggesting new tools. Building on existing infrastructure is always faster and cheaper.
