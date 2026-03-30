# /batch

Run battlecard generation for all saved competitors.

**Usage:** `/batch`

**Optional:** `/batch --diff-only` — only report what changed since last run, skip full synthesis

---

You are running the Battlecard Engine in batch mode. Follow this pipeline exactly.

## Step 1 — Load Competitor List

Read `competitors/competitor-list.json`. Parse the array of competitor objects.

If the file is empty or the array has no entries, stop and tell the user to add competitors to `competitors/competitor-list.json` first.

Display the list to the user:
```
Found [N] competitors:
  1. [Name] — [domain]
  2. [Name] — [domain]
  ...
```

Ask: "Run battlecard generation for all [N] competitors? This will use Firecrawl for each one."

Only proceed after explicit confirmation.

## Step 2 — Run Per-Competitor

For each competitor in the list, run the full `/battlecard` pipeline (Steps 1-5 only — no distribution per competitor during batch).

Track progress:
```
[1/N] Running: competitor.com...
[2/N] Running: other-competitor.com...
```

If a competitor fails (Firecrawl error, scrape block, etc.), log the error, skip that competitor, and continue with the rest. Report all failures at the end.

## Step 3 — Batch Summary

After all competitors are processed, display a summary:

```
Batch complete — [N] battlecards generated, [X] failed

Generated:
  - output/YYYY-MM-DD-competitor1.md — [key change or "First run"]
  - output/YYYY-MM-DD-competitor2.md — [key change or "First run"]

Failed:
  - competitor3.com — [error reason]
```

Surface the most notable change across all competitors (e.g., "Competitor X raised prices" or "Competitor Y launched a new free tier").

## Step 4 — Batch Distribution (confirm before executing)

Ask: "Distribute all [N] battlecards? This will create Google Docs and post a batch summary to Slack."

Only proceed after explicit confirmation.

On approval:
1. **Google Drive MCP**: Create a Google Doc per battlecard in the `Battlecards` folder (same as single-run behavior). Log each doc URL.
2. **Slack MCP**: Post a single batch summary message to `#competitive-intel` with the list of new battlecards, each with its Google Doc link, and a one-line summary of the most significant change detected across the batch.
