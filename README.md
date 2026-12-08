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

## Free Creator Resources on YapCam

- [Free Voice-Following Web Teleprompter](https://yapcam.cc/teleprompter) (also in [Español](https://yapcam.cc/teleprompter/es), [Deutsch](https://yapcam.cc/teleprompter/de), [Português](https://yapcam.cc/teleprompter/pt), [Français](https://yapcam.cc/teleprompter/fr), [Italiano](https://yapcam.cc/teleprompter/it), [日本語](https://yapcam.cc/teleprompter/ja), [Bahasa Indonesia](https://yapcam.cc/teleprompter/id), [Türkçe](https://yapcam.cc/teleprompter/tr), [Nederlands](https://yapcam.cc/teleprompter/nl), [Tiếng Việt](https://yapcam.cc/teleprompter/vi))
- [Teleprompter Script Formatter](https://yapcam.cc/script-formatter)
- [Video Script Timer & Speech Length Calculator](https://yapcam.cc/script-timer)
- [25 Free Video Script Templates](https://yapcam.cc/script-templates) ([Printable PDF](https://yapcam.cc/downloads/video-script-templates.pdf))
- [iPhone Teleprompter Pricing & Privacy Benchmark (2026)](https://yapcam.cc/blog/iphone-teleprompter-pricing-and-privacy-benchmark-2026)
- [How to Keep Eye Contact While Reading a Teleprompter on iPhone](https://yapcam.cc/blog/how-to-keep-eye-contact-reading-teleprompter-on-iphone)
- [How to Write a Video Script for a Teleprompter](https://yapcam.cc/blog/how-to-write-a-teleprompter-script)
