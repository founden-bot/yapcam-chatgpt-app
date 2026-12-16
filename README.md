# YapCam MCP Server & ChatGPT App

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-founden-bot-yapcam-chatgpt-app-5599cf33/badge.svg)](https://www.tensorblock.co/mcp/servers/github-founden-bot-yapcam-chatgpt-app-5599cf33)

[YapCam](https://yapcam.cc) is a voice-following teleprompter for iPhone, iPad, and the web. This repository holds the ChatGPT app package and documentation for YapCam's public remote MCP server, which lets anyone who writes a video script, speech, sponsor read, or pitch with an AI assistant estimate its runtime, format it for camera delivery, convert SRT/VTT transcripts, and send it straight to a teleprompter.

## Connect from any MCP client

Endpoint: `https://yapcam.cc/api/mcp` (Streamable HTTP, stateless, no authentication required)

Discovery files:
- `https://yapcam.cc/.well-known/mcp.json`
- `https://yapcam.cc/.well-known/agent-card.json`
- `https://yapcam.cc/llms.txt` and `https://yapcam.cc/llms-full.txt`
- Official MCP Registry: `cc.yapcam/teleprompter` (`v1.1.0`)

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

## Tools (5)

- `send_script_to_teleprompter`: sends a script (with optional title and BCP-47 language tag) and returns a private short link (`yapcam.cc/s/<id>`) plus estimated read time. Opening the link on a computer opens the [web teleprompter](https://yapcam.cc/teleprompter); opening it on an iPhone or iPad imports it into the [YapCam camera app](https://apps.apple.com/app/id6809358324). Kept 30 days, then deleted.
- `time_script`: counts words, calculates speaking duration at a chosen words-per-minute pace, and reports how many words to cut or add to fit a target length (such as 60 seconds for a Reel or Short). Stores nothing.
- `estimate_script_duration`: analyzes a script across slow (115 WPM), natural (135 WPM), conversational (150 WPM), and short-form (170 WPM) delivery paces, flags sentences over 22 words that break eye contact, and checks fit against an optional target slot. Stores nothing.
- `format_teleprompter_script`: cleans Markdown headings, bullets, and optional stage cues into short breath-paced teleprompter lines with optional `[PAUSE]` cues. Stores nothing.
- `convert_srt_to_script`: strips cue numbers, timestamps, WebVTT tags, rolling auto-caption duplicates, and `[Music]` cues from SRT, VTT, or YouTube transcripts into clean camera-ready paragraphs. Stores nothing.

## Creator Utilities & Open Datasets

- [20 Flagship Video Script Templates](https://yapcam.cc/templates) (1-click browser teleprompter & iPhone/iPad QR handoff)
- [Free Embeddable Script Timer Widget](https://yapcam.cc/embed) (1-line HTML iframe for creator blogs & newsletters)
- [Free Voice-Following Web Teleprompter](https://yapcam.cc/teleprompter) (MIT engine: [founden-bot/voice-follow](https://github.com/founden-bot/voice-follow))
- [SRT & Transcript to Teleprompter Converter](https://yapcam.cc/srt-teleprompter)
- [Short-Form 60s Hook & Pacing Script Timer](https://yapcam.cc/short-form-script-timer)
- [Teleprompter Camera Eye-Line & Reading-Distance Calculator](https://yapcam.cc/eye-line-calculator)
- [Sponsor Ad-Read & Podcast Intro Timer](https://yapcam.cc/ad-read-timer)
- [56 Open Video Script Templates (CC BY 4.0)](https://github.com/founden-bot/video-script-templates)
- [391-Audiobook Reading-Aloud Pace Study (CC BY 4.0)](https://github.com/founden-bot/reading-aloud-pace)

## Interactive Script-Pacing Tool, Comparisons & Localized Hubs

- [Interactive Script Timer & Live Teleprompter Pacing Tool (110 to 180 WPM)](https://yapcam.cc/tools/script-timer)
- Comparisons: [YapCam vs PromptSmart](https://yapcam.cc/compare/promptsmart), [BIGVU](https://yapcam.cc/compare/bigvu), [Captions](https://yapcam.cc/compare/captions), [Elgato Prompter](https://yapcam.cc/compare/elgato), [Descript Eye Contact](https://yapcam.cc/compare/descript)
- Creator Setups: [iPhone Eye-Contact Teleprompter](https://yapcam.cc/teleprompter-for/iphone-eye-contact-teleprompter), [iPad Desk Teleprompter](https://yapcam.cc/teleprompter-for/ipad-desk-teleprompter), [Shorts & Reels Voice-Scroll Setup](https://yapcam.cc/teleprompter-for/shorts-reels-voice-scroll-setup)
- Localized App Store Hubs: [Español](https://yapcam.cc/es), [Italiano](https://yapcam.cc/it), [Nederlands](https://yapcam.cc/nl), [Português](https://yapcam.cc/pt), [Français](https://yapcam.cc/fr)
- MCP Resources (`resources/list` & `resources/read`): exposes `yapcam://tools/script-timer`, `yapcam://compare/*`, `yapcam://guides/*`, and `yapcam://locales/*` as Markdown context for AI assistants alongside [`/llms-full.txt`](https://yapcam.cc/llms-full.txt).

## 15 Ready-to-Use Creator Script & Teleprompter Hubs

- [All 15 Creator Script Hubs](https://yapcam.cc/scripts): [YouTube Talking-Head Hooks](https://yapcam.cc/scripts/youtube-talking-head-hooks) · [TikTok/Reels 60s Pacing](https://yapcam.cc/scripts/tiktok-reels-60s-pacing) · [LinkedIn Founder Video](https://yapcam.cc/scripts/linkedin-founder-video) · [Podcast Intro & Ad-Reads](https://yapcam.cc/scripts/podcast-intro-ad-read) · [Online Course & Webinar](https://yapcam.cc/scripts/online-course-webinar) · [Real Estate Walkthrough](https://yapcam.cc/scripts/real-estate-walkthrough) · [SaaS Demo & Loom](https://yapcam.cc/scripts/saas-demo-loom) · [Product Launch](https://yapcam.cc/scripts/product-launch-video) · [Medical & Legal Explainer](https://yapcam.cc/scripts/medical-legal-explainer) · [iPhone Tripod Eye-Contact](https://yapcam.cc/scripts/iphone-tripod-eye-contact) · [iPad Pro Desk Teleprompter](https://yapcam.cc/scripts/ipad-pro-desk-teleprompter) · [Coaching Videos](https://yapcam.cc/scripts/coaching-video-scripts) · [UGC Ads](https://yapcam.cc/scripts/ugc-ad-scripts) · [Keynote Rehearsal](https://yapcam.cc/scripts/keynote-rehearsal-scripts) · [News & Commentary](https://yapcam.cc/scripts/news-commentary-teleprompter)

## Teleprompter Switcher Guides & Client-Side Script Timer

- [10 Teleprompter Switcher Guides (BIGVU, Captions, PromptSmart Pro, CapCut, Descript, Elgato, Parrot, Elegant, Apple Notes)](https://yapcam.cc/vs)
- [Zero-Upload Browser WPM Script Timer & Local Cue-Card Previewer](https://yapcam.cc/tools/script-timer)
- [15 Creator Script Templates & Camera Setup Hubs](https://yapcam.cc/scripts)
