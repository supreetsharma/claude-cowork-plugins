# Product Strategy Plugin

A comprehensive product strategy toolkit for Claude. Covers market analysis & positioning, go-to-market planning, product-market fit assessment, and growth modeling — with autonomous agents for critique and research, plus automatic framework suggestions and assumption tracking.

## Components

### Skill: Product Strategy

On-demand domain expertise across four strategy areas. Loads automatically when you ask about positioning, GTM, PMF, growth, pricing, competitive analysis, or related topics. Includes detailed reference guides for deep dives.

### Commands

| Command | Description |
|---------|-------------|
| `/positioning-canvas [product]` | Build a positioning canvas using April Dunford's methodology |
| `/gtm-plan [product]` | Create a full go-to-market plan with pricing, channels, and launch timeline |
| `/pmf-assessment [product]` | Assess product-market fit with qualitative and quantitative signals |
| `/growth-model [product]` | Design a growth model with North Star metric, growth loops, and experiment backlog |

### Agents

| Agent | Description |
|-------|-------------|
| **Strategy Critic** | Pressure-tests strategy documents across six dimensions: assumptions, customer reality, competitive blind spots, execution feasibility, internal consistency, and missing perspectives |
| **Market Researcher** | Autonomous deep-dive research on markets, competitors, and industry trends. Produces structured research briefs |

### Hooks

| Hook | Trigger | Description |
|------|---------|-------------|
| Framework Suggester | After every response | When a strategy question is answered without a structured framework, suggests the most relevant one |
| Assumption Tracker | After every response | Scans strategy output for unstated assumptions and flags them with validation suggestions |

## Setup

No configuration required. The plugin works out of the box with Claude's built-in capabilities and web search.

### Optional Enhancements

Connect external tools to pull real data into strategy analyses. See `CONNECTORS.md` for details on supported tool categories.

## Usage

**Ask strategy questions naturally** — the skill loads automatically:
- "How should we position our product against Competitor X?"
- "What pricing model makes sense for a B2B SaaS with $10K ACV?"
- "Do we have product-market fit?"

**Use commands for structured deliverables:**
- `/positioning-canvas Acme Analytics`
- `/gtm-plan Acme Analytics v2.0`
- `/pmf-assessment Acme Analytics`
- `/growth-model Acme Analytics`

**Trigger agents for specialized tasks:**
- "Poke holes in this positioning canvas" → Strategy Critic
- "Research the market for AI-powered analytics tools" → Market Researcher

## Frameworks Included

- Positioning Canvas (April Dunford)
- TAM/SAM/SOM market sizing
- Jobs-to-be-Done (JTBD)
- 7 Powers / Competitive Moats (Hamilton Helmer)
- GTM Motion selection (PLG, SLG, CLG, Hybrid)
- Value-based pricing architecture
- Sean Ellis Test
- Retention cohort analysis
- Pivot vs. Persevere framework
- North Star Metric design
- Growth loop mapping
- ICE experiment prioritization
- Unit economics (LTV/CAC)
