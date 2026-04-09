# Google Maps Gym Scraper for Hong Kong

**Date:** 2026-04-09
**Status:** Approved

## Overview

A simple Apify-based scraper to extract gym and fitness center data from Google Maps for Hong Kong. Uses an existing community actor for reliability with minimal custom code.

## Stack

- **Actor:** `api-ninja/google-maps-scraper` (300+ users, $1.20/1K results)
- **Output:** JSON
- **Runtime:** Apify platform (local dev via `apify run`)

## Data Fields

| Field | Description |
|-------|-------------|
| `name` | Gym/fitness center name |
| `address` | Full street address |
| `phone` | Contact phone number |
| `rating` | Google rating (0-5) |
| `hours` | Operating hours |
| `socialLinks` | Instagram, Facebook, etc. |

## Input Configuration

```json
{
  "location": "Hong Kong",
  "textQuery": "gym OR fitness center",
  "maxItems": 1000
}
```

## Output Format

```json
[
  {
    "name": "California Fitness",
    "address": "...",
    "phone": "+852-...",
    "rating": 4.5,
    "hours": "Mon-Fri 6AM-11PM",
    "socialLinks": {
      "instagram": "...",
      "facebook": "..."
    }
  }
]
```

## Process

1. Configure INPUT.json with search parameters
2. Run actor via `apify run` (local) or push to Apify Console
3. Fetch results from dataset as JSON

## Files

- `gym-scraper/INPUT.json` — Actor configuration
- `gym-scraper/README.md` — Setup instructions

## Cost Estimate

- ~$0.10-0.50 for ~500-1000 gyms
- Apify free plan includes $5/month credits

## Alternative

If `api-ninja` doesn't meet needs, alternatives:
- `kaix/google-maps-places-scraper` — 76+ fields, ~$0.1/1K
- `web.harvester/google-maps-scraper` — 45+ fields, monthly rental
