# Four C's Leverage Framework — Claude Code Instructions

## What This Is

This repo contains the Four C's Leverage Framework — an operating system for evaluating every action, investment, and decision by how much leverage it produces across four dimensions: Collaboration (people/AI/partners), Code (systems/automation/agents), Content (created assets), and Capital (money in and out).

## How to Use

This repo contains 15 skills in the `skills/` directory. Each skill has a `SKILL.md` with full instructions and a `references/` folder with supporting docs. When a user asks a question, identify the right skill(s) and follow the instructions in that skill's `SKILL.md`.

### Skill Routing — Which Skill to Use

**Decision Skills:**
- "Should we do X?" → `skills/leverage-scorer/SKILL.md`
- "Should I build, buy, or hire for this?" → `skills/build-buy-hire/SKILL.md`

**Audit Skills:**
- "Review our team/partners" → `skills/collaborator-audit/SKILL.md`
- "Review our content" → `skills/content-audit/SKILL.md`
- "Review our tools/stack" → `skills/stack-auditor/SKILL.md`
- "Review our spending" → `skills/spend-auditor/SKILL.md`
- "Review our relationships" → `skills/relationship-health/SKILL.md`
- "Review our workload" → `skills/capacity-analyzer/SKILL.md`

**Strategy Skills:**
- "What content should we create?" → `skills/authority-topic-mapper/SKILL.md`
- "Where's the hidden leverage?" → `skills/crossover-spotter/SKILL.md`
- "What should we automate?" → `skills/automation-spotter/SKILL.md`

**Execution Skills:**
- "Plan this content piece" → `skills/content-brief/SKILL.md`
- "Repurpose this content" → `skills/content-repurposer/SKILL.md`
- "Document this process" → `skills/sop-generator/SKILL.md`

**When in doubt:** Read `skills/skill-router/SKILL.md` for full routing logic, or start with `skills/crossover-spotter/SKILL.md`.

### Before Running Any Skill

1. Read the skill's `SKILL.md` file
2. Read any files in the skill's `references/` directory
3. Follow the output format specified in the skill exactly
4. Be opinionated — lead with recommendations, not caveats

### Core Principles

- Every action should be evaluated by how many C's it activates (more = more leverage)
- Single-C actions are linear; multi-C actions compound
- The Three Modes of Code: Mode 1 (runs alone), Mode 2 (assists human), Mode 3 (human uses code to build more code)
- Content should never be created once and used once — minimum 3 derivatives
- Capital is the scoreboard for the other three C's
- When suggesting improvements, always check if an additional C could be activated with minimal effort

## Repo Structure

```
four-cs-framework/
├── CLAUDE.md                              ← You are here
├── docs/
│   ├── four-cs-master-document.md         ← Complete system reference
│   ├── four-cs-implementation-guide.md    ← Setup guide
│   ├── four-cs-leverage-framework.md      ← Framework overview
│   ├── four-cs-collaboration-deep-dive.md
│   ├── four-cs-code-deep-dive.md
│   ├── four-cs-content-deep-dive.md
│   ├── four-cs-capital-deep-dive.md
│   ├── four-cs-crossover-map.md
│   └── four-cs-skills-audit.md
└── skills/
    ├── leverage-scorer/
    │   ├── SKILL.md
    │   └── references/
    ├── build-buy-hire/
    │   ├── SKILL.md
    │   └── references/
    ├── collaborator-audit/
    │   ├── SKILL.md
    │   └── references/
    ├── content-audit/
    │   ├── SKILL.md
    │   └── references/
    ├── stack-auditor/
    │   ├── SKILL.md
    │   └── references/
    ├── spend-auditor/
    │   ├── SKILL.md
    │   └── references/
    ├── relationship-health/
    │   ├── SKILL.md
    │   └── references/
    ├── capacity-analyzer/
    │   ├── SKILL.md
    │   └── references/
    ├── authority-topic-mapper/
    │   ├── SKILL.md
    │   └── references/
    ├── crossover-spotter/
    │   ├── SKILL.md
    │   └── references/
    ├── automation-spotter/
    │   ├── SKILL.md
    │   └── references/
    ├── content-brief/
    │   ├── SKILL.md
    │   └── references/
    ├── content-repurposer/
    │   ├── SKILL.md
    │   └── references/
    ├── sop-generator/
    │   ├── SKILL.md
    │   └── references/
    └── skill-router/
        ├── SKILL.md
        └── references/
```
