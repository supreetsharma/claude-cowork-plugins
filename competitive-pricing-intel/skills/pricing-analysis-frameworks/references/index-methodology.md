# Price Index Methodology

Detailed computation methods for competitive price indices.

## Single-Product Index

The atomic unit. Compute for every product-competitor pair.

```python
def product_index(your_price, competitor_price):
    """Returns index where 100 = price parity."""
    if competitor_price is None or competitor_price <= 0:
        return None  # Cannot compute
    return round((your_price / competitor_price) * 100, 2)
```

### Handling Pack Size Differences

When products have different pack sizes, normalize to unit price first:

```python
your_unit_price = your_price / your_pack_size
comp_unit_price = comp_price / comp_pack_size
index = (your_unit_price / comp_unit_price) * 100
```

### Handling Shipping

For e-commerce data with shipping costs:

```python
your_total = your_price + your_shipping
comp_total = comp_price + comp_shipping
index = (your_total / comp_total) * 100
```

Always document which price basis was used (selling price, price+shipping, regular price).

## Category-Level Index

### Unweighted (Simple Average)

```python
category_index = df[df['Category'] == target_category]['ProductIndex'].mean()
```

Pros: Simple, no extra data needed. Cons: A $2 widget has the same weight as a $2,000 TV.

### Revenue-Weighted

```python
df['WeightedIndex'] = df['ProductIndex'] * df['Revenue']
category_index = df.groupby('Category')['WeightedIndex'].sum() / df.groupby('Category')['Revenue'].sum()
```

Pros: Reflects business importance. Cons: Requires revenue data not in Wiser exports.

### SKU-Count Approximation

When revenue data is unavailable, weight by competitive coverage (more competitor matches = more commercially important product):

```python
df['MatchWeight'] = df.groupby('ProductKey')['Competitor'].transform('nunique')
df['WeightedIndex'] = df['ProductIndex'] * df['MatchWeight']
category_index = df.groupby('Category')['WeightedIndex'].sum() / df.groupby('Category')['MatchWeight'].sum()
```

## Multi-Competitor Index

When analyzing position against multiple competitors simultaneously:

### Average Across Competitors

```python
# For each product, average index across all competitors
product_avg_index = df.groupby('ProductKey')['ProductIndex'].mean()
```

### Min-Competitor Index (Most Aggressive)

```python
# For each product, index against the cheapest competitor
min_comp_price = df.groupby('ProductKey')['CompetitorPrice'].min()
product_min_index = (your_prices / min_comp_price) * 100
```

This is the "market position" index — where you stand relative to the best available price.

### Named-Competitor Index

```python
# Index against a specific competitor (e.g., Amazon)
amazon_df = df[df['Competitor'] == 'Amazon']
amazon_index = (your_prices / amazon_df['Price']) * 100
```

## Index Distribution Analysis

Beyond averages, examine the shape of the distribution:

```python
import numpy as np

indices = df['ProductIndex']

summary = {
    'mean': indices.mean(),
    'median': indices.median(),
    'std': indices.std(),
    'p10': np.percentile(indices, 10),   # 10th percentile
    'p25': np.percentile(indices, 25),
    'p75': np.percentile(indices, 75),
    'p90': np.percentile(indices, 90),
    'pct_below_95': (indices < 95).mean() * 100,
    'pct_at_market': ((indices >= 95) & (indices <= 105)).mean() * 100,
    'pct_above_105': (indices > 105).mean() * 100,
}
```

**Interpretation guide:**
- Mean ≈ Median → symmetric distribution (normal competitive positioning)
- Mean > Median → right-skewed (a few very overpriced items pulling up the average)
- High std → inconsistent pricing strategy (some items very cheap, some very expensive)
- Low std → disciplined pricing (tight clustering around target index)

## Week-Over-Week Index Movement

```python
# Compute index for both weeks
wk1_index = compute_indices(df_wk1)
wk2_index = compute_indices(df_wk2)

# Join and compare
merged = wk1_index.merge(wk2_index, on='ProductKey', suffixes=('_wk1', '_wk2'))
merged['IndexChange'] = merged['Index_wk2'] - merged['Index_wk1']

# Positive IndexChange = you became more expensive relative to competitor
# (either you raised price, or competitor lowered price)
# Negative IndexChange = you became more competitive
```

## Reporting Best Practices

1. Always report both the average index AND the distribution (% in each tier)
2. Show index by competitor side-by-side — patterns differ by competitor
3. For week-over-week, highlight the direction of change, not just the level
4. Round indices to 1 decimal place for reporting (e.g., 103.2)
5. Use color coding: green (< 100 / competitive), yellow (100-110), red (> 110)
