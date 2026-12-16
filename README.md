# ApexFetch Agent Tools

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-bryanphandhy-apexfetch-agent-tools-c75050ea/badge.svg)](https://www.tensorblock.co/mcp/servers/github-bryanphandhy-apexfetch-agent-tools-c75050ea)

One pinned Apify Hosted MCP server, **5 live production Actors** (more shipping weekly), packaged cleanly for **Claude Code, Cursor, Gemini CLI, `skills.sh`, and any Streamable HTTP MCP client** — so your AI agent can query live ad libraries, verify B2B emails, and transcribe YouTube videos immediately without browsing a store.

Every Actor runs under **`LIMITED_PERMISSIONS`** in lightweight **256 MB** containers with **pay-per-event pricing** and **`$0` charged on misses, errors, or filtered items**. Full schemas, live benchmarks, and current pricing live at [apify.com/apexfetch](https://apify.com/apexfetch) and [bryanphandhy.github.io/apexfetch-studio](https://bryanphandhy.github.io/apexfetch-studio/).

## One-Command Install

See [SETUP.md](SETUP.md). Only an Apify API token (`APIFY_TOKEN`, includes `$5/mo` free tier) is required.

- **Claude Code Plugin** — `.claude-plugin/plugin.json` + `.claude-plugin/marketplace.json` + `.mcp.json` + 3 skills
- **Cursor Plugin** — `.cursor-plugin/plugin.json` + `./skills/`
- **Gemini CLI Extension** — `gemini extensions install https://github.com/bryanphandhy/apexfetch-agent-tools`
- **Universal Agent Skills (`skills.sh`)** — `npx skills add bryanphandhy/apexfetch-agent-tools`
- **Official MCP Registry (`server.json`) / Any MCP Client** — paste the pinned Streamable HTTP URL below with `Authorization: Bearer <APIFY_TOKEN>`

## Pinned Streamable HTTP MCP URL

```text
https://mcp.apify.com/?tools=fetch-actor-details,apexfetch/youtube-fast-transcripts-intel,apexfetch/meta-ad-library-winning-ads-scraper,apexfetch/b2b-website-leads-contact-enricher,apexfetch/google-ads-transparency-scraper,apexfetch/linkedin-ad-library-scraper
```

## Included Actors (Live on Apify Store)

| Actor | What Your Agent Gets | Billing Fairness |
| :--- | :--- | :--- |
| [`apexfetch/meta-ad-library-winning-ads-scraper`](https://apify.com/apexfetch/meta-ad-library-winning-ads-scraper) | Active Meta (FB/IG) ads, live EU DSA reach & age/gender breakdown, `daysRunning` longevity, creative variations, decoded landing UTMs | Hard `maxAds` cap, **`$0` on inactive/filtered ads** |
| [`apexfetch/google-ads-transparency-scraper`](https://apify.com/apexfetch/google-ads-transparency-scraper) | Google Search, YouTube & Shopping ads, decoded headlines/copy, advertiser verification, EU/EEA impression bounds by surface | Hard `maxAds` cap, **`$0` on misses** |
| [`apexfetch/linkedin-ad-library-scraper`](https://apify.com/apexfetch/linkedin-ad-library-scraper) | B2B Sponsored Content & Video ads, targeting criteria, EU impression metrics, longevity scoring (no login/cookies) | Hard `maxAds` cap, **`$0` on misses** |
| [`apexfetch/b2b-website-leads-contact-enricher`](https://apify.com/apexfetch/b2b-website-leads-contact-enricher) | Live DNS MX/SPF/DMARC verified emails, role scoring, phone/socials, and 36 ad-pixel & storefront signatures | **Pay-for-performance:** `$0` email bonus if none found |
| [`apexfetch/youtube-fast-transcripts-intel`](https://apify.com/apexfetch/youtube-fast-transcripts-intel) | Video/Shorts/Playlist/Channel transcripts, 130+ language translations, SRT/VTT/Markdown, Viral Outliers, `?t=` quote search | Strict `maxResults`, **`$0` on failed/filtered videos** |

## Included Agent Skills (`./skills/`)
- `apexfetch-competitor-ads-intel` — Cross-platform Meta + Google + LinkedIn winning-ad analysis
- `apexfetch-b2b-leads-mx` — Active-advertiser domain -> live DNS MX/SPF-verified lead enrichment
- `apexfetch-video-transcripts` — YouTube transcript RAG chunks, Shorts, viral outliers & spoken quote search

## Open MIT n8n Workflows & Starter Kits
- Interactive Portal & Cost Calculator: https://bryanphandhy.github.io/apexfetch-studio/
- Meta Winning Ads -> MX-Verified B2B Leads (n8n + Python): https://github.com/bryanphandhy/meta-ads-b2b-leads-n8n-mcp-starter
- Google + LinkedIn Ads Weekly Monitor (n8n + Python): https://github.com/bryanphandhy/google-ads-transparency-n8n-mcp-starter
- YouTube Transcripts & Viral Outliers (n8n + Obsidian): https://github.com/bryanphandhy/youtube-transcript-n8n-mcp-starter

## License
MIT
