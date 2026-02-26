# Excel Template Specifications

Detailed column layouts, data types, and formatting rules for each workbook output.

## Common Formatting Standards

### Header Row (Row 1)
- Bold, white text on dark blue (#1E3A5F) background
- Font: Calibri 11pt
- Freeze panes: row 1 frozen on all sheets
- Auto-filter enabled on all columns

### Data Rows
- Font: Calibri 10pt
- Alternating row colors: white / light gray (#F8FAFC)
- Wrap text: OFF (use truncation for long descriptions)

### Column Types and Formats

| Data Type | Excel Format | Width | Alignment |
|-----------|-------------|-------|-----------|
| Product Key/SKU | Text (@ format) | 15 | Left |
| Product Title | Text, truncated | 40 | Left |
| Competitor Name | Text | 25 | Left |
| Price (currency) | $#,##0.00 | 12 | Right |
| Price Index | #,##0.0 | 10 | Center |
| Percentage | 0.0% | 10 | Center |
| Count | #,##0 | 10 | Center |
| Date | YYYY-MM-DD | 12 | Center |
| Status (Pass/Fail) | Text | 10 | Center |
| URL | Hyperlink | 20 | Left |

### Conditional Formatting — Price Index

Apply to all columns containing price index values:

| Range | Background | Font Color |
|-------|-----------|------------|
| < 90 | #DCFCE7 (light green) | #166534 (dark green) |
| 90–95 | #F0FDF4 (very light green) | #166534 |
| 95–105 | No fill | Default |
| 105–110 | #FEF9C3 (light yellow) | #854D0E (dark yellow) |
| 110–115 | #FEE2E2 (light red) | #991B1B (dark red) |
| > 115 | #DC2626 (red) | #FFFFFF (white) |

### Conditional Formatting — Price Changes

| Condition | Background | Font Color |
|-----------|-----------|------------|
| Price decrease (negative) | #DCFCE7 | #166534 |
| Price increase (positive) | #FEE2E2 | #991B1B |
| No change (zero) | No fill | Default |

### Conditional Formatting — Pass/Fail

| Value | Background | Font Color |
|-------|-----------|------------|
| PASS | #DCFCE7 | #166534 |
| FAIL | #FEE2E2 | #991B1B |

## Workbook: Weekly Price Review

### Sheet: Summary

| Column | Header | Type | Notes |
|--------|--------|------|-------|
| A | Competitor | Text | One row per competitor + "Market Average" row |
| B | Products Matched | Count | Number of products with match to this competitor |
| C | Avg Index | Index | Average price index vs. this competitor |
| D | Median Index | Index | Median price index |
| E | % Below Market (<95) | Percentage | Products where you're cheaper |
| F | % At Market (95-105) | Percentage | Products at parity |
| G | % Above Market (>105) | Percentage | Products where you're more expensive |
| H | WoW Index Change | Index (+/-) | Change from prior week (if available) |

### Sheet: Product Detail

| Column | Header | Type |
|--------|--------|------|
| A | Product Key | SKU |
| B | Product Title | Title |
| C | Category | Text |
| D | Competitor | Text |
| E | Market/Zip | Text |
| F | Your Price | Currency |
| G | Competitor Regular Price | Currency |
| H | Competitor Selling Price | Currency |
| I | Price Index | Index |
| J | Match Type | Text |
| K | Price Type | Text |
| L | Availability | Text |
| M | Competitor URL | URL |

Sort: by Price Index descending (most overpriced first).

### Sheet: Exceptions

Same columns as Product Detail, filtered to index >110 or <90.
Additional column: "Exception Type" = "Overpriced" or "Underpriced".
Sort: by absolute index deviation from 100, descending.

### Sheet: Promo Tracker

| Column | Header | Type |
|--------|--------|------|
| A | Product Key | SKU |
| B | Product Title | Title |
| C | Competitor | Text |
| D | Regular Price | Currency |
| E | Sale Price | Currency |
| F | Promo Depth (%) | Percentage |
| G | Price Type | Text |
| H | WoW Change | Text ("New Promo", "Continuing", "Ended") |

### Sheet: Category Roll-Up

Pivot table layout:
- Rows: Category names
- Columns: Competitor names
- Values: Average price index
- Include row/column totals

## Workbook: Price Beat Compliance

### Sheet: Compliance Summary

| Column | Header | Type |
|--------|--------|------|
| A | SKU | SKU |
| B | Title | Title |
| C | Status | Pass/Fail |
| D | Your Price | Currency |
| E | Lowest Competitor Price | Currency |
| F | Lowest Competitor | Text |
| G | Gap ($) | Currency |
| H | Gap (%) | Percentage |
| I | Recommended Price | Currency |
| J | # Competitors Beating You | Count |

Sort: FAIL items first, sorted by Gap (%) descending.

### Sheet: Violations Detail

| Column | Header | Type |
|--------|--------|------|
| A | SKU | SKU |
| B | Title | Title |
| C | Beating Retailer | Text |
| D | Seller Type | Text (1P/3P) |
| E | Their Price | Currency |
| F | Your Price | Currency |
| G | Unit Price (theirs) | Currency |
| H | Unit Price (yours) | Currency |
| I | Gap ($) | Currency |
| J | Gap (%) | Percentage |

One row per SKU-retailer violation pair.

## Workbook: Competitor Watch

### Sheet: Change Summary

| Column | Header | Type |
|--------|--------|------|
| A | Competitor | Text |
| B | Total Changes | Count |
| C | Price Decreases | Count |
| D | Price Increases | Count |
| E | New Promos | Count |
| F | Ended Promos | Count |
| G | Avg Change ($) | Currency |
| H | Avg Change (%) | Percentage |

### Sheet: All Changes

| Column | Header | Type |
|--------|--------|------|
| A | Product Key | SKU |
| B | Product Title | Title |
| C | Category | Text |
| D | Competitor | Text |
| E | Week 1 Price | Currency |
| F | Week 2 Price | Currency |
| G | Change ($) | Currency |
| H | Change (%) | Percentage |
| I | Change Type | Text (aggressive/retreating/promo/structural) |

## Workbook: Pricing Opportunities

### Sheet: Opportunity Summary

| Column | Header | Type |
|--------|--------|------|
| A | Opportunity Type | Text |
| B | SKU Count | Count |
| C | Avg Index Gap | Index |
| D | Avg Price Gap ($) | Currency |
| E | Est. Annualized Impact ($) | Currency |
| F | Ease of Execution | Text (Easy/Medium/Hard) |
| G | Priority Score | Number |

### Sheet: [One per opportunity type]

| Column | Header | Type |
|--------|--------|------|
| A | Product Key | SKU |
| B | Product Title | Title |
| C | Category | Text |
| D | Current Price | Currency |
| E | Target Price | Currency |
| F | Price Change | Currency |
| G | Current Index | Index |
| H | Target Index | Index |
| I | Competitor Reference | Text |
| J | Est. Impact ($) | Currency |

## Implementation Note

When creating workbooks in Python, use `openpyxl` for formatting control:

```python
from openpyxl import Workbook
from openpyxl.styles import Font, PatternFill, Alignment, numbers
from openpyxl.formatting.rule import CellIsRule
from openpyxl.utils import get_column_letter

# Header style
header_font = Font(name='Calibri', size=11, bold=True, color='FFFFFF')
header_fill = PatternFill(start_color='1E3A5F', end_color='1E3A5F', fill_type='solid')

# Apply to header row
for cell in ws[1]:
    cell.font = header_font
    cell.fill = header_fill
    cell.alignment = Alignment(horizontal='center')

# Freeze panes
ws.freeze_panes = 'A2'

# Auto-filter
ws.auto_filter.ref = ws.dimensions
```
