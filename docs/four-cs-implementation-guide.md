# Four C's Implementation Guide

## Two-Track Setup

**Track 1: Claude.ai Project** → For you and your team's daily use
**Track 2: Claude Code** → For you to build agents, automations, and systems

---

## Track 1: Claude.ai Project Setup

### Step 1: Create a Project

Go to claude.ai → Projects → Create new project

**Name:** "Four C's Operating System" (or whatever your team will recognize)

### Step 2: Add Project Knowledge

Upload these files as project knowledge (the files that teach Claude how to think about your business). Upload in this order of priority:

**Must-have (upload these first):**
1. `four-cs-master-document.md` — The complete system in one file. This alone gives Claude the full framework, all 15 skill summaries, the routing logic, and the operating rhythm.

**Add for deeper skill execution (upload if you want Claude to run full skills, not just summaries):**
2. `skill-router/SKILL.md` — Full routing engine with all situation mappings
3. `leverage-scorer/SKILL.md` + `leverage-scorer/references/four-cs-framework.md` — Most frequently used decision skill
4. `crossover-spotter/SKILL.md` + `crossover-spotter/references/crossover-patterns.md` — The "start here when unsure" skill
5. `content-repurposer/SKILL.md` + `content-repurposer/references/repurposing-playbook.md` — Highest-frequency execution skill
6. `content-brief/SKILL.md` — Content execution
7. `sop-generator/SKILL.md` — Process documentation

**Add based on need (upload when running specific audits):**
8. `collaborator-audit/SKILL.md` + reference
9. `content-audit/SKILL.md` + reference
10. `stack-auditor/SKILL.md` + reference
11. `spend-auditor/SKILL.md` + reference
12. `build-buy-hire/SKILL.md` + reference
13. `relationship-health/SKILL.md`
14. `capacity-analyzer/SKILL.md`
15. `automation-spotter/SKILL.md`
16. `authority-topic-mapper/SKILL.md`

**Note on Project Knowledge limits:** Claude.ai Projects have a knowledge capacity. If you hit the limit, the master document alone covers 90% of what you need. Only add individual SKILL.md files when you want Claude to produce the full detailed output format for that specific skill.

### Step 3: Set the Project Custom Instructions

Paste this into the Project's custom instructions field:

```
You are operating within the Four C's Leverage Framework. Every action, investment, and decision should be evaluated by how much leverage it produces across the Four C's: Collaboration (people/AI/partners), Code (systems/automation/agents), Content (created assets), and Capital (money in and out).

When someone asks a question or describes a situation:
1. Identify which C's are involved
2. Route to the appropriate skill(s) using the Skill Router logic
3. Follow the skill's output format exactly
4. Always be opinionated — lead with a recommendation
5. Always suggest how to activate additional C's for more compounding leverage

When in doubt, start with the Crossover Spotter approach: look at what they're already doing and find the leverage they're leaving on the table.

Key skills available: Leverage Scorer (evaluate actions 0-12), Build vs Buy vs Hire (decide approach), Content Repurposer (1→many), Content Brief (plan content), SOP Generator (document processes), Collaborator Audit, Content Audit, Stack Auditor, Spend Auditor, Relationship Health Check, Capacity Analyzer, Authority Topic Mapper, Crossover Spotter, Automation Spotter.

For the Quarterly Business Review, run audits in this order: Spend → Stack → Collaborator → Capacity → Relationship → Content, then find opportunities with Crossover Spotter → Automation Spotter → Authority Topic Mapper, then make decisions with Leverage Scorer → Build vs Buy vs Hire, then plan execution with Content Brief → SOP Generator → Content Repurposer.
```

### Step 4: Invite Your Team

Go to Project settings → Share → Add your team members. Everyone in the project gets the same framework-informed Claude.

### Step 5: Teach the Team How to Use It

Share these starter prompts with your team so they know how to activate the system:

**Daily use prompts:**
- "Score this idea through the Leverage Scorer: [describe idea]"
- "I'm deciding between X and Y — run both through the Leverage Scorer and compare"
- "Should I build, buy, or hire for this: [describe need]"
- "Run the Crossover Spotter on what I'm working on this week: [list activities]"
- "Create a content brief for: [topic]"
- "Repurpose this into social content: [paste blog post or transcript]"
- "Document this process as an SOP: [describe process]"

**Monthly prompts:**
- "Run a Relationship Health Check on these partnerships: [list them]"
- "Analyze our team's capacity: [list people and their tasks]"
- "Run a quick spend audit on these expenses: [list them]"

**Quarterly prompts:**
- "Run the full Quarterly Business Review — start with the Spend Audit"
- "What content should we create this quarter? Run the Authority Topic Mapper"
- "Find all the automation opportunities in our current workflows"

---

## Track 2: Claude Code Setup

### Step 1: Install Skills

In Claude Code, install each `.skill` file. The skills are packaged as zip archives with the `.skill` extension. Install them using Claude Code's skill installation process.

**Core skills to install first:**
```
leverage-scorer.skill
skill-router.skill
crossover-spotter.skill
build-buy-hire.skill
```

**Content pipeline:**
```
content-repurposer.skill
content-brief.skill
authority-topic-mapper.skill
content-audit.skill
```

**Audit and analysis:**
```
collaborator-audit.skill
stack-auditor.skill
spend-auditor.skill
automation-spotter.skill
capacity-analyzer.skill
relationship-health.skill
```

**Process documentation:**
```
sop-generator.skill
```

### Step 2: How Skills Trigger in Claude Code

Once installed, skills trigger automatically based on their descriptions. For example:

- Say "should we do X" → Leverage Scorer activates
- Say "should I build or buy this" → Build vs. Buy vs. Hire activates
- Say "repurpose this blog post" → Content Repurposer activates
- Say "document how we handle onboarding" → SOP Generator activates
- Say "what tools should we cut" → Stack Auditor activates

You don't need to name the skill — Claude Code matches your request to the skill description and loads the right one.

### Step 3: Use Claude Code for Mode 3 (Building)

This is where Claude Code really shines for the framework. Use it to:

**Build agents from skill outputs:**
- Run the Automation Spotter → identify a candidate → use Claude Code to actually BUILD the automation in Zapier/Make or as a custom agent
- Run the SOP Generator → get the documented process → use Claude Code to build an automation that executes the process

**Build from audit findings:**
- Run the Stack Auditor → find integration gaps → use Claude Code to build Zapier/Make workflows that connect the tools
- Run the Content Audit → find repurposing targets → use Claude Code to build a content pipeline

**Build dashboards and trackers:**
- Run the Spend Auditor → take the findings → use Claude Code to build a financial tracking spreadsheet or dashboard
- Run the Capacity Analyzer → take the utilization data → use Claude Code to build a workload tracker

---

## How the Two Tracks Work Together

```
DAILY WORKFLOW:

Team Member (Claude.ai Project)          You (Claude Code)
─────────────────────────────────         ─────────────────────────
"Score this idea"                         "Build an agent that..."
  → Leverage Scorer runs                    → Uses skill outputs as specs
  → Gets recommendation                    → Creates actual automations
                                           
"Create a brief for X topic"              "Automate the onboarding flow"
  → Content Brief generates                 → SOP Generator → Claude Code builds it
  → Team executes the brief                 → Zapier/Make workflow created
                                           
"Repurpose this blog post"                "Build a content pipeline"
  → Content Repurposer runs                 → Repurposer logic → automated workflow
  → Team publishes derivatives              → Agent handles repurposing automatically

QUARTERLY:

All (Claude.ai Project)                   You (Claude Code)
─────────────────────────────────         ─────────────────────────
Full QBR sequence runs                    Take QBR findings and BUILD:
  → 6 audits complete                      → New automations
  → Opportunities identified                → Updated agents
  → Decisions made                          → New skills if needed
  → Execution planned                       → Dashboard updates
```

---

## Getting Started: First 7 Days

### Day 1: Project Setup
- [ ] Create the Claude.ai Project
- [ ] Upload the master document as project knowledge
- [ ] Add the custom instructions
- [ ] Invite team members

### Day 2: First Skill Test
- [ ] Pick a real decision you're facing right now
- [ ] Run it through the Leverage Scorer in the Project
- [ ] Verify the output feels right and useful

### Day 3: Content Pipeline Test
- [ ] Take your most recent piece of long-form content
- [ ] Run it through the Content Repurposer
- [ ] Have the team publish 2-3 of the derivatives

### Day 4: First Audit
- [ ] Run a Crossover Spotter on your current week's activities
- [ ] Identify the #1 immediate win
- [ ] Do it

### Day 5: Claude Code Setup
- [ ] Install the core skills in Claude Code
- [ ] Test the Leverage Scorer triggers automatically
- [ ] Build one small automation from an Automation Spotter finding

### Day 6: Team Training
- [ ] Share the starter prompts with the team
- [ ] Have each team member run one skill in the Project
- [ ] Collect feedback on what was useful vs. confusing

### Day 7: Establish the Rhythm
- [ ] Schedule the monthly cadence (which weeks focus on what)
- [ ] Schedule the first Quarterly Business Review
- [ ] Identify which audit to run first based on your biggest pain point

---

## Ongoing Maintenance

| Cadence | Action |
|---|---|
| **Daily** | Use decision filter (how many C's?) before major actions |
| **Weekly** | Run Content Repurposer on any new content created |
| **Monthly** | Light Spend Auditor + Relationship Health Check on key accounts |
| **Quarterly** | Full QBR sequence (all 14 skills in the 4-phase order) |
| **As needed** | Any skill triggered by a specific situation (use Skill Router) |
| **Semi-annually** | Review the skill pack itself — are skills still accurate? Do new ones need to be built? |
