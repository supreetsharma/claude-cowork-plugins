# Growth & Retention — Reference Guide

## North Star Metric

### Selection Criteria

A good North Star Metric must be:
- **Leading** — Predicts future revenue, not just records past performance
- **Actionable** — Teams can directly influence it through product work
- **Value-reflecting** — Captures the core value exchange between product and customer
- **Measurable** — Can be tracked accurately with current instrumentation
- **Simple** — Understandable by everyone in the company

### North Star by Business Model

| Business Model | Example North Star | Why |
|---------------|-------------------|-----|
| SaaS (B2B) | Weekly active teams using core feature | Reflects multi-user value and stickiness |
| Marketplace | Transactions completed per week | Captures both supply and demand health |
| Consumer subscription | Daily engaged users (with qualifying action) | Measures habit formation |
| E-commerce | Repeat purchase rate within 90 days | Captures retention and satisfaction |
| Developer tools | Weekly API calls by active projects | Reflects integration depth and dependency |
| Content platform | Weekly active creators publishing | Captures supply-side health |

### Input Metrics

Break the North Star into 3-5 input metrics that teams can directly optimize:

Example for "Weekly active teams using core feature":
1. New team signups (acquisition)
2. Teams completing onboarding (activation)
3. Core feature adoption rate (engagement)
4. Week-2 team retention (retention)
5. Seats added per team (expansion)

## Growth Model

### The Growth Loop

Map the full cycle that drives sustainable growth:

```
Acquisition → Activation → Engagement → Retention → Monetization → Referral
     ↑                                                                    |
     └────────────────────────────────────────────────────────────────────┘
```

### Acquisition

Sources to evaluate:
- **Organic search** — SEO, content marketing, programmatic pages
- **Paid acquisition** — SEM, social ads, display, sponsorships
- **Viral/referral** — Invite programs, word-of-mouth, social sharing
- **Partnerships** — Co-marketing, integrations, resellers
- **Community** — Developer relations, forums, events, open source

For each channel, track: volume, CAC, quality (activation rate of acquired users), scalability.

### Activation

The goal: get new users to their "aha moment" as fast as possible.

**Identifying the Aha Moment:**
1. Analyze retained users vs. churned users
2. Find the action that retained users did (and churned users didn't)
3. Validate correlation is causal (run experiments)
4. Optimize onboarding to drive users toward that action

**Reducing Time-to-Value:**
- Remove steps between signup and core action
- Progressive disclosure — don't overwhelm on day one
- Contextual guidance — in-app prompts at decision points
- Templates and presets — reduce blank-canvas paralysis
- Social proof — show what successful users did first

### Engagement

**Core Action Framework:**
- Define 1-3 core actions that represent genuine value delivery
- Track frequency: daily, weekly, monthly depending on product type
- Set engagement thresholds: "An engaged user does X at least Y times per Z period"

**Engagement Loops:**
- **Habit loop** — Trigger → Action → Variable reward → Investment
- **Content loop** — New content → Notification → Visit → Consumption → Content creation
- **Social loop** — Activity → Notification to connections → Visit → Engagement → More activity

### Retention

**Cohort Analysis Method:**

1. Define cohorts (usually by signup week or month)
2. Define retention event (login, core action, transaction)
3. Plot retention rate at each time interval
4. Compare cohorts to detect trends

**Retention by Time Period:**

| Period | Name | Focus |
|--------|------|-------|
| Day 1-7 | New user retention | Onboarding quality |
| Week 2-4 | Short-term retention | Habit formation |
| Month 2-3 | Medium-term retention | Product depth |
| Month 6+ | Long-term retention | Core value and switching costs |

**Churn Diagnostics:**
- When do users churn? (Which day/week is the steepest drop?)
- Who churns? (Segment by source, plan, behavior pattern)
- Why do they churn? (Exit surveys, behavioral analysis, customer interviews)
- What predicts churn? (Build a churn prediction model from behavioral signals)

**Anti-Churn Playbook:**
1. Identify at-risk users using leading indicators (declining usage, support tickets, feature adoption gaps)
2. Trigger interventions: in-app messages, email sequences, CSM outreach
3. Offer value: training, feature discovery, use-case expansion
4. Last resort: discount or plan change (be careful — this trains price sensitivity)

## Growth Experimentation

### ICE Prioritization

Score each growth experiment on three dimensions (1-10):
- **Impact** — How many users does this affect? How much will the metric move?
- **Confidence** — How sure are you this will work? (data, precedent, intuition)
- **Ease** — How fast and cheap is this to implement?

ICE Score = (Impact + Confidence + Ease) / 3

### Experiment Design

For each growth experiment:
1. **Hypothesis** — "If we [change], then [metric] will [improve by X%] because [reason]."
2. **Primary metric** — One metric that determines success
3. **Guardrail metrics** — Metrics that must not degrade (e.g., retention, revenue)
4. **Sample size** — Calculate required sample for statistical significance
5. **Duration** — Minimum 1 full business cycle (usually 1-2 weeks)
6. **Decision criteria** — Pre-commit to what constitutes a win

### Common Growth Levers

**Quick wins (days):**
- Simplify signup flow (remove fields)
- Add social proof to landing page
- Fix broken onboarding steps
- Send better welcome emails

**Medium bets (weeks):**
- Redesign onboarding flow
- Launch referral program
- Add templates or quickstart wizards
- Implement in-app upgrade prompts

**Strategic investments (months):**
- Build viral mechanics into core product
- Create content engine (SEO, blog, community)
- Develop integration ecosystem
- Launch self-serve analytics for users

## Unit Economics

### LTV/CAC Framework

**Customer Lifetime Value (LTV):**
LTV = (ARPU × Gross Margin) / Monthly Churn Rate

**Customer Acquisition Cost (CAC):**
CAC = Total Sales & Marketing Spend / New Customers Acquired

**Healthy Benchmarks:**
- LTV/CAC > 3:1 (good), > 5:1 (excellent, may be under-investing in growth)
- CAC Payback Period < 12 months (good), < 6 months (excellent)
- Gross Margin > 70% for SaaS

### Payback Period Analysis

Payback Period = CAC / (Monthly ARPU × Gross Margin)

Track payback by:
- Acquisition channel (which channels are most efficient?)
- Customer segment (which segments are most valuable?)
- Cohort (is efficiency improving over time?)
