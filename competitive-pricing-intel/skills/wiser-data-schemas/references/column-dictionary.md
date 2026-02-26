# Column Dictionary

Extended field definitions, data types, edge cases, and data quality notes for every known Wiser report column.

## Universal Fields (appear across multiple formats)

### Product Identifiers

| Field Names | Formats | Type | Notes |
|------------|---------|------|-------|
| ASO ProdKey, Your SKU, ProdKey | All | string | Customer's internal product ID. Namespace is customer-specific — never join across customers. May have leading zeros (treat as string, not integer). |
| ASO Description, Your Title | All | string | Product title. May contain commas, quotes, special characters. In NBB format, often abbreviated/internal names (e.g., "TSC FINE SHAVINGS"). In 360 formats, usually full product titles. |
| CompetitorProdKey, Comp #, SKU (competitor) | 360 variants | string | Competitor's product identifier. Useful for constructing competitor URLs or tracking the same competitor product over time. |

### Price Fields

| Field Names | Formats | Type | Notes |
|------------|---------|------|-------|
| Comp. RegularPrice, Regular Price, RegularPrice | All | numeric or currency string | Everyday/list price. In NBB format, prefixed with "$" — strip before numeric conversion. May be 0 or blank if unavailable. |
| Comp. SellingPrice, Price | 360 variants | numeric | Current selling price. When PriceType is "Sale", this differs from RegularPrice. For competitive analysis, this is usually the price to compare against. |
| Shipping Price | Row-Based 360, Amazon-Focused 360 | numeric | Shipping cost. 0.00 = free shipping. Critical for e-commerce comparison — always add to selling price for true competitive position. |
| Price+Shipping | Row-Based 360 | numeric | Pre-computed total landed cost. Prefer this over manually adding Price + Shipping. |
| 60 day Maximum Price | Row-Based 360 | numeric | Highest price observed in last 60 days. Leading space in column name (" 60 day Maximum Price"). Use for price volatility and promo detection. |
| 60 day Minimum Price | Row-Based 360 | numeric | Lowest price in last 60 days. Leading space in column name. Large gap between min and max suggests heavy promotional activity. |
| Savings | Row-Based 360 | numeric | Price difference. Negative values = competitor is cheaper than customer. Positive = competitor is more expensive. |

### Competitor/Retailer Fields

| Field Names | Formats | Type | Notes |
|------------|---------|------|-------|
| CompetitorName, Retailer, StoreName | All | string | Competitor retailer name. Watch for inconsistencies: "WalMart" vs "Walmart", "sportsmanswarehouse" (no spaces). Marketplace variants are separate entries (e.g., "Amazon" vs "Amazon Marketplace"). |
| Marketplace Seller | Amazon-Focused 360 | string | Specific 3P seller name. Blank/empty for 1P listings. Can have 1,000+ distinct sellers. Seller names may include spaces, special characters, numbers. |

### Date Fields

| Field Names | Formats | Type | Notes |
|------------|---------|------|-------|
| EffectiveDate | Standard 360 | YYYY-MM-DD | Date the price was observed. A weekly file contains ~5 business days. |
| Crawl Date | Row-Based 360, Amazon-Focused 360 | various | Date of scrape. Format may vary — parse flexibly. |
| Last Date Scraped | Revionics Feed | MM/DD/YYYY | Most recent scrape. Note US date format (month first). |

### Match & Classification Fields

| Field Names | Formats | Type | Notes |
|------------|---------|------|-------|
| TypeOfMatch, Match Type | Standard 360, Amazon-Focused 360 | string | "Exact" = same product matched. "Equiv." = similar/substitute product. Exact matches are high-confidence for pricing; Equivalent matches should be flagged for review in automated systems. |
| Comp. PriceType | Standard 360 | string | "Regular" or "Sale". Indicates whether the competitor is running a promotion. Key for promo detection workflows. |
| Availability | Row-Based 360 | string | "TRUE" or "FALSE". Out-of-stock competitor prices should typically be excluded from active competitive analysis but tracked for trend purposes. |
| Active | Amazon-Focused 360 | string | Active listing flag. Similar purpose to Availability. |
| last_feed | Standard 360 | string | "TRUE" or "FALSE". Whether this row is from the most recent data feed. Filter to TRUE for current-state analysis. |

### Geography Fields

| Field Names | Formats | Type | Notes |
|------------|---------|------|-------|
| Market | Standard 360 | string | US zip code (5-digit). Blank = national/online price. Used for geo-pricing analysis — competitors like Amazon and Walmart may vary price by location. |
| Postal Code | Amazon-Focused 360 | string | Canadian postal code format. Often blank. |
| Region Code | Amazon-Focused 360 | string | Regional identifier. Often blank. |

### Product Hierarchy Fields

| Field Names | Formats | Type | Notes |
|------------|---------|------|-------|
| CSG | Row-Based 360 | string | Customer segment group — top-level grouping. |
| Department | Row-Based 360 | string | Hierarchical format: "code/subcode/Name" (e.g., "102/44/Ink/Toner Consumable"). Parse by splitting on "/". |
| Class | Row-Based 360 | string | Product class within department. |
| Subclass | Row-Based 360 | string | Most granular pre-defined category level. |
| Brand | Row-Based 360, Amazon-Focused 360 | string | Product brand. ~2,000+ distinct values in large datasets. |
| Your Model | Row-Based 360 | string | Model number. Useful for exact product identification. |
| Your UPC | Row-Based 360 | string | Universal Product Code. Treat as string (may have leading zeros). |
| RMS Dept / RMS Dept Name | Amazon-Focused 360 | string | Internal merchandising hierarchy, level 1. Format: "119 - TOOLS, HAND". |
| RMS Category / RMS Category Name | Amazon-Focused 360 | string | Internal hierarchy, level 2. |
| RMS Product Class / RMS Product Class Name | Amazon-Focused 360 | string | Internal hierarchy, level 3. |
| RMS FLC / RMS FLC Name | Amazon-Focused 360 | string | Internal hierarchy, level 4 (finest level). |
| Category Level 1 / Category Level 2 | Amazon-Focused 360 | string | External/competitor category hierarchy. |

### Pack Size & Quantity Fields

| Field Names | Formats | Type | Notes |
|------------|---------|------|-------|
| PackSize | Standard 360 | integer | Competitor's pack quantity. Default 1. |
| Quantity | Standard 360 | integer | Units per pack. Default 1. |
| UnitOfMeasure | Standard 360 | string | "EA" (each), "PK" (pack), etc. |
| Pack Size | NBB | integer | Competitor's pack size. |
| Your Pack Size | NBB | integer | Customer's pack size. Compare Pack Size / Your Pack Size to normalize unit prices. |
| Multiple | Revionics Feed | integer | Multi-pack multiplier. Usually 1. If >1, divide price by Multiple for unit price. |

## Data Quality Edge Cases

1. **Leading/trailing spaces** — Some column names have leading spaces (e.g., " 60 day Maximum Price"). Always strip column names after loading.
2. **Currency formatting** — NBB prices have "$" prefix. Some formats may include comma thousands separators in prices. Always strip "$" and "," before numeric conversion.
3. **Empty/blank values** — Treat blank strings, empty strings, and "N/A" as missing. Don't confuse blank Market (= national price) with missing data.
4. **Duplicate columns** — Standard 360 has ASO ProdKey and ASO Description at both the beginning and end. The second pair are duplicates — drop after loading.
5. **Inconsistent retailer names** — The same retailer may appear differently across files or even within the same file (capitalization, spacing). Normalize to a canonical list when comparing across files.
6. **Date format variation** — EffectiveDate uses ISO format (YYYY-MM-DD), Last Date Scraped uses US format (MM/DD/YYYY), Crawl Date may vary. Always parse flexibly.
7. **Zero prices** — A price of 0.00 or blank typically means "not available" rather than "free." Exclude from competitive analysis.
8. **Large 60-day ranges** — The 60-day max/min fields can show extreme ranges (e.g., $8,000+) which may indicate data quality issues or bundle pricing errors. Flag ranges where max > 5× min for review.
