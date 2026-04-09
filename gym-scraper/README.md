# Google Maps Gym Scraper - Hong Kong

Extract gym and fitness center data from Google Maps for Hong Kong.

## Actor

Uses `api-ninja/google-maps-scraper` from Apify Store.

## Setup

1. Login to Apify:
   ```bash
   apify login
   ```

2. Run locally:
   ```bash
   cp INPUT.json storage/key_value_stores/default/
   apify run
   ```

3. Or run via API:
   ```bash
   apify push
   # Then trigger from Apify Console
   ```

## Output

Results saved to dataset. To fetch:
```bash
apify dataset items --format json > gyms-hk.json
```

## Cost

~$1.20 per 1,000 results. Apify free plan includes $5/month credits.
