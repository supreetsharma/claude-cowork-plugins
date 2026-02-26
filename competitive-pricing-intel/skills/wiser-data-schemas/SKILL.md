---
name: wiser-data-schemas
description: >
  This skill should be used when the user asks to "parse Wiser data",
  "read a pricing report", "load competitive data", "analyze a 360 report",
  "open a price file", "check data format", or needs to understand
  the structure of any Wiser Competitive Pricing Intel data export.
  Also triggers when any command needs to auto-detect and parse files
  in the workspace.
version: 0.1.0
---

# Wiser Data Schemas

Parse and interpret Wiser Competitive Pricing Intel data exports. These files come in multiple format families and variants. Always auto-detect the format before parsing.

## Format Detection

Read the first line (header row) of each .csv or .psv file. Classify using these fingerprints:

1. **Standard 360** — Header contains `EffectiveDate` AND `CompetitorName` AND `Market` AND `Comp. RegularPrice`
2. **Row-Based 360** — Header contains `CSG` AND `Department` AND `Class` AND `Subclass` AND `Shipping Price`
3. **Amazon-Focused 360** — Header contains `RMS Dept` AND `Marketplace Seller` AND `Comp #`
4. **Never-Be-Beat (NBB)** — Header contains `Your SKU` AND `Your Title` AND `Retailer` AND `Regular Price` AND `Pack Size` AND `Your Pack Size` (exactly 6 columns)
5. **Revionics Feed** — File extension is `.psv` AND header contains `ProdKey|Last Date Scraped|StoreName|RegularPrice|Multiple`

If a file doesn't match any fingerprint, report it as "unrecognized format" and show the header for the user to clarify.

## Format Family: 360 Competitive Reports

The core competitive pricing feed. Each row is a price observation for one competitor on one product. A single product can have many rows (one per competitor, per market/geo, per scrape date).

### Variant: Standard 360

Typical filename pattern: `360_to_{customer}_{YYYYMMDD}.csv`

| Column | Type | Description |
|--------|------|-------------|
| EffectiveDate | date (YYYY-MM-DD) | Date the price was scraped |
| ASO ProdKey | string | Customer's internal product identifier |
| ASO Description | string | Product title/description |
| CompetitorName | string | Retailer or competitor name |
| Market | string | Zip code for geo-pricing; blank = national/online |
| CompetitorProdKey | string | Competitor's product ID |
| Comp. RegularPrice | numeric | Competitor's everyday/list price |
| Comp. SellingPrice | numeric | Competitor's current selling price (may differ during promos) |
| Comp. PriceType | string | "Regular" or "Sale" |
| PackSize | integer | Competitor's pack quantity |
| Quantity | integer | Units in package |
| UnitOfMeasure | string | "EA", "PK", etc. |
| TypeOfMatch | string | "Exact" or "Equiv." |
| Comp. URL | URL | Direct link to competitor product page |
| ASO ProdKey (dup) | string | Duplicate of column 1 — ignore or drop |
| ASO Description (dup) | string | Duplicate of column 2 — ignore or drop |
| last_feed | boolean | TRUE/FALSE — whether this is the latest feed |

**Parsing notes:**
- CSV with commas inside quoted fields — always use a proper CSV parser (Python `csv` module or `pandas.read_csv`)
- Columns 14 and 15 are duplicates of columns 1 and 2 — drop them after loading
- Market field may be blank for online-only competitors
- A weekly file typically contains 5 business days of EffectiveDates

### Variant: Row-Based 360

Typical filename pattern: `360pi_to_{customer}_rowbased_{YYYYMMDD}.csv`

| Column | Type | Description |
|--------|------|-------------|
| Your SKU | string | Customer's product ID |
| Your Title | string | Product title |
| CSG | string | Customer segment group |
| Department | string | Hierarchical code (e.g., "102/44/Ink/Toner Consumable") |
| Class | string | Product class within department |
| Subclass | string | Product subclass |
| Brand | string | Product brand |
| Your Model | string | Model number |
| Your UPC | string | UPC barcode |
| Retailer | string | Competitor retailer name |
| Regular Price | numeric | Competitor's regular/list price |
| Price | numeric | Competitor's current selling price |
| Shipping Price | numeric | Shipping cost (critical for total landed cost) |
| Price+Shipping | numeric | Total competitive price including shipping |
| 60 day Maximum Price | numeric | Highest price seen in last 60 days |
| 60 day Minimum Price | numeric | Lowest price seen in last 60 days |
| Savings | numeric | Difference (negative = competitor is cheaper) |
| Availability | string | "TRUE" or "FALSE" |
| Add On | string | "TRUE"/"FALSE" — add-on item flag |
| Crawl Date | date | Date of price scrape |
| ShopCA Bundle Flag | string | Bundle indicator |
| AMZ Shipping MSG | string | Amazon-specific shipping message |
| URL | URL | Competitor product page |
| product id path Name | string | Competitor's product path/category |

**Key differences from Standard 360:**
- Pre-structured product hierarchy (Department/Class/Subclass) — no need to infer categories
- Shipping dimension — use Price+Shipping for true competitive comparison
- 60-day historical price range — use for promo detection and price volatility analysis
- Availability flag — filter out-of-stock competitors from active analysis
- Distinguishes marketplace (e.g., "Amazon Marketplace" vs. "Amazon") in Retailer field

### Variant: Amazon-Focused 360

Typical filename pattern: `customer{name}_amazon_{YYYYMMDD}.csv`

| Column | Type | Description |
|--------|------|-------------|
| RMS Dept | string | Internal dept code |
| RMS Dept Name | string | Dept name (e.g., "119 - TOOLS, HAND") |
| RMS Category | string | Internal category code |
| RMS Category Name | string | Category name |
| RMS Product Class | string | Internal class code |
| RMS Product Class Name | string | Class name |
| RMS FLC | string | Internal FLC code |
| RMS FLC Name | string | FLC name |
| Your SKU | string | Customer's product ID |
| Your Title | string | Product title |
| Retailer | string | "Amazon Canada", "Amazon Canada Marketplace", etc. |
| Marketplace Seller | string | Specific 3P seller name (blank for 1P) |
| Brand | string | Product brand |
| Category Level 1 | string | Broad category |
| Category Level 2 | string | Sub-category |
| Postal Code | string | Geo identifier (may be blank) |
| Regular Price | numeric | Regular price |
| Price | numeric | Current selling price |
| Shipping Price | numeric | Shipping cost |
| Crawl Date | date | Scrape date |
| Active | string | Active listing flag |
| Comp # | string | Competitor reference number |
| SKU | string | Competitor's SKU |
| Region Code | string | Regional identifier |
| URL | URL | Product page |
| Match Type | string | "Exact" or "Equiv." |

**Key differences:**
- Deep internal merchandising hierarchy (RMS Dept → Category → Product Class → FLC)
- Marketplace Seller field distinguishes 1P (blank seller) from 3P (named seller) — critical for channel analysis
- Focused on Amazon ecosystem — typically only 2 "retailers" (Amazon 1P and Amazon Marketplace) but potentially 1,000+ individual 3P sellers
- Dual category system: internal RMS hierarchy AND external Category Level 1/2

## Format Family: Never-Be-Beat (NBB) Reports

Small, focused datasets for price-leadership compliance programs.

Typical filename pattern: `Never-Be-Beat-{YYYY_MM_DD_HH_MM_SS}.csv`

| Column | Type | Description |
|--------|------|-------------|
| Your SKU | string | Customer's product ID |
| Your Title | string | Product name (often abbreviated/internal) |
| Retailer | string | Competitor retailer name |
| Regular Price | currency string | Price with "$" prefix (e.g., "$5.79") |
| Pack Size | integer | Competitor's pack size |
| Your Pack Size | integer | Customer's pack size |

**Parsing notes:**
- Regular Price is a currency-formatted string — strip "$" and "," before converting to float
- Compare pack-adjusted unit prices: `price / pack_size`
- Typical scale: ~50 SKUs × ~30 retailers = ~700 rows
- The entire purpose is exception detection: find where any retailer beats your price

## Format Family: Downstream Integration Feeds

### Revionics Feed

Typical filename pattern: `{customer}_revionics_online.{MMDDYY}.psv`

| Column | Type | Description |
|--------|------|-------------|
| ProdKey | string | Customer's product ID (shared namespace with Standard 360) |
| Last Date Scraped | date (MM/DD/YYYY) | Most recent scrape date |
| StoreName | string | Competitor name |
| RegularPrice | numeric | Competitor's price |
| Multiple | integer | Multi-pack multiplier (usually 1) |

**Parsing notes:**
- Pipe-delimited (|) — use `sep='|'` in pandas or split on `|`
- Only 5 fields — this is the minimum viable feed for a price optimization engine
- ProdKey aligns with the corresponding 360 report for the same customer
- Multiple field: if >1, the price is for a multi-pack; divide by Multiple for unit price

## Cross-Format Awareness

- Each customer has their own product key namespace — never join across customers
- When two files of the same format exist with different dates, they are consecutive weekly snapshots — join on product + competitor (+ market where applicable) for week-over-week analysis
- The Revionics feed and Standard 360 for the same customer share ProdKey and competitor names — the Revionics feed is a simplified extract of the 360 data
- Marketplace retailers (e.g., "Amazon Marketplace", "Best Buy Canada Marketplace") are distinct from their 1P counterparts ("Amazon", "Best Buy Canada")

## Additional Resources

- **`references/column-dictionary.md`** — Extended field definitions with edge cases and data quality notes
- **`references/parsing-patterns.md`** — Ready-to-use Python/pandas code for each format
- **`references/format-detection.md`** — Detailed header fingerprinting logic and ambiguity resolution
