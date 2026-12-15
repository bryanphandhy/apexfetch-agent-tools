---
name: apexfetch-b2b-leads-mx
description: Extract bounce-free B2B website emails, phones, social links, live DNS MX/SPF/DMARC deliverability checks, and 36 ad-pixel/storefront signals via ApexFetch Apify MCP tools.
---

# ApexFetch B2B Website Leads & MX Enrichment

Use `apexfetch/b2b-website-leads-contact-enricher` when the user provides a list of company websites or domains and needs verified contact emails, email deliverability hygiene, or marketing tech/pixel detection.

## Key Capabilities
- Crawls homepage and high-signal contact pages (`/contact`, `/about`, `/team`) in lightweight 256 MB containers.
- Runs **live DNS MX, SPF, and DMARC checks** to filter out dead/parked domains and score role emails (`sales@`, `partnerships@`, `hello@`) above legal/compliance aliases.
- Detects **36 storefront and ad-pixel signatures** (Shopify, WooCommerce, Meta Pixel, Google Ads, LinkedIn Insight Tag, TikTok Pixel, HubSpot, Klaviyo, etc.).
- **Pay-for-performance billing:** `$0` charged for the verified-email event when no deliverable email is found.

## Chaining Workflow
1. Pull active advertisers from `apexfetch/meta-ad-library-winning-ads-scraper` or `apexfetch/linkedin-ad-library-scraper`.
2. Deduplicate their landing-page domains.
3. Pass domains into `apexfetch/b2b-website-leads-contact-enricher` to get bounce-safe B2B outreach rows.
