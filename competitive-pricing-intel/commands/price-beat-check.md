---
description: Scan for SKUs where competitors are beating your price
allowed-tools: Read, Write, Edit, Bash(python3:*), Glob, Grep
argument-hint: [margin-buffer-%] [--exclude-3p]
---

Run a price-beat compliance scan to identify every product where one or more competitors is priced below you.

## Step 1: Detect and Parse Data

Read the `wiser-data-schemas` skill for format detection and parsing patterns.

1. Scan the workspace for Wiser data files
2. Auto-detect format for each file
3. Parse using the correct loader
4. This command works with any format — NBB, Standard 360, Row-Based 360, Amazon-Focused 360, or Revionics Feed

## Step 2: Normalize Prices for Fair Comparison

Read the `pricing-analysis-frameworks` skill for the exception-based analysis framework.

1. Normalize for pack size differences:
   - NBB: compute unit price = Regular Price / Pack Size for each retailer, and Your unit price = price / Your Pack Size
   - Standard 360: normalize using PackSize and Quantity fields
   - Other formats: use Multiple or default to 1
2. For e-commerce formats with shipping: use Price+Shipping for total landed cost comparison
3. Strip currency formatting ("$", ",") from price strings
4. Exclude zero or blank prices (not available, not "free")
5. Exclude out-of-stock competitors (Availability = FALSE) if the field exists

## Step 3: Identify Violations

For each product (SKU/ProdKey):
1. Find the minimum competitor unit price across all retailers
2. Compare to your price (or inferred "your price" position)
3. Flag as FAIL if any competitor's price is lower than yours
4. Compute:
   - Dollar gap = Your Price - Min Competitor Price
   - Percent gap = Dollar Gap / Your Price × 100
   - List of all beating competitors with their prices

If `$1` is provided as a margin buffer percentage (e.g., "2" for 2%):
- Adjust the pass threshold: PASS if your price is within the buffer of the lowest competitor
- Recommended price = Min Competitor Price × (1 - buffer/100)

If `--exclude-3p` is specified or `$2` contains "exclude-3p":
- Exclude marketplace/3P seller prices from the comparison
- Only compare against 1P retailer prices

## Step 4: Classify Violations (for marketplace data)

If the data distinguishes 1P from 3P:
1. Tag each violation as "1P Violation" or "3P Violation"
2. 1P violations: recommend price adjustment to match
3. 3P violations: recommend channel investigation (possible MAP violation, gray market, unauthorized seller) rather than automatic price match

## Step 5: Generate Recommendations

For each FAIL SKU:
1. Recommended new price = Min Competitor Price (or Min - buffer if specified)
2. Flag the most important violations: largest dollar gap, most competitors beating you, or highest-traffic products
3. Separate "match now" recommendations from "investigate first" (3P violations)

## Step 6: Generate Output

Read the `report-templates` skill for the Price Beat Compliance template.

1. Create markdown compliance scorecard:
   - Overall pass rate (X of Y SKUs, Z% compliance)
   - Violations table sorted by gap magnitude
   - 1P vs 3P violation breakdown if applicable
   - Top recommended actions
2. Create xlsx workbook with sheets: Compliance Summary, Violations Detail, All SKU Status
3. Apply pass/fail conditional formatting
4. Save both files to the workspace

Present the markdown summary directly and provide the xlsx file link.
