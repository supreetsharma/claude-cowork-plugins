# Opportunity Scoring

A framework for prioritizing discovered needs based on the gap between importance and satisfaction.

## The Opportunity Algorithm

**Opportunity Score = Importance + max(Importance - Satisfaction, 0)**

This formula (from Tony Ulwick's Outcome-Driven Innovation) highlights needs that are both important AND underserved.

| Importance (1-5) | Satisfaction (1-5) | Opportunity Score | Classification |
|-------------------|--------------------|--------------------|----------------|
| 5 | 1 | 9 | High opportunity |
| 5 | 3 | 7 | Moderate opportunity |
| 5 | 5 | 5 | Table stakes (must have, well-served) |
| 3 | 1 | 5 | Niche opportunity |
| 3 | 5 | 3 | Over-served (don't invest here) |
| 1 | 1 | 1 | Low priority |

## Scoring Guidelines

### Importance (1-5)
Rate based on interview evidence, not assumption.

- **5 — Critical**: Persona mentioned it unprompted. Described it with emotional language. It's tied to their core KPIs or job security.
- **4 — High**: Persona confirmed it's a significant pain when asked. Has active workarounds in place.
- **3 — Moderate**: Persona acknowledges it matters but it's not top-of-mind. No active workarounds.
- **2 — Low**: Persona recognizes it when described but hasn't felt it acutely. "Yeah, that would be nice."
- **1 — Minimal**: Persona doesn't really care about this. Mentioned it only when directly asked.

### Satisfaction (1-5)
Rate how well their current solution (including workarounds) addresses the need.

- **5 — Fully satisfied**: Current tools/processes handle this well. No frustration expressed.
- **4 — Mostly satisfied**: Works but with minor complaints. Not a switching trigger.
- **3 — Partially satisfied**: Works but with significant friction. Active workarounds needed.
- **2 — Poorly satisfied**: Current approach barely works. Source of regular frustration.
- **1 — Not satisfied**: No current solution. Completely manual, or they've given up trying.

## Opportunity Matrix

```
                    IMPORTANCE
                Low ◄─────────► High
         ┌──────────┬──────────┐
    High │ OVER-    │ TABLE    │
  S      │ SERVED   │ STAKES   │
  A      │          │          │
  T      │ Don't    │ Must     │
  I      │ invest   │ match    │
  S      ├──────────┼──────────┤
  F      │ LOW      │ HIGH     │
  A      │ PRIORITY │ OPPORT-  │
  C      │          │ UNITY    │
  T      │ Ignore   │ Invest   │
  I      │ for now  │ heavily  │
  O Low  └──────────┴──────────┘
  N
```

## Cross-Persona Opportunity Tracking

After multiple discovery sessions, aggregate opportunity scores:

| Need | Sarah | Marcus | Priya | James | Anika | David | Avg Score | Confidence |
|------|-------|--------|-------|-------|-------|-------|-----------|------------|
| [Need A] | 8 | 7 | 9 | 6 | - | 8 | 7.6 | High (5/6) |
| [Need B] | 5 | 9 | 7 | 3 | - | 6 | 6.0 | High (5/6) |
| [Need C] | - | - | - | - | 9 | - | 9.0 | Low (1/6) |

**Confidence** = how many personas you've tested this need with. A high score from one persona is an anecdote. A high score across 4+ is a pattern.

## Assumption Tracker

Every discovery session should update the assumption tracker:

| Assumption | Evidence For | Evidence Against | Confidence | Next Step |
|------------|-------------|-----------------|------------|-----------|
| "Category managers need real-time competitive alerts" | Sarah: missed a Mondelez price drop by 3 days | James: doesn't check digital tools regularly | Medium | Test with Priya and David |
| "MAP enforcement speed is the #1 brand protection pain" | Anika: described 10-30 day resolution cycle | (none yet) | Low | Need 2+ more brand protection personas |

### Confidence Levels
- **Low**: Evidence from 1 persona or mixed signals
- **Medium**: Consistent evidence from 2-3 personas
- **High**: Consistent evidence from 4+ personas with commitment signals
- **Validated**: Evidence + commitment signal (willing to pay, join beta, introduce to boss)

### Next Steps by Confidence
- **Low** → Run more problem interviews targeting this assumption
- **Medium** → Start solution interviews to test potential approaches
- **High** → Design and test specific solutions
- **Validated** → Build it
