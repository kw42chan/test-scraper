# Google Maps Gym Scraper Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Extract gym and fitness center data from Google Maps for Hong Kong using an existing Apify actor.

**Architecture:** Use `api-ninja/google-maps-scraper` actor with JSON input configuration. Run locally via Apify CLI and export results as JSON.

**Tech Stack:** Apify CLI, `api-ninja/google-maps-scraper` actor, JSON

---

## Task 1: Verify Apify CLI Setup

**Files:**
- Check: `.env`
- Check: `apify CLI`

- [ ] **Step 1: Verify APIFY_TOKEN is set**

Run: `echo $APIFY_TOKEN` (should show token)
If empty, check `.env` file for `APIFY_TOKEN`

- [ ] **Step 2: Verify apify CLI is installed**

Run: `apify --version`

- [ ] **Step 3: Login to Apify**

Run: `apify login`

---

## Task 2: Run the Gym Scraper

**Files:**
- Modify: `gym-scraper/INPUT.json`

- [ ] **Step 1: Ensure INPUT.json is ready**

Current config:
```json
{
  "location": "Hong Kong",
  "textQuery": "gym OR fitness center",
  "maxItems": 1000
}
```

- [ ] **Step 2: Copy INPUT.json to Apify storage**

Run: `cp gym-scraper/INPUT.json storage/key_value_stores/default/INPUT.json`

- [ ] **Step 3: Run the actor**

Run: `apify run`
Expected: Actor starts, scrapes Google Maps for gyms in Hong Kong

---

## Task 3: Export Results

**Files:**
- Output: `gym-scraper/gyms-hk.json`

- [ ] **Step 1: Export dataset to JSON**

Run: `apify dataset items --format json > gym-scraper/gyms-hk.json`

- [ ] **Step 2: Verify output**

Run: `head -50 gym-scraper/gyms-hk.json`
Expected: JSON array with gym objects containing name, address, phone, rating, hours, socialLinks

---

## Task 4: Validate Data Quality

**Files:**
- Verify: `gym-scraper/gyms-hk.json`

- [ ] **Step 1: Count results**

Run: `cat gym-scraper/gyms-hk.json | jq length`
Expected: Number of gyms scraped

- [ ] **Step 2: Check for required fields**

Run: `cat gym-scraper/gyms-hk.json | jq '.[0] | keys'`
Expected: name, address, phone, rating, hours, socialLinks

---

## Summary

| Task | Action |
|------|--------|
| 1 | Verify Apify CLI setup |
| 2 | Run gym scraper actor |
| 3 | Export results to JSON |
| 4 | Validate data quality |

**Cost estimate:** ~$0.10-0.50 for 500-1000 gyms (covered by Apify free plan)
