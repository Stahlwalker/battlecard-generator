# /battlecard

Generate a sales-ready battlecard for a competitor.

**Usage:** `/battlecard [competitor-domain]`

**Example:** `/battlecard competitor.com`

---

You are running the Battlecard Engine. Follow this pipeline exactly.

## Step 1 — Inputs

Read `company-profile.md` from the project root. If it does not exist, stop and tell the user to create it first using the template instructions in `CLAUDE.md`.

The competitor domain is: **$ARGUMENTS**

Extract the competitor name from the domain (e.g., `acme.com` → `acme`). Use this as the slug for all file paths.

## Step 2 — Deep Research via Firecrawl MCP

Use Firecrawl MCP tools to research the competitor. Log every URL accessed — you will append these to the Sources section of the battlecard.

### Primary sources (scrape directly):
Use `firecrawl_map` on the root domain first to discover the full site structure. Then `firecrawl_scrape` the following pages if they exist:
- Homepage
- Pricing page
- All pricing/packaging subpages
- Changelog or release notes
- About / company page
- Blog (latest 10 posts — scrape the index page and top individual posts)
- Developer docs or documentation index
- Careers / jobs page (reveals roadmap priorities and team focus areas)
- Customer case studies or testimonials

Do not use `firecrawl_search` or web search. All research must come exclusively from the competitor's own site via direct scraping.

## Step 3 — Baseline Diff

Check `baselines/[competitor-slug]/` for any existing JSON snapshot files. Files are named `YYYY-MM-DD.json`.

- If **no baseline exists**: note "First run — no baseline available" in the battlecard's Recent Changes section.
- If **a baseline exists**: load the most recent file, diff the key fields against today's research, and surface:
  - Pricing changes (new tiers, price increases/decreases, feature gate changes)
  - New product announcements or feature launches
  - Leadership or funding changes
  - Messaging or positioning shifts
  - Any page that disappeared (e.g., a removed feature page)

Save today's research as a new snapshot: `baselines/[competitor-slug]/YYYY-MM-DD.json`

The snapshot should be a structured JSON object capturing: pricing tiers and prices, key product features, leadership names, funding stage, and any other data points you extracted.

## Step 4 — Battlecard Synthesis

Write the battlecard using **sales language, not marketing copy**. Rules:
- Every claim must be traceable to a source URL
- Use specific numbers, product names, timeframes — never vague superlatives
- Competitor strengths must be included honestly — reps lose credibility when battlecards are pure cheerleading
- Talk tracks should sound like a human speaking in a sales call, not a press release
- "20-30% lower TCO on sustained training runs" beats "better pricing"
- Frame weaknesses as what buyers will push back on, not just what's bad

### Battlecard sections:

**Overview**
What the competitor does, who they serve, market position, company stage (funding, employee count, founded year if available).

**Pricing & Packaging**
List all tiers by name, price, and billing cadence. Call out free tier details, trial terms, and any feature gates that matter to buyers. Note the source URL and scrape date.

**Key Strengths**
3-5 honest strengths. Source each one. These are what reps will hear buyers praise — be accurate so reps aren't blindsided.

**Key Weaknesses**
3-5 weaknesses derived from the competitor's own site — gaps in documentation, pricing model limitations, missing features, implicit constraints in how they describe their product. Do not use any third-party sources.

**How We Win**
Map our differentiators (from company-profile.md) directly against this competitor. One paragraph per differentiator. Be specific about which buyer segments we win against this competitor and why.

**Objection Handling**
List the 4-6 most common objections reps hear when competing against this vendor. For each:
- The objection (verbatim buyer language if possible)
- The talk track (2-4 sentences, conversational, not corporate)
- Any supporting proof point

**Recent Changes** *(from baseline diff)*
What changed since the last run. If first run, note that. If meaningful changes exist, flag the most important ones at the top.

**Sources**
Every URL accessed during research, with the date accessed. Group by: Primary Sources, Third-Party Sources, Search Queries Used.

## Step 5 — Output

Write the completed battlecard to:
`output/[YYYY-MM-DD]-[competitor-slug].md`

Use today's date. Confirm the file was written successfully.

## Step 6 — Distribution (confirm before executing)

**Pause and show the user the battlecard first.** Ask: "Ready to distribute? This will create a Google Doc and post to Slack."

Only proceed after explicit user confirmation.

On approval:
1. **Google Drive MCP**: Create a new Google Doc in a folder called `Battlecards`. Title the doc `[YYYY-MM-DD] [Competitor Name] Battlecard`. Format the content with proper headings. Log the direct doc URL.
2. **Slack MCP**: Post to the designated competitive intelligence channel (default: `#competitive-intel`). Opening line should vary — use one of: "Hat off the press!", "Look alive, team!", or "Intel drop incoming!" — followed by the competitor name, a one-sentence summary of the biggest new finding, and the Google Doc link.

If either MCP call fails, report the error clearly and offer to retry.
