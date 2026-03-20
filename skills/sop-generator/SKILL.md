---
name: sop-generator
description: "Turn any process, workflow, or task description into a structured Standard Operating Procedure (SOP) document. Use this skill whenever someone describes how they do something and it should be documented, when onboarding a new team member and realizing no documentation exists, when a process has been asked about multiple times, when someone says 'how do we do X' and the answer isn't written down, or when capturing a process before someone leaves the team. Also trigger when someone says 'document this process', 'create an SOP', 'write up how we do this', 'make a procedure doc', 'turn this into a checklist', or any request to formalize a workflow. This is a Collaboration × Content × Code skill — it captures human knowledge as a reusable content asset that can be used to onboard collaborators and eventually automate steps."
---

# SOP Generator

## Purpose

Transform a process description, Loom transcript, meeting notes, or verbal explanation into a structured, reusable SOP that any team member (or AI agent) could follow to execute the process correctly. Every SOP is simultaneously a Content asset, a Collaboration enabler, and a Code precursor (it maps which steps could eventually be automated).

## When to Use

- Someone explains how they do something and it should be captured
- A process has been asked about 3+ times in Slack/chat
- Onboarding a new collaborator and no documentation exists for their role
- A team member is leaving and their knowledge needs to be preserved
- After the Collaborator Audit identifies missing onboarding materials
- After building a new workflow and wanting to document it
- When a Loom or training video needs a written companion doc

## How It Works

### Step 1: Capture the Raw Process

Accept input in any form:
- **Verbal description:** "Here's how we handle client onboarding..."
- **Loom transcript:** Paste or summarize a Loom recording
- **Meeting notes:** Action items or workflow discussed in a meeting
- **Chat history:** Slack thread explaining a process
- **Existing rough doc:** Informal notes that need structure

If the input is incomplete, ask:
- What triggers this process? (When does it start?)
- What are the major steps?
- Who's responsible for each step?
- What tools are used?
- What does "done" look like? (How do you know it's complete?)
- Are there any decision points where the path changes?
- What are the common mistakes or gotchas?

### Step 2: Structure the SOP

Every SOP follows this structure. Adapt the depth based on complexity.

### Step 3: Tag for Automation

For every step, assess its automation potential using the Automation Maturity Ladder:
- **Level 0 (Manual):** Human must do this, no tool assists
- **Level 1 (Templated):** Human does it using a template or checklist
- **Level 2 (Assisted):** AI/tool helps, human reviews
- **Level 3 (Supervised):** AI/tool does it, human spot-checks
- **Level 4 (Autonomous):** Fully automated, no human needed

### Step 4: Generate the Output

---

## Output Format

```
## 📋 SOP: [Process Name]

**Version:** 1.0
**Created:** [date]
**Owner:** [person or role responsible for maintaining this SOP]
**Last Updated:** [date]

---

### Overview

**What this process does:** [1-2 sentences]
**When to use it:** [What triggers this process]
**Who's involved:** [Roles, not names — so it survives personnel changes]
**Tools needed:** [List every tool/platform used]
**Estimated time:** [How long this takes end-to-end]
**End result:** [What "done" looks like]

---

### Prerequisites

[What needs to be true or in place before starting. Access, information, approvals, etc.]

- [ ] [Prerequisite 1]
- [ ] [Prerequisite 2]
- [ ] [Prerequisite 3]

---

### Process Steps

#### Step 1: [Step Name]
**Owner:** [Role]
**Tool:** [Tool used]
**Automation Level:** [Level 0-4 — current]
**Target Automation Level:** [Level 0-4 — where this could go]

**Instructions:**
[Clear, specific instructions that someone unfamiliar with the process could follow. Use numbered sub-steps if complex. Include screenshots placeholders where visual guidance would help.]

1. [Sub-step]
2. [Sub-step]
3. [Sub-step]

**⚠️ Watch out for:** [Common mistakes, edge cases, or gotchas]

**✅ Done when:** [How to verify this step is complete]

---

#### Step 2: [Step Name]
[Same format as above]

---

#### Step 3: [Step Name]
[Same format as above]

---

[Continue for all steps]

---

### Decision Points

[If the process has branching logic — where choices lead to different paths]

| Decision | If Yes → | If No → |
|---|---|---|
| [Question/condition] | [Go to Step X / Do Y] | [Go to Step X / Do Z] |

---

### Automation Roadmap

| Step | Current Level | Target Level | What It Would Take | Priority |
|---|---|---|---|---|
| [Step 1] | [0-4] | [0-4] | [specific: build Zap, create template, train agent, etc.] | [high/med/low] |
| [Step 2] | [0-4] | [0-4] | [specific action] | [high/med/low] |

**Automation potential:** [X of Y steps could move up at least one level]
**Estimated time savings if automated:** [X hours/week or month]

---

### Troubleshooting

| Problem | Likely Cause | Fix |
|---|---|---|
| [Common issue 1] | [Why it happens] | [How to fix it] |
| [Common issue 2] | [Why it happens] | [How to fix it] |

---

### Version History

| Version | Date | Changes | Updated By |
|---|---|---|---|
| 1.0 | [date] | Initial creation | [who] |

---

### Linked Resources

- [Link to template/tool used in Step X]
- [Link to related SOP]
- [Link to training video if one exists]
- [Link to relevant Loom]
```

## SOP Principles

1. **Write for the stranger test.** Could someone who has never done this process follow the SOP and get it right on the first try? If not, it's not detailed enough.

2. **Use roles, not names.** "Account Manager" instead of "Sarah." SOPs should survive personnel changes.

3. **Include the why, not just the how.** When a step has a non-obvious reason, explain it briefly. People follow processes better when they understand the purpose.

4. **Tag every step for automation.** This is what makes SOPs a Code precursor, not just a Content asset. Every SOP should make it obvious which steps could be automated and what it would take.

5. **Keep it maintainable.** An SOP that's never updated is worse than no SOP — it gives false confidence. Include a version history and assign an owner who's responsible for keeping it current.

6. **One process per SOP.** Don't combine multiple workflows into one mega-doc. If a process has sub-processes, link to separate SOPs for each.

7. **Capture the edge cases.** The straightforward path is easy. The real value of an SOP is documenting what happens when things go sideways — the decision points, the troubleshooting, the "watch out for" warnings.

8. **SOPs are a Four C's play.** Creating an SOP is Content. Using it to onboard is Collaboration. Tagging steps for automation is Code. Reducing errors and training time saves Capital. One document, four C's.
