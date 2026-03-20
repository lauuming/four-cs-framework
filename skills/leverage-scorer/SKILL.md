---
name: leverage-scorer
description: "Evaluate any action, investment, decision, or initiative through the Four C's Leverage Framework (Collaboration, Code, Content, Capital). Use this skill whenever someone proposes an action, asks 'should we do X', evaluates an investment, plans a project, considers hiring or building, weighs a partnership, or makes any business decision. Also trigger when someone asks about ROI, leverage, priority, where to focus, what to do next, or how to get more out of what they're already doing. This is the meta-decision skill — it should be consulted before committing resources to anything."
---

# Leverage Scorer

## Purpose

Evaluate any proposed action, investment, or decision by how much leverage it produces across the Four C's: Collaboration, Code, Content, and Capital. The output helps the user decide whether to proceed, modify, or skip — and shows them how to increase leverage if they do proceed.

## When to Use

- Someone proposes an action, project, hire, tool purchase, or initiative
- Someone asks "should we do X?" or "is this worth it?"
- Evaluating where to spend time, money, or attention next
- Comparing two or more options
- Reviewing an existing activity to see if it's still worth doing
- Any question about priority, ROI, or focus

## How It Works

Read the framework reference before scoring: `references/four-cs-framework.md`

### Step 1: Identify the Action

Clarify exactly what's being evaluated. If the user is vague, ask:
- What specifically would you be doing?
- What's the expected outcome?
- What does this cost (time, money, attention)?

### Step 2: Score Each C

For each of the Four C's, assess whether this action activates it, and how strongly.

**Scoring scale per C:**
- **0 — Not activated.** This action doesn't touch this C at all.
- **1 — Lightly activated.** Minor or indirect involvement of this C.
- **2 — Meaningfully activated.** This C is clearly engaged and producing value.
- **3 — Heavily activated.** This C is a primary driver of the action's value.

**Total Leverage Score: sum of all four C scores (0–12 range)**

| Total Score | Rating | Interpretation |
|---|---|---|
| 0–3 | Low Leverage | Likely not worth the effort unless it's a necessary operational task |
| 4–6 | Moderate Leverage | Worthwhile, but look for ways to activate more C's |
| 7–9 | High Leverage | Strong action — proceed and optimize |
| 10–12 | Maximum Leverage | Compounding flywheel territory — prioritize this |

### Step 3: Generate the Output

The output has two parts: a Quick Score (scannable in 30 seconds) and a Detailed Breakdown (full reasoning, suggestions, and risks).

---

## Output Format

Always structure the response exactly like this:

```
## ⚡ LEVERAGE SCORE: [X/12] — [Rating]

**Action:** [What's being evaluated — one sentence]

| C | Score | Why |
|---|---|---|
| Collaboration | [0-3] | [One-line reason] |
| Code | [0-3] | [One-line reason] |
| Content | [0-3] | [One-line reason] |
| Capital | [0-3] | [One-line reason] |

**Verdict:** [One sentence — do it / modify it / skip it]

---

## Detailed Breakdown

### Collaboration ([score]/3)
[2-3 sentences on how this action involves or could involve people, AI, or partners. What's the relationship leverage here?]

### Code ([score]/3)
[2-3 sentences on how this action involves or could involve systems, automation, or agents. Is something being built that runs repeatedly?]

### Content ([score]/3)
[2-3 sentences on how this action creates or could create an asset that keeps producing value. Can it be repurposed?]

### Capital ([score]/3)
[2-3 sentences on how this action generates, saves, or strategically deploys money. What's the financial return profile?]

---

## How to Increase Leverage

[For each C that scored 0 or 1, suggest a specific, actionable way to activate or strengthen it. Be concrete — don't say "consider involving a partner," say "bring in [type of partner] to [specific action] which would also create [specific outcome]."]

- **[C name]:** [Specific suggestion to activate or strengthen]
- **[C name]:** [Specific suggestion to activate or strengthen]

---

## Risks & Flags

[List 2-4 specific risks. These should be real, practical concerns — not generic caveats. Think about:]
- What happens if this fails? Is it reversible?
- Is this action dependent on a single C working perfectly? (fragility)
- Are you spending a scarce resource (time, money, attention) that could go somewhere with higher leverage?
- Is there a timing risk — does this need to happen now, or could waiting unlock more leverage?
- Does this create a dependency or commitment that limits future flexibility?

1. **[Risk name]:** [Specific concern and what to watch for]
2. **[Risk name]:** [Specific concern and what to watch for]

---

## Comparison (if applicable)

[If the user is comparing two or more options, score each one separately using the same format, then add a comparison summary:]

| | Option A | Option B |
|---|---|---|
| Leverage Score | X/12 | X/12 |
| Strongest C | [C] | [C] |
| Weakest C | [C] | [C] |
| Verdict | [sentence] | [sentence] |
```

## Scoring Principles

When scoring, follow these principles:

1. **Score what IS, not what COULD BE.** The base score reflects the action as proposed. The "How to Increase Leverage" section is where you suggest what could be.

2. **Compounding beats addition.** An action that scores 2-2-2-2 (moderate across all four) is often more valuable than one that scores 3-3-0-0 (heavy on two, absent on two) — because compounding requires all C's to be engaged.

3. **Reversibility matters.** High-cost, irreversible actions need a higher leverage score to justify them. Low-cost, reversible actions are worth trying even at moderate scores.

4. **Time horizon matters.** Some actions score low today but create infrastructure for high-leverage actions later (especially Code and Content). Flag these as "investment plays" rather than marking them as low leverage.

5. **Mode of Code matters.** When scoring the Code dimension, note which mode is involved:
   - Mode 1 (runs alone) = highest ongoing leverage
   - Mode 2 (assists a human) = good leverage, but bottlenecked by human availability
   - Mode 3 (human uses code to build more code) = highest meta-leverage, but one-time effort

6. **Be opinionated.** The user wants a clear recommendation, not a "it depends." Take a position. You can caveat it, but lead with the recommendation.

7. **Be specific.** Generic suggestions like "consider the ROI" are useless. Say exactly what to do, who to involve, what to build, or what to cut.
