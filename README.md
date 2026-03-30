# Battlecard Engine

A competitive intelligence engine that researches competitors, synthesizes sales-ready battlecards, and distributes them to your team. Runs entirely inside Claude Code — no external scripts, no packages.

## What it does

Sales reps lose deals when competitive intel is stale, buried in a wiki, or written in marketing language. This engine produces battlecards that are current, specific, and written the way reps actually talk.

Each battlecard includes:
- Pricing & packaging breakdown
- Honest competitor strengths (so reps aren't blindsided)
- Key weaknesses sourced from the competitor's own site
- Talk tracks for the most common objections
- A diff against the previous run to surface what changed
- Full source list with every URL accessed

## Requirements

- [Claude Code](https://claude.ai/code) with MCP support
- [Firecrawl](https://firecrawl.dev) API key (for web research)
- Google Drive MCP (optional, for doc creation)
- Slack MCP (optional, for team distribution)

## Setup

**1. Add your company profile**

Create `company-profile.md` in the project root with your positioning, differentiators, and target buyers. This file is required before running any battlecard command.

**2. Add competitors**

Edit `competitors/competitor-list.json`:

```json
[
  { "name": "Acme", "domain": "acme.com" },
  { "name": "Globex", "domain": "globex.com" }
]
```

**3. Configure MCP servers**

Add your API keys to `.claude/settings.json`:
- Firecrawl: required for all research
- Google Drive: optional, for creating docs
- Slack: optional, for posting to `#competitive-intel`

## Usage

**Single competitor:**
```
/battlecard competitor.com
```

**All saved competitors:**
```
/batch
```

**Diff-only (what changed since last run):**
```
/batch --diff-only
```

## How it works

1. **Research** — Firecrawl maps and scrapes the competitor's site (homepage, pricing, changelog, blog, docs, careers, case studies)
2. **Baseline diff** — compares today's findings against the last saved snapshot in `baselines/`
3. **Synthesis** — generates the battlecard in sales language, with every claim sourced
4. **Output** — writes to `output/YYYY-MM-DD-[competitor-slug].md`
5. **Distribution** — after your confirmation, creates a Google Doc and posts to Slack

Distribution always requires explicit confirmation. Nothing is sent automatically.

## File structure

```
.claude/
  settings.json              — MCP server configuration
  commands/
    battlecard.md            — /battlecard command definition
    batch.md                 — /batch command definition

company-profile.md           — Your positioning (gitignored)
competitors/
  competitor-list.json       — Saved competitors for batch runs

baselines/                   — JSON snapshots per competitor (gitignored)
  [competitor-slug]/
    YYYY-MM-DD.json

output/                      — Generated battlecards (gitignored)
  YYYY-MM-DD-[competitor-slug].md

CLAUDE.md                    — Full system documentation
README.md                    — This file
```

## Refresh cadence

Run `/batch` monthly, or immediately after a major competitor event — pricing change, funding announcement, product launch, acquisition. The baseline diff surfaces what changed so you don't re-read everything from scratch.
