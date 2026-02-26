---
name: discovery-methodology
description: >
  This skill should be used when the user asks about "discovery methods",
  "how to run a discovery session", "interview techniques", "Jobs to be Done",
  "JTBD", "opportunity scoring", "assumption testing", "the Mom Test", or
  needs guidance on structuring product discovery research and synthesis.
version: 0.1.0
---

# Product Discovery Methodology

Frameworks and best practices for running effective product discovery — from problem interviews through solution validation and research synthesis.

## Core Principles

1. **Talk about their life, not your idea.** (The Mom Test) — Ask about concrete past behavior, not hypothetical futures. "Tell me about the last time you dealt with a pricing discrepancy" beats "Would you use an automated alert system?"

2. **Seek evidence over opinion.** — "That would be useful" is an opinion. "I spent 4 hours last Tuesday doing that manually" is evidence. Push for specifics: when, how often, how painful, what did you do instead.

3. **Separate problem space from solution space.** — Spend at least 60% of discovery time understanding the problem before testing solutions. The most common discovery mistake is jumping to solutions too early.

4. **Triangulate across personas.** — One persona's pain point is an anecdote. Three personas' pain point is a pattern. Use the research log to track convergence and divergence.

5. **Update assumptions explicitly.** — Every discovery session should strengthen or weaken at least one assumption. If it doesn't, the questions weren't specific enough.

## Interview Frameworks

### Problem Interview (The Mom Test)
Use for early-stage exploration when you're trying to understand the problem space.

**Structure:**
- Open with context: "Tell me about your role and what a typical week looks like"
- Explore workflows: "Walk me through how you [do the thing] today"
- Find pain: "What's the hardest part of that?" / "If you could wave a magic wand..."
- Quantify: "How often does that happen?" / "How much time does that take?"
- Understand alternatives: "How do you handle that today?" / "Have you tried to solve this?"
- Get commitment signals: "Would you be willing to try a beta?" / "Who else should I talk to?"

**Rules:**
- Never pitch. Ask questions.
- When they describe a problem, ask "Can you give me a specific example?"
- When they say "it would be nice to have X," ask "Tell me about the last time you needed X"
- If they go on a tangent, let them — tangents often reveal the real pain

### Solution Interview
Use when you have a concept, prototype, or feature idea to validate.

**Structure:**
- Recap their problem (from previous discovery): "Last time we talked about [pain point]. Is that still accurate?"
- Present the concept simply: describe it in 2-3 sentences, no jargon
- Observe their reaction: enthusiasm, confusion, indifference, skepticism
- Dig into the reaction: "What about that resonated?" / "What concerns you?"
- Test the value proposition: "How would this change your workflow?"
- Test willingness to pay/adopt: "What would you trade off to get this?" / "What would need to be true for you to switch?"
- Identify blockers: "What would prevent you from using this?"

**Rules:**
- Present concepts, not finished features — leave room for them to shape it
- Watch body language and tone, not just words
- "That's interesting" is not validation. "I would cancel my Profitero contract for that" is validation
- Test the hardest assumption first

### Jobs-to-be-Done Interview
Use to uncover the underlying motivation behind behavior.

**Structure:**
- **Situation**: "What was going on when you first started looking for [solution]?"
- **Motivation**: "What were you hoping to achieve?"
- **Outcome**: "What does success look like? How would you know it's working?"
- **Barriers**: "What's gotten in the way of achieving that?"
- **Push/pull factors**: "What pushed you away from your old approach?" / "What pulled you toward the new one?"
- **Anxieties**: "What worried you about making the switch?"
- **Habits**: "What habits or routines would you have to change?"

**Output format — JTBD Statement:**
> When [situation], I want to [motivation], so I can [desired outcome].

## Synthesis Frameworks

Detailed templates are in the references directory:

- `references/mom-test-principles.md` — Extended principles and anti-patterns
- `references/jtbd-framework.md` — Full JTBD framework with examples
- `references/opportunity-scoring.md` — Opportunity-importance-satisfaction scoring method
