# Channel & Niche Strategy

> Defines channel purpose, audience, content pillars, visual identity, format and cadence.

Part of the **[AI Video Production Skills](https://github.com/iqbalatvideogen-png/AI-Video-Production-Skills)** library (Strategy and research). Version 1.3.1.

Defines a YouTube channel's strategy before any single video: target audience and their level, the promise of the channel, 3-5 content pillars, format mix (long 16:9, Shorts 9:16, series), length, posting cadence, visual identity (palette hex, type, signature style skill) and voice identity (own voice or ElevenLabs expressive TTS). Covers maths, mathematical cinematics, cinematic documentaries, global news, space, computer vision education, Claude Code mastery, AI/ML, ultimate explainers, science, history, tech docs and CS education. Use when someone says "help me start a channel", "what should my channel be about", "pick a niche", "channel strategy", "content pillars", "posting schedule", "faceless channel idea", "brand my channel" or "my channel is not growing, rethink it".

## Install

Claude Code (personal skills folder):

```bash
git clone https://github.com/iqbalatvideogen-png/channel-niche-strategy.git ~/.claude/skills/channel-niche-strategy
```

Project-only install: clone into `<your-project>/.claude/skills/channel-niche-strategy` instead.

Claude.ai / Claude Desktop: download this repo as a ZIP and upload it under Settings → Capabilities → Skills.

Check: start Claude Code and ask *"What skills do you have for video?"*. `channel-niche-strategy` should be listed.

## Use

Just describe what you want; Claude loads the skill when the request matches. You can also name it:

```text
Use the channel-niche-strategy skill to ...
```

For the full idea-to-video pipeline, also install `video-explainer`, which routes between all skills in the library.

## What's inside

```text
SKILL.md
VERSION
examples/
  developer-ai-channel.md
references/
  niche-profiles.md
templates/
  channel-strategy.md
```

## Requirements

See the *Inputs* and *Workflow* sections of [SKILL.md](SKILL.md). Typical tools: Python 3.10+, Node 18+, FFmpeg, Playwright (Chromium) for code-rendered styles. Narration uses your own recorded voice or ElevenLabs (API key in the `ELEVENLABS_API_KEY` environment variable, never in chat).

## Credits

Original skill. Technique research drew on the MIT-licensed [DoorlessAI explainer-video](https://github.com/doorlessai/explainer-video) and [stickman-video-director](https://github.com/doorlessai/stickman-video-director) projects; no code or text was copied from them.

## License

MIT. See [LICENSE](LICENSE).
