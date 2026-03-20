---
name: content-audit
description: "Audit all existing content assets to identify what's working, what's stale, what's missing, and what should be repurposed. Use this skill whenever someone wants to review their content library, figure out what content to create next, identify gaps in their content strategy, find high-performing content that hasn't been repurposed, flag outdated content that needs refreshing, or assess whether their content is actually building authority. Also trigger when someone asks 'what content should I create', 'what's our best performing content', 'is our content working', 'what topics should we cover', 'what are we missing', or any question about content strategy, content planning, or content performance."
---

# Content Audit

## Purpose

Inventory all existing content assets across all channels and categories, evaluate their performance and current leverage, and produce a clear action plan: what to keep, refresh, repurpose, retire, or create from scratch. The output answers the question "What should we create next and why?"

## When to Use

- Don't know what content to create next
- Feeling like content efforts aren't producing results
- Haven't reviewed existing content in 3+ months
- Preparing a quarterly or monthly content plan
- New to a role and need to understand what content exists
- Suspecting there's high-performing content that was never repurposed
- After a business pivot or new service launch

## How It Works

Read the audit reference: `references/audit-playbook.md`

### Step 1: Inventory Existing Content

If the user hasn't provided an inventory, help them build one by asking for content across all six categories:

1. **Internal Ops** — SOPs, training videos, onboarding docs, playbooks
2. **Client-Facing** — Proposals, reports, case studies, deliverables
3. **Public-Facing** — Blog posts, YouTube videos, podcast episodes, website pages
4. **Social Media** — LinkedIn posts, tweets/threads, Instagram posts, carousels
5. **Advertising** — Ad creative, landing pages, funnels
6. **Educational** — Courses, workshops, webinars, guides, templates

For each piece, capture (where available):
- Title / description
- Format (written, video, audio, visual)
- Channel / platform
- Date published
- Performance data (views, engagement, leads, revenue — whatever they track)
- Last updated date
- Has it been repurposed? To what?

### Step 2: Evaluate Each Asset

Score each content piece across three leverage multipliers:

| Multiplier | Score 1-3 | What It Measures |
|---|---|---|
| **Reach** | How many people have seen or could see this | 1 = very few, 3 = wide audience |
| **Lifespan** | How long this content keeps producing value | 1 = expired/dated, 3 = evergreen |
| **Repurposability** | How many derivatives could be made from this | 1 = fully exploited or not repurposable, 3 = untapped potential |

**Content Leverage Score = Reach × Lifespan × Repurposability (1-27)**

### Step 3: Classify Each Asset

| Category | Score Range | Action |
|---|---|---|
| **🏆 Top Performers** | High reach, high lifespan | Repurpose aggressively, update to keep current, boost with paid |
| **💎 Hidden Gems** | Low reach but high lifespan + repurposability | Redistribute to new channels, repurpose into new formats |
| **🔄 Refresh Candidates** | Good topic, dated execution | Update with current info, new examples, better formatting |
| **⚡ Repurpose Targets** | Any score, but never repurposed | Run through Content Repurposer skill |
| **📦 Archive** | Low on all three, outdated, or irrelevant | Remove from active channels or mark as legacy |
| **🕳️ Gaps** | Topics/formats that don't exist yet | Prioritize for creation based on authority and demand |

### Step 4: Identify Gaps

Cross-reference existing content against:
- **Authority topics:** What should you be known for that you haven't covered?
- **Audience questions:** What do clients/prospects ask repeatedly that has no content answer?
- **Competitor coverage:** What are competitors covering that you aren't?
- **Channel gaps:** Which channels have no content presence?
- **Format gaps:** Which content formats haven't been explored? (e.g., all written, no video)
- **Funnel gaps:** Is there content for every stage? (awareness → consideration → decision → retention)

### Step 5: Generate the Output

---

## Output Format

```
## 📊 CONTENT AUDIT

**Audit Date:** [date]
**Total Assets Inventoried:** [X]
**Channels Covered:** [list]

### Executive Summary

[3-5 sentences: overall content health, biggest finding, highest-leverage opportunity, most urgent action]

---

### Content Health Dashboard

| Category | Count | % of Total |
|---|---|---|
| 🏆 Top Performers | [X] | [X%] |
| 💎 Hidden Gems | [X] | [X%] |
| 🔄 Refresh Candidates | [X] | [X%] |
| ⚡ Repurpose Targets | [X] | [X%] |
| 📦 Archive | [X] | [X%] |

**Authority Score:** [Strong / Moderate / Weak] — Does your content clearly signal expertise in your core topics?
**Repurposing Rate:** [X%] of content has been repurposed to 2+ channels
**Freshness Rate:** [X%] of content updated in the last 6 months

---

### Top Performers — Protect and Amplify

| Asset | Channel | Leverage Score | Repurposed? | Action |
|---|---|---|---|---|
| [title] | [channel] | [X/27] | [yes/no] | [specific action] |

---

### Hidden Gems — Redistribute and Repurpose

| Asset | Channel | Leverage Score | Opportunity | Action |
|---|---|---|---|---|
| [title] | [channel] | [X/27] | [what's untapped] | [specific action] |

---

### Refresh Candidates — Update and Republish

| Asset | Channel | Last Updated | What Needs Refreshing | Priority |
|---|---|---|---|---|
| [title] | [channel] | [date] | [what's stale] | [high/medium/low] |

---

### Repurpose Targets — Run Through Content Repurposer

| Asset | Source Format | Derivative Potential | Recommended Derivatives |
|---|---|---|---|
| [title] | [format] | [high/medium] | [e.g., "LinkedIn post, Twitter thread, email newsletter"] |

---

### Archive — Retire or Remove

| Asset | Channel | Reason | Action |
|---|---|---|---|
| [title] | [channel] | [why it should be archived] | [remove / redirect / leave as-is] |

---

### Gap Analysis

| Gap Type | What's Missing | Priority | Recommended Action |
|---|---|---|---|
| Authority topic | [topic you should own but haven't covered] | [high/med/low] | [create: format, channel] |
| Audience question | [FAQ with no content answer] | [high/med/low] | [create: format, channel] |
| Channel gap | [platform with no presence] | [high/med/low] | [start with: format, cadence] |
| Format gap | [content type never tried] | [high/med/low] | [test with: specific topic] |
| Funnel gap | [stage with no content] | [high/med/low] | [create: asset type] |

---

### Content Calendar — Next 30 Days

Based on this audit, here's the prioritized plan:

| Week | Action | Asset | Type | Channel | Why Now |
|---|---|---|---|---|---|
| 1 | [Create/Refresh/Repurpose] | [title] | [format] | [channel] | [reason] |
| 2 | [Create/Refresh/Repurpose] | [title] | [format] | [channel] | [reason] |
| 3 | [Create/Refresh/Repurpose] | [title] | [format] | [channel] | [reason] |
| 4 | [Create/Refresh/Repurpose] | [title] | [format] | [channel] | [reason] |

---

### Four C's Impact

| C | Current State | After Recommended Actions |
|---|---|---|
| Collaboration | [how content supports or could support collaborators] | [projected] |
| Code | [how content is or could be systematized] | [projected] |
| Content | [current leverage assessment] | [projected] |
| Capital | [content's contribution to revenue] | [projected] |
```

## Audit Principles

1. **Performance data beats gut feeling.** If analytics are available, use them. If not, note that the audit is qualitative and recommend setting up tracking.

2. **Recency matters.** Content from 12+ months ago in a fast-moving space is likely stale unless it's genuinely evergreen. Check dates.

3. **Repurposing is almost always the highest-leverage action.** Before creating anything new, look for existing content that can be redistributed. Creating from scratch should be reserved for true gaps.

4. **Authority alignment is the filter.** Not all content is worth keeping or creating. Everything should pass the Authority Filter: signals expertise, builds trust, differentiates from competitors, has durability.

5. **Don't audit in isolation.** Content exists to serve the other C's — Collaboration (onboarding, training), Code (SOPs for systems), and Capital (lead generation, sales enablement). Assess content by what it does for the business, not just by engagement metrics.

6. **Recommend a cadence.** A one-time audit is useful. A quarterly audit creates a system. Always recommend when to re-run this.
