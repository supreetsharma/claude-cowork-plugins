---
description: Deep competitive analysis for a specific product category
allowed-tools: Read, Write, Edit, Bash(python3:*), Glob, Grep
argument-hint: <category-keyword-or-dept-code>
---

Produce a strategic competitive analysis for a specific product category or department.

## Step 1: Parse Data and Identify Category

Read the `wiser-data-schemas` skill for parsing and the `pricing-analysis-frameworks` skill reference `category-inference.md`.

1. Scan and parse all Wiser data files in the workspace
2. Determine how to identify the target category based on `$ARGUMENTS`:
   - If `$ARGUMENTS` matches a department code or name in structured hierarchy data (Row-Based 360 Department field, Amazon-Focused 360 RMS fields): filter directly
   - If `$ARGUMENTS` is a keyword (e.g., "fishing", "appliances", "tools"): use keyword matching against product titles/descriptions
   - If `$ARGUMENTS` is a list of product keys: filter to those specific products
3. Report: "Analyzing category: [Name] — [X] products, [Y] competitor matches"
4. If zero matches, suggest alternative keywords or show available categories

## Step 2: Compute Category-Level Competitive Position

Read the `pricing-analysis-frameworks` skill for index methodology.

1. Compute product-level price index for every product-competitor pair in the category
2. Aggregate to category level by competitor (mean, median, std, distribution tiers)
3. Compute the overall category index (across all competitors)
4. If two weeks of data exist, show week-over-week change at the category level

## Step 3: Analyze Index Distribution

1. Compute the distribution of product-level indices across the standard tiers:
   - Significantly Below Market (<90)
   - Below Market (90-95)
   - At Market (95-105)
   - Above Market (105-115)
   - Significantly Above Market (>115)
2. Identify the shape: is it tight (disciplined category pricing) or wide (inconsistent)?
3. Flag outliers: products with the most extreme indices in both directions

## Step 4: Assess Competitor Strategies in This Category

Read the `pricing-analysis-frameworks` skill reference `strategic-frameworks.md`.

For each major competitor in this category:
1. Compute price volatility (if 60-day data available)
2. Check promotional intensity (Sale vs. Regular PriceType, or Regular-Selling price gap)
3. Classify their strategy: EDLP, Hi-Lo, Price Leadership, or Margin Optimization
4. Note: strategy may differ by category — a competitor can be EDLP in appliances and Hi-Lo in accessories

## Step 5: Marketplace Dynamics (if applicable)

If the data includes marketplace/3P sellers for this category:
1. Count 3P sellers per product
2. Compare 1P vs. best 3P price
3. Identify products with heavy 3P competition vs. products with 1P-only competition
4. Flag potential MAP concerns

## Step 6: Size the Opportunity

Read the `pricing-analysis-frameworks` skill for opportunity sizing methods.

1. **Margin recovery**: products with index <90 — "if repriced to index 95, estimated impact = $X"
2. **Margin capture**: products with index 90-98 — "if repriced to index 100, estimated impact = $X"
3. **Competitive risk**: products with index >110 — "estimated volume at risk if competitor position maintained"
4. Use conservative unit volume assumptions (state the assumption; let user override)
5. Total the opportunity across all products in the category

## Step 7: Identify Competitive Risks

1. Products where multiple competitors (3+) are priced below you — consensus says you're overpriced
2. Products where a key competitor (Amazon, Walmart) is significantly below — high-traffic risk
3. Categories where your index has been rising week-over-week — trend worsening

## Step 8: Generate Output

Read the `report-templates` skill for the Category Deep Dive template.

1. Create markdown strategy brief:
   - Category overview (product count, competitor count, overall index)
   - Index by competitor table
   - Distribution analysis
   - Competitor strategy signals
   - Opportunity sizing
   - Prioritized recommendations
2. Create xlsx workbook: Category Summary, Product Detail, Pricing Outliers
3. Save both files to the workspace

Present the markdown summary directly and provide the xlsx file link.
