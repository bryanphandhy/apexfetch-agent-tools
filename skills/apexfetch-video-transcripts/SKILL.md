---
name: apexfetch-video-transcripts
description: Extract YouTube video & Shorts transcripts, 130+ language translations, SRT/WebVTT/Markdown exports, viral outlier velocity scores, and timestamped spoken quote search via ApexFetch Apify MCP tools.
---

# ApexFetch YouTube Transcripts, Shorts & Viral Outliers

Use `apexfetch/youtube-fast-transcripts-intel` when the user wants full transcripts, timestamped quotes (`?t=` deep links), channel viral outlier detection, or clean Markdown/RAG chunks from YouTube videos, Shorts, playlists, or channels.

## Key Capabilities
- Extracts timestamped segments and clean plain text for videos, Shorts, playlists, channels, and keyword searches.
- Translates captions into **130+ languages** and exports ready-to-use **SRT, WebVTT, Obsidian Markdown, and RAG chunks**.
- Computes **Viral Outlier Velocity** (`viewsPerDay` vs channel median) to surface breakout videos automatically.
- Searches spoken transcripts for exact quotes and generates clickable `youtu.be/...?t=SEC` timestamps.
- Strict `maxResults` hard-cap and **`$0` charged on failed or filtered videos**.
