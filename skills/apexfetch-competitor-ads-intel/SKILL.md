---
name: apexfetch-competitor-ads-intel
description: Monitor competitor ads across Meta Ad Library (EU DSA reach & longevity), Google Ads Transparency Center (Search, YouTube & Shopping), and LinkedIn Ad Library (B2B impressions & targeting) via ApexFetch Apify MCP tools.
---

# ApexFetch Cross-Platform Competitor Ads Intelligence

Use the pinned `apexfetch-apify` MCP tools when the user asks to research competitor ad creatives, find winning long-running ads (`daysRunning >= 14`), extract EU DSA reach/demographics, or audit B2B ad spend across platforms.

## Available Tools
1. **`apexfetch/meta-ad-library-winning-ads-scraper`** — Active-only Meta (Facebook & Instagram) ads with EU DSA reach/age/gender breakdowns, `daysRunning` longevity score, creative variation count, and decoded destination URLs/UTMs. `$0` charged on inactive/filtered ads.
2. **`apexfetch/google-ads-transparency-scraper`** — Google Search, YouTube & Shopping ads from Google Ads Transparency Center with decoded headlines/copy, advertiser verification, and EU/EEA impression bounds by surface.
3. **`apexfetch/linkedin-ad-library-scraper`** — B2B Sponsored Content, Video & Document ads from LinkedIn Ad Library with targeting criteria, EU impression metrics, and longevity scoring (no login or cookies required).

## Best Practices
- Always call `fetch-actor-details` first if unsure of an input parameter name.
- Set strict `maxAds` caps (e.g., `20`–`50`) during exploratory queries to keep costs predictable.
- Filter active ads with `daysRunning >= 14` or `>= 30` to separate scaling winners from short-lived creative tests.
- Chain winning advertiser landing domains into `apexfetch/b2b-website-leads-contact-enricher` when building agency prospecting lists.
