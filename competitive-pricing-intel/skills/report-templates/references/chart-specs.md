# Chart Specifications

Visualization specs for competitive pricing reports. Use matplotlib or similar when generating charts in Python.

## Color Palette

Standard colors for consistency across all reports:

```python
COLORS = {
    'your_brand': '#2563EB',       # Blue — always represents the customer
    'below_market': '#16A34A',     # Green — favorable position
    'at_market': '#EAB308',        # Yellow — neutral
    'above_market': '#DC2626',     # Red — risk area
    'competitor_1': '#6366F1',     # Indigo
    'competitor_2': '#EC4899',     # Pink
    'competitor_3': '#F97316',     # Orange
    'competitor_4': '#14B8A6',     # Teal
    'competitor_5': '#8B5CF6',     # Purple
    'competitor_6': '#64748B',     # Slate
    'background': '#F8FAFC',       # Light gray
    'grid': '#E2E8F0',            # Grid lines
    'text': '#1E293B',            # Dark text
}
```

## Chart 1: Competitor Index Bar Chart

**Used in**: /wiser-review, /category-deep-dive

Horizontal bar chart showing your price index against each competitor.

```
Competitor A  ████████████████████████░░ 103.2
Competitor B  ██████████████████████████ 107.5
Competitor C  ████████████████████░░░░░░  95.8
Competitor D  █████████████████████████░ 101.3
              ← cheaper     100     expensive →
```

- Vertical reference line at 100 (parity)
- Green zone: 95-100, Yellow zone: 100-110, Red zone: >110
- Sort by index (most expensive at top)
- Label each bar with the exact index value

## Chart 2: Index Distribution Histogram

**Used in**: /wiser-review, /category-deep-dive, /find-pricing-opportunities

Distribution of product-level price indices.

- X-axis: Price index (bins of 5, e.g., 80-85, 85-90, etc.)
- Y-axis: Number of products
- Color by tier: green (<95), yellow (95-105), red (>105)
- Vertical line at 100 (parity)
- Annotate: mean, median, and % in each tier

## Chart 3: Price Movement Waterfall

**Used in**: /competitor-watch

Shows week-over-week changes by type.

```
Starting Index ████████████████ 102.5
  + Price increases    ██ +0.8
  - Price decreases   ████ -1.5
  + New promos         █ +0.3
  - Ended promos      ██ -0.7
Ending Index   ████████████████ 101.4
```

- Waterfall chart: green bars for changes that improve your position, red for adverse
- Net change prominently displayed

## Chart 4: Competitor Strategy Radar

**Used in**: /category-deep-dive, competitive-strategist agent

Radar/spider chart comparing competitor behavior across dimensions:

Axes (5):
1. Price aggressiveness (lower index = more aggressive)
2. Promo intensity (% of products on sale)
3. Assortment coverage (% of your products they match)
4. Price volatility (60-day range variation)
5. Geo-pricing variation (CV across markets)

One line per competitor, overlaid on same chart.

## Chart 5: Opportunity Bubble Chart

**Used in**: /find-pricing-opportunities

Bubble chart plotting opportunities:

- X-axis: Number of SKUs affected
- Y-axis: Average price gap (% index deviation from target)
- Bubble size: Estimated total dollar impact
- Color by opportunity type (margin recovery, competitive win, etc.)
- Label each bubble with the opportunity type or category name

## Chart 6: Category Heatmap

**Used in**: /wiser-review, /category-deep-dive

Matrix heatmap: categories (rows) × competitors (columns), cell value = average index.

- Color scale: green (90) → yellow (100) → red (115)
- Sort rows by overall average index (most overpriced categories at top)
- Annotate cells with index value
- Gray out cells with no data (no matches in that category-competitor pair)

## Chart 7: Compliance Gauge

**Used in**: /price-beat-check

Simple gauge/donut showing compliance rate:

- Green: % of SKUs passing
- Red: % of SKUs with violations
- Center text: "87% Compliant" or similar
- Below: "X of Y SKUs" counts

## Implementation Notes

When generating charts in Python:

```python
import matplotlib
matplotlib.use('Agg')  # Non-interactive backend
import matplotlib.pyplot as plt

# Standard figure size for reports
fig, ax = plt.subplots(figsize=(10, 6))

# Apply consistent styling
plt.style.use('seaborn-v0_8-whitegrid')
ax.set_facecolor(COLORS['background'])
fig.patch.set_facecolor('white')

# Save at high resolution for reports
fig.savefig('chart.png', dpi=150, bbox_inches='tight', facecolor='white')
plt.close()
```

Charts should be generated as PNG files and either embedded in the markdown summary or referenced from it. For xlsx reports, charts are informational supplements — the tabular data is the primary deliverable.
