---
description: Audit data quality, coverage, and freshness of Wiser data files
allowed-tools: Read, Write, Edit, Bash(python3:*), Glob, Grep
argument-hint: [file-path]
---

Assess the quality, coverage, and freshness of Wiser competitive pricing data in the workspace.

## Step 1: Detect and Parse All Files

Read the `wiser-data-schemas` skill for format detection and parsing.

1. Scan the workspace for all .csv and .psv files
2. Auto-detect each file's format
3. Parse all files
4. If `$ARGUMENTS` specifies a file path, analyze only that file
5. Report: file inventory with format type, row count, date range

## Step 2: Coverage Analysis

For each file:

1. **Product coverage**: Total unique products (SKUs/ProdKeys)
2. **Competitor coverage**: Unique competitors/retailers
3. **Match rate**: % of products with at least 1 competitor match (requires knowing the customer's full product catalog — if unavailable, report total products with matches and note this may be a subset)
4. **Coverage by competitor**: For each competitor, how many products have a match? Which competitor has the best/worst coverage?
5. **Coverage by market/geo**: If geographic data exists, how many unique markets? Any markets with sparse data?
6. **Category coverage**: If hierarchy exists, which departments/categories have the most and fewest competitive matches?

## Step 3: Freshness Analysis

1. **Scrape date range**: Oldest and newest dates in the file
2. **Date distribution**: How many observations per date? Any gaps (missing days)?
3. **Staleness warning**: Flag products where the most recent scrape is >7 days old
4. **Consistency**: Are all competitors scraped on the same dates, or are some lagging?

## Step 4: Match Quality Assessment

1. **Match type distribution**: % Exact vs. % Equivalent matches (where TypeOfMatch/Match Type exists)
2. **By competitor**: Do some competitors have mostly Equivalent matches? (lower confidence data)
3. **By category**: Any categories with only Equivalent matches? (may need human review of match quality)
4. **Unmatchable products**: Products with zero competitor matches — list the top ones, infer why (niche products, private label, etc.)

## Step 5: Data Quality Checks

1. **Zero/blank prices**: Count products with price = 0 or blank. These are missing data, not free products.
2. **Price outliers**: Flag prices that seem implausible — e.g., >$10,000 for a consumer product, or <$0.01
3. **60-day range anomalies** (Row-Based 360): Flag products where 60d Max > 5× 60d Min — possible data error or extreme bundling variance
4. **Duplicate rows**: Check for exact duplicate rows (same product + competitor + market + price + date)
5. **Marketplace seller quality** (Amazon-Focused 360): Flag sellers with very few listings (possible fly-by-night)
6. **Availability rate**: % of competitor observations where product is in-stock vs. out-of-stock

## Step 6: Week-Over-Week Stability (if two files of same format exist)

1. **Product count stability**: How many products in each file? Significant drop (>5%) warrants investigation.
2. **Competitor count stability**: Did any competitors appear/disappear between weeks?
3. **Coverage delta**: Products gained vs. lost between weeks
4. **Price continuity**: % of product-competitor pairs with stable prices (change <1%) — a proxy for data consistency

## Step 7: Generate Output

Read the `report-templates` skill for the Data Health template.

1. Create markdown scorecard:
   - Top-line metrics (products, competitors, coverage rate, freshness)
   - By-competitor coverage table
   - Key quality flags and warnings
   - WoW stability metrics if applicable
2. Create xlsx workbook: Health Summary, Coverage by Competitor, Unmatched Products, Freshness Detail, WoW Comparison
3. Save both files to the workspace

Present the markdown summary directly and provide the xlsx file link.
