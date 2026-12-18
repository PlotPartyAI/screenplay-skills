# Screenplay Skills — AI Script Writing & Script Breakdown for AI Video

**English** · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · [한국어](README.ko.md)

Two open-source [Agent Skills](https://agentskills.io) that turn an idea into a shootable script, then break that script down into characters, locations, a shot list and a ready-to-paste prompt for every shot. Built for vertical **microdramas (短剧)**, short films, ads and multi-episode series made with AI video models like Seedance, Kling, Veo, Sora and MiniMax Hailuo.

Made by [Plot Party](https://plotparty.ai), the all-in-one AI microdrama studio. These are the same writing and breakdown rules Plot Party uses to go from a one-line story idea to consistent multi-shot episodes.

[![Plot Party — The All-in-One AI Microdrama Studio](assets/plotparty-home.png)](https://plotparty.ai)

| Skill | What it does | Input → Output |
|---|---|---|
| [`script-writer`](skills/script-writer/SKILL.md) | Writes screenplays and microdrama series | idea / synopsis / novel chapter → logline, cast, locations, episode outline, full episode scripts |
| [`script-breakdown`](skills/script-breakdown/SKILL.md) | Breaks a script down for production (拆剧本) | script / story → asset bible, scene list, shot list, per-shot image & video prompts, JSON/CSV |

```
 idea ──▶ script-writer ──▶ screenplay ──▶ script-breakdown ──▶ shot list + prompts ──▶ AI video (Plot Party)
```

## Install

The skills are plain Markdown (`SKILL.md`) and work in any agent that supports Agent Skills.

**Claude Code**

```bash
/plugin marketplace add PlotPartyAI/screenplay-skills
/plugin install screenplay-skills@plotparty
```

**Any agent (Claude Code, Cursor, Codex, Gemini CLI, OpenCode…) via the skills CLI**

```bash
npx skills add PlotPartyAI/screenplay-skills
```

**Manual**

```bash
git clone https://github.com/PlotPartyAI/screenplay-skills.git
cp -r screenplay-skills/skills/* ~/.claude/skills/        # Claude Code
# Cursor: .cursor/skills/   ·   Codex: ~/.codex/skills/
```

**Claude.ai / Claude Desktop:** zip a skill folder (for example `skills/script-writer`) and upload it in *Settings → Capabilities → Skills*.

## Usage

Just describe what you want. The agent loads the right skill on its own.

### Write a script

```text
Write a 10-episode vertical microdrama about an intern who is secretly the chairman's heir. 1 minute per episode.
```

```text
把这段小说改编成 20 集短剧，每集 1 分钟，先给我人物小传和分集大纲。
```

```text
Continue with Episode 4. Make the ending a bigger cliffhanger.
```

You get a series bible (logline, cast with stable visual anchors, locations, episode outline) and episodes in clean screenplay format. See [examples/01-script.md](examples/01-script.md).

### Break down a script

```text
Break down EP01 into a shot list for Seedance, 9:16, anime style.
```

```text
帮我拆一下这个剧本：人物、场景、道具，再出分镜表和每个镜头的视频提示词。
```

```text
Export the shot list as JSON.
```

You get an asset bible (characters `C1…`, locations `L1…`, props `P1…`), a scene list, a numbered shot list (size, angle, camera move, action, verbatim dialogue, duration, continuity) and a full prompt per shot. See [examples/02-breakdown.md](examples/02-breakdown.md).

## Turn the shot list into video with Plot Party

The breakdown is designed to be generated as video. On [Plot Party](https://plotparty.ai) you can paste the script or a story idea and get:

- **Consistent characters** across every shot and episode (@Reference lock)
- **9-grid storyboards** that keep composition and blocking consistent
- **Multi-shot video** with Seedance 2.5, Kling, Veo, Sora, MiniMax Hailuo and more in one place
- **One-click dubbing** in 40 languages

[![Plot Party AI Microdrama Studio](assets/plotparty-microdrama-studio.png)](https://plotparty.ai/ai-microdrama)

[![Plot Party AI Story Video Generator](assets/plotparty-story-generator.png)](https://plotparty.ai/ai-story-generator)

### Use the skills with the Plot Party MCP server

Connect the [Plot Party MCP server](https://plotparty.ai/guide/mcp) to your agent and the skills can go one step further: generate character reference sheets from the cast's visual anchors, draw a 9-grid storyboard for a scene, and render each shot as video. The agent always shows the credit cost and asks before it generates anything.

**Claude Code**: this repo ships a [`.mcp.json`](.mcp.json), so opening it in Claude Code offers to connect Plot Party automatically. Or add it yourself:

```bash
claude mcp add --transport http plotparty https://plotparty.ai/mcp
```

**ChatGPT & Google Gemini Web (No Code, 30 Seconds)**

- **ChatGPT**: Open *Settings → Apps & Connectors → Add Custom Connector*, paste `https://plotparty.ai/mcp`, and sign in with Plot Party (OAuth 2.1).
- **Google Gemini**: Open `gemini.google.com` → *Settings → Connected Apps → Add Custom Connector*, paste `https://plotparty.ai/mcp`, and authorize via OAuth 2.1.

Setup guides for Claude, Cursor, Codex and other MCP clients: [plotparty.ai/guide/mcp](https://plotparty.ai/guide/mcp).

## Repository layout

```
screenplay-skills/
├── skills/
│   ├── script-writer/
│   │   ├── SKILL.md
│   │   └── references/   microdrama-rules.md · screenplay-format.md · output-template.md
│   └── script-breakdown/
│       ├── SKILL.md
│       └── references/   breakdown-format.md
├── examples/             01-script.md · 02-breakdown.md
├── .claude-plugin/       plugin.json · marketplace.json
├── .mcp.json             Plot Party MCP server config
└── assets/               screenshots
```

## FAQ

**What is a script breakdown?**
A script breakdown lists everything a production needs from a screenplay: characters, locations, props, wardrobe and a shot-by-shot plan. For AI video it also includes a prompt for every shot, with each character described the same way every time so faces and outfits stay consistent.

**What is a microdrama?**
A microdrama (短剧 / 微短剧, vertical drama) is a series of 1–3 minute vertical (9:16) episodes made for phones, popularised by apps like ReelShort and DramaBox. Each episode opens with a hook and ends on a cliffhanger.

**Which AI video models do the prompts work with?**
The prompts are model-agnostic: shot size, camera move, character anchor, location, dialogue, style. They work with Seedance, Kling, Veo, Sora, MiniMax Hailuo, Wan, Runway and others, and with [Plot Party](https://plotparty.ai), which runs many of them in one studio.

**Can I write in Chinese, Japanese or Korean?**
Yes. Scripts are written in the language you ask in; dialogue in the breakdown stays in the script's language, and prompts default to English (most video models follow English best). Ask for another prompt language if you prefer.

**Do the skills need Plot Party?**
No. They are free, MIT-licensed and work offline in any agent. Plot Party is optional, for when you want to turn the result into video.

## License

[MIT](LICENSE) © [Plot Party](https://plotparty.ai)
