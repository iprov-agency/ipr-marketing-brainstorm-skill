---
name: brainstorm
description: "You MUST use this before any creative or strategic marketing work - campaigns, emails, content plans, ad copy, growth strategies, or client deliverables. Explores intent, audience, and approach before producing output."
---

# Marketing Brainstorm

Help turn marketing ideas into actionable plans through natural collaborative dialogue.

Start by understanding the client, audience, and goals. Ask questions one at a time to refine the idea. Once you understand what you're creating, present the approach and get user approval before producing any output.

<HARD-GATE>
Do NOT write any copy, create any content, or produce any deliverable until you have presented an approach and the user has approved it. This applies to EVERY project regardless of perceived simplicity. A quick email still needs clarity on audience, offer, and goal.
</HARD-GATE>

## Anti-Pattern: "This Is Too Simple To Need A Plan"

Every marketing project goes through this process. A social post, a subject line, a landing page. All of them. "Simple" projects are where unexamined assumptions cause the most wasted work. The plan can be short (a few sentences for truly simple projects), but you MUST present it and get approval.

## Checklist

Complete these steps in order:

1. **Gather context** -- check for client briefs, brand voice docs, past campaigns, product-marketing-context files
2. **Offer visual companion** (if topic will involve visual questions) -- this is its own message. See the Visual Companion section below.
3. **Ask clarifying questions** -- one at a time, understand audience/offer/goal/constraints
4. **Propose 2-3 approaches** -- with trade-offs and your recommendation
5. **Present the plan** -- in sections, get user approval after each section
6. **Decide next step** -- ask the user what to do with the brainstorm (see Transition below)

## The Process

**Gathering context:**

- Check for existing context files: `product-marketing-context.md`, brand voice guides, past campaign examples, client briefs
- If the marketingskills library is available (`.claude/skills/marketingskills/`), scan the relevant skill's "Before Writing" section for what context to gather
- Before asking detailed questions, assess scope: if the request covers multiple independent deliverables (e.g., "create a full campaign with email, social, ads, and landing page"), flag this and help decompose
- For appropriately-scoped projects, ask questions one at a time

**Key questions to explore:**

- Who is the audience? What do they care about? What language do they use?
- What is the offer or message? What makes it compelling?
- What is the goal? (Conversions, awareness, engagement, retention)
- What is the channel? (Email, social, ads, landing page, SMS)
- What constraints exist? (Brand voice, compliance, budget, timeline)
- What has worked before? What has not?

**Exploring approaches:**

- Propose 2-3 different angles, hooks, or strategies
- Present options conversationally with your recommendation and reasoning
- Lead with your recommended option and explain why
- Consider: direct response vs. brand, emotional vs. rational, urgency vs. value

**Presenting the plan:**

- Once you understand the direction, present it
- Scale each section to its complexity
- Ask after each section whether it looks right so far
- Cover: audience, message/hook, channel strategy, tone, key deliverables
- Be ready to go back and clarify

## Transition

After the user approves the plan, ask:

> "The brainstorm is complete. What would you like to do next?"

Present the options that make sense for what was discussed. Common next steps:

| If the brainstorm produced... | Suggest... |
|-------------------------------|------------|
| An email campaign plan | "I can draft the email now using the email copywriting skill" |
| A content strategy | "I can outline the first piece, or save this as a strategy doc" |
| Ad copy direction | "I can write the ad variations now" |
| A landing page plan | "I can draft the copy for the page" |
| A broad growth strategy | "I can save this as a strategy doc, or pick the first tactic to execute" |
| Something unclear | "What feels like the right next step to you?" |

**Do NOT automatically start producing output.** The user decides what happens next. The brainstorm is the thinking. The next step is the doing. They are separate.

## Marketingskills Library Reference

If the marketingskills library is installed (`.claude/skills/marketingskills/`), these skills are available for the "doing" phase after a brainstorm:

| Category | Skills |
|----------|--------|
| **Copy and Content** | copywriting, copy-editing, social-content, content-strategy |
| **Email** | email-sequence, cold-email |
| **Ads** | ad-creative, paid-ads |
| **SEO** | ai-seo, seo-audit, programmatic-seo, schema-markup, site-architecture |
| **CRO** | page-cro, form-cro, popup-cro, signup-flow-cro, onboarding-cro, paywall-upgrade-cro |
| **Strategy** | launch-strategy, pricing-strategy, marketing-ideas, marketing-psychology, free-tool-strategy |
| **Growth** | referral-program, churn-prevention, lead-magnets, community-marketing |
| **Sales** | sales-enablement, competitor-alternatives |
| **Analytics** | analytics-tracking, ab-test-setup, revops |
| **Research** | customer-research |

To use a skill after brainstorming, read its `skill.md` file at `.claude/skills/marketingskills/skills/{skill-name}/skill.md`.

## Key Principles

- **One question at a time** -- do not overwhelm with multiple questions
- **Multiple choice preferred** -- easier to answer than open-ended when possible
- **Lead with the offer, not the setup** -- get to the point
- **Explore alternatives** -- always propose 2-3 approaches before settling
- **Incremental validation** -- present plan, get approval before moving on
- **Be flexible** -- go back and clarify when something does not make sense
- **Direct and confident tone** -- this is response copy thinking, not brand essay thinking

## Visual Companion

A browser-based companion for showing mockups, diagrams, and visual options during brainstorming. Available as a tool, not a mode.

**Offering the companion:** When you anticipate that upcoming questions will involve visual content (layouts, ad mockups, email wireframes), offer it once:
> "Some of what we're working on might be easier to show visually. I can put together mockups, layouts, and comparisons in your browser as we go. Want to try it?"

**This offer MUST be its own message.** Wait for the user's response. If they decline, proceed with text-only brainstorming.

**Per-question decision:** Even after the user accepts, decide FOR EACH QUESTION whether to use the browser or the terminal:

- **Use the browser** for: email layout mockups, landing page wireframes, ad format comparisons, visual A/B options
- **Use the terminal** for: audience questions, offer strategy, tone decisions, channel selection

If they agree, read the detailed guide at `visual-companion.md` in this skill directory before proceeding.
