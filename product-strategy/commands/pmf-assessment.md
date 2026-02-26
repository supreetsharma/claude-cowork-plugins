---
description: Assess product-market fit with qualitative and quantitative signals
argument-hint: [product-name]
allowed-tools: Read, Write, WebSearch, WebFetch
---

Conduct a product-market fit assessment for $ARGUMENTS.

Load the product-strategy skill and reference `references/product-market-fit.md` for detailed PMF frameworks.

Ask the user to provide any available data (accept whatever they have — not all data is required):
- Sean Ellis survey results (% "very disappointed")
- Retention cohort data (weekly or monthly)
- DAU/MAU ratio
- NPS score
- NRR or churn rate
- Organic/referral traffic percentage
- Customer interview themes or quotes
- Core engagement metrics

Produce a structured PMF assessment with these sections:

1. **PMF Stage** — Classify where the product sits: Problem-Solution Fit, Solution-Market Fit, Product-Market Fit, or Scale Readiness. Explain why.

2. **Signal Scorecard** — Rate each available signal as Strong PMF, Moderate, Weak, or Insufficient Data. Use a table format.

3. **Qualitative Analysis** — Synthesize customer feedback themes. Identify what customers love, what's missing, and what alternatives they'd consider.

4. **Quantitative Analysis** — Analyze retention curves, engagement metrics, and revenue signals. Compare against benchmarks for the product's category.

5. **Diagnosis** — Clear statement: "This product [has / is approaching / does not yet have] product-market fit because..."

6. **Recommended Actions** — Prioritized list of 3-5 actions to strengthen PMF. Be specific about what to test and how to measure.

7. **Pivot vs. Persevere Assessment** — If PMF is weak, evaluate whether to iterate on the current path or consider a pivot. Reference the pivot types framework.

Save the assessment as a markdown file named `pmf-assessment-[product-name].md`.
