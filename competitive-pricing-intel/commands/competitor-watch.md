---
description: Track week-over-week competitor price movements and flag key changes
allowed-tools: Read, Write, Edit, Bash(python3:*), Glob, Grep
argument-hint: [competitor-filter] [min-change-threshold]
---

Analyze two weeks of Wiser data to identify and classify all competitor price movements.

## Prerequisites

This command requires at least two data files of the same format with different dates. If only one file exists, inform the user that week-over-week analysis requires a second file and suggest running `/wiser-review` instead for a point-in-time snapshot.

## Step 1: Detect and Pair Weekly Files

Read the `wiser-data-schemas` skill for format detection.

1. Scan the workspace for all Wiser data files
2. Auto-detect format for each file
3. Group files by format type and customer
4. Within each group, identify the two files as Week 1 (earlier date) and Week 2 (later date) based on filename date or data content dates
5. Report: "Comparing [Format] data: Week of [Date1] vs. Week of [Date2]"

## Step 2: Load and Join

Read the `wiser-data-schemas` skill reference `parsing-patterns.md` for the week-over-week join pattern.

1. Parse both files using the correct format-specific loader
2. Determine the join key based on format:
   - Standard 360: ProductKey + CompetitorName + Market
   - Row-Based 360: Your SKU + Retailer
   - Amazon-Focused 360: Your SKU + Retailer + Marketplace Seller
   - NBB: Your SKU + Retailer
   - Revionics: ProdKey + StoreName
3. Join with outer merge (to capture new entries and dropped entries)
4. Tag each row: both_weeks, week1_only (dropped), week2_only (new)

If `$1` is provided, filter to only the specified competitor(s) before analysis.

## Step 3: Identify and Classify Changes

For products present in both weeks:
1. Compute price change (Week 2 Price - Week 1 Price) and percent change
2. If `$2` is provided as a minimum change threshold, filter out changes below that threshold
3. Classify each change:

| Change | Criteria | Classification |
|--------|----------|---------------|
| Competitor dropped price | Selling price decreased | **Aggressive** |
| Competitor raised price | Selling price increased | **Retreating** |
| New promotion launched | PriceType Regular→Sale, or Regular > Selling (new gap) | **Promo Start** |
| Promotion ended | PriceType Sale→Regular, or price increased back toward Regular | **Promo End** |
| Regular price structural change | Regular price changed (not just selling price) | **Structural** |
| Availability changed | In-stock → Out-of-stock or reverse | **Availability Change** |

For products in Week 2 only (new entries):
- Tag as "New Competitive Entry" — a new product-competitor match appeared

For products in Week 1 only (dropped):
- Tag as "Dropped" — competitor delisted or product went unmatched

## Step 4: Quantify Impact

1. Count changes by type and competitor
2. Compute average index shift by competitor: did this competitor get more or less aggressive overall?
3. Identify most-impacted categories (by number of changes and magnitude)
4. Rank the top 20 most impactful changes by absolute dollar or percentage change
5. Flag changes that flipped your competitive position (e.g., you were cheaper, now you're more expensive)

## Step 5: Interpret Patterns

Analyze the changes for strategic signals:
- Is a specific competitor making broad price moves across categories? (possible price strategy shift)
- Are changes concentrated in one category? (targeted competitive attack)
- Are multiple competitors moving in the same direction? (market-wide adjustment, likely cost-driven)
- Are promo starts/ends clustered? (seasonal promotional event)

Write 2-3 sentences of interpretation.

## Step 6: Generate Output

Read the `report-templates` skill for the Competitor Watch template.

1. Create markdown alert report:
   - Summary counts by competitor and change type
   - Top impactful changes table
   - Pattern interpretation
2. Create xlsx workbook: Change Summary, All Changes, New Entries, Dropped Entries
3. Apply conditional formatting (price decreases in green/red depending on perspective)
4. Save both files to the workspace

Present the markdown summary directly and provide the xlsx file link.
