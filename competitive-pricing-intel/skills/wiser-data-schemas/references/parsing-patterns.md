# Parsing Patterns

Ready-to-use Python/pandas code for loading each Wiser data format correctly.

## Standard 360

```python
import pandas as pd

df = pd.read_csv('360_to_customer_20260216.csv', dtype=str)

# Drop duplicate columns (positions 14, 15 are duplicates of 1, 2)
# The duplicates have auto-renamed headers like "ASO ProdKey.1"
dup_cols = [c for c in df.columns if c.endswith('.1')]
df = df.drop(columns=dup_cols)

# Type conversions
df['EffectiveDate'] = pd.to_datetime(df['EffectiveDate'])
df['Comp. RegularPrice'] = pd.to_numeric(df['Comp. RegularPrice'], errors='coerce')
df['Comp. SellingPrice'] = pd.to_numeric(df['Comp. SellingPrice'], errors='coerce')  # Use Comp. Selling Price if that's the header
df['PackSize'] = pd.to_numeric(df['PackSize'], errors='coerce').fillna(1).astype(int)
df['Quantity'] = pd.to_numeric(df['Quantity'], errors='coerce').fillna(1).astype(int)

# Standardize competitor names
df['CompetitorName'] = df['CompetitorName'].str.strip()

# Filter to latest feed only if needed
df_latest = df[df['last_feed'] == 'TRUE']
```

## Row-Based 360

```python
import pandas as pd

df = pd.read_csv('360pi_to_customer_rowbased_20260226.csv', dtype=str)

# Currency and numeric conversions
for col in ['Regular Price', 'Price', 'Shipping Price', 'Price+Shipping',
            ' 60 day Maximum Price', ' 60 day Minimum Price', 'Savings']:
    if col in df.columns:
        df[col] = df[col].astype(str).str.replace('$', '', regex=False).str.replace(',', '', regex=False)
        df[col] = pd.to_numeric(df[col], errors='coerce')

# Note: some column names have leading spaces (e.g., " 60 day Maximum Price")
# Strip whitespace from column names
df.columns = df.columns.str.strip()

# Parse crawl date
df['Crawl Date'] = pd.to_datetime(df['Crawl Date'], errors='coerce')

# Filter to available products only
df_available = df[df['Availability'] == 'TRUE']

# Use Price+Shipping for true competitive comparison
# Fall back to Price if Shipping Price is 0 or NaN
df['CompetitivePrice'] = df['Price+Shipping'].fillna(df['Price'])

# Extract department hierarchy
# Department format: "102/44/Ink/Toner Consumable"
df['DeptCode'] = df['Department'].str.split('/').str[0]
df['DeptSubCode'] = df['Department'].str.split('/').str[1]
df['DeptName'] = df['Department'].str.split('/', n=2).str[2]

# Detect marketplace vs 1P retailers
df['IsMarketplace'] = df['Retailer'].str.contains('Marketplace', case=False, na=False)
```

## Amazon-Focused 360

```python
import pandas as pd

df = pd.read_csv('customer_amazon_20260225.csv', dtype=str)

# Numeric conversions
for col in ['Regular Price', 'Price', 'Shipping Price']:
    if col in df.columns:
        df[col] = df[col].astype(str).str.replace('$', '', regex=False).str.replace(',', '', regex=False)
        df[col] = pd.to_numeric(df[col], errors='coerce')

df['Crawl Date'] = pd.to_datetime(df['Crawl Date'], errors='coerce')

# Distinguish 1P from 3P
df['Is3P'] = df['Marketplace Seller'].str.strip().ne('') & df['Marketplace Seller'].notna()
df['SellerType'] = df['Is3P'].map({True: '3P', False: '1P'})

# Use RMS hierarchy for categorization
# Format: "119 - TOOLS, HAND"
df['RMS Dept Code'] = df['RMS Dept Name'].str.split(' - ').str[0].str.strip()
df['RMS Dept Label'] = df['RMS Dept Name'].str.split(' - ', n=1).str[1].str.strip()

# Price+Shipping for total landed cost (compute if not present)
df['CompetitivePrice'] = df['Price'].fillna(0) + df['Shipping Price'].fillna(0)

# Seller concentration analysis
seller_counts = df[df['Is3P']].groupby('Marketplace Seller').size().sort_values(ascending=False)
```

## Never-Be-Beat (NBB)

```python
import pandas as pd

df = pd.read_csv('Never-Be-Beat-2026_02_17_15_43_58.csv', dtype=str)

# Parse currency
df['Regular Price'] = df['Regular Price'].str.replace('$', '', regex=False).str.replace(',', '', regex=False)
df['Regular Price'] = pd.to_numeric(df['Regular Price'], errors='coerce')

df['Pack Size'] = pd.to_numeric(df['Pack Size'], errors='coerce').fillna(1).astype(int)
df['Your Pack Size'] = pd.to_numeric(df['Your Pack Size'], errors='coerce').fillna(1).astype(int)

# Compute unit price for fair comparison
df['UnitPrice'] = df['Regular Price'] / df['Pack Size']

# Find the lowest competitor unit price per SKU
lowest_by_sku = df.groupby('Your SKU').agg(
    LowestUnitPrice=('UnitPrice', 'min'),
    LowestRetailer=('Retailer', lambda x: df.loc[df.loc[x.index, 'UnitPrice'].idxmin(), 'Retailer']),
    CompetitorCount=('Retailer', 'nunique')
).reset_index()
```

## Revionics Feed (PSV)

```python
import pandas as pd

df = pd.read_csv('academy_revionics_online.021626.psv', sep='|', dtype=str)

df['RegularPrice'] = pd.to_numeric(df['RegularPrice'], errors='coerce')
df['Multiple'] = pd.to_numeric(df['Multiple'], errors='coerce').fillna(1).astype(int)
df['Last Date Scraped'] = pd.to_datetime(df['Last Date Scraped'], format='%m/%d/%Y', errors='coerce')

# Unit price
df['UnitPrice'] = df['RegularPrice'] / df['Multiple']
```

## Week-Over-Week Join Pattern

Works with any format — adjust key columns as needed.

```python
# Load two weeks
df_wk1 = load_file('week1.csv')  # Use appropriate loader above
df_wk2 = load_file('week2.csv')

# Define join key (adjust column names per format)
key_cols = ['ProductKey', 'Competitor']  # Add 'Market' if geo-pricing data exists

# Merge
merged = df_wk1.merge(
    df_wk2,
    on=key_cols,
    how='outer',
    suffixes=('_wk1', '_wk2'),
    indicator=True
)

# Classify changes
merged['PriceChange'] = merged['Price_wk2'] - merged['Price_wk1']
merged['PctChange'] = (merged['PriceChange'] / merged['Price_wk1'] * 100).round(2)
merged['ChangeType'] = 'no_change'
merged.loc[merged['PriceChange'] < 0, 'ChangeType'] = 'price_decrease'
merged.loc[merged['PriceChange'] > 0, 'ChangeType'] = 'price_increase'
merged.loc[merged['_merge'] == 'right_only', 'ChangeType'] = 'new_entry'
merged.loc[merged['_merge'] == 'left_only', 'ChangeType'] = 'dropped'
```

## Auto-Detection Function

```python
import csv

def detect_wiser_format(filepath):
    """Detect the format of a Wiser data file by reading its header."""
    delimiter = '|' if filepath.endswith('.psv') else ','

    with open(filepath, 'r') as f:
        if delimiter == '|':
            headers = f.readline().strip().split('|')
        else:
            reader = csv.reader(f)
            headers = next(reader)

    headers_lower = [h.strip().lower() for h in headers]
    headers_set = set(headers_lower)

    # Check fingerprints in order of specificity
    if 'rms dept' in headers_set and 'marketplace seller' in headers_set:
        return 'amazon_focused_360'

    if 'csg' in headers_set and 'department' in headers_set and 'shipping price' in headers_set:
        return 'rowbased_360'

    if 'effectivedate' in headers_set and 'competitorname' in headers_set and 'market' in headers_set:
        return 'standard_360'

    if delimiter == '|' and 'prodkey' in headers_set and 'storename' in headers_set:
        return 'revionics_feed'

    if headers_set == {'your sku', 'your title', 'retailer', 'regular price', 'pack size', 'your pack size'}:
        return 'never_be_beat'

    # Broader NBB check (some variants may have slight column name differences)
    if 'your sku' in headers_set and 'your title' in headers_set and 'pack size' in headers_set and len(headers) <= 8:
        return 'never_be_beat'

    return 'unknown'
```
