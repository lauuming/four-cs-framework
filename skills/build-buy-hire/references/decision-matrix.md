# Build vs. Buy vs. Hire — Decision Matrix Reference

## Quick Decision Tree

Use this to get a fast initial read before doing the full evaluation:

```
Is this task happening more than 3x per week?
├── YES → Is it pattern-based (same steps each time)?
│   ├── YES → Does your specific process matter, or would a standard approach work?
│   │   ├── SPECIFIC PROCESS → BUILD (agent or automation)
│   │   └── STANDARD IS FINE → BUY (find a tool that does this)
│   └── NO (requires judgment each time) → HIRE, with BUILD assist (Mode 2)
└── NO → Is it high-value when it happens?
    ├── YES → Does it require relationship sensitivity or creativity?
    │   ├── YES → HIRE (human judgment needed)
    │   └── NO → BUY or BUILD template (Level 1-2 automation)
    └── NO → TEMPLATE it and do it manually (don't over-invest)
```

## Build — When Code Is the Answer

**Strong signals for Build:**
- Task happens frequently (daily or weekly)
- Steps are predictable and pattern-based
- Your process is specific to your business and off-the-shelf tools don't match
- Volume is growing and will continue to grow
- The task is currently a bottleneck because a human is in the loop unnecessarily
- You already have the infrastructure to build (Claude Code, Zapier/Make)

**Weak signals for Build (consider alternatives):**
- Task happens rarely (monthly or less)
- High judgment or creativity required
- You need it working immediately (building takes time)
- Requirements are unclear or changing rapidly
- The task is a one-time or short-term need

**Build options by complexity:**
| Complexity | Approach | Tools | Example |
|---|---|---|---|
| Simple | Template or checklist | Notion, Google Docs | Standardized client onboarding checklist |
| Medium | Automation workflow | Zapier, Make, n8n | Form submission → task creation → notification |
| High | Agent + skill | Claude Code, custom agents | Content repurposing agent that takes a blog post and produces social posts |
| Very High | Full system | Claude Code + APIs + integrations | End-to-end lead qualification pipeline with scoring, routing, and follow-up |

## Buy — When a Tool Is the Answer

**Strong signals for Buy:**
- Someone has already solved this problem well
- A standard approach is fine (you don't need heavy customization)
- You need it working quickly (days, not weeks)
- The tool integrates with your existing stack
- The ongoing cost is justified by the time saved
- Maintenance and updates are handled by the vendor

**Weak signals for Buy (consider alternatives):**
- You'd only use 10% of the tool's features
- The tool forces you to change your process significantly
- Vendor lock-in is high and switching costs are steep
- The tool doesn't integrate with your stack without significant custom work
- Multiple tools do overlapping things (consolidation is needed, not another subscription)

**Evaluation criteria for tools:**
| Criteria | Question |
|---|---|
| Fit | Does it solve the actual problem without forcing process changes? |
| Integration | Does it connect to your existing stack (Notion, Slack, Zapier/Make)? |
| Cost | Is the ongoing cost justified by time/output saved? |
| Adoption | Will the team actually use it, or will it become shelfware? |
| Lock-in | How hard is it to leave if it doesn't work out? |
| Scalability | Does pricing scale reasonably as usage grows? |

## Hire — When a Person Is the Answer

**Strong signals for Hire:**
- Task requires human judgment, creativity, or relationship sensitivity
- The task changes significantly each time it's done
- Emotional intelligence or persuasion is involved
- The task requires real-time adaptation to unpredictable inputs
- A human relationship IS the product (client management, sales, partnerships)
- The task requires expertise you don't have and can't quickly build

**Weak signals for Hire (consider alternatives):**
- The task is mostly repetitive with minor variations
- A human is doing work that follows a clear pattern
- The role exists mainly because "we've always had someone do this"
- The person spends most of their time on tasks that could be automated
- You're hiring to avoid learning how to automate

**Hire options by commitment level:**
| Level | Type | Best For | Cost Profile |
|---|---|---|---|
| Lowest | AI agent (Mode 1) | Pattern-based tasks | API costs only |
| Low | AI-assisted human (Mode 2) | Tasks needing judgment + speed | Reduced human hours |
| Medium | Part-time contractor | Specific skills, variable workload | Hourly/project-based |
| Higher | Fractional expert | Strategic input, part-time leadership | Monthly retainer |
| Highest | Full-time employee | Core function, ongoing commitment | Salary + benefits |

## Hybrid Patterns

Most real solutions combine approaches:

| Hybrid | How It Works | Example |
|---|---|---|
| **Build + Hire** | Agent handles volume, human handles exceptions | AI drafts all follow-up emails (Build), human personalizes the top 20% (Hire) |
| **Build + Buy** | Custom automation wraps around an existing tool | Zapier automation (Build) pushes data into HubSpot (Buy) with custom logic |
| **Buy + Hire** | Tool does heavy lifting, human manages and optimizes | Analytics tool (Buy) generates reports, analyst (Hire) interprets and recommends |
| **Build + Buy + Hire** | Full stack solution | Claude agent (Build) generates content briefs, Canva (Buy) templates the design, designer (Hire) does final polish |

## Phase-Based Approach

Not everything needs to be solved permanently on day one. Consider:

| Phase | Approach | Purpose |
|---|---|---|
| **Phase 1: Validate** | Template + manual | Confirm the process works before investing |
| **Phase 2: Assist** | Buy a tool or build Mode 2 | Speed up the human, prove volume justifies investment |
| **Phase 3: Automate** | Build Mode 1 or Mode 3 | Remove the human from the loop where proven safe |
| **Phase 4: Optimize** | Refine, monitor, expand | Improve quality, handle edge cases, scale |

This phased approach reduces risk: you don't build an expensive system for a process that might change, and you don't hire for a role that might be automatable.
