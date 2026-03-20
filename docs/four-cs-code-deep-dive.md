# Code — Deep Dive

## The Leverage Principle

Code is leverage through systems. Anything you build once that runs, scales, or executes without you touching it again. The highest-leverage Code removes a human from a loop permanently. The lowest-leverage Code is something you built that still needs constant babysitting — at that point it's just a different kind of manual work.

---

## The Build vs. Buy vs. Hire Decision

This is the core friction point. Every time you identify a task or workflow, the question is:

| Option | When It's Right | When It's Wrong |
|---|---|---|
| **Build (Code)** | Task is repetitive, pattern-based, and your specific process matters | One-off task, highly creative/judgment-heavy, or you'd spend more building than doing |
| **Buy (Tool/SaaS)** | Someone already solved this well, and their solution fits your workflow | Tool forces you to change your process, or you're paying for 90% of features you don't use |
| **Hire (Collaboration)** | Task requires judgment, relationships, or adaptability that code can't handle yet | Task is purely mechanical, or you're hiring to avoid learning how to automate |

**The hybrid answer:** Many tasks are best solved with Code + Collaboration — an agent does 80% of the work, a human handles the 20% that requires judgment. The skill is knowing where to draw that line for each task.

---

## The Automation Maturity Ladder

Not everything needs to be fully autonomous on day one. Code leverage exists on a spectrum.

| Level | What It Looks Like | Example |
|---|---|---|
| **Level 0 — Manual** | Human does everything, no systems | Writing every email from scratch |
| **Level 1 — Templated** | Human does the work but uses templates/frameworks to speed up | Email templates, SOP checklists, reusable doc structures |
| **Level 2 — Assisted** | AI or tool helps, human reviews and approves | Claude drafts the email, you edit and send |
| **Level 3 — Supervised** | Agent does the work end-to-end, human spot-checks | Agent sends follow-up emails, you review a weekly summary |
| **Level 4 — Autonomous** | System runs without human involvement | Zapier trigger → agent processes → action taken, no human in loop |

**The goal isn't to get everything to Level 4.** The goal is to get every task to the right level — and know which level that is.

---

## Code Sub-Types — Detailed Breakdown

### A. Agents

Autonomous AI workers that handle tasks or workflows end-to-end.

| Agent Category | What It Handles | Maturity Target | Examples |
|---|---|---|---|
| **Task agents** | Single, well-defined jobs | Level 3–4 | Draft social posts, summarize meetings, format reports |
| **Workflow agents** | Multi-step processes with decisions | Level 2–3 | Client onboarding flow, content pipeline, lead qualification |
| **Research agents** | Information gathering and synthesis | Level 2–3 | Competitive analysis, market research, opportunity scanning |
| **Communication agents** | Drafting and managing messages | Level 2–3 | Email follow-ups, Slack updates, client check-ins |
| **Monitoring agents** | Watching for signals and alerting | Level 3–4 | Track partner activity, flag overdue tasks, surface opportunities |

**Opportunity signals an agent could detect:**
- A human is doing the same type of task more than X times per week (candidate for a task agent)
- A workflow has more than Y manual handoff points (candidate for a workflow agent)
- Information is being gathered manually on a recurring schedule (candidate for a research agent)
- Responses follow a predictable pattern with minor variations (candidate for a communication agent)

---

### B. Automations

If/then logic that connects tools and triggers actions — the plumbing between systems.

| Automation Type | What It Does | Tools | Examples |
|---|---|---|---|
| **Trigger-based** | When X happens, do Y | Zapier, Make, n8n | New form submission → create task in Notion → send Slack alert |
| **Scheduled** | Run at a set time/interval | Cron, Make, Zapier | Weekly report generation, daily data sync, monthly invoice reminders |
| **Conditional routing** | Different actions based on criteria | Make, n8n, custom logic | Lead score > 50 → route to sales, < 50 → nurture sequence |
| **Data sync** | Keep systems in sync | Zapier, custom APIs | CRM update → update project management → update billing |

**Opportunity signals an agent could detect:**
- Someone manually copies data between two tools on a regular basis
- A process has a "waiting on" step that's just someone remembering to check something
- The same notification or update is being sent to multiple places manually
- A decision point in a workflow follows a clear rule that could be codified

---

### C. Skills (Claude Code Specific)

Packaged capabilities that an agent can call on — the building blocks of what your agents can actually do.

| Skill Category | Purpose | Examples |
|---|---|---|
| **Creation skills** | Produce an output | Generate a proposal, draft a social post, create an SOP |
| **Analysis skills** | Evaluate and assess | Audit a collaborator, score a lead, analyze content performance |
| **Transformation skills** | Convert one thing into another | Repurpose a blog post into social threads, turn meeting notes into action items |
| **Integration skills** | Connect to external tools/data | Pull from CRM, write to Notion, send via Slack |
| **Decision skills** | Apply a framework to make or recommend a choice | Build vs. buy evaluation, collaborator keep/exit, content channel selection |

**Opportunity signals an agent could detect:**
- An agent repeatedly hits a wall because it lacks a specific capability (new skill needed)
- A skill exists but its output quality has degraded (skill needs updating)
- Multiple agents need the same capability that doesn't exist yet (high-leverage skill to build)
- A new API or tool becomes available that enables a skill that wasn't possible before

---

### D. Systems / Infrastructure

The tech stack, integrations, and architecture that connect everything together.

| System Layer | What It Covers | Examples |
|---|---|---|
| **Communication layer** | How people and agents talk to each other | Slack, email, meeting tools, notification routing |
| **Project management layer** | How work gets tracked and assigned | Notion, Asana, Trello — task boards, pipelines, dashboards |
| **Data layer** | Where information lives and how it flows | CRM, databases, spreadsheets, file storage |
| **AI layer** | Where agents live and how they're orchestrated | Claude Code, custom agents, MCP servers, API connections |
| **Automation layer** | How triggers and workflows connect the above layers | Zapier, Make, n8n, cron jobs, webhooks |

**Opportunity signals an agent could detect:**
- Data lives in one system but is needed in another with no connection (integration gap)
- Team uses workarounds to get around tool limitations (system isn't serving the process)
- Multiple tools serve the same function with no clear primary (consolidation opportunity)
- A process requires logging into 3+ tools to complete (orchestration opportunity)

---

### E. Templates / Frameworks

Reusable structures that standardize how work gets done — the lowest-effort, highest-consistency form of Code.

| Template Type | What It Standardizes | Examples |
|---|---|---|
| **Process templates** | How a workflow is executed step-by-step | Client onboarding checklist, content publishing process |
| **Output templates** | What a deliverable looks like | Proposal format, report structure, email sequences |
| **Decision templates** | How a choice gets made | Build vs. buy matrix, hiring scorecard, partner evaluation criteria |
| **Communication templates** | How recurring messages are structured | Follow-up emails, status updates, meeting agendas |

**Opportunity signals an agent could detect:**
- Same type of deliverable is created differently each time (output template needed)
- A decision gets made repeatedly but without consistent criteria (decision template needed)
- New team members or collaborators ask "how do we do X?" and the answer isn't documented (process template needed)
- An existing template hasn't been updated in X months despite process changes (refresh needed)

---

## Code Skill Definitions (For Claude Code)

| Skill Name | What It Does | Inputs | Outputs |
|---|---|---|---|
| **Automation Candidate Spotter** | Identifies tasks and workflows that should move up the maturity ladder | Task logs, time tracking, workflow descriptions | Ranked list of automation candidates with recommended level |
| **Build vs. Buy vs. Hire Evaluator** | Applies decision framework to a specific task or need | Task description, frequency, complexity, budget context | Recommendation (build/buy/hire) with reasoning and cost estimate |
| **Agent Designer** | Specs out a new agent — what it does, what skills it needs, what level of autonomy | Workflow description, current friction points | Agent blueprint: purpose, skills, inputs, outputs, human oversight points |
| **Skill Gap Analyzer** | Identifies capabilities that agents need but don't have | Current skill inventory, failed task logs, manual override frequency | Missing skills list ranked by impact |
| **Stack Auditor** | Reviews current tool/system stack for redundancy, gaps, and integration opportunities | Tool list, usage data, cost data | Optimization report: keep, consolidate, replace, integrate |
| **Maturity Assessor** | Maps every recurring task to its current automation level and recommends target level | Task inventory with frequency and complexity | Maturity ladder map with upgrade recommendations |
| **Template Generator** | Creates reusable templates for processes, outputs, decisions, or communications | Process description, examples of past outputs | Ready-to-use template with instructions |

---

## Compounding Plays — Where Code Meets the Other C's

| Play | C's Involved | How It Works |
|---|---|---|
| Agent replaces a manual collaborator task | Code → Collaboration | Free up a human by automating what they were doing manually |
| Build a skill that produces content at scale | Code → Content | One skill generates social posts, proposals, or SOPs on demand |
| Automation reduces tool spend by consolidating stack | Code → Capital | Fewer tools, less cost, same or better output |
| Agent monitors partner relationships and flags action items | Code → Collaboration | System watches for dormant or high-potential partnerships |
| Template standardizes client deliverables, reducing revision cycles | Code → Content → Capital | Faster output, fewer revisions, more profitable projects |
| Automation routes qualified leads to the right collaborator | Code → Collaboration → Capital | System handles the handoff, human closes the deal |
| Agent evaluates which tasks should be built, bought, or hired | Code → Code (meta) → Capital + Collaboration | The system itself helps you decide where to invest |

---

## What's Next

Pick a sub-section to go deeper on, or move to the next C.

- **Go deeper on a Code Sub-Type** — flesh out the full detail for any of A through E
- **Go deeper on a Skill** — define inputs, logic, and outputs in buildable detail
- **Move to Content**
- **Move to Capital**
