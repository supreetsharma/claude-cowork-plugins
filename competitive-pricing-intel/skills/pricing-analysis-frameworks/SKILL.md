---
name: pricing-analysis-frameworks
description: >
  This skill should be used when the user asks to "analyze pricing",
  "compute price index", "find pricing opportunities", "detect promotions",
  "compare competitor prices", "assess competitive position", "size an opportunity",
  or needs guidance on pricing strategy, competitive benchmarking, geo-pricing,
  marketplace dynamics, or any analytical methodology applied to competitive pricing data.
version: 0.1.0
---

# Pricing Analysis Frameworks

Analytical methodologies for competitive pricing intelligence. Apply these frameworks to parsed Wiser data to produce actionable insights.

## Price Index Construction

The price index is the fundamental unit of competitive analysis. It expresses your price relative to a competitor's price as a ratio.

### Formula

```
Price Index = (Your Price / Competitor Price) × 100
```

- Index = 100 → priced the same as competitor
- Index > 100 → you are MORE expensive (e.g., 110 = 10% above)
- Index < 100 → you are LESS expensive (e.g., 92 = 8% below)

### Which Price to Use

Select the appropriate price field based on the data format and analysis goal:

| Scenario | Price Field | Rationale |
|----------|------------|-----------|
| In-store comparison | Selling Price / Price | What the customer actually pays |
| E-commerce comparison | Price+Shipping | Total landed cost matters online |
| Excluding promos | Regular Price | Isolates structural pricing |
| Promo-inclusive | Selling Price | Captures current market reality |
| Pack-adjusted | Price / PackSize | Fair apples-to-apples comparison |

### Aggregation Levels

1. **Product-level index**: One index per product-competitor pair. The most granular view.
2. **Category-level index**: Average (or median) of product-level indices within a category. Weights options:
   - **Unweighted**: Simple average of all product indices. Easy to compute but overweights niche items.
   - **Revenue-weighted**: Weight each product's index by its sales volume/revenue. Requires sales data (not in Wiser exports). If unavailable, use unweighted.
   - **SKU-count-weighted**: Weight categories by number of matched products. Proxy for assortment breadth.
3. **Total-store index**: Average across all categories. The headline number for executive reporting.

### Handling Missing Data

- Products with no competitor match: exclude from index calculation, report as "coverage gaps"
- Products with only Equivalent matches: compute index but flag with lower confidence
- Out-of-stock competitors (Availability = FALSE): exclude from active index, compute separately as "if they were in stock" index

## Competitive Position Classification

Bucket products by their price index to identify patterns:

| Tier | Index Range | Label | Implication |
|------|-------------|-------|-------------|
| 1 | < 90 | Significantly Below Market | Likely leaving margin on the table. Candidate for price increase unless strategically intentional. |
| 2 | 90 – 95 | Below Market | Competitive but potentially underpriced. Monitor. |
| 3 | 95 – 105 | At Market | Well-positioned. No immediate action needed. |
| 4 | 105 – 115 | Above Market | At risk of losing price-sensitive customers. Review for selective adjustments. |
| 5 | > 115 | Significantly Above Market | Urgent — likely losing volume. Immediate review recommended. |

Distribution analysis: Compute what % of products fall in each tier. A healthy competitive position typically has 60-70% of SKUs "at market" with small tails on each side.

## Exception-Based Analysis (Price Beat Detection)

For "never be beat" and price-leadership programs. The goal is binary: for each product, are you being beat or not?

### Algorithm

```
For each product:
  1. Gather all competitor prices (pack-adjusted if needed)
  2. Filter to available competitors only (if availability data exists)
  3. Find the minimum competitor price
  4. Compare to your price:
     - Your price ≤ min competitor → PASS
     - Your price > min competitor → FAIL (violation)
  5. For failures, compute:
     - Dollar gap = Your Price - Min Competitor Price
     - Percent gap = Dollar Gap / Your Price × 100
     - Beating competitor(s) = list of competitors at or below min
```

### Prioritization

Rank violations by impact, not just gap size:

1. **Dollar gap × estimated velocity** (if available) = revenue impact
2. If no velocity data: rank by % gap (larger % = more price-sensitive likely)
3. Secondary sort by competitor importance (Walmart/Amazon violations > niche retailer)

### 1P vs. 3P Distinction

For marketplace data, separate violations into:
- **1P violations**: Major retailer is undercutting you. High urgency — affects brand perception.
- **3P violations**: Marketplace seller is undercutting. May be a MAP violation, gray market, or liquidation. Different response playbook — contact brand or flag to channel team, don't necessarily match.

## Promotion Detection

Identify when competitors are running temporary price promotions.

### Method 1: PriceType Field (Standard 360)

Direct signal — when `Comp. PriceType` = "Sale", the competitor is on promotion.

- Week-over-week transition from "Regular" → "Sale" = new promo launched
- "Sale" → "Regular" = promo ended
- Track promo frequency by competitor to identify Hi-Lo vs. EDLP strategies

### Method 2: Regular vs. Selling Price Gap

When RegularPrice > SellingPrice, a promotion is active.

```
Promo Depth = (Regular Price - Selling Price) / Regular Price × 100
```

- Depth > 20% = deep promotion (likely limited-time event)
- Depth 5-20% = moderate promotion
- Depth < 5% = minor markdown or price adjustment

### Method 3: 60-Day Historical Range (Row-Based 360)

Use the 60-day min/max fields:

```
Price Volatility = (60d Max - 60d Min) / 60d Max × 100
```

- Volatility > 30% = heavy promotional activity (Hi-Lo strategy)
- Volatility < 10% = stable pricing (EDLP strategy)
- Current price near 60d Min = currently on promotion
- Current price near 60d Max = at regular price

## Geo-Pricing Analysis

Detect whether competitors vary prices by geography (zip code, postal code, region).

### When Applicable

Only for formats with geographic dimension: Standard 360 (Market/zip code), Amazon-Focused 360 (Postal Code/Region Code).

### Method

```
For each product-competitor pair:
  1. Collect all market-level prices
  2. Compute: min, max, mean, std deviation, coefficient of variation (CV)
  3. Flag geo-pricing if CV > 5% (meaningful price variation)
  4. Identify which markets have the highest and lowest prices
```

A competitor with consistent prices across all markets is running national pricing. A competitor with high CV is geo-pricing — this is common for Amazon and Walmart.

## Marketplace Seller Analysis

For formats with 3P seller data (Amazon-Focused 360, Row-Based 360 with marketplace retailers).

### Key Metrics

- **Seller concentration**: How many 3P sellers per product? High concentration = commodity product with price pressure.
- **1P vs. 3P price gap**: Is Amazon's 1P price above or below the lowest 3P offer? If 3P is significantly below 1P, there may be unauthorized sellers or gray market goods.
- **Buy Box proxy**: The lowest available price (1P or 3P) is likely the Buy Box winner. Index against this.
- **Seller reliability**: Sellers with many listings across categories are established; sellers with few listings may be fly-by-night.

## Opportunity Sizing

Estimate the financial impact of pricing changes.

### Margin Recovery (products priced below market)

```
For each underpriced product (index < 95):
  Potential Price Increase = Competitor Price × Target Index / 100 - Your Price
  Margin Recovery = Potential Price Increase × Estimated Units Sold
```

If unit sales data is unavailable, use conservative defaults or ask the user:
- Default assumption: 10 units/week for a general SKU (adjust by category)
- Or use "if 1 unit/week" as a per-unit-per-week metric that scales

### Competitive Wins (small price reductions to win "best price")

```
For each product where you're close to lowest (index 100-105):
  Price Reduction Needed = Your Price - Min Competitor Price
  Volume Uplift Estimate = X% (typically 5-15% for winning "lowest price" badge)
  Net Impact = (Additional Units × Margin per Unit) - (Price Reduction × Total Units)
```

## Additional Resources

- **`references/index-methodology.md`** — Detailed price index math with weighted computation examples
- **`references/category-inference.md`** — How to infer product categories when structured hierarchy is unavailable
- **`references/strategic-frameworks.md`** — Pricing strategy archetypes and detection methods
- **`references/marketplace-analysis.md`** — Deep dive on 1P vs. 3P dynamics and MAP compliance frameworks
