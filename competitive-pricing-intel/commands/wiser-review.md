---
description: Run a weekly competitive price review across all data in the workspace
allowed-tools: Read, Write, Edit, Bash(python3:*), Glob, Grep
argument-hint: [competitor-filter] [category-filter]
---

Generate a comprehensive weekly competitive price review from Wiser data files in the workspace.

## Step 1: Detect and Parse Data

Read the `wiser-data-schemas` skill for format detection and parsing patterns.

1. Scan the workspace for .csv and .psv files
2. Auto-detect each file's format (Standard 360, Row-Based 360, Amazon-Focused 360, NBB, Revionics Feed)
3. Parse all detected files using the correct loader for each format
4. Report what was found: file count, format types, date ranges, product counts, competitor counts

If `$1` is provided, filter to only the specified competitor(s).
If `$2` is provided, filter to only the specified category or department.

## Step 2: Compute Price Indices

Read the `pricing-analysis-frameworks` skill for index methodology.

1. Select the appropriate price field for each format:
   - Standard 360: use `Comp. SellingPrice`
   - Row-Based 360: use `Price+Shipping` (or `Price` if shipping is 0)
   - Amazon-Focused 360: use `Price`
   - Revionics Feed: use `RegularPrice`
2. Compute product-level price index for every product-competitor pair
3. Handle pack-size normalization where PackSize or Multiple fields exist
4. Filter out unavailable products (Availability = FALSE) from active indices
5. Filter to Exact matches for primary analysis; compute Equivalent match indices separately
6. Aggregate to category level (use structured hierarchy if available, infer from descriptions if not)
7. Compute overall index by competitor

## Step 3: Identify Exceptions

1. Flag products with index > 110 (overpriced — risk of losing volume)
2. Flag products with index < 90 (underpriced — margin opportunity)
3. Rank overpriced items by index gap magnitude (largest first)
4. Rank underpriced items by index gap magnitude
5. Select top 20 in each direction for the summary

## Step 4: Detect Promotional Activity

1. For Standard 360: identify products where PriceType = "Sale"
2. For all formats: compare RegularPrice vs SellingPrice/Price — gap indicates promotion
3. For Row-Based 360: use 60-day min/max to assess price volatility
4. If two weeks of data exist, identify new promos (not on sale last week, on sale this week) and ended promos

## Step 5: Week-Over-Week Analysis (if two files exist)

1. Join the two weeks on product + competitor (+ market if applicable)
2. Compute index change per product
3. Identify the biggest movers (largest index change in either direction)
4. Compute aggregate index shift by competitor and category

## Step 6: Marketplace Analysis (if marketplace data exists)

For Row-Based 360 or Amazon-Focused 360 with marketplace retailers:
1. Separate 1P and 3P observations
2. Compare 1P vs best 3P price per product
3. Report marketplace dynamics in a dedicated section

## Step 7: Generate Output

Read the `report-templates` skill for format specifications.

1. Create a markdown executive summary following the Weekly Price Review template
2. Create an xlsx workbook with sheets: Summary, Product Detail, Exceptions, Promo Tracker, Category Roll-Up
3. Apply all formatting rules from the xlsx-templates reference
4. Save both files to the workspace

Present the markdown summary directly and provide the xlsx file link.
