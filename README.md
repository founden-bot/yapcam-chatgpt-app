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
- [Video script timer](https://yapcam.cc/script-timer) (words-to-minutes calculator and sentence-length checker)
- [Video script templates](https://yapcam.cc/script-templates) (25 spoken-ready templates for YouTube, TikTok, Reels, courses, and speeches)
- [YapCam on the App Store](https://apps.apple.com/app/id6809358324)

## What is in this repository

- `plugin.json`, `mcp.json`, `assets/`: the app package submitted to OpenAI's plugin directory.
- `demo.mp4`: review walkthrough with live calls to `https://yapcam.cc/api/mcp`.

Privacy: https://yapcam.cc/legal/privacy | Support: https://yapcam.cc/support
