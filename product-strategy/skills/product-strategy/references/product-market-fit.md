# Product-Market Fit — Reference Guide

## PMF Assessment Framework

### Qualitative Signals

#### Sean Ellis Test (Survey-Based)

Ask existing users: "How would you feel if you could no longer use [product]?"

- **Very disappointed** — Target ≥40% for PMF
- **Somewhat disappointed** — Indicates value but not must-have
- **Not disappointed** — Product is nice-to-have at best

Follow-up questions:
- "What type of person would benefit most from [product]?"
- "What is the main benefit you receive?"
- "How can we improve [product] for you?"

#### Customer Interview Signals

Strong PMF signals:
- Customers describe the product in their own words (not your marketing copy)
- Customers proactively recommend to peers without prompting
- Customers express anxiety about losing access
- Customers have built workflows around the product
- Customers pull you into new use cases you didn't anticipate

Weak PMF signals:
- Customers use polite but vague praise ("it's nice")
- Usage is driven by a single champion; others are indifferent
- Customers compare you favorably but haven't switched
- Feature requests dominate over praise for existing functionality

### Quantitative Signals

#### Retention Curves

Plot cohort retention over time (weekly for consumer, monthly for B2B):

- **Flattening curve** — PMF signal. Some users find lasting value.
- **Decaying to zero** — No PMF. Every user eventually leaves.
- **Smile curve** — Strong PMF. Users leave briefly but come back.

Benchmarks by category:
- Consumer social: 25%+ D30 retention
- Consumer SaaS: 40%+ M3 retention
- B2B SaaS: 85%+ annual logo retention
- Enterprise SaaS: 90%+ annual logo retention

#### Engagement Metrics

| Metric | What It Measures | PMF Threshold |
|--------|-----------------|---------------|
| DAU/MAU | Frequency of use | >20% consumer, >40% B2B |
| Core action frequency | Depth of engagement | ≥3x/week for core action |
| Time-to-value | Speed of first value | <5 min for PLG, <1 day for SLG |
| NPS | Willingness to recommend | >50 is excellent, >30 is good |
| Organic traffic % | Word-of-mouth strength | >30% of signups from organic/referral |

#### Revenue Signals

- Net Revenue Retention (NRR) >100% — Customers spending more over time
- Quick Ratio >4 — New + expansion revenue far outpaces churn
- Negative churn — Expansion from existing customers exceeds lost revenue
- Shortening sales cycles — Buyers are finding you, not the other way around

## Pivot vs. Persevere Framework

### When to Persevere

- Retention curves are flattening, even if growth is slow
- A specific segment shows strong signals (even if overall numbers are weak)
- Customer interviews reveal consistent, passionate use cases
- The problem is validated, but the solution needs iteration

### When to Pivot

- Retention curves decay to zero across all cohorts
- Sean Ellis test consistently under 20% "very disappointed"
- Users churn after initial trial, regardless of onboarding improvements
- You're solving a problem customers acknowledge but won't pay for
- Market timing is off (too early or too late)

### Pivot Types

| Pivot Type | Description | Example |
|-----------|-------------|---------|
| Customer segment | Same product, different customer | Slack: gaming → enterprise |
| Problem | Same customer, different problem | Instagram: check-ins → photos |
| Solution | Same problem, different approach | YouTube: dating site → video sharing |
| Channel | Same product, different distribution | Enterprise → PLG |
| Revenue model | Same product, different monetization | Ads → subscription |
| Value capture | Same product, different pricing metric | Per-seat → usage-based |

### Validated Learning Process

For every strategic decision:
1. **Hypothesis** — State what you believe and why
2. **Experiment** — Define the smallest test that validates or invalidates
3. **Metric** — Pick one metric that determines success/failure before running
4. **Decision criteria** — Pre-commit: "If X > Y, we persevere. If X < Y, we pivot."
5. **Timeline** — Set a bounded evaluation period (typically 2-6 weeks)

## PMF Stages

### Stage 1: Problem-Solution Fit

Focus: Validate the problem is real, painful, and frequent.
Methods: Customer discovery interviews (aim for 30+), problem validation surveys.
Exit criteria: 10+ customers can articulate the problem unprompted.

### Stage 2: Solution-Market Fit

Focus: Validate your solution solves the problem better than alternatives.
Methods: Prototype testing, concierge MVP, wizard-of-oz testing.
Exit criteria: Users choose your solution over alternatives and can explain why.

### Stage 3: Product-Market Fit

Focus: Prove sustainable demand and retention at a meaningful scale.
Methods: Sean Ellis test, retention analysis, revenue metrics.
Exit criteria: ≥40% "very disappointed", flattening retention, NRR >100%.

### Stage 4: Scale Readiness

Focus: Validate unit economics and operational capacity for growth.
Methods: LTV/CAC analysis, operational stress tests, team capacity planning.
Exit criteria: LTV/CAC >3, payback period <18 months, processes documented.
