# Utilee MCP Server

[![Utilee MCP connector](https://glama.ai/mcp/connectors/dev.utilee.mcp/utilee/badges/score.svg)](https://glama.ai/mcp/connectors/dev.utilee.mcp/utilee)

Free, stateless, read-only **Model Context Protocol (MCP)** server exposing 11 deterministic creator and automation utilities from [Utilee](https://www.utilee.dev) — built for the exact jobs LLMs routinely get wrong:

- **DST-aware cron schedules** (`cron_explain`)
- **SMPTE 29.97 / 59.94 drop-frame timecode arithmetic** (`timecode_calculate`)
- **SRT ↔ WebVTT ↔ YouTube SBV conversion & transcript extraction** (`subtitles_convert`, `subtitles_to_transcript`, `script_to_subtitles`)
- **Voiceover read-time & 60-second Short checks** (`script_timing`)
- **Aspect ratios & vertical-video / YouTube banner safe-zone pixel coordinates** (`aspect_ratio`, `social_safe_zones`)
- **Up-to-date SaaS cost calculators** (`elevenlabs_cost_estimate`, `automation_cost_compare`, `newsletter_cost_compare`)

- **Remote MCP Endpoint (Streamable HTTP):** `https://mcp.utilee.dev/public`
- **Discovery JSON:** `https://mcp.utilee.dev/public/info`
- **Interactive Web Tools & Docs:** https://www.utilee.dev/mcp
- **Authentication:** None required (free, read-only, 60 req/min per IP)

---

## Connect in 10 Seconds

### Claude Code
```bash
claude mcp add --transport http utilee https://mcp.utilee.dev/public
```

### Cursor / Windsurf (`mcp.json`)
```json
{
  "mcpServers": {
    "utilee": {
      "url": "https://mcp.utilee.dev/public"
    }
  }
}
```

### Claude.ai (Custom Connector)
Add a Custom Connector with URL:
```
https://mcp.utilee.dev/public
```

### Verify with `curl`
```bash
curl -sS -X POST https://mcp.utilee.dev/public \
  -H 'content-type: application/json' \
  -H 'accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}'
```

---

## Available Tools (11)

Every response returns deterministic JSON plus a direct link to open the interactive browser tool on [utilee.dev](https://www.utilee.dev) (all 20 browser tools run locally in your tab with zero uploads).

| Tool | What it computes | Interactive Browser UI |
| --- | --- | --- |
| `cron_explain` | Parse 5/6-field cron or `@daily`/`@hourly` macros, plain-English reading, next DST-aware run times in any IANA time zone, DOM+DOW trap warnings, and snippets for n8n, GitHub Actions, crontab & Make. | [Cron Expression Generator](https://www.utilee.dev/tools/cron-expression-generator) |
| `timecode_calculate` | Add/subtract SMPTE timecodes, convert to frames & real clock time (`HH:MM:SS.mmm`), and convert/conform frame rates (`23.976`, `24`, `25`, `29.97 NDF/DF`, `59.94 DF`). | [Timecode Calculator](https://www.utilee.dev/tools/timecode-calculator) |
| `subtitles_convert` | Convert between `.srt`, WebVTT (`.vtt`), and YouTube `.sbv`, clamp overlapping cues, and report malformed timing blocks. | [SRT ↔ VTT Converter](https://www.utilee.dev/tools/srt-to-vtt) · [SBV to SRT](https://www.utilee.dev/tools/sbv-to-srt) |
| `subtitles_to_transcript` | Convert SRT/VTT/SBV captions into clean paragraphs, removing timestamps, HTML/VTT tags, sound descriptions, and rolling YouTube auto-caption repeats. | [SRT to Text](https://www.utilee.dev/tools/srt-to-text) |
| `script_to_subtitles` | Split a plain-text script into readable 2-line captions timed by WPM or fit-to-length as `.srt` or `.vtt`. | [TXT to SRT](https://www.utilee.dev/tools/txt-to-srt) |
| `script_timing` | Measure spoken duration at 130/150/170 WPM, word & character counts, per-paragraph cumulative timestamps, and 60-second Short fit. | [Speech Time Calculator](https://www.utilee.dev/tools/voiceover-script-timer) |
| `aspect_ratio` | Simplify `width × height` to exact + nearest standard ratio, or solve missing width/height with even-pixel rounding for H.264/H.265. | [Aspect Ratio Calculator](https://www.utilee.dev/tools/aspect-ratio-calculator) |
| `social_safe_zones` | Exact UI-covered and clear safe-zone pixel coordinates for TikTok, Instagram Reels, YouTube Shorts (`1080×1920`), all three combined, and YouTube Channel Banners (`2560×1440`). | [Safe Zone Checker](https://www.utilee.dev/tools/safe-zone-checker) · [YouTube Banner Checker](https://www.utilee.dev/tools/youtube-banner-safe-area) |
| `elevenlabs_cost_estimate` | Estimate ElevenLabs credits per video/month, finished audio minutes, cheapest eligible plan, cost per minute, and rollover waste. | [ElevenLabs Cost Calculator](https://www.utilee.dev/tools/elevenlabs-cost-calculator) |
| `automation_cost_compare` | Compare monthly and annual cost across n8n Cloud, self-hosted n8n, Make, and Zapier by workflow runs × steps (executions vs operations vs tasks). | [n8n vs Make vs Zapier Calculator](https://www.utilee.dev/tools/n8n-vs-make-vs-zapier-cost-calculator) |
| `newsletter_cost_compare` | Compare monthly and annual pricing for beehiiv and Kit (ConvertKit) by subscriber count, automations, and monetization tier. | [beehiiv vs Kit Calculator](https://www.utilee.dev/tools/beehiiv-vs-kit-pricing-calculator) |

---

## More from Utilee

- **All 20 Zero-Upload Browser Tools:** https://www.utilee.dev/tools *(includes Teleprompter, Silence Remover, SRT Editor, Frame Extractor, Image Resizer, Email Subject Line Tester, and YouTube Thumbnail Feed Previewer)*
- **Tested Comparison Guides:** https://www.utilee.dev/guides
- **Machine-Readable Index:** https://www.utilee.dev/llms.txt

## License

MIT — see [LICENSE](./LICENSE).
