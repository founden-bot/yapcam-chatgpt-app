# YapCam MCP Server & ChatGPT App

[YapCam](https://yapcam.cc) is a voice-following teleprompter for iPhone and the web. This repository holds the ChatGPT app package and documentation for YapCam's remote MCP server, which lets anyone who writes a video script, speech, or pitch with an AI assistant send it directly to a teleprompter and read it to camera.

## Connect from any MCP client

Endpoint: `https://yapcam.cc/api/mcp` (Streamable HTTP, no sign-in required)

**Claude Code**

```bash
claude mcp add --transport http yapcam https://yapcam.cc/api/mcp
```

**Cursor / VS Code / Claude Desktop (`mcp.json`)**

```json
{
  "mcpServers": {
    "yapcam": {
      "url": "https://yapcam.cc/api/mcp"
    }
  }
}
```

**Claude.ai / ChatGPT**

Add `https://yapcam.cc/api/mcp` under Settings > Connectors. Setup guide: [yapcam.cc/assistants](https://yapcam.cc/assistants).

## Tools

- `send_script_to_teleprompter`: sends a script (with optional title and BCP-47 language tag) and returns a private short link (`yapcam.cc/s/<id>`) plus estimated read time. Opening the link on a computer opens the [web teleprompter](https://yapcam.cc/teleprompter); opening it on an iPhone imports it into the [YapCam iPhone camera app](https://apps.apple.com/app/id6809358324). Kept 30 days, then deleted.
- `time_script`: counts words, calculates speaking duration at a chosen words-per-minute pace, and reports how many words to cut or add to fit a target length (such as 60 seconds for a Reel or Short). Stores nothing.

## Companion tools & resources

- [Web teleprompter](https://yapcam.cc/teleprompter) (browser teleprompter powered by open-source [voice-follow](https://github.com/founden-bot/voice-follow))
- [Teleprompter script formatter](https://yapcam.cc/script-formatter) (strips Markdown, breaks run-on sentences into breath-sized lines, inserts `[PAUSE]` cues)
- [Video script timer](https://yapcam.cc/script-timer) (words-to-minutes calculator and sentence-length checker)
- [Video script templates](https://yapcam.cc/script-templates) (40 editable spoken-ready templates with live reading-time calculators for YouTube, TikTok, Reels, courses, demos, pitches, and speeches)
- [Reading-aloud pace study](https://yapcam.cc/reading-aloud-pace) (open CC BY 4.0 dataset of 391 audiobooks by 281 readers: 157 WPM English median)
- [iPhone teleprompter app comparison](https://yapcam.cc/compare) (15 apps compared side by side on price, voice-following, and privacy)
- [YapCam on the App Store](https://apps.apple.com/app/id6809358324) (use code `CREATOR` for your first month of YapCam Pro free)

## What is in this repository

- `plugin.json`, `mcp.json`, `assets/`: the app package submitted to OpenAI's plugin directory.
- `demo.mp4`: review walkthrough with live calls to `https://yapcam.cc/api/mcp`.

Privacy: https://yapcam.cc/legal/privacy | Support: https://yapcam.cc/support

## Official MCP Registry & Discovery

- **Official MCP Registry**: `cc.yapcam/teleprompter` (`https://registry.modelcontextprotocol.io/v0.1/servers/cc.yapcam%2Fteleprompter/versions/latest`)
- **Glama MCP Directory**: [glama.ai/mcp/connectors/cc.yapcam/teleprompter](https://glama.ai/mcp/connectors/cc.yapcam/teleprompter) (browse tools, check metadata, or test online with MCP Inspector)
- **MCP Discovery**: [yapcam.cc/.well-known/mcp.json](https://yapcam.cc/.well-known/mcp.json)
- **A2A Agent Card**: [yapcam.cc/.well-known/agent-card.json](https://yapcam.cc/.well-known/agent-card.json)
- **LLM Reference**: [yapcam.cc/llms.txt](https://yapcam.cc/llms.txt)

## Free Creator & Developer Tools Powered by `voice-follow`

- **[Free Online Voice-Following Teleprompter](https://yapcam.cc/teleprompter)** (33 languages, mirror mode, zero sign-up)
- **[SRT, VTT & YouTube Transcript to Teleprompter Converter](https://yapcam.cc/srt-teleprompter)** (plus plain script to timed `.srt` / `.vtt` export)
- **[Video Script Timer & Speech Length Calculator](https://yapcam.cc/script-timer)** + **[30-Second Speaking Speed Test (WPM)](https://yapcam.cc/wpm-test)**
- **[56 Editable Video Script Templates (+ Printable PDF)](https://yapcam.cc/script-templates)** & **[36 Video Script Hooks](https://yapcam.cc/video-hooks)**
- **[Teleprompter Distance & Eye-Contact Calculator](https://yapcam.cc/teleprompter-distance)** & **[Printable Speech Cue Card Maker](https://yapcam.cc/cue-cards)**
- **[Reading-Aloud Pace Study (391 Audiobooks, CC BY 4.0 CSV)](https://yapcam.cc/reading-aloud-pace)**
- **[Send Scripts from ChatGPT, Claude & Cursor via MCP](https://yapcam.cc/assistants)** (`https://yapcam.cc/api/mcp`)
- **[YapCam for iPhone & iPad on the App Store](https://apps.apple.com/app/id6809358324)** (4K camera with voice-following teleprompter under the front lens)
