# Screenplay Skills：AI 脚本執筆 & 脚本分解スキル（AI 動画向け）

[English](README.md) · [简体中文](README.zh-CN.md) · **日本語** · [한국어](README.ko.md)

オープンソースの [Agent Skills](https://agentskills.io) を 2 つ収録しています。**脚本執筆**：一行のアイデアから、そのまま撮れる脚本を書き上げます。**脚本分解**：脚本をキャラクター・ロケーション・小道具・ショットリストに分解し、ショットごとにそのまま貼り付けられる画像／動画プロンプトを付けます。縦型**ショートドラマ（縦型短編ドラマ）**、短編映画、広告、連続シリーズ向けに設計され、Seedance、Kling、Veo、Sora、MiniMax Hailuo などの AI 動画モデルに対応します。

オールインワン AI ショートドラマスタジオ [Plot Party](https://plotparty.ai/ja) が開発しました。Plot Party が一行のストーリーから、キャラクターが一貫したマルチショットのエピソードを作るときに使っているのと同じ執筆・分解ルールです。

[![Plot Party — オールインワン AI ショートドラマスタジオ](assets/plotparty-home.png)](https://plotparty.ai/ja)

| Skill | 機能 | 入力 → 出力 |
|---|---|---|
| [`script-writer`](skills/script-writer/SKILL.md) | 脚本・ショートドラマシリーズを執筆 | アイデア / あらすじ / 小説の章 → ログライン、登場人物、ロケーション、エピソード構成、各話の完全な脚本 |
| [`script-breakdown`](skills/script-breakdown/SKILL.md) | 制作用に脚本を分解 | 脚本 / ストーリー → アセット表、シーン一覧、ショットリスト、ショットごとの画像・動画プロンプト、JSON/CSV |

```
 アイデア ──▶ script-writer ──▶ 脚本 ──▶ script-breakdown ──▶ ショットリスト + プロンプト ──▶ AI 動画（Plot Party）
```

## インストール

スキルはプレーンな Markdown（`SKILL.md`）なので、Agent Skills に対応したエージェントならどれでも動きます。

**Claude Code**

```bash
/plugin marketplace add PlotPartyAI/screenplay-skills
/plugin install screenplay-skills@plotparty
```

**任意のエージェント（Claude Code、Cursor、Codex、Gemini CLI、OpenCode など）：skills CLI を使用**

```bash
npx skills add PlotPartyAI/screenplay-skills
```

**手動インストール**

```bash
git clone https://github.com/PlotPartyAI/screenplay-skills.git
cp -r screenplay-skills/skills/* ~/.claude/skills/        # Claude Code
# Cursor: .cursor/skills/   ·   Codex: ~/.codex/skills/
```

**Claude.ai / Claude デスクトップ版：** スキルのフォルダ（例：`skills/script-writer`）を zip にして、*設定 → 機能 → Skills* からアップロードします。

## 使い方

やりたいことをそのまま伝えるだけです。エージェントが適切なスキルを自動で読み込みます。

### 脚本を書く

```text
新人社員が実は会長の後継者だった、という縦型ショートドラマを全 10 話で書いて。1 話 1 分。
```

```text
この小説を全 20 話のショートドラマに脚色して。1 話 1 分、まず人物設定とエピソード構成から。
```

```text
第 4 話を続けて。ラストのクリフハンガーをもっと強く。
```

シリーズバイブル（ログライン、固定の外見アンカー付きキャラクター表、ロケーション、エピソード構成）と、整った脚本フォーマットの各話が出力されます。例：[examples/01-script.md](examples/01-script.md)

### 脚本を分解する

```text
EP01 を Seedance 用のショットリストに分解して。9:16、アニメ調。
```

```text
この脚本を分解して：人物・ロケーション・小道具、それからショットリストと各ショットの動画プロンプトも。
```

```text
ショットリストを JSON で書き出して。
```

アセット表（キャラクター `C1…`、ロケーション `L1…`、小道具 `P1…`）、シーン一覧、番号付きショットリスト（ショットサイズ、アングル、カメラワーク、アクション、原文のセリフ、尺、つながり）、そしてショットごとの完全なプロンプトが出力されます。例：[examples/02-breakdown.md](examples/02-breakdown.md)

## Plot Party でショットリストを動画にする

分解結果はそのまま動画生成に使えるように設計されています。[Plot Party](https://plotparty.ai/ja) に脚本やストーリーのアイデアを貼り付けると、次のことができます。

- **キャラクターの一貫性**：すべてのショット・すべての話数で同じ顔（@Reference ロック）
- **9 コマ絵コンテ**：構図と立ち位置を統一
- **マルチショット動画**：Seedance 2.5、Kling、Veo、Sora、MiniMax Hailuo などを 1 つのワークスペースで
- **ワンクリック吹き替え**：40 言語に対応

[![Plot Party AI ショートドラマスタジオ](assets/plotparty-microdrama-studio.png)](https://plotparty.ai/ai-microdrama)

[![Plot Party AI ストーリー動画ジェネレーター](assets/plotparty-story-generator.png)](https://plotparty.ai/ai-story-generator)

### Plot Party MCP サーバーと組み合わせる

[Plot Party MCP サーバー](https://plotparty.ai/guide/mcp) をエージェントに接続すると、スキルがもう一歩先まで進めます。キャラクターの外見アンカーから三面図を生成し、シーンの 9 コマ絵コンテを描き、各ショットを動画としてレンダリングします。生成の前には必ず消費クレジットを提示し、確認を取ってから実行します。

**Claude Code**：このリポジトリには [`.mcp.json`](.mcp.json) が含まれているため、Claude Code で開くと Plot Party への接続が自動で提案されます。手動で追加する場合：

```bash
claude mcp add --transport http plotparty https://plotparty.ai/mcp
```

**ChatGPT・Google Gemini（Web 版、コード不要、30 秒）**

- **ChatGPT**：*設定 → アプリとコネクタ → カスタムコネクタを追加* を開き、`https://plotparty.ai/mcp` を貼り付けて、Plot Party アカウントでサインインします（OAuth 2.1）。
- **Google Gemini**：`gemini.google.com` → *設定 → 接続済みアプリ → カスタムコネクタを追加* を開き、`https://plotparty.ai/mcp` を貼り付けて、OAuth 2.1 で認可します。

Claude、Cursor、Codex など、その他の MCP クライアントの接続手順は [plotparty.ai/guide/mcp](https://plotparty.ai/guide/mcp) を参照してください。

## リポジトリ構成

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
├── .mcp.json             Plot Party MCP サーバー設定
└── assets/               スクリーンショット
```

## よくある質問

**脚本分解（スクリプトブレイクダウン）とは？**
脚本から制作に必要なものをすべて洗い出す作業です。キャラクター、ロケーション、小道具、衣装、そしてショットごとの撮影計画。AI 動画の場合はさらにショットごとのプロンプトを用意し、同じキャラクターを毎回同じ文で描写することで、顔や衣装がぶれないようにします。

**ショートドラマ（マイクロドラマ）とは？**
スマートフォン視聴向けに作られた、1 話 1〜3 分の縦型（9:16）連続ドラマです。ReelShort や DramaBox などのアプリで広まりました。各話は冒頭でフックを置き、クリフハンガーで終わります。

**プロンプトはどの AI 動画モデルで使えますか？**
プロンプトはモデルに依存しない構成（ショットサイズ、カメラワーク、キャラクターアンカー、ロケーション、セリフ、スタイル）です。Seedance、Kling、Veo、Sora、MiniMax Hailuo、Wan、Runway などで使えるほか、多数のモデルを 1 つのスタジオで扱える [Plot Party](https://plotparty.ai/ja) でもそのまま使えます。

**日本語で脚本を書けますか？**
はい。依頼した言語で脚本を書きます。分解時のセリフは脚本の言語のまま残り、プロンプトはデフォルトで英語です（多くの動画モデルは英語に最もよく従うため）。日本語のプロンプトが必要な場合は指定してください。

**Plot Party は必須ですか？**
いいえ。2 つのスキルは無料・MIT ライセンスで、どのエージェントでもオフラインで動作します。Plot Party は、結果を動画にしたいときに使うオプションです。

## ライセンス

[MIT](LICENSE) © [Plot Party](https://plotparty.ai/ja)
