---
description: Get prioritized pricing actions ranked by impact and urgency
allowed-tools: Read, Write, Edit, Bash(python3:*), Glob, Grep
argument-hint: [max-actions] [urgency-filter] [competitor-filter]
---

Synthesize all available competitive data into a prioritized list of pricing actions, ranked by estimated business impact and urgency.

## Step 1: Run Full Analytical Pipeline

Read the `wiser-data-schemas` skill and `pricing-analysis-frameworks` skill.

1. Scan and parse all Wiser data files in the workspace
2. Compute product-level price indices for all products and competitors
3. Run price-beat detection (identify all products where competitors undercut you)
4. If two weeks of data exist, run week-over-week change detection
5. If marketplace data exists, identify 1P vs. 3P dynamics

This step builds the analytical foundation. Do not generate reports yet — the output of this command is a single prioritized action list, not multiple reports.

## Step 2: Identify Candidate Actions

Scan the analytical results for actionable situations. Each situation becomes a candidate action:

### Defend Actions (respond to competitor aggression)
- Competitor dropped price on products where you're now overpriced (index >105)
- Competitor launched a new promotion on products in a key category
- Multiple competitors are below you on the same product (consensus pricing gap)
- A key competitor (Amazon, Walmart) moved to undercut you on high-visibility items

### Capture Actions (take margin where market allows)
- Products where you're significantly underpriced (index <90) relative to all competitors
- Products where you're slightly underpriced (index 90-98) with room for small increases
- Products where a competitor raised price, creating room for you to raise without losing position
- Categories where 3P sellers are pricing above you (you have headroom)

### Monitor Actions (watch but don't act yet)
- Competitor promo that's likely temporary — wait for it to end rather than matching
- Small price movements (<3%) that may be rounding or dynamic pricing noise
- New competitive entries with uncertain staying power

## Step 3: Score and Prioritize

For each candidate action, compute a priority score:

```
Priority Score = Impact Weight × Urgency Weight

Impact Weight:
- Number of SKUs affected: 1-5 SKUs = 1, 6-20 = 2, 21-50 = 3, 50+ = 4
- Average price gap: <3% = 1, 3-8% = 2, 8-15% = 3, >15% = 4
- Competitor importance: niche = 1, regional = 2, national = 3, Amazon/Walmart = 4

Urgency Weight:
- Immediate (competitor promo may expire, position deteriorating) = 3
- This cycle (should address in current weekly review) = 2
- Strategic (longer-term consideration) = 1
```

Sort all actions by Priority Score descending.

If `$1` is provided as max-actions count, limit the output to that many.
If `$2` filters by urgency (e.g., "immediate"), show only actions of that urgency.
If `$3` filters by competitor, show only actions related to that competitor.

## Step 4: Enrich Each Action

For the top actions, provide:

1. **What**: Clear directive — "Lower price on [X] [category] SKUs" or "Raise price on [Y] underpriced items"
2. **Why**: The competitive trigger — "Walmart dropped prices by avg 8% on fishing lures this week" or "You're 12% below all competitors on these 15 camping products"
3. **Products**: List the specific SKUs involved (top 5 by impact; full list in xlsx)
4. **Magnitude**: Average price change needed ($), number of SKUs, estimated total impact
5. **Urgency**: Immediate / This Cycle / Strategic, with rationale
6. **Action Type**: Defend / Capture / Monitor
7. **Recommended Price Targets**: For Defend actions, match or beat the competitor. For Capture actions, suggest a target index (e.g., move from index 88 to index 95).

## Step 5: Generate Output

Read the `report-templates` skill for the Next Best Actions template.

1. Create markdown action brief:
   - Grouped by urgency tier (Immediate → This Cycle → Strategic)
   - Each action numbered with What/Why/Magnitude/Urgency
   - Top 3-5 actions get detailed product callouts
2. Create xlsx workbook: Action List (all actions with scores), Action Detail (product-level for each action), Supporting Analysis (index data behind recommendations)
3. Save both files to the workspace

Present the markdown summary directly and provide the xlsx file link.
