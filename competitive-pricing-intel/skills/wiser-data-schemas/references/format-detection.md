# Format Detection

Detailed logic for auto-classifying Wiser data files by reading their headers.

## Detection Algorithm

```
1. Determine delimiter:
   - .psv extension → pipe (|) delimiter
   - .csv extension → comma (,) delimiter
   - Other → try comma, fall back to pipe

2. Read header row using appropriate delimiter

3. Normalize headers: strip whitespace, lowercase

4. Match against fingerprints (in order of specificity):

   a. Amazon-Focused 360
      REQUIRED: "rms dept" AND "marketplace seller" AND "comp #"
      CONFIRMS: "rms dept name", "rms category", "rms flc"

   b. Row-Based 360
      REQUIRED: "csg" AND "department" AND "class" AND "subclass" AND "shipping price"
      CONFIRMS: "60 day maximum price", "price+shipping", "availability"

   c. Standard 360
      REQUIRED: "effectivedate" AND "competitorname" AND "market"
      CONFIRMS: "comp. regularprice", "comp. sellingprice" (or "comp. selling price"), "comp. pricetype"

   d. Revionics Feed
      REQUIRED: pipe delimiter AND "prodkey" AND "storename" AND "regularprice" AND "multiple"
      CONFIRMS: "last date scraped", exactly 5 columns

   e. Never-Be-Beat
      REQUIRED: "your sku" AND "your title" AND "retailer" AND "regular price" AND "pack size"
      CONFIRMS: "your pack size", 6 or fewer columns

   f. Unknown → report header and ask user
```

## Filename Pattern Hints

Filenames can provide supplementary hints (but should not override header-based detection):

| Pattern | Likely Format |
|---------|--------------|
| `360_to_{customer}_{date}.csv` | Standard 360 |
| `360pi_to_{customer}_rowbased_{date}.csv` | Row-Based 360 |
| `customer{name}_amazon_{date}.csv` | Amazon-Focused 360 |
| `Never-Be-Beat-{date}.csv` | NBB |
| `{customer}_revionics_online.{date}.psv` | Revionics Feed |

## Ambiguity Resolution

If a file matches multiple fingerprints (unlikely but possible):
1. Prefer the most specific match (Amazon-Focused > Row-Based > Standard)
2. Count confirming columns — more confirmations = higher confidence
3. If still ambiguous, report both possibilities and ask the user

## Customer Identification

The filename typically encodes the customer name:
- `360_to_academy2_` → Academy Sports
- `360pi_to_bbyca_` → Best Buy Canada
- `customerhomehardware_` → Home Hardware
- `Never-Be-Beat-` → Customer identified by product names (not in filename)

When multiple files from the same customer exist with different dates, note them as weekly snapshots for week-over-week analysis.

## Output Format

After detection, summarize each file as:

```
{filename}
  Format: {format_name}
  Customer: {inferred_customer}
  Rows: {row_count}
  Date range: {min_date} to {max_date}
  Products: {unique_product_count}
  Competitors/Retailers: {unique_competitor_count}
  Markets/Geo: {unique_market_count or "N/A"}
```
