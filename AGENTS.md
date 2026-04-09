# AGENTS.md

## Overview
Test-scraper project for OpenRice (Hong Kong restaurant reviews). Uses Apify Actors for web scraping.

## Key Commands
```bash
apify run          # Run actor locally (requires INPUT.json in storage/key_value_stores/default/)
apify push         # Deploy to Apify platform
apify login        # Authenticate (uses APIFY_TOKEN from .env)
```

## Environment
- `APIFY_TOKEN` is configured in `.env` - do not expose or commit

## Skills
- `apify-actor-development` skill is installed - use it for Apify Actor work

## Testing
- Reviewer agent available in `agents/reviewer.md`

## Notes
- Local storage (`storage/`) is NOT synced to Apify Console
- Results from `apify run` appear locally only
