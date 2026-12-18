# Screenplay Skills：AI 写剧本 & 拆剧本技能包

[English](README.md) · **简体中文** · [日本語](README.ja.md) · [한국어](README.ko.md)

这里有两个开源的 [Agent Skills](https://agentskills.io)。**写剧本**：从一句话创意写成能直接拍的剧本。**拆剧本**：把剧本拆成人物、场景、道具、分镜表，并给每个镜头配一条能直接粘贴的生图/生视频提示词。它们为**竖屏短剧（微短剧）**、短片、广告和多集剧集设计，适配 Seedance、可灵 Kling、Veo、Sora、海螺 MiniMax 等 AI 视频模型。

由一站式 AI 微短剧创作套件 [Plot Party](https://plotparty.ai) 出品。Plot Party 从一句话故事做到角色一致的多镜头成片，用的就是这套写作与拆解规则。

[![Plot Party — 一站式 AI 微短剧创作套件](assets/plotparty-home.png)](https://plotparty.ai)

| Skill | 作用 | 输入 → 输出 |
|---|---|---|
| [`script-writer`](skills/script-writer/SKILL.md) | 写剧本 | 创意 / 梗概 / 小说章节 → 一句话故事、人物小传、场景、分集大纲、完整分集剧本 |
| [`script-breakdown`](skills/script-breakdown/SKILL.md) | 拆剧本 | 剧本 / 故事 → 资产表、场次表、分镜表、每个镜头的图像与视频提示词、JSON/CSV |

```
 创意 ──▶ script-writer ──▶ 剧本 ──▶ script-breakdown ──▶ 分镜表 + 提示词 ──▶ AI 视频（Plot Party）
```

## 安装

两个 skill 都是纯 Markdown（`SKILL.md`），支持 Agent Skills 的工具都能用。

**Claude Code**

```bash
/plugin marketplace add PlotPartyAI/screenplay-skills
/plugin install screenplay-skills@plotparty
```

**任意 Agent（Claude Code、Cursor、Codex、Gemini CLI、OpenCode……）**

```bash
npx skills add PlotPartyAI/screenplay-skills
```

**手动安装**

```bash
git clone https://github.com/PlotPartyAI/screenplay-skills.git
cp -r screenplay-skills/skills/* ~/.claude/skills/        # Claude Code
# Cursor: .cursor/skills/   ·   Codex: ~/.codex/skills/
```

**Claude.ai / Claude 桌面版：** 把某个 skill 文件夹（如 `skills/script-writer`）打成 zip，在「设置 → 功能 → Skills」上传。

## 使用方法

直接说需求就行，Agent 会自动调用对应的 skill。

### 写剧本

```text
写一部 10 集竖屏短剧：实习生其实是董事长的继承人。每集 1 分钟。
```

```text
把这段小说改编成 20 集短剧，每集 1 分钟，先给我人物小传和分集大纲。
```

```text
继续写第 4 集，结尾的钩子再狠一点。
```

你会拿到：剧本圣经（一句话故事、带固定外貌锚点的人物表、场景表、分集大纲），以及规范格式的分集剧本。示例见 [examples/01-script.md](examples/01-script.md)。

### 拆剧本

```text
帮我拆一下这个剧本：人物、场景、道具，再出分镜表和每个镜头的视频提示词。
```

```text
把第 1 集拆成 Seedance 的分镜，9:16，动漫风格。
```

```text
把分镜表导出成 JSON。
```

你会拿到：资产表（人物 `C1…`、场景 `L1…`、道具 `P1…`）、场次表、编号分镜表（景别、机位、运镜、动作、原文台词、时长、连贯性），以及每个镜头的完整提示词。示例见 [examples/02-breakdown.md](examples/02-breakdown.md)。

## 用 Plot Party 把分镜做成视频

拆出来的分镜表可以直接拿去生成视频。在 [Plot Party](https://plotparty.ai) 粘贴剧本或一句话创意，就能得到：

- **角色一致性**：每个镜头、每一集都是同一张脸（@Reference 锁定）
- **九宫格分镜**：构图和走位保持统一
- **多镜头视频**：Seedance 2.5、可灵、Veo、Sora、海螺等模型在同一个工作台里使用
- **一键配音**：支持 40 种语言

[![Plot Party AI 微短剧工作室](assets/plotparty-microdrama-studio.png)](https://plotparty.ai/ai-microdrama)

[![Plot Party AI 故事视频生成器](assets/plotparty-story-generator.png)](https://plotparty.ai/ai-story-generator)

### 搭配 Plot Party MCP 使用

把 [Plot Party MCP](https://plotparty.ai/guide/mcp) 接到你的 Agent 上，skill 还能多做一步：按人物外貌锚点生成角色三视图，给一场戏出九宫格分镜，再把每个镜头渲染成视频。生成前 Agent 会先告诉你要花多少积分，等你确认后才动手。

**Claude Code**：仓库根目录自带 [`.mcp.json`](.mcp.json)，用 Claude Code 打开本仓库时会提示一键连接 Plot Party。也可以手动添加：

```bash
claude mcp add --transport http plotparty https://plotparty.ai/mcp
```

**ChatGPT 与 Google Gemini 网页版（无需代码，30 秒）**

- **ChatGPT**：打开「设置 → 应用与连接器 → 添加自定义连接器」，粘贴 `https://plotparty.ai/mcp`，用 Plot Party 账号登录授权（OAuth 2.1）。
- **Google Gemini**：打开 `gemini.google.com` →「设置 → 已连接的应用 → 添加自定义连接器」，粘贴 `https://plotparty.ai/mcp`，通过 OAuth 2.1 授权。

Claude、Cursor、Codex 等其他 MCP 客户端的接入步骤见 [plotparty.ai/guide/mcp](https://plotparty.ai/guide/mcp)。

## 常见问题

**什么是拆剧本？**
拆剧本（剧本拆解）就是把剧本里制作需要的东西逐项列出来：人物、场景、道具、服装，以及逐镜头的拍摄计划。做 AI 视频时，还要给每个镜头写一条提示词，并且每次都用同一段话描述同一个角色，这样脸和服装才不会漂移。

**什么是微短剧？**
微短剧（竖屏短剧）是专为手机观看制作的 9:16 系列剧，每集 1–3 分钟，代表平台有红果、ReelShort、DramaBox。每集开头要有钩子，结尾要留悬念。

**提示词适用哪些模型？**
提示词结构与模型无关，按「景别运镜 + 人物锚点 + 场景 + 台词 + 风格」来写。Seedance、可灵、Veo、Sora、海螺、万相、Runway 都能用，也可以直接在聚合了多种模型的 [Plot Party](https://plotparty.ai) 里使用。

**能写中文剧本吗？**
可以。用什么语言提需求，剧本就用什么语言写。拆剧本时台词保留原文；提示词默认用英文（大多数视频模型对英文理解最好），需要的话也可以指定中文。

**一定要用 Plot Party 吗？**
不需要。两个 skill 都免费、MIT 开源，在任何 Agent 里都能离线使用。Plot Party 是可选项，想把结果做成视频时再用。

## 许可证

[MIT](LICENSE) © [Plot Party](https://plotparty.ai)
