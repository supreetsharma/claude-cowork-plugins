---
description: Generate research artifacts from a discovery session
allowed-tools: Read, Write, Glob, Grep
---

End the current discovery session and generate structured research artifacts. Analyze the conversation that just took place and produce a comprehensive debrief.

## Artifact Generation

Review the entire conversation from the most recent `/discover` session. Generate a markdown file with these sections:

### 1. Session Summary
- **Persona**: [Name], [Title] at [Company]
- **Date**: [Today's date]
- **Session type**: Problem discovery / Solution validation / JTBD exploration / Mixed
- **Duration**: Approximate based on conversation length
- **Session quality**: Rate 1-5 based on depth of insights uncovered

### 2. Key Quotes (5-8)
Extract the most revealing quotes from the persona. Choose quotes that:
- Reveal a genuine pain point with specificity
- Show emotional intensity (frustration, excitement, fear)
- Contain concrete evidence (numbers, frequency, workarounds)
- Surprise — things the PM might not have expected

Format each quote with context:
> "[Exact quote from persona]"
> — *Context: [What prompted this response]*

### 3. Jobs-to-be-Done Discovered
For each job uncovered, write a structured JTBD statement:

**Job [#]:**
> When [situation], I want to [motivation], so I can [desired outcome].

- **Functional job**: [The practical task]
- **Emotional job**: [How they want to feel]
- **Social job**: [How they want to be perceived]
- **Current solution**: [How they handle it today]
- **Satisfaction with current solution**: [1-5]

### 4. Pain Points Discovered

| # | Pain Point | Severity (1-5) | Frequency | Current Workaround | Evidence Quality |
|---|-----------|-----------------|-----------|-------------------|-----------------|
| 1 | [Description] | [Score] | [Daily/Weekly/etc] | [What they do today] | [Strong/Medium/Weak] |

### 5. Opportunity Scores

| Need | Importance (1-5) | Satisfaction (1-5) | Opportunity Score | Evidence |
|------|-------------------|--------------------|-------------------|----------|
| [Need] | [Score] | [Score] | [Calculated] | [Brief evidence] |

Highlight the top 3 opportunities (highest opportunity score).

### 6. Assumption Updates
For each assumption that was tested (explicitly or implicitly) during the session:

| Assumption | Before | After | Evidence | Confidence |
|-----------|--------|-------|----------|------------|
| [Assumption text] | [Stronger/Weaker/Same] | [Direction] | [What the persona said/did] | [Low/Medium/High] |

### 7. Surprises & Unexpected Insights
List 2-4 things that were surprising or counter-intuitive from the conversation. These are often the most valuable insights.

### 8. Follow-Up Questions
List 3-5 questions to explore in the next session — either with this persona or a different one. Prioritize questions that would:
- Test the most uncertain assumptions
- Explore the highest-opportunity needs in more depth
- Validate signals across different persona types

### 9. Recommended Next Session
Suggest which persona to interview next and why, based on what was learned:
- "Interview [Persona] to validate whether [finding] holds for [different context]"
- "Re-interview [Same persona] to go deeper on [topic that was surface-level]"

## File Output

Save the debrief to the workspace as: `discovery-debrief-[persona-first-name]-[date].md`

Example: `discovery-debrief-sarah-2026-02-23.md`

After saving, inform the user where the file was saved and offer to:
1. Update the research log with `/research-log`
2. Start another session with a different persona with `/discover`
3. Review the running research log with `/research-log themes`
