# Setup — ApexFetch Agent Tools

Only one credential is needed: an **Apify API token** (`APIFY_TOKEN`).
Apify's free plan includes **`$5/month` in free platform credits** (no credit card required to start testing).

1. Get your token at [Apify Console -> Settings -> API & Integrations](https://console.apify.com/settings/integrations).
2. Export it in your shell:
   ```bash
   export APIFY_TOKEN="apify_api_your_token_here"
   ```
3. Install using your preferred AI coding client:

### Claude Code
```bash
/plugin marketplace add bryanphandhy/apexfetch-agent-tools
/plugin install apexfetch-agent-tools@apexfetch
```

### Cursor
Install directly from this GitHub repository (`.cursor-plugin/plugin.json` + `./skills/`), or paste `.mcp.json` into `~/.cursor/mcp.json`.

### Gemini CLI
```bash
gemini extensions install https://github.com/bryanphandhy/apexfetch-agent-tools
```

### Skills.sh / Universal Agent Skills
```bash
npx skills add bryanphandhy/apexfetch-agent-tools
```

### Any Streamable HTTP MCP Client (Claude Desktop, VS Code, Windsurf, n8n)
- **URL:** `https://mcp.apify.com/?tools=fetch-actor-details,apexfetch/youtube-fast-transcripts-intel,apexfetch/meta-ad-library-winning-ads-scraper,apexfetch/b2b-website-leads-contact-enricher,apexfetch/google-ads-transparency-scraper,apexfetch/linkedin-ad-library-scraper`
- **Header:** `Authorization: Bearer <APIFY_TOKEN>`

Interactive builder & cost calculator: https://bryanphandhy.github.io/apexfetch-studio/
