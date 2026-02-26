# Strategic Frameworks

Pricing strategy archetypes and how to detect them from competitive data patterns.

## Pricing Strategy Archetypes

### EDLP (Everyday Low Price)

**Characteristics:**
- Consistent prices over time (low price volatility)
- Little to no gap between regular price and selling price
- Prices cluster tightly around a competitive index target
- Few or no "Sale" PriceType observations

**Detection signals:**
- 60-day max/min range < 10% of max price
- PriceType = "Regular" for 95%+ of observations
- Standard deviation of price index < 5 across time periods
- Competitor: Walmart, Costco are classic EDLP operators

**Implication for your pricing:**
- EDLP competitors are predictable — your price positioning is stable
- Matching EDLP competitors requires structural price adjustments, not promotional responses
- EDLP competitors rarely create urgency — their prices won't bounce back next week

### Hi-Lo (Promotional Pricing)

**Characteristics:**
- Regular prices set high, frequent promotional prices significantly lower
- Large gap between regular price and selling price during promos
- High price volatility over time
- Frequent PriceType shifts between "Regular" and "Sale"

**Detection signals:**
- 60-day max/min range > 25% of max price
- PriceType = "Sale" for 20%+ of observations
- Regular Price > Selling Price for many products
- Promo depth (regular - selling / regular) averaging 15-30%

**Implication for your pricing:**
- Hi-Lo competitors create temporary price pressure — don't necessarily match permanently
- Track promo cadence: if a competitor promotes category X every 3 weeks, you can anticipate and plan
- During non-promo periods, you may appear very competitive; during promo periods, you may look expensive

### Price Leadership

**Characteristics:**
- Prices consistently at or below all competitors
- Actively monitors and matches the market
- Index typically 95-100 against the field
- Rapid response to competitor price changes

**Detection signals:**
- Average index < 100 against most competitors
- Low variance in index across categories (disciplined execution)
- Week-over-week price changes often mirror competitor moves with 1-week lag

**Implication for your pricing:**
- A price leader in your market forces you to choose: match (margin pressure) or differentiate (service, selection, experience)
- If YOU are the price leader, this data confirms you're executing the strategy

### Margin Optimization

**Characteristics:**
- Prices vary significantly by product — some below market, some well above
- Products with less price transparency priced higher
- Commodity products priced competitively, niche products priced for margin
- Index varies widely across categories

**Detection signals:**
- High standard deviation of price index (> 15) across the assortment
- Bimodal distribution: cluster of indices near 95-100 AND another cluster at 110+
- Categories with many competitors indexed lower than categories with few competitors

**Implication for your pricing:**
- Competitor is sophisticated — they're pricing strategically by product
- Analyze which products they choose to be aggressive on vs. premium

## Strategy Detection Algorithm

```python
def detect_competitor_strategy(competitor_df):
    """
    Analyze a single competitor's pricing data to infer their strategy.
    Input: DataFrame filtered to one competitor with columns:
           RegularPrice, SellingPrice, PriceType (if available),
           60dMax, 60dMin (if available), ProductIndex
    """
    signals = {}

    # Price volatility (if 60-day data available)
    if '60dMax' in competitor_df.columns and '60dMin' in competitor_df.columns:
        valid = competitor_df[(competitor_df['60dMax'] > 0) & (competitor_df['60dMin'] > 0)]
        volatility = ((valid['60dMax'] - valid['60dMin']) / valid['60dMax'] * 100).median()
        signals['price_volatility'] = volatility
    else:
        signals['price_volatility'] = None

    # Promo intensity (if PriceType available)
    if 'PriceType' in competitor_df.columns:
        sale_pct = (competitor_df['PriceType'] == 'Sale').mean() * 100
        signals['sale_percentage'] = sale_pct
    else:
        signals['sale_percentage'] = None

    # Regular vs Selling price gap
    if 'RegularPrice' in competitor_df.columns and 'SellingPrice' in competitor_df.columns:
        gap = ((competitor_df['RegularPrice'] - competitor_df['SellingPrice'])
               / competitor_df['RegularPrice'] * 100)
        signals['avg_promo_depth'] = gap[gap > 0].mean()
        signals['pct_on_promo'] = (gap > 1).mean() * 100
    else:
        signals['avg_promo_depth'] = None
        signals['pct_on_promo'] = None

    # Index distribution
    idx = competitor_df['ProductIndex'].dropna()
    signals['mean_index'] = idx.mean()
    signals['median_index'] = idx.median()
    signals['std_index'] = idx.std()
    signals['pct_below_95'] = (idx < 95).mean() * 100
    signals['pct_above_110'] = (idx > 110).mean() * 100

    # Classification logic
    strategy = 'Unknown'

    # EDLP detection
    if (signals.get('price_volatility', 100) < 10 and
        signals.get('sale_percentage', 100) < 5):
        strategy = 'EDLP'

    # Hi-Lo detection
    elif (signals.get('price_volatility', 0) > 25 or
          signals.get('sale_percentage', 0) > 20 or
          signals.get('pct_on_promo', 0) > 15):
        strategy = 'Hi-Lo'

    # Price leadership detection
    elif signals['mean_index'] < 98 and signals['std_index'] < 10:
        strategy = 'Price Leadership'

    # Margin optimization detection
    elif signals['std_index'] > 15:
        strategy = 'Margin Optimization'

    # Could be EDLP without volatility data
    elif (signals['std_index'] < 8 and
          signals.get('pct_on_promo', 0) < 10):
        strategy = 'Likely EDLP'

    return {
        'strategy': strategy,
        'signals': signals,
        'confidence': 'high' if signals.get('price_volatility') is not None else 'medium'
    }
```

## Competitive Response Framework

Once you've identified competitor strategies, apply this decision framework:

| Competitor Strategy | Your Response if Price Leader | Your Response if Differentiator |
|--------------------|------------------------------|-------------------------------|
| EDLP | Match structurally on KVIs, accept gap on tail | Don't try to match; emphasize service/selection |
| Hi-Lo | Don't match promos; stay stable | Ignore — your customers value consistency |
| Price Leadership | Selective match on high-visibility items | Acknowledge gap; compete on non-price value |
| Margin Optimization | Mirror their approach — aggressive where they are, margin where they aren't | Focus on the categories they price high |

## Presenting Strategic Findings

When reporting strategy findings:

1. Lead with the classification and confidence level
2. Show the supporting data signals (don't just assert — prove it)
3. Compare strategies across competitors in a single view
4. Connect to actionable implications specific to the customer's own strategy
5. Note limitations: strategy detection is probabilistic, not definitive
