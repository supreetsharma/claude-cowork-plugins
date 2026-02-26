---
name: report-templates
description: >
  This skill should be used when generating any output document from
  competitive pricing analysis — "create a report", "generate a review",
  "build a scorecard", "format the results", "produce a summary".
  Defines the standard structure and format for all plugin deliverables
  to ensure consistency across commands.
version: 0.1.0
---

# Report Templates

Standard output formats for every plugin deliverable. Each command produces one or more outputs following these templates. All outputs consist of a markdown executive summary (for quick reading) paired with an xlsx workbook (for detailed data and downstream use).

## General Formatting Rules

### Markdown Summaries

- Lead with the bottom line: "Your overall competitive index is 103.2 — slightly above market."
- Use tables for structured comparisons (keep to ≤8 columns for readability)
- Bold the most important numbers
- End with 2-3 prioritized recommendations
- Keep to 1-2 pages (under 800 words)
- No filler, no methodology explanation (the user knows what they asked for)

### Excel Workbooks

- First sheet = "Summary" with high-level metrics and visual-friendly layout
- Subsequent sheets = detail data sorted by relevance (most actionable first)
- Freeze top row (headers) on every sheet
- Format price columns as currency (2 decimal places)
- Format index columns as number (1 decimal place)
- Format percentage columns with "%" suffix (1 decimal place)
- Use conditional formatting on index columns: green (<100), yellow (100–110), red (>110)
- Include filter-ready headers (user will want to slice by competitor, category, etc.)
- Column widths: auto-fit to content, min 10 chars, max 40 chars

## Template: Weekly Price Review (`/wiser-review`)

### Markdown Summary

```
## Competitive Price Review — [Date Range]

**Overall Position**: Index [X] vs. market (prior week: [Y], change: [+/-Z])

### By Competitor
| Competitor | Index | WoW Change | Products Matched | Notable |
|-----------|-------|------------|-----------------|---------|
| ...       | ...   | ...        | ...             | ...     |

### Top Exceptions
**Most Overpriced** (biggest risk):
| Product | Your Price | Market Low | Index | Competitor |
|---------|-----------|-----------|-------|------------|
| ...     | ...       | ...       | ...   | ...        |

**Most Underpriced** (margin opportunity):
| Product | Your Price | Market High | Index | Competitor |
|---------|-----------|------------|-------|------------|
| ...     | ...       | ...        | ...   | ...        |

### Promo Activity
[X] competitor products on sale this week ([+/-Y] vs. last week).
Key promos: [list top 3-5 notable promos by impact]

### Recommendations
1. [Most urgent action]
2. [Second priority]
3. [Third priority]
```

### Excel Workbook — Sheets

1. **Summary**: Overall index by competitor, category-level heatmap, WoW changes
2. **Product Detail**: Every product-competitor-market row with index, prices, match type
3. **Exceptions**: Products with index > 110 or < 90, sorted by gap magnitude
4. **Promo Tracker**: Products where competitor is on sale, promo depth, duration if detectable
5. **Category Roll-Up**: Index by category × competitor matrix

## Template: Price Beat Compliance (`/price-beat-check`)

### Markdown Summary

```
## Price Beat Compliance — [Date]

**Result**: [X] of [Y] SKUs PASS ([Z]% compliance rate)

### Violations ([N] SKUs)
| SKU | Title | Beating Retailer | Their Price | Your Price | Gap ($) | Gap (%) |
|-----|-------|-----------------|-------------|-----------|---------|---------|
| ... | ...   | ...             | ...         | ...       | ...     | ...     |

[If marketplace data: separate 1P vs 3P violation counts]

### Recommended Actions
1. [List SKUs needing immediate price adjustment with recommended new price]
2. [3P violations requiring channel investigation rather than price match]
```

### Excel Workbook — Sheets

1. **Compliance Summary**: Pass/fail by SKU, overall compliance rate
2. **Violations Detail**: Full violation list with recommended prices, sorted by gap
3. **All SKU Status**: Every SKU with its competitive landscape (all retailers and prices)

## Template: Competitor Watch (`/competitor-watch`)

### Markdown Summary

```
## Competitor Price Movements — [Week 1 Date] → [Week 2 Date]

**Summary**: [X] price changes detected across [Y] competitors.

### By Competitor
| Competitor | Price Drops | Price Increases | New Promos | Ended Promos |
|-----------|------------|----------------|-----------|-------------|
| ...       | ...        | ...            | ...       | ...         |

### Most Impactful Changes
| Product | Competitor | Old Price | New Price | Change | Type |
|---------|-----------|-----------|-----------|--------|------|
| ...     | ...       | ...       | ...       | ...    | ...  |

### What This Means
[2-3 sentences interpreting the pattern — is a competitor getting more aggressive?
Running a seasonal event? Adjusting structurally?]
```

### Excel Workbook — Sheets

1. **Change Summary**: Aggregate counts and direction by competitor
2. **All Changes**: Every price change with classification (aggressive/retreating/promo/structural)
3. **New Entries**: Products newly entering the competitive set
4. **Dropped Entries**: Products no longer matched (out of stock or delisted)

## Template: Category Deep Dive (`/category-deep-dive`)

### Markdown Summary

```
## Category Analysis: [Category Name]

**Products**: [X] SKUs with competitive matches
**Position**: Index [X] vs. market average

### By Competitor
| Competitor | Index | Products Matched | Strategy Signal |
|-----------|-------|-----------------|----------------|
| ...       | ...   | ...             | EDLP / Hi-Lo / etc. |

### Index Distribution
| Tier | Count | % | Implication |
|------|-------|---|-------------|
| Significantly Below (<90) | ... | ... | Margin opportunity |
| Below Market (90-95) | ... | ... | Monitor |
| At Market (95-105) | ... | ... | Well-positioned |
| Above Market (105-115) | ... | ... | Risk |
| Significantly Above (>115) | ... | ... | Urgent |

### Opportunity Sizing
Estimated margin recovery if all >110 items repriced to 105: $[X] per [period]
Estimated margin capture if all <90 items repriced to 95: $[X] per [period]

### Recommendations
1. ...
2. ...
```

### Excel Workbook — Sheets

1. **Category Summary**: Index by competitor, distribution, opportunity sizing
2. **Product Detail**: Every product in the category with full competitive landscape
3. **Pricing Outliers**: Products at index extremes (<90 or >115)

## Template: Next Best Actions (`/next-best-actions`)

### Markdown Summary

```
## Next Best Actions — [Date]

### Immediate (act this pricing cycle)
1. **[Action]**: [X] SKUs in [category]. [Competitor] dropped prices by avg [Y]%.
   Recommended: [match/monitor/hold]. Est. impact: $[Z].
2. ...

### This Cycle (address within current review period)
1. ...

### Strategic (longer-term consideration)
1. ...
```

### Excel Workbook — Sheets

1. **Action List**: Prioritized table with urgency, type, product count, estimated impact
2. **Action Detail**: Product-level breakdown for each action
3. **Supporting Analysis**: Index data and competitor moves behind each recommendation

## Template: Pricing Opportunities (`/find-pricing-opportunities`)

### Markdown Summary

```
## Pricing Opportunities — [Date]

**Total Opportunity Identified**: $[X] estimated annualized impact across [Y] SKUs

### By Opportunity Type
| Type | SKU Count | Avg Gap | Est. Impact | Priority |
|------|----------|---------|-------------|----------|
| Margin Recovery (index <90) | ... | ... | ... | ... |
| Margin Capture (index 90-98) | ... | ... | ... | ... |
| Competitive Wins (close to lowest) | ... | ... | ... | ... |
| Promo Response | ... | ... | ... | ... |
| Coverage Gaps | ... | ... | ... | ... |

### Top 10 Opportunities
[Table with specific products, current index, target index, estimated impact]

### Prioritization
Quick wins (high impact, easy execution): [list]
Strategic moves (high impact, complex): [list]
```

### Excel Workbook — Sheets

1. **Opportunity Summary**: Totals by type with sizing
2. **Margin Recovery**: Products priced significantly below market
3. **Margin Capture**: Products slightly below market
4. **Competitive Wins**: Products close to the lowest price
5. **Promo Response**: Competitor promotions to evaluate
6. **Coverage Gaps**: Products with no or few competitive matches

## Template: Data Health (`/data-health`)

### Markdown Summary

```
## Data Health Scorecard — [Date]

### Coverage
- Products in file: [X]
- Products with ≥1 competitor match: [Y] ([Z]%)
- Avg competitors per product: [N]

### By Competitor
| Competitor | Products Matched | % Coverage | Avg Match Quality |
|-----------|-----------------|-----------|------------------|
| ...       | ...             | ...       | Exact: X% / Equiv: Y% |

### Freshness
- Scrape date range: [oldest] to [newest]
- Products with stale data (>7 days): [X]

### Quality Flags
- [Any anomalies, warnings, or data quality issues]

### Week-over-Week Stability (if two files available)
- Products added: [X], dropped: [Y]
- Coverage change: [+/-Z]%
```

### Excel Workbook — Sheets

1. **Health Summary**: All metrics in one view
2. **Coverage by Competitor**: Detailed match counts
3. **Unmatched Products**: Products with zero competitive matches
4. **Freshness Detail**: Product-level scrape dates
5. **WoW Comparison**: Side-by-side stability metrics (if two weeks available)

## Additional Resources

- **`references/chart-specs.md`** — Visualization specifications for each report type
- **`references/xlsx-templates.md`** — Detailed column layouts, data types, and conditional formatting rules for each workbook
