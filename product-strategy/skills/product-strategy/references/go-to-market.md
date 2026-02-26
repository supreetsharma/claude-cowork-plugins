# Go-to-Market Strategy — Reference Guide

## GTM Motion Selection

### Product-Led Growth (PLG)

Best for: Low ACV (<$5K), self-serve, broad market, simple onboarding.

Key components:
- Free tier or freemium model to drive adoption
- In-product upgrade triggers tied to value moments
- Self-serve onboarding with time-to-value under 5 minutes
- Usage-based expansion revenue
- Product-qualified leads (PQLs) for sales assist

Success metrics: signup-to-activation rate, time-to-value, expansion revenue %, viral coefficient.

### Sales-Led Growth (SLG)

Best for: High ACV (>$25K), complex buying process, enterprise customers.

Key components:
- Outbound prospecting and account-based marketing
- Multi-threading across buyer personas
- Proof-of-concept and pilot programs
- Custom onboarding and implementation
- Customer success for retention and expansion

Success metrics: pipeline velocity, win rate, ACV, sales cycle length, net revenue retention.

### Community-Led Growth (CLG)

Best for: Developer tools, open source, passionate user bases.

Key components:
- Community platform (Discord, Slack, forum)
- Content and education programs
- Champion identification and enablement
- Open-source-to-commercial conversion path
- Developer advocacy and relations

Success metrics: community growth, contribution rate, community-sourced leads, champion-influenced deals.

### Hybrid Motions

Most scaling companies blend motions:
- **PLG + Sales-Assist** — Self-serve for SMB, sales overlay for enterprise
- **CLG + PLG** — Community builds awareness, product drives conversion
- **Content-Led + SLG** — Thought leadership generates inbound for sales team

## Pricing Architecture

### Value-Based Pricing Process

1. **Identify value metrics** — What unit of value does the customer receive? (users, transactions, API calls, revenue managed)
2. **Segment by willingness-to-pay** — Run Van Westendorp or conjoint analysis. Identify 3-4 pricing tiers.
3. **Anchor to value delivered** — Price should be 10-20% of the economic value created for the customer.
4. **Structure tiers** — Each tier should have a clear "good, better, best" logic.

### Tier Design Principles

- **Free/Starter** — Enough value to activate, clear upgrade trigger
- **Growth/Pro** — Core features for serious users, biggest population tier
- **Enterprise** — Custom needs: SSO, SLAs, dedicated support, custom integrations
- Remove friction from the most common upgrade path
- Avoid "feature gating" that frustrates users — gate by usage or scale instead

### Pricing Anti-Patterns

- Pricing by cost-plus (ignores value)
- Too many tiers (decision paralysis)
- Hidden pricing (erodes trust)
- Penalizing growth (charging more as customers succeed)
- Annual-only contracts for early-stage products (slows learning)

## Launch Planning

### Pre-Launch (4-8 weeks out)

- Define launch tier: Tier 1 (major, full marketing push), Tier 2 (notable, targeted push), Tier 3 (minor, changelog + email)
- Set success criteria with specific metrics and timeframes
- Prepare messaging: positioning statement, key benefits, proof points
- Create assets: landing page, demo, docs, support materials
- Recruit beta testers and early advocates
- Brief internal teams: sales, support, marketing

### Launch Week

- Coordinated announcement across channels
- Founder/CEO post for Tier 1 launches
- Product Hunt or Hacker News for developer/B2B products (if appropriate)
- Customer stories or case studies ready to share
- Support team on high-alert for issues

### Post-Launch (2-4 weeks)

- Track metrics against success criteria daily
- Collect and triage feedback
- Rapid iteration on critical issues
- Follow-up content: "what we learned", deep dives, tutorials
- Decision point: double down, iterate, or course-correct

## Channel Strategy

### Direct Sales

Pros: High control, deep customer relationships, higher margins.
Cons: Expensive, slow to scale, requires sales team build-out.
Best for: Complex products, high ACV, enterprise market.

### Partner / Reseller

Pros: Faster market access, leverage existing relationships.
Cons: Lower margins, less control over customer experience.
Best for: Geographic expansion, industry verticals, ecosystem plays.

### Marketplace

Pros: Built-in distribution, trust signals, integrated billing.
Cons: Revenue share (15-30%), platform dependency, commoditization risk.
Best for: SaaS tools, integrations, app ecosystems.

### Evaluation Framework

For each channel, score (1-5):
- **Reach** — How many target customers does it access?
- **Cost** — What is the customer acquisition cost?
- **Control** — How much influence over the customer experience?
- **Speed** — How fast can you activate this channel?
- **Scalability** — Does it get better or worse at scale?
