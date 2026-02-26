# Marketplace Analysis

Frameworks for analyzing 1P vs. 3P dynamics, seller concentration, and MAP compliance.

## 1P vs. 3P Distinction

In Wiser data, marketplace retailers appear as separate entries from their 1P counterparts:

| 1P Retailer | Marketplace Retailer |
|------------|---------------------|
| Amazon | Amazon Marketplace |
| Amazon Canada | Amazon Canada Marketplace |
| Best Buy Canada | Best Buy Canada Marketplace |
| Best Buy US | BestBuy US Marketplace |
| Walmart Canada | Walmart Canada Marketplace |
| Newegg Canada | Newegg Canada Marketplace |

### Identifying 1P vs. 3P

**Row-Based 360**: Check if Retailer name contains "Marketplace"
**Amazon-Focused 360**: Check the Marketplace Seller field — blank/empty = 1P, named seller = 3P

```python
# Row-Based 360
df['Is3P'] = df['Retailer'].str.contains('Marketplace', case=False, na=False)

# Amazon-Focused 360
df['Is3P'] = df['Marketplace Seller'].str.strip().ne('') & df['Marketplace Seller'].notna()
```

## Seller Concentration Analysis

For products with 3P marketplace data:

```python
def seller_analysis(df_3p, product_key_col='Your SKU'):
    """Analyze 3P seller dynamics per product."""

    results = df_3p.groupby(product_key_col).agg(
        seller_count=('Marketplace Seller', 'nunique'),
        min_3p_price=('Price', 'min'),
        max_3p_price=('Price', 'max'),
        median_3p_price=('Price', 'median'),
        price_spread=('Price', lambda x: x.max() - x.min()),
    ).reset_index()

    # Price dispersion: how much do sellers disagree on price?
    results['price_dispersion_pct'] = (
        results['price_spread'] / results['median_3p_price'] * 100
    ).round(1)

    return results
```

### Interpretation

| Seller Count | Price Dispersion | Interpretation |
|-------------|-----------------|----------------|
| 1-2 | Low (<10%) | Limited competition, stable pricing |
| 3-5 | Low (<10%) | Moderate competition, consensus pricing |
| 3-5 | High (>25%) | Price war or mixed seller quality |
| 10+ | Low (<10%) | Commodity product, tight market |
| 10+ | High (>25%) | Chaotic marketplace, possible unauthorized sellers |

## 1P vs. 3P Price Gap Analysis

Compare the 1P price to the best 3P price for each product:

```python
def onep_vs_threep_gap(df, product_key_col='Your SKU'):
    """Compare 1P and 3P pricing for the same products."""

    # Separate 1P and 3P
    df_1p = df[~df['Is3P']].groupby(product_key_col)['Price'].min().reset_index()
    df_1p.columns = [product_key_col, 'Price_1P']

    df_3p = df[df['Is3P']].groupby(product_key_col)['Price'].min().reset_index()
    df_3p.columns = [product_key_col, 'BestPrice_3P']

    # Merge
    comparison = df_1p.merge(df_3p, on=product_key_col, how='inner')
    comparison['Gap'] = comparison['Price_1P'] - comparison['BestPrice_3P']
    comparison['GapPct'] = (comparison['Gap'] / comparison['Price_1P'] * 100).round(1)

    # Classify
    comparison['Status'] = 'At Parity'
    comparison.loc[comparison['GapPct'] > 5, 'Status'] = '1P Above 3P'
    comparison.loc[comparison['GapPct'] < -5, 'Status'] = '1P Below 3P'

    return comparison
```

### Implications by Gap Direction

**1P Above 3P (3P is cheaper):**
- 3P sellers may be sourcing at lower cost (gray market, liquidation, authorized wholesale)
- Potential MAP violation if 3P price is below manufacturer's minimum
- For the brand: investigate these sellers and enforce channel policies
- For the retailer: these 3P prices represent the real competitive floor

**1P Below 3P (1P is cheaper):**
- Normal — 1P retailer often has better terms with the brand
- 3P sellers adding their margin on top of wholesale cost
- The 1P price is the competitive benchmark to index against

**At Parity:**
- Market is efficiently priced
- 3P sellers likely matching the 1P price algorithmically

## MAP Compliance Detection

Minimum Advertised Price (MAP) violations can be detected when you know or can infer the MAP:

### Without Known MAP

Flag potential violations using statistical methods:

```python
def detect_potential_map_violations(df, product_key_col='Your SKU'):
    """
    Flag products where 3P sellers are priced anomalously low.
    Proxy: if a seller's price is >20% below the median, it may be a MAP violation.
    """
    median_prices = df.groupby(product_key_col)['Price'].median()

    df = df.merge(median_prices.rename('MedianPrice'), on=product_key_col)
    df['BelowMedianPct'] = ((df['MedianPrice'] - df['Price']) / df['MedianPrice'] * 100).round(1)

    # Flag significant outliers
    df['PotentialMAPViolation'] = df['BelowMedianPct'] > 20

    violations = df[df['PotentialMAPViolation']].sort_values('BelowMedianPct', ascending=False)

    return violations[['Your SKU', 'Your Title', 'Marketplace Seller', 'Price',
                       'MedianPrice', 'BelowMedianPct']]
```

### With Known MAP

If the customer provides a MAP schedule:

```python
def check_map_compliance(df, map_schedule):
    """
    map_schedule: dict of {sku: map_price}
    """
    df['MAPPrice'] = df[product_key_col].map(map_schedule)
    df['BelowMAP'] = df['Price'] < df['MAPPrice']
    df['MAPGap'] = df['MAPPrice'] - df['Price']

    violations = df[df['BelowMAP']].sort_values('MAPGap', ascending=False)
    return violations
```

## Buy Box Analysis

The "Buy Box" on Amazon is won by the seller with the best combination of price, fulfillment, and rating. As a proxy:

```python
def estimate_buy_box_winner(df, product_key_col='Your SKU'):
    """
    Estimate the Buy Box winner as the lowest-priced available seller.
    In reality, fulfillment method and seller rating also factor in,
    but price is the dominant signal.
    """
    available = df[df.get('Active', 'TRUE') != 'FALSE']
    buy_box = available.loc[available.groupby(product_key_col)['Price'].idxmin()]
    buy_box['IsBuyBoxWinner'] = True

    return buy_box[['Your SKU', 'Retailer', 'Marketplace Seller', 'Price', 'IsBuyBoxWinner']]
```

## Reporting Marketplace Findings

Present marketplace analysis in three sections:

1. **Landscape Overview**: Total 3P sellers, avg sellers per product, price dispersion summary
2. **1P vs. 3P Comparison**: Distribution of gap percentages, notable outliers
3. **Actionable Flags**: Potential MAP violations, unauthorized sellers (if identifiable), products with excessive 3P competition
