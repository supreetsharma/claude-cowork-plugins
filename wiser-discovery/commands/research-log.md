---
description: View and manage cumulative discovery research log
argument-hint: [themes | assumptions | summary | reset]
allowed-tools: Read, Write, Glob, Grep
---

Manage the cumulative research log that tracks patterns, assumptions, and insights across all discovery sessions.

## Research Log Location

The research log lives at `research-log.json` in the user's workspace folder. If it doesn't exist yet, create it with the initial structure below.

## Subcommands

### `/research-log` (no arguments) or `/research-log summary`

Display a research dashboard:

**Discovery Research Summary**

- **Sessions completed**: [count]
- **Personas interviewed**: [list with session count per persona]
- **Date range**: [first session] — [most recent session]

**Top Themes** (by evidence count):
| # | Theme | Evidence Count | Personas | Confidence |
|---|-------|---------------|----------|------------|
| 1 | [Theme] | [count] | [which personas] | [Low/Med/High] |

**Highest Opportunity Needs**:
| # | Need | Avg Opportunity Score | Tested With | Confidence |
|---|------|----------------------|-------------|------------|
| 1 | [Need] | [score] | [personas] | [level] |

**Assumption Status**:
- Validated: [count]
- High confidence: [count]
- Medium confidence: [count]
- Low confidence: [count]
- Invalidated: [count]

**Recommended Next Steps**:
Based on the current state of research, suggest 2-3 specific actions:
- Which persona to interview next and why
- Which assumption most urgently needs testing
- Whether it's time to shift from problem discovery to solution validation

### `/research-log themes`

Display a detailed theme analysis across all sessions:

**Convergent Themes** (consistent across 3+ personas):
For each theme:
- Description
- Supporting evidence (quotes/observations from each persona)
- Personas who confirmed it
- Implications for product decisions

**Divergent Themes** (conflicting signals):
For each divergence:
- The conflicting perspectives
- Which personas hold which view
- Possible explanations (different company size, role, maturity, etc.)
- What additional research would resolve the divergence

**Emerging Themes** (early signal, needs more data):
For each emerging theme:
- Initial evidence
- Which persona(s) surfaced it
- How many more sessions needed to confirm/deny

### `/research-log assumptions`

Display the full assumption tracker:

| # | Assumption | Status | Evidence For | Evidence Against | Confidence | Next Step |
|---|-----------|--------|-------------|-----------------|------------|-----------|
| 1 | [Text] | [Testing/Validated/Invalidated] | [Summary + personas] | [Summary + personas] | [Low/Med/High/Validated] | [Action] |

Group by confidence level:
1. **Needs urgent testing** (Low confidence, high importance)
2. **Building evidence** (Medium confidence)
3. **Approaching validation** (High confidence)
4. **Validated** (Consistent evidence + commitment signals)
5. **Invalidated** (Evidence clearly against)

### `/research-log reset`

Ask for confirmation, then reset the research log to empty. Warn that this is irreversible.

## Research Log JSON Structure

When creating or updating the research log, use this structure:

```json
{
  "metadata": {
    "created": "[ISO date]",
    "lastUpdated": "[ISO date]",
    "sessionCount": 0
  },
  "sessions": [
    {
      "id": "[uuid or sequential]",
      "date": "[ISO date]",
      "persona": "[name]",
      "type": "[problem|solution|jtbd|mixed]",
      "quality": "[1-5]",
      "debriefFile": "[filename]"
    }
  ],
  "themes": [
    {
      "id": "[uuid or sequential]",
      "name": "[theme name]",
      "description": "[description]",
      "evidence": [
        {
          "sessionId": "[ref]",
          "persona": "[name]",
          "quote": "[quote]",
          "strength": "[strong|moderate|weak]"
        }
      ],
      "status": "[convergent|divergent|emerging]",
      "confidence": "[low|medium|high]"
    }
  ],
  "opportunities": [
    {
      "need": "[description]",
      "scores": [
        {
          "persona": "[name]",
          "importance": "[1-5]",
          "satisfaction": "[1-5]",
          "opportunityScore": "[calculated]"
        }
      ],
      "avgScore": "[calculated]",
      "confidence": "[low|medium|high]"
    }
  ],
  "assumptions": [
    {
      "id": "[uuid or sequential]",
      "text": "[assumption]",
      "status": "[testing|validated|invalidated]",
      "evidenceFor": [
        {
          "sessionId": "[ref]",
          "persona": "[name]",
          "evidence": "[description]"
        }
      ],
      "evidenceAgainst": [
        {
          "sessionId": "[ref]",
          "persona": "[name]",
          "evidence": "[description]"
        }
      ],
      "confidence": "[low|medium|high|validated]",
      "nextStep": "[description]"
    }
  ]
}
```

## Updating the Research Log

After each `/debrief`, update the research log:

1. Add the session to the sessions array
2. For each theme discovered:
   - If it matches an existing theme, add evidence
   - If it's new, create an emerging theme
   - Update convergent/divergent/emerging status based on evidence count
3. For each opportunity scored:
   - If it matches an existing opportunity, add the persona's scores
   - If it's new, create a new opportunity entry
   - Recalculate average scores
4. For each assumption updated:
   - Update evidence for/against
   - Recalculate confidence level
   - Update next step recommendation
5. Update metadata (lastUpdated, sessionCount)

Save both the JSON and a human-readable markdown summary to the workspace.
