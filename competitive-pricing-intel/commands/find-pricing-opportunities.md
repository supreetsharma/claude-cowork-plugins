---
description: Scan for margin recovery, competitive wins, and pricing optimization opportunities
allowed-tools: Read, Write, Edit, Bash(python3:*), Glob, Grep
argument-hint: [min-opportunity-threshold] [category-filter] [opportunity-type]
---

Systematically scan all competitive data to identify and size pricing opportunities across five categories.

## Step 1: Build the Price Index Landscape

Read the `wiser-data-schemas` skill and `pricing-analysis-frameworks` skill.

1. Scan and parse all Wiser data files in the workspace
2. Compute product-level price index vs. every competitor
3. For each product, also compute:
   - Index vs. the market minimum (cheapest competitor)
   - Index vs. the market average (mean competitor price)
   - Index vs. market maximum (most expensive competitor)
4. Assign categories using structured hierarchy or keyword inference
5. If marketplace data exists, compute separate 1P and 3P indices

## Step 2: Scan for Five Opportunity Types

### Opportunity Type 1: Margin Recovery

Products where you are significantly underpriced relative to ALL competitors.

```
Criteria: Index vs. market minimum < 90
(You're at least 10% cheaper than even the cheapest competitor)
```

These represent clear margin recovery — you can raise price without losing competitive position because no one is near your current price.

Compute per product:
- Current index vs. market min
- Target price at index 95 (still below all competitors)
- Price increase = Target Price - Current Price
- If unit volume data available: margin recovery = price increase × units

### Opportunity Type 2: Margin Capture

Products where you're slightly below market — small price increases unlikely to trigger customer defection.

```
Criteria: Index vs. market average between 90 and 98
(You're 2-10% below the average competitor)
```

More nuanced than margin recovery. These items are competitively priced but there's incremental margin available without moving to the "above market" tier.

Compute: price increase to reach index 100, estimated impact.

### Opportunity Type 3: Competitive Wins

Products where you're close to but not quite the lowest price. A small price reduction could win the "best price" position.

```
Criteria: Index vs. market minimum between 100 and 108
(You're within 8% of the cheapest competitor)
```

Especially valuable for items in price-match guarantee programs or for Amazon Buy Box positioning.

Compute: price reduction needed to match or beat lowest competitor, estimated volume uplift.

### Opportunity Type 4: Promo Response

Competitors currently running promotions. Evaluate whether to match, ignore, or counter.

```
Criteria: Competitor PriceType = "Sale", or Regular Price > Selling Price by >5%
```

For each competitor promo:
- Promo depth (% off regular)
- Is this a new promo this week? (if two weeks of data)
- Is the competitor a major player (Amazon/Walmart) or niche?
- Recommendation: Match (if major competitor, key category), Monitor (if likely short-term), Ignore (if niche competitor or deep discount not worth matching)

### Opportunity Type 5: Coverage Gaps

Products with zero or very few competitor matches.

```
Criteria: 0-1 competitor matches for a product
```

Two-sided opportunity:
- **Pricing freedom**: with no competitive benchmark, you may be able to price for margin
- **Blind spot risk**: you may be over or underpriced with no way to know
- Flag these for the user: "Consider requesting additional competitive matches from Wiser for these products"

## Step 3: Filter and Configure

If `$1` is provided as a minimum threshold: exclude opportunities below that dollar value.
If `$2` specifies a category: limit scan to that category only.
If `$3` specifies an opportunity type (e.g., "margin-recovery"): show only that type.

## Step 4: Size the Total Opportunity

1. Aggregate by opportunity type:
   - SKU count per type
   - Average price gap per type
   - Estimated total impact per type (using unit volume assumptions)
2. Grand total: "Total identified opportunity: $X across Y SKUs"
3. State assumptions clearly: "Assumes [Z] units/week per SKU. Adjust as needed."

## Step 5: Marketplace-Specific Opportunities (if applicable)

For data with 3P seller visibility:
1. **3P arbitrage**: Products where 3P sellers price well above 1P — if you index against 3P, you look cheap; if you index against 1P, you look fairly priced. Consider indexing against the relevant price.
2. **3P undercut**: Products where rogue 3P sellers are dramatically below market — may be a channel compliance issue rather than a pricing opportunity.
3. **Buy Box opportunities**: Products where a small price reduction could win the Buy Box from a 3P seller.

## Step 6: Build Prioritization Matrix

Rank all opportunities across two dimensions:

1. **Impact**: Estimated dollar impact (high/medium/low)
2. **Ease of execution**: How easy is it to implement?
   - Easy: Simple price change, no brand/vendor constraints
   - Medium: Requires vendor negotiation or cross-functional alignment
   - Hard: Requires strategy change or significant risk assessment

```
              High Impact    Medium Impact   Low Impact
Easy          ★★★ Do First   ★★ Quick Win    ★ Fill-in
Medium        ★★★ Plan Next  ★★ Evaluate     ★ Backlog
Hard          ★★ Strategic   ★ Consider      Skip
```

## Step 7: Generate Output

Read the `report-templates` skill for the Pricing Opportunities template.

1. Create markdown executive summary:
   - Total opportunity headline
   - Breakdown by opportunity type (table)
   - Top 10 individual opportunities
   - Prioritization matrix summary
2. Create xlsx workbook with tabs:
   - Opportunity Summary (totals by type)
   - Margin Recovery (products indexed <90)
   - Margin Capture (products indexed 90-98)
   - Competitive Wins (products indexed 100-108 vs. min)
   - Promo Response (active competitor promos)
   - Coverage Gaps (0-1 matches)
3. Apply formatting per xlsx-templates reference
4. Save both files to the workspace

Present the markdown summary directly and provide the xlsx file link.
