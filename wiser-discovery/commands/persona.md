---
description: Browse, inspect, or create customer personas
argument-hint: [list | persona name | create]
allowed-tools: Read, Write, Glob
---

Manage the Wiser brand-side customer persona library.

## Subcommands

### `/persona list` (or no arguments)

Display the full persona roster as a compact table:

| # | Name | Role | Company | Wiser Products | Relationship | Attitude |
|---|------|------|---------|----------------|-------------|----------|
| 1 | Sarah Chen | Sr. Category Manager | NourishCo ($500M CPG) | Price Intel | 18-month customer | Pragmatic optimizer |
| 2 | Marcus Williams | eCommerce Director | VitalBrands ($2.3B brand) | Price Intel + MAP | 3-year customer ($180K) | Strategic platform buyer |
| 3 | Priya Patel | Pricing Analyst | UrbanGlow ($120M DTC) | Price Intel + MAP | New (4 months, $45K) | Hands-on power user |
| 4 | James O'Brien | VP Trade Marketing | Heritage Foods ($1.8B CPG) | Price Intel (reluctant) | 8-month customer ($95K) | Change-resistant exec |
| 5 | Anika Morales | Brand Protection Mgr | Luxora Skincare ($350M) | MAP Monitoring | 2-year customer ($72K) | Risk-averse guardian |
| 6 | David Kim | Head of Digital Commerce | PeakForm Athletics ($85M) | Price Intel | Brand new (6 weeks, $28K) | Scrappy builder |

After displaying, suggest: "Use `/persona [name]` to see a full profile, `/discover [name]` to start a session, or `/persona create` to build a custom persona."

### `/persona [name]`

Read the full persona profile from `${CLAUDE_PLUGIN_ROOT}/skills/wiser-personas/references/persona-[matched-name].md` and present it in a readable format. Organize the profile as:

**[Name] — [Title] at [Company]**

Then present these sections:
1. **Company Snapshot** — Industry, revenue, size, tech stack, competitive position
2. **Wiser Relationship** — What they use, how much they pay, how long they've been a customer, satisfaction level
3. **Day-in-the-Life** — What their week looks like, key workflows
4. **Top Pain Points** — Ranked with severity and current workaround for each
5. **Decision-Making** — Budget authority, evaluation style, buying triggers, deal-breakers
6. **Emotional Drivers** — What motivates them, what they fear, what would get them promoted
7. **Interview Tips** — How to get the best conversation: what topics they're passionate about, what to avoid, how to build rapport

### `/persona create`

Guide the user through creating a custom persona. Ask for:

1. **Role & title** — What job does this persona have?
2. **Company archetype** — Size, industry, growth stage, competitive position
3. **Wiser relationship** — Prospect, new customer, existing customer? Which products?
4. **Attitude archetype** — Pick from or blend: Pragmatic Optimizer, Strategic Buyer, Power User, Change-Resistant Exec, Risk-Averse Guardian, Scrappy Builder
5. **Top 3 pain points** — What frustrates them most?
6. **Decision-making style** — Budget authority, evaluation approach, key influencers

Generate a full persona profile following the same structure as the built-in personas. Save it to `${CLAUDE_PLUGIN_ROOT}/skills/wiser-personas/references/persona-[kebab-case-name].md`.

Confirm creation and note that the persona is now available for `/discover` sessions.
