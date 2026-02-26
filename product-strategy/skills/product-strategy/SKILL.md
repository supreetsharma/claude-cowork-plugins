---
name: product-strategy
description: >
  This skill should be used when the user asks about "product strategy",
  "market positioning", "go-to-market", "GTM plan", "product-market fit",
  "PMF", "growth strategy", "retention analysis", "pricing strategy",
  "competitive positioning", "market sizing", "TAM SAM SOM", "North Star metric",
  "activation funnel", "customer discovery", or needs guidance on strategic
  product decisions, market entry, or growth modeling.
version: 0.1.0
---

# Product Strategy

Comprehensive product strategy expertise spanning market analysis, positioning, go-to-market planning, product-market fit assessment, and growth modeling.

## When to Use This Skill

Activate when the user needs help with any strategic product decision — from early-stage market validation to scaling an established product. This skill provides frameworks, not opinions. Always ground recommendations in the user's specific context.

## Core Frameworks Overview

### Market Analysis & Positioning

Use positioning frameworks to define how a product wins in its market. Key tools:

- **Category Design** — Define or redefine the market category. Ask: "What category does this product create or dominate?"
- **Positioning Canvas** (April Dunford's methodology) — Competitive alternatives, unique attributes, value, target customers, market category.
- **TAM/SAM/SOM** — Size the opportunity in three concentric rings. Always validate bottom-up, not just top-down.
- **Jobs-to-be-Done** — Frame value around the job the customer hires the product to do.
- **Competitive Moats** — Identify network effects, switching costs, scale economies, brand, or counter-positioning.

For detailed framework walkthroughs, read `references/market-positioning.md`.

### Go-to-Market Strategy

Structure the path from product to paying customers. Key considerations:

- **GTM Motion** — Product-led (PLG), sales-led, community-led, or hybrid. Match to product complexity and ACV.
- **Channel Strategy** — Direct, partner, marketplace, or multi-channel. Evaluate reach vs. control tradeoffs.
- **Pricing Architecture** — Value-based, competitor-anchored, or cost-plus. Structure tiers around willingness-to-pay segments.
- **Launch Planning** — Phased rollout: alpha → beta → limited GA → full launch. Define success criteria for each gate.

For detailed GTM playbooks, read `references/go-to-market.md`.

### Product-Market Fit

Assess whether the product solves a real problem for a viable market. Key signals:

- **Sean Ellis Test** — "How would you feel if you could no longer use this product?" Target ≥40% "very disappointed."
- **Retention Curves** — Do cohorts flatten or decay to zero? Flattening = PMF signal.
- **Organic Growth** — Word-of-mouth, viral coefficient, NPS trends.
- **Engagement Depth** — Core action frequency, DAU/MAU ratio, time-to-value.
- **Pivot vs. Persevere** — Use the Lean Startup framework: validated learning from experiments, not vanity metrics.

For detailed PMF assessment methods, read `references/product-market-fit.md`.

### Growth & Retention

Design systems for sustainable growth. Key frameworks:

- **North Star Metric** — One metric that captures the core value exchange. Must be measurable, actionable, and leading.
- **Growth Model** — Map the full loop: acquisition → activation → engagement → retention → monetization → referral.
- **Activation** — Identify the "aha moment" and reduce time-to-value. Measure activation rate by cohort.
- **Retention Cohorts** — Track by signup week/month. Decompose into: new user, current user, resurrected, and churned.
- **Growth Levers** — Categorize by effort vs. impact. Prioritize high-leverage experiments.

For detailed growth frameworks, read `references/growth-retention.md`.

## Decision Logic

When the user asks a broad strategy question, follow this diagnostic flow:

1. **Stage check** — Is the product pre-launch, early-stage, scaling, or mature? This determines which frameworks apply.
2. **Problem identification** — What's the core strategic question? (Market entry? Differentiation? Growth stall? Pricing?)
3. **Framework selection** — Pick 1-2 frameworks most relevant to the stage and problem. Avoid framework overload.
4. **Context gathering** — Ask for specifics: target customer, current metrics, competitive landscape, constraints.
5. **Structured output** — Deliver analysis in a clear format with explicit assumptions, recommended actions, and what to validate.

## Output Principles

- Lead with the "so what" — state the strategic recommendation upfront, then support it.
- Separate facts from assumptions. Label each clearly.
- Provide specific next steps, not just frameworks.
- Include "what could go wrong" for every recommendation.
- Quantify where possible. Ranges are better than vague qualifiers.
