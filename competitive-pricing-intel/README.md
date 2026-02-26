# Competitive Pricing Intel

Turn Wiser Competitive Pricing Intel data exports into actionable workflows — weekly price reviews, competitor tracking, opportunity sizing, and strategic analysis.

## Who it's for

Pricing analysts, category managers, and pricing strategists at retailers and brands who receive competitive pricing data from Wiser Solutions. Also useful for Wiser CSMs and Solutions teams analyzing customer data.

## What it does

Drop your Wiser data files into the workspace and start analyzing. The plugin auto-detects file formats (Standard 360, Row-Based 360, Amazon-Focused 360, Never-Be-Beat, Revionics Feed) and provides structured commands for every stage of the pricing workflow.

## Commands

| Command | What it does |
|---------|-------------|
| `/wiser-review` | Full weekly competitive price review with indices, exceptions, and promo detection |
| `/price-beat-check` | Scan for SKUs where competitors are beating your price |
| `/competitor-watch` | Track week-over-week competitor price movements |
| `/category-deep-dive` | Strategic competitive analysis for a specific category |
| `/data-health` | Audit data quality, coverage, and freshness |
| `/next-best-actions` | Prioritized pricing actions ranked by impact and urgency |
| `/find-pricing-opportunities` | Scan for margin recovery, competitive wins, and optimization opportunities |

## Skills

| Skill | Purpose |
|-------|---------|
| `wiser-data-schemas` | Auto-detect and parse all Wiser report formats |
| `pricing-analysis-frameworks` | Price index methodology, competitive positioning, promo detection, strategy inference |
| `report-templates` | Consistent output formatting for all deliverables |

## Agent

**competitive-strategist** — Ask open-ended strategic questions about your competitive data ("What strategy is Walmart running in fishing?", "Are competitors geo-pricing?") and get an investigative analysis.

## Getting Started

1. Place your Wiser data export files (.csv or .psv) in the workspace
2. The plugin auto-detects your files on session start
3. Run `/data-health` to verify data quality
4. Run `/wiser-review` for a full competitive picture
5. Use `/next-best-actions` for prioritized recommendations

## Supported Data Formats

- **Standard 360 Competitive Report** (.csv) — Product-competitor-market price observations with match types and promo flags
- **Row-Based 360** (.csv) — Enriched format with product hierarchy, shipping costs, 60-day price history, and availability
- **Amazon-Focused 360** (.csv) — Amazon 1P vs. 3P marketplace analysis with seller-level granularity
- **Never-Be-Beat Report** (.csv) — Price-leadership compliance for curated KVI baskets
- **Revionics Feed** (.psv) — Simplified feed for price optimization engine integration

## Customization

This plugin uses connector placeholders for downstream tool integration. See `CONNECTORS.md` for details on configuring your price optimization engine, BI tool, and communication platforms.
