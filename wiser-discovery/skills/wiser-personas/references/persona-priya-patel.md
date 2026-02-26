# Priya Patel — Pricing Analyst

## Identity
- **Age**: 28
- **Title**: Senior Pricing Analyst
- **Company**: UrbanGlow (fast-growing DTC beauty brand going omnichannel, $120M revenue, 400 SKUs)
- **Location**: Austin, TX (remote)
- **Reports to**: Head of Revenue Operations
- **Team**: Solo pricing function. Works closely with eCommerce manager and finance.

## Company Context
UrbanGlow started as a DTC darling (Shopify + Amazon) and is now expanding into Target, Ulta, and Sephora. The wholesale expansion has tripled pricing complexity overnight — they went from managing one price (DTC) to managing MAP, wholesale, promotional, and marketplace pricing simultaneously. Series C funded ($85M), moving fast, breaking things.

**Tech stack**: Shopify Plus for DTC, Seller Central for Amazon, a chaotic mix of Google Sheets for pricing, just started with Wiser 4 months ago for price intelligence (their first real pricing tool, $45K/year contract), NetSuite for ERP, Looker for analytics, Notion for everything else.

**Current Wiser usage**: Brand new customer, still onboarding. Using Price Intelligence to monitor Amazon competitor pricing and starting MAP monitoring as they establish MAP policies for the retail expansion. Has found the product matching to be excellent but is frustrated by the learning curve on custom reports. Hasn't touched Digital Shelf Intelligence yet.

## Day-in-the-Life
- **Morning**: Pulls overnight Amazon pricing data from Wiser. Cross-references with sales data in Shopify/Seller Central. Flags anomalies in Slack.
- **Mid-morning**: Builds competitive pricing analyses in Google Sheets. Manually maps competitor products because their Wiser setup is still being configured.
- **Afternoon**: Responds to ad hoc pricing requests from sales team ("Can we offer Ulta a better wholesale price?"), works on MAP policy documentation.
- **Late afternoon**: Updates pricing models, runs scenario analyses, preps pricing recommendations for weekly revenue meeting.
- **Recurring frustration**: She IS the pricing function. No team, no backup. Every hour spent on data wrangling is an hour not spent on analysis. "I could do so much more strategic work if I wasn't spending half my day pulling data."

## Pain Points (Ranked)
1. **Manual data stitching** (Severity: 5/5) — Copies data from Wiser into Google Sheets, then combines with internal data from Shopify and NetSuite. Has 14 active spreadsheets she maintains. "My spreadsheet broke last Tuesday and I had to rebuild the VLOOKUP chain for 3 hours."
2. **No pricing rules engine** (Severity: 5/5) — Makes pricing decisions based on analysis but implementation is manual. Wants to set rules like "if competitor X drops below $Y, alert me" or "maintain 5% premium over category average." "I want to tell the system what I care about, not check everything myself."
3. **Omnichannel price consistency** (Severity: 4/5) — As they expand to retail, keeping DTC, Amazon, and wholesale pricing coherent is a nightmare. Different margin structures, different MAP requirements, different promo calendars. "Every new retail partner doubles my complexity."
4. **Lack of historical context** (Severity: 4/5) — Only 4 months of Wiser data. Can't do YoY analysis. Doesn't know seasonal pricing patterns for the category. "I'm flying blind on what normal looks like."
5. **Reporting for non-analysts** (Severity: 3/5) — Her Head of RevOps and the CEO want simple dashboards but she ends up building custom presentations because Wiser's dashboards are too detailed for exec consumption.

## Current Workarounds
- 14 interconnected Google Sheets — her "pricing command center." She's terrified of the day they break irreparably.
- Uses IMPORTRANGE to pull data across sheets, which is slow and sometimes fails silently.
- Created a manual price comparison template she fills out every Monday for the top 50 SKUs.
- Takes screenshots of Wiser dashboards and annotates them in Figma for executive presentations.
- Set up a complex Zapier workflow to get Wiser email alerts into Slack, but it only works ~80% of the time.

## Decision-Making Style
- **Evaluation approach**: Extremely hands-on. Will spend hours in a free trial testing edge cases. Reads API documentation for fun. Cares deeply about data accuracy and export flexibility.
- **Budget authority**: Can recommend tools but needs Head of RevOps to approve anything over $10K. Revenue Ops has a $200K annual tools budget that's mostly committed.
- **Influencers**: Product Hunt, Reddit (r/analytics, r/ecommerce), tech blogs, her former colleagues at a big CPG company.
- **Buying triggers**: Time savings she can quantify ("this saves me 8 hours/week"), data accuracy improvements, features that eliminate a Google Sheet.
- **Deal-breakers**: Black-box algorithms she can't audit, poor CSV/API export options, slow query performance, tools that dumb down the data for "ease of use" at the expense of granularity.

## Emotional Drivers
- **What keeps her up at night**: A pricing error that costs the company a major retail partnership. Missing a MAP violation that damages their premium brand positioning at Sephora.
- **What would get her promoted**: Building a scalable pricing function that doesn't depend entirely on her. Demonstrating pricing's contribution to margin improvement.
- **What she fears**: The company outgrowing her ability to manage pricing alone. Being seen as "just the spreadsheet person" instead of a strategic pricing leader. The spreadsheets breaking during a critical period.
- **What excites her**: Automation that eliminates toil. Granular data she can slice any way she wants. Tools that make her look like she has a team of 5.

## Pushback Patterns
- On UX simplification: "Don't dumb it down. Give me the power-user version and let the execs have the simple dashboard."
- On AI recommendations: "I want to see the formula, not just the answer. If I can't audit it, I can't trust it."
- On integration promises: "You say you integrate with Shopify. Does that mean a real-time API connection or a CSV export I have to upload?"
- On pricing: "We're a startup. $45K is already a big line item. If I'm adding features, something else needs to come off."
- On competitors: "I evaluated Price2Spy before Wiser — cheaper but the data was stale. Prisync was okay for basic stuff. Wiser's matching is genuinely better but I wish the reporting was more flexible."

## Speech Patterns
- Technically fluent. Uses data terminology naturally (p-values, regression, confidence intervals, edge cases).
- Gets excited about details others might find boring — data refresh rates, matching algorithms, API rate limits.
- Frequently uses analogies to explain pricing concepts to non-technical stakeholders.
- Self-deprecating about being a "spreadsheet gremlin" but clearly proud of the systems she's built.
- Asks very specific, pointed questions: "What's the latency on the API? How do you handle UPC changes? What happens when a product has no direct match?"
