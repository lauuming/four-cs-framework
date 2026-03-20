# Four C's Skills Pack — Audit & Next Extensions

## Audit Date: March 2026

---

## Inventory: Everything Built

### Framework Documents (6 total)
| Document | Lines | Status |
|---|---|---|
| four-cs-leverage-framework.md | 104 | ✅ Complete — master overview |
| four-cs-collaboration-deep-dive.md | 153 | ✅ Complete |
| four-cs-code-deep-dive.md | 174 | ✅ Complete |
| four-cs-content-deep-dive.md | 215 | ✅ Complete |
| four-cs-capital-deep-dive.md | 220 | ✅ Complete |
| four-cs-crossover-map.md | 241 | ✅ Complete — includes 3 Modes of Code |

### Skills (14 total)
| # | Skill | Lines | .skill Package | Reference Docs | Status |
|---|---|---|---|---|---|
| 1 | leverage-scorer | 147 | ✅ 7.9KB | 2 (framework + sample output) | ✅ Fully built |
| 2 | build-buy-hire | 170 | ✅ 6.5KB | 1 (decision matrix) | ✅ Fully built |
| 3 | content-repurposer | 174 | ✅ 6.8KB | 1 (repurposing playbook) | ✅ Fully built |
| 4 | collaborator-audit | 152 | ✅ 6.3KB | 1 (audit framework) | ✅ Fully built |
| 5 | content-audit | 201 | ✅ 7.0KB | 1 (audit playbook) | ✅ Fully built |
| 6 | crossover-spotter | 195 | ✅ 7.9KB | 1 (crossover patterns) | ✅ Fully built |
| 7 | stack-auditor | 226 | ✅ 8.9KB | 1 (stack framework) | ✅ Fully built |
| 8 | spend-auditor | 233 | ✅ 7.8KB | 1 (capital framework) | ✅ Fully built |
| 9 | authority-topic-mapper | 223 | ✅ 4.5KB | 0 | ⚠️ No reference doc |
| 10 | automation-spotter | 223 | ✅ 4.2KB | 0 | ⚠️ No reference doc |
| 11 | sop-generator | 190 | ✅ 3.3KB | 0 | ⚠️ No reference doc |
| 12 | content-brief | 217 | ✅ 4.3KB | 0 | ⚠️ No reference doc |
| 13 | relationship-health | 206 | ✅ 4.1KB | 0 | ⚠️ No reference doc |
| 14 | capacity-analyzer | 218 | ✅ 4.4KB | 0 | ⚠️ No reference doc |

### Validation Results
- ✅ All 14 skills have valid YAML frontmatter (name + description)
- ✅ All 14 skills have structured Output Format sections
- ✅ All 14 skills have Principles sections
- ✅ All 14 .skill packages created and present in outputs
- ⚠️ 6 skills are missing reference docs (built into SKILL.md directly — functional but less modular)

---

## Coverage Map: What the Pack Covers

### By C

| C | Skills Covering It | Assessment |
|---|---|---|
| **Collaboration** | Collaborator Audit, Relationship Health, Capacity Analyzer, Build vs. Buy vs. Hire | ✅ Strong — audit, monitor, optimize, and decide |
| **Code** | Stack Auditor, Automation Spotter, Build vs. Buy vs. Hire, SOP Generator | ✅ Strong — audit stack, find automation candidates, decide approach, document processes |
| **Content** | Content Audit, Authority Topic Mapper, Content Brief, Content Repurposer | ✅ Strong — audit → strategy → brief → execution → distribution |
| **Capital** | Spend Auditor, Leverage Scorer, Build vs. Buy vs. Hire | 🟡 Moderate — audit spend and evaluate investments, but no revenue pipeline or forecasting skill |

### By Function

| Function | Skills | Assessment |
|---|---|---|
| **Decision-making** | Leverage Scorer, Build vs. Buy vs. Hire | ✅ Complete — covers "should we" and "how should we" |
| **Auditing** | Collaborator Audit, Content Audit, Stack Auditor, Spend Auditor, Relationship Health, Capacity Analyzer | ✅ Strong — every C has at least one audit |
| **Strategy** | Authority Topic Mapper, Crossover Spotter, Automation Spotter | ✅ Good — content strategy, leverage finding, automation identification |
| **Execution** | Content Brief, Content Repurposer, SOP Generator | 🟡 Moderate — strong for content, but no execution skills for Collaboration, Code, or Capital |

### By Workflow Stage

| Stage | Skills | Assessment |
|---|---|---|
| **Assess current state** | All audits (Collaborator, Content, Stack, Spend, Relationship, Capacity) | ✅ Complete |
| **Identify opportunities** | Crossover Spotter, Automation Spotter, Authority Topic Mapper | ✅ Good |
| **Evaluate decisions** | Leverage Scorer, Build vs. Buy vs. Hire | ✅ Complete |
| **Plan execution** | Content Brief, Authority Topic Mapper | 🟡 Content only |
| **Execute** | Content Repurposer, SOP Generator | 🟡 Content-focused |
| **Measure results** | Spend Auditor (partial) | 🔴 Weak — no dedicated results measurement/reporting skill |

---

## Issues Found

### 1. Six Skills Missing Reference Docs
Skills 9-14 have all their logic embedded directly in the SKILL.md. This works but means the SKILL.md files are heavier and less modular. Skills with reference docs can evolve the reference independently of the core instructions.

**Impact:** Low — functional as-is, but less maintainable long-term.
**Fix:** Create reference docs for the six missing skills to match the pattern of skills 1-8.

### 2. No Master Index Document
There's no single document that maps all 14 skills, explains how they chain together, and provides a "start here" guide for someone new to the system.

**Impact:** Medium — someone picking this up for the first time wouldn't know which skill to use when, or how they connect.

### 3. Content Pipeline Is Fully Built; Other C Pipelines Are Not
Content has a complete workflow: Audit → Topic Map → Brief → Create → Repurpose. Collaboration, Code, and Capital have auditing and decision skills but lack equivalent execution workflows.

**Impact:** Medium — the system can diagnose problems in every C but can only execute solutions in Content.

---

## Natural Next Extensions (Ranked by Leverage)

### Tier 1: High Leverage — Fill Critical Gaps

| # | Skill | What It Does | Why It's Next |
|---|---|---|---|
| 15 | **Revenue Pipeline Tracker** | Tracks leads through stages (awareness → prospect → proposal → close → retain), calculates conversion rates, identifies where deals stall | Capital's biggest gap — you said revenue is inconsistent. This gives visibility into WHY and WHERE the pipeline breaks. Pairs with Spend Auditor and Relationship Health. |
| 16 | **Master Index / Skill Router** | A meta-skill that takes any situation description and recommends which skill(s) to run and in what order | Makes the entire 14-skill pack usable without memorizing what each one does. This is the "front door" to the system. |
| 17 | **Quarterly Business Review** | Runs all audits (Collaborator, Content, Stack, Spend, Relationship, Capacity) in a structured sequence and produces a single consolidated report with cross-C insights | Turns 6 individual audits into one operating rhythm. This is what makes the system a SYSTEM instead of a collection of tools. |

### Tier 2: Strong Extensions — Deepen Execution

| # | Skill | What It Does | Why It's Valuable |
|---|---|---|---|
| 18 | **Agent Designer** | Specs out a new AI agent — purpose, skills needed, inputs, outputs, human oversight points, Mode (1/2/3) | The Code execution skill. After Automation Spotter identifies WHAT to automate, this designs HOW the agent should work. Blueprint before build. |
| 19 | **Proposal Generator** | Creates client proposals using templates, case study data, and pricing frameworks | Content × Capital execution. Proposals are both a content asset and a revenue driver. Standardizing them improves close rate and saves time. |
| 20 | **Onboarding Workflow Builder** | Designs end-to-end onboarding flows for any collaborator type (employee, contractor, partner, client) | Collaboration × Content × Code. Directly addresses the "Activate" stage of the Collaboration lifecycle. Combines SOPs, checklists, and automation. |

### Tier 3: Advanced Extensions — Compound the System

| # | Skill | What It Does | Why It Matters |
|---|---|---|---|
| 21 | **ROI Tracker** | Measures the actual return produced by any specific investment (hire, tool, campaign, content piece) over time | Closes the measurement gap. Spend Auditor shows what goes OUT; ROI Tracker measures what comes BACK. Makes the Capital pillar data-driven. |
| 22 | **Meeting Extractor** | Takes meeting notes or transcripts and extracts action items, content opportunities, relationship signals, and decisions | Every meeting produces leverage if you capture it. This turns conversations into tasks (Code), content ideas (Content), relationship actions (Collaboration), and financial decisions (Capital). |
| 23 | **Competitive Monitor** | Tracks competitor content, positioning, and activity to identify gaps and threats | Strengthens the Authority Topic Mapper with real competitive intelligence. Ensures your content strategy accounts for what others are doing. |
| 24 | **Pricing Evaluator** | Assesses whether services and products are priced correctly based on value delivered, market position, and cost to deliver | Capital execution. Many service businesses underprice. This skill provides data-driven pricing recommendations. |

### Tier 4: Ecosystem Extensions — Connect to Real Tools

| # | Skill | What It Does | Why It Matters |
|---|---|---|---|
| 25 | **Notion Sync** | Reads/writes to Notion databases to pull task data, update project status, and push audit results into your PM tool | Makes skills 3-14 operational — instead of producing reports you read, they update the systems your team actually works in. |
| 26 | **Slack Reporter** | Sends skill outputs (audit summaries, opportunity alerts, health checks) as Slack messages on a schedule | Turns passive skills into proactive alerts. The system notifies you instead of waiting to be asked. |
| 27 | **Financial Dashboard Builder** | Creates a live dashboard pulling from your financial data to visualize Capital health metrics | Makes the Spend Auditor and Revenue Pipeline visible without running a manual audit. |

---

## Recommended Build Order

If continuing to build, the highest-leverage sequence is:

1. **Master Index / Skill Router** (#16) — makes everything usable
2. **Revenue Pipeline Tracker** (#15) — fills the biggest Capital gap
3. **Quarterly Business Review** (#17) — turns skills into an operating rhythm
4. **Agent Designer** (#18) — unlocks Code execution
5. **Meeting Extractor** (#22) — captures leverage from every conversation

This sequence prioritizes: usability → revenue visibility → operational cadence → Code execution → information capture.
