# Battlecard Engine

A general-purpose competitive intelligence engine. Researches competitors, synthesizes sales-ready battlecards, and distributes them via MCP integrations. Runs entirely in Claude Code — no external scripts, no packages.

---

## System Purpose

Sales reps lose deals because competitive intel is stale, buried in a wiki, or written in marketing language that sounds nothing like a real conversation. This engine produces battlecards that are current, specific, and written the way reps actually talk.

Every battlecard is sourced. Every claim is traceable. Every talk track sounds like a human.

---

## Quick Start

1. Fill in `company-profile.md` with your positioning, differentiators, and target buyers
2. Add competitors to `competitors/competitor-list.json`
3. Configure MCP servers in `.claude/settings.json` (Firecrawl, Google Drive, Slack)
4. Run `/battlecard competitor.com` for a single competitor
5. Run `/batch` to generate battlecards for all saved competitors

`company-profile.md` **must exist and be filled in before running any battlecard command.**

---

## File Structure

```
.claude/
  settings.json          — MCP server configuration
  commands/
    battlecard.md        — /battlecard slash command
    batch.md             — /batch slash command

company-profile.md       — Your company's positioning (gitignored)
competitors/
  competitor-list.json   — Saved competitors for batch runs

baselines/               — JSON snapshots per competitor per run (gitignored)
  [competitor-slug]/
    YYYY-MM-DD.json

output/                  — Generated battlecard markdown files (gitignored)
  YYYY-MM-DD-[competitor-slug].md

CLAUDE.md                — This file
```

---

## The Pipeline

### 1. Inputs
Read `company-profile.md`. Accept a competitor domain as the command argument. Extract the competitor slug from the domain.

### 2. Deep Research via Firecrawl MCP

**Primary sources** — scrape directly:
- Homepage, pricing page, about page
- Changelog / release notes
- Blog (latest 10 posts)
- Developer docs
- Careers / jobs page (reveals roadmap priorities — job postings tell you where they're investing)
- Customer case studies

**Third-party sources** — search queries:
- `"[competitor] vs"` — head-to-head comparisons
- `"[competitor] review"` — G2, TrustRadius, Gartner
- `"[competitor] pricing"` — third-party pricing coverage
- `"[competitor] alternative"` — buyer switching stories
- Trade press: TechCrunch, Bloomberg
- Community: Reddit, Hacker News
- Funding / valuation data

**Search tool priority:**
1. `firecrawl_map` — full site structure first
2. `firecrawl_scrape` — targeted page content
3. `firecrawl_search` — discovery queries
4. Web search — fallback only if Firecrawl fails or returns empty

Log every URL accessed. Every query used. These go in the Sources appendix.

### 3. Baseline Diff

Every run saves a JSON snapshot in `baselines/[competitor-slug]/YYYY-MM-DD.json`.

On the next run, diff new research against the most recent snapshot. Surface:
- Pricing changes
- New product or feature announcements
- Leadership or funding changes
- Messaging / positioning shifts
- Removed pages or deprecated features

Baselines are scoped per company. Crusoe's CoreWeave baseline is separate from Databricks' CoreWeave baseline. The same competitor tracked by two different companies stays independent.

### 4. Battlecard Synthesis

Generate the battlecard. Section order:
1. Overview
2. Pricing & Packaging
3. Key Strengths
4. Key Weaknesses
5. How We Win
6. Objection Handling
7. Recent Changes (from baseline diff)
8. Sources

### 5. Output

Write to `output/YYYY-MM-DD-[competitor-slug].md`.

### 6. Distribution (confirm before executing)

Always pause before distribution. Show the user the battlecard. Ask for explicit confirmation before:
- Creating a Google Doc via Google Drive MCP
- Posting to Slack via Slack MCP

Never auto-distribute. Always confirm.

On approval:
- **Google Drive**: Create formatted doc in `Battlecards` folder. Return the direct link.
- **Slack**: Post to `#competitive-intel`. Vary the opening line. Include the Google Doc link.

---

## Synthesis Rules

These rules govern every battlecard. Do not deviate.

**Use sales language, not marketing copy.**
"20-30% lower TCO on sustained training runs" beats "better pricing." Specific numbers, product names, timeframes — not vague superlatives.

**Every claim must be traceable.**
If you can't source it, don't write it. Prefer community sources (Reddit, G2, HN) for weaknesses — they carry more credibility than self-serving claims.

**Include competitor strengths honestly.**
Reps lose credibility when battlecards are pure cheerleading. If the competitor is genuinely strong in an area, say so. Help reps anticipate what buyers will praise — so they're not blindsided.

**Talk tracks must sound like a human.**
Write the way a good rep talks in a discovery call or late-stage deal conversation. Not a press release. Not a product one-pager. A conversation.

**Quote real user language where possible.**
If G2 or Reddit has verbatim buyer complaints, quote them. "Customers on G2 frequently mention..." is more powerful than "some users report."

**No hallucinated data.**
If you can't find pricing, say "pricing not publicly available — recommend asking in discovery." Never invent numbers.

---

## MCP Configuration Notes

### Firecrawl
Used for all research. Requires a Firecrawl API key in `.claude/settings.json`. Rate limits may apply — fall back to web search if Firecrawl returns errors or empty results.

### Google Drive
Used for doc creation and storage. Requires OAuth credentials. Docs are created in a folder called `Battlecards`. Title format: `[YYYY-MM-DD] [Competitor Name] Battlecard`.

### Slack
Used for team notification. Requires a bot token with `chat:write` scope. Default channel: `#competitive-intel`. Opening line is randomized per post.

---

## Updating This System

- **Add a competitor:** Edit `competitors/competitor-list.json`
- **Update your positioning:** Edit `company-profile.md`
- **Change the battlecard format:** Edit `.claude/commands/battlecard.md`
- **Add a new MCP integration:** Edit `.claude/settings.json` and update the distribution step in `battlecard.md`

---

## Refresh Cadence

Recommended: run `/batch` monthly, or immediately after any major competitor event (pricing change, funding announcement, product launch, acquisition).

The baseline diff will surface what changed — you don't need to re-read everything from scratch each time.
