# Changelog

All notable changes to Gimme Gimme are documented here.

## [Unreleased]

### Removed
- 2027-01-01: project shut down; the scheduled GitHub Actions workflow is disabled. See [ADR 0002](docs/adr/0002-shut-down-project.md)

### Added
- `config-mysterymaker.json` profile for Reddit monitoring — scans subreddits for murder mystery party discussions to flag engagement opportunities for mysterymaker.party
- Keyword filter support in ingestion pipeline — configs can specify `keyword_filter` array to pre-filter items before scoring
- `config-progressive.json` profile for queer and progressive culture signal
- `config-zeitgeist.json` profile for tracking cultural movement momentum (rising/falling/shifting)
- `output_instructions` config field — configs can now define their own summarizer output format instead of inheriting the hard-coded newsletter format. Newsletter configs omit it and keep the default. See [ADR 0001](docs/adr/0001-config-driven-output-formatting.md)
- Empty-signal suppression — when the summarizer returns the `NO_OPPORTUNITIES` sentinel (or an empty body), no email is sent. Configs opt in by having their system prompt emit the sentinel; newsletter configs are unaffected

### Changed
- All configs moved to M/W/F schedule (`0 7 * * 1,3,5`)
- Progressive config: broadened sources (added r/union, r/housing, r/immigration) and added topic diversity requirements to system prompt to prevent single-issue dominance
- PMM config: updated system prompt to target lean PMM teams rather than privacy-specific company

### Fixed
- ScrapingBee Reddit fetches now retry transient 5xx and network errors (3 attempts, exponential backoff) instead of dropping a source on a single failure; fails fast on 4xx. The 2026-06-26 run lost 9 of 24 sources — including the most relevant ones (r/partygames, r/mystery, r/boardgames) — to one-off ScrapingBee 500s
- Summarization crash (404 `not_found_error`): `claude-sonnet-4-20250514` model ID is retired and no longer served. Updated to the current `claude-sonnet-4-6` (documented drop-in replacement; same Messages API surface, no other code changes needed)
- Duplicate email deliveries: GitHub Actions cron ran every 30 min but schedule window was 60 min, causing double matches. Changed workflow cron to hourly (`0 * * * *`)

### Changed (prior)
- Rebranded from Damelo to Gimme Gimme across all files, package directory, workflow, and email templates
- Renamed project from Signal Digest to Damelo, then to Gimme Gimme
- All config subject lines and names updated to "Gimme Gimme:" prefix

### Added
- Within-digest deduplication: items with >=0.5 Jaccard similarity on title tokens are collapsed, keeping the higher-scoring one
- Cross-config deduplication: novelty scoring now checks seen_topics from other configs (last 24h) so sequential digest runs don't repeat lead stories
- Culture config: added r/OutOfTheLoop (weight 3), r/TikTokCringe, r/FYP, YouTube Trending as TikTok/Instagram proxies
- Culture config: system prompt now prioritizes viral/meme content from proxy sources
- Mainstream config: added r/OutOfTheLoop (weight 3), r/popculturechat, r/movies, YouTube Trending, Variety, Entertainment Weekly
- Mainstream config: removed r/all and r/entertainment
- Privacy config: added noyb (weight 3), IAPP News, Euractiv Tech for EU/international coverage
- Apify integration placeholder in ingest.py for future TikTok/Instagram scraping
- Inactive Apify source entries in culture and mainstream configs
- `active` flag support in ingestion — sources with `"active": false` are skipped
- README.md with setup, usage, and social media integration roadmap
- `requests` added to requirements.txt for Apify HTTP calls

### Changed
- All configs: "Why It Matters" / "Cultural Analysis" / "Worth Knowing" sections now require distinct linked articles instead of commentary on previous section
- Privacy config: added geographic balance prompt so EU/international stories get fair representation alongside US stories
- All configs: explicit instructions that every main section item must have its own title, read time, TLDR, and "Read more" link

## [2025-03-18]

### Changed
- Bold the read time alongside the title in digest items

## [2025-03-17]

### Added
- `config-mainstream.json` profile for general public consciousness signal

## [2025-03-16]

### Changed
- Send digest as HTML email with markdown-to-HTML conversion

## [2025-03-15]

### Fixed
- Grant workflow write permission for seen_topics push
- Fix workflow: stage seen_topics before git pull --rebase
- Bail early on full content fetching after 3 consecutive failures
- Fix Resend 'from' field key and Medium full content fetching

## [2025-03-14]

### Added
- Initial commit: newsletter digest tool
