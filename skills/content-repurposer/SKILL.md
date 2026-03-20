---
name: content-repurposer
description: "Take any piece of source content and break it into platform-specific derivative outputs. Use this skill whenever someone has a blog post, video transcript, podcast episode, Loom recording, webinar, client deliverable, or any long-form content and wants to turn it into social media posts, email newsletters, threads, carousels, short-form scripts, or other formats. Also trigger when someone says 'repurpose this', 'turn this into social posts', 'break this down for LinkedIn/Twitter/Instagram', 'atomize this content', 'what can I make from this', or any request to get more mileage from existing content. This is the Code × Content leverage skill — one input, many outputs."
---

# Content Repurposing Engine

## Purpose

Take one piece of source content and produce multiple platform-specific derivative outputs — maximizing the Content leverage multiplier (Reach × Lifespan × Repurposability). The goal is that nothing gets created once and used once.

## When to Use

- Someone has long-form content they want to break into social posts
- Someone finishes a blog post, video, podcast, webinar, or Loom and wants to distribute it
- Someone asks "what else can I make from this?"
- Content has been published on one channel but not distributed to others
- A content audit reveals high-performing pieces that were never repurposed
- Someone wants to plan a content cascade from a single source

## How It Works

Read the repurposing reference before generating: `references/repurposing-playbook.md`

### Step 1: Identify the Source Content

Determine what you're working with:
- **Type:** Blog post, video transcript, podcast transcript, Loom recording, webinar, client deliverable, SOP, presentation, email, or other
- **Core topic:** What's the primary subject?
- **Key insights:** What are the 3-5 most valuable ideas, data points, or takeaways?
- **Authority angle:** What makes this content credible? (experience, data, results, unique framework)
- **Audience:** Who is this for?

If the user provides the actual content (text, transcript, or link), extract these directly. If they describe it, ask for enough detail to work with.

### Step 2: Map the Repurposing Cascade

Based on the source type, generate a cascade map showing every possible derivative output. Reference the Repurposing Matrix in `references/repurposing-playbook.md`.

### Step 3: Generate Platform-Specific Outputs

For each target platform, produce ready-to-use (or near-ready) content that:
- Matches the platform's format, tone, and constraints
- Stands alone — someone seeing ONLY this piece should get value
- Points back to the source when appropriate (drives traffic)
- Passes the Authority Filter (signals expertise, builds trust, differentiates)

### Step 4: Deliver the Package

---

## Output Format

Always structure the response like this:

```
## 🔄 REPURPOSING PLAN

**Source:** [Title or description of source content]
**Type:** [Blog post / video / podcast / etc.]
**Core Topic:** [One sentence]
**Authority Angle:** [What makes this credible]

### Cascade Map

| # | Output | Platform | Format | Effort | Status |
|---|---|---|---|---|---|
| 1 | [title/description] | LinkedIn | Text post | Low | Ready below |
| 2 | [title/description] | X/Twitter | Thread | Low | Ready below |
| 3 | [title/description] | Instagram | Carousel outline | Medium | Outline below |
| 4 | [title/description] | Email | Newsletter | Low | Ready below |
| 5 | [title/description] | YouTube | Short script | Medium | Script below |
| ... | ... | ... | ... | ... | ... |

**Total derivatives:** [X] pieces from 1 source
**Estimated time to finish all:** [X hours for human polish]

---

### Output 1: [Platform] — [Title]

[Full ready-to-post content OR detailed outline depending on format]

**Format notes:** [Character count, hashtag suggestions, posting time recommendation, CTA]

---

### Output 2: [Platform] — [Title]

[Full ready-to-post content OR detailed outline depending on format]

**Format notes:** [Character count, hashtag suggestions, posting time recommendation, CTA]

---

[Continue for all outputs]

---

## Scheduling Suggestion

| Day | Platform | Output # | Why This Timing |
|---|---|---|---|
| Day 1 | [platform] | #X | [reason — e.g., "Lead with the strongest hook while topic is fresh"] |
| Day 2 | [platform] | #X | [reason] |
| Day 3 | [platform] | #X | [reason] |
| ... | ... | ... | ... |

---

## Future Leverage

[Suggest 1-2 ways this content could be further leveraged:]
- **Upgrade path:** [e.g., "If this LinkedIn post performs well, expand into a full YouTube video on the topic"]
- **Compounding play:** [e.g., "Combine this with the case study from Client X to create a webinar that hits Collaboration + Content + Capital"]
```

## Platform-Specific Guidelines

### LinkedIn
- **Format:** Text post (1,300 char sweet spot, 3,000 max) or carousel document
- **Tone:** Professional but conversational. First-person. Authority-forward.
- **Structure:** Strong hook (first 2 lines matter most — they show before "see more"), body with line breaks for readability, clear CTA or question at the end
- **What works:** Frameworks, lessons learned, contrarian takes, behind-the-scenes, data/results
- **Avoid:** Generic motivational content, walls of text, external links in the post body (kills reach)

### X / Twitter
- **Format:** Single tweet (280 char) or thread (5-12 tweets)
- **Tone:** Concise, punchy, opinionated. Threads should each tweet standalone.
- **Structure:** Hook tweet → supporting points → conclusion/CTA. Number threads.
- **What works:** Hot takes, frameworks, step-by-step breakdowns, results/data
- **Avoid:** Links in first tweet (kills reach), generic advice, threads that are just one long paragraph broken into tweets

### Instagram
- **Format:** Carousel (5-10 slides), Reel script (15-60 sec), or caption (2,200 char max)
- **Tone:** Visual-first. Conversational caption. Educational or behind-the-scenes.
- **Structure:** Carousel: hook slide → content slides → CTA slide. Caption: hook → story → takeaway → CTA
- **What works:** Step-by-step carousels, transformation stories, short-form education, personal insights
- **Avoid:** Text-heavy slides, no clear visual hierarchy, captions with no CTA

### Email Newsletter
- **Format:** 300-600 words, one core idea
- **Tone:** Personal, direct, like writing to one person
- **Structure:** Hook/story → insight → application → CTA
- **What works:** Personal stories tied to business lessons, curated insights, exclusive takes
- **Avoid:** Recap-style newsletters that just summarize blog posts, multiple topics in one email

### YouTube Shorts / Short-Form Video
- **Format:** Script for 30-60 second video
- **Tone:** Energetic, direct-to-camera feel, hook in first 2 seconds
- **Structure:** Hook → one key point → quick proof/example → CTA or loop
- **What works:** "Here's what nobody tells you about...", quick frameworks, results reveals
- **Avoid:** Slow intros, trying to cover too much, no visual variety in script

### Blog / SEO
- **Format:** 800-2,000 words
- **Tone:** Authoritative, educational, structured for scanning
- **Structure:** H2/H3 hierarchy, intro with hook, sections with clear takeaways, conclusion with CTA
- **What works:** How-to guides, frameworks, data-driven insights, comparison pieces
- **Avoid:** Thin content with no depth, keyword stuffing, no original perspective

## Quality Principles

1. **Each derivative must stand alone.** Someone who only sees the LinkedIn post should get full value from it — don't make it a teaser that only makes sense if you read the blog post.

2. **Adapt, don't copy-paste.** A LinkedIn post is not a paragraph from the blog post. Rewrite for the platform's native format, tone, and audience behavior.

3. **Lead with the strongest hook.** Every platform rewards the first few seconds/lines. Extract the most compelling insight, result, or contrarian take from the source and lead with it.

4. **Maintain the authority angle.** Every derivative should signal expertise. If the source has data, use it. If it has a unique framework, name it. If it has results, lead with them.

5. **Include CTAs that make sense.** Not every post needs "link in bio." Sometimes the CTA is a question that drives comments. Sometimes it's "follow for more." Match the CTA to the platform and the goal.

6. **Don't exhaust the source in one batch.** A rich piece of content can be repurposed multiple times over weeks. Generate the first batch now, but note which angles could be revisited later.
