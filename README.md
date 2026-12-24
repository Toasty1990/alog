# Jer Watch

Jer Watch — agentic receipts archive. Lists of verbatim, timestamped
statements mined from public streams/posts, kept as plain text
(markdown + csv) and published as a static site.

## Search & access

- `docs/search.html` — vanilla-JS search over all timestamped entries (`/` to focus, `?q=` URLs are shareable, category chips, every hit permalinks via `§`)
- `docs/raw/entries.jsonl` / `entries.csv` — flat dump of every entry for grep/jq
- Document pages keep full no-JS readability; search is progressive enhancement

## Lists

- `renfair-moderation-scan.md` — 2h livestream transcript, moderation-scan format (2026-12-23)
- `TheQuartering_*` — deleted/archived tweet analyses (CSVs + reports, 2026-12-23)

## Rebuild

```sh
python3 render.py        # data/ -> docs/
git add -A && git commit -m "rebuild"
```

## Policy

- Quotes are verbatim from machine transcripts/archives, transcription errors included.
- No private bystanders are named, ever. Public-figure handles only.
- Raw transcripts and full dumps stay local (never committed); only curated scans are published.
- Purpose: platform moderation complaints and public receipts. Not an invitation to contact anyone.
