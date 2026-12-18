# Screenplay Skills: AI 대본 작성 & 대본 분석 스킬 (AI 영상용)

[English](README.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · **한국어**

오픈소스 [Agent Skills](https://agentskills.io) 두 가지를 담았습니다. **대본 작성**: 한 줄 아이디어를 바로 촬영할 수 있는 대본으로 씁니다. **대본 분석**: 대본을 캐릭터, 장소, 소품, 샷 리스트로 나누고, 샷마다 바로 붙여 넣을 수 있는 이미지/영상 프롬프트를 붙입니다. 세로형 **숏드라마(마이크로드라마)**, 단편 영화, 광고, 여러 회차의 시리즈를 위해 설계했으며 Seedance, Kling, Veo, Sora, MiniMax Hailuo 같은 AI 영상 모델에 맞춰져 있습니다.

올인원 AI 숏드라마 스튜디오 [Plot Party](https://plotparty.ai/ko)가 만들었습니다. Plot Party가 한 줄 스토리에서 캐릭터가 일관된 멀티샷 에피소드를 만들 때 쓰는 것과 같은 작성·분석 규칙입니다.

[![Plot Party — 올인원 AI 숏드라마 스튜디오](assets/plotparty-home.png)](https://plotparty.ai/ko)

| Skill | 기능 | 입력 → 출력 |
|---|---|---|
| [`script-writer`](skills/script-writer/SKILL.md) | 대본과 숏드라마 시리즈 작성 | 아이디어 / 시놉시스 / 소설 챕터 → 로그라인, 등장인물, 장소, 회차 구성, 회차별 완성 대본 |
| [`script-breakdown`](skills/script-breakdown/SKILL.md) | 제작용 대본 분석 | 대본 / 스토리 → 에셋 표, 씬 목록, 샷 리스트, 샷별 이미지·영상 프롬프트, JSON/CSV |

```
 아이디어 ──▶ script-writer ──▶ 대본 ──▶ script-breakdown ──▶ 샷 리스트 + 프롬프트 ──▶ AI 영상 (Plot Party)
```

## 설치

스킬은 일반 Markdown(`SKILL.md`) 파일이라 Agent Skills를 지원하는 에이전트라면 어디서든 동작합니다.

**Claude Code**

```bash
/plugin marketplace add PlotPartyAI/screenplay-skills
/plugin install screenplay-skills@plotparty
```

**모든 에이전트 (Claude Code, Cursor, Codex, Gemini CLI, OpenCode 등): skills CLI 사용**

```bash
npx skills add PlotPartyAI/screenplay-skills
```

**수동 설치**

```bash
git clone https://github.com/PlotPartyAI/screenplay-skills.git
cp -r screenplay-skills/skills/* ~/.claude/skills/        # Claude Code
# Cursor: .cursor/skills/   ·   Codex: ~/.codex/skills/
```

**Claude.ai / Claude 데스크톱:** 스킬 폴더(예: `skills/script-writer`)를 zip으로 묶어 *설정 → 기능 → Skills*에서 업로드합니다.

## 사용법

원하는 것을 그대로 말하면 됩니다. 에이전트가 알맞은 스킬을 알아서 불러옵니다.

### 대본 쓰기

```text
인턴이 사실 회장의 후계자라는 세로형 숏드라마를 10화로 써 줘. 회당 1분.
```

```text
이 소설을 20화짜리 숏드라마로 각색해 줘. 회당 1분, 먼저 인물 소개와 회차 구성부터.
```

```text
4화 이어서 써 줘. 엔딩 클리프행어를 더 세게.
```

시리즈 바이블(로그라인, 고정된 외형 앵커가 있는 캐릭터 표, 장소, 회차 구성)과 깔끔한 대본 형식의 회차별 대본을 받게 됩니다. 예시: [examples/01-script.md](examples/01-script.md)

### 대본 분석하기

```text
EP01을 Seedance용 샷 리스트로 분석해 줘. 9:16, 애니메이션 스타일.
```

```text
이 대본 분석해 줘: 인물, 장소, 소품, 그리고 샷 리스트와 샷별 영상 프롬프트까지.
```

```text
샷 리스트를 JSON으로 내보내 줘.
```

에셋 표(캐릭터 `C1…`, 장소 `L1…`, 소품 `P1…`), 씬 목록, 번호가 매겨진 샷 리스트(샷 크기, 앵글, 카메라 무빙, 액션, 원문 대사, 길이, 연속성), 그리고 샷마다 완성된 프롬프트를 받게 됩니다. 예시: [examples/02-breakdown.md](examples/02-breakdown.md)

## Plot Party로 샷 리스트를 영상으로 만들기

분석 결과는 바로 영상으로 생성할 수 있도록 설계되었습니다. [Plot Party](https://plotparty.ai/ko)에 대본이나 스토리 아이디어를 붙여 넣으면 다음을 얻을 수 있습니다.

- **캐릭터 일관성**: 모든 샷과 모든 회차에서 같은 얼굴 (@Reference 잠금)
- **9컷 스토리보드**: 구도와 동선을 일관되게 유지
- **멀티샷 영상**: Seedance 2.5, Kling, Veo, Sora, MiniMax Hailuo 등을 한 작업 공간에서
- **원클릭 더빙**: 40개 언어 지원

[![Plot Party AI 숏드라마 스튜디오](assets/plotparty-microdrama-studio.png)](https://plotparty.ai/ai-microdrama)

[![Plot Party AI 스토리 영상 생성기](assets/plotparty-story-generator.png)](https://plotparty.ai/ai-story-generator)

### Plot Party MCP 서버와 함께 쓰기

[Plot Party MCP 서버](https://plotparty.ai/guide/mcp)를 에이전트에 연결하면 스킬이 한 걸음 더 나아갑니다. 캐릭터 외형 앵커로 3면도를 만들고, 씬의 9컷 스토리보드를 그리고, 각 샷을 영상으로 렌더링합니다. 에이전트는 생성 전에 항상 소모 크레딧을 보여 주고 확인을 받은 뒤에 실행합니다.

**Claude Code**: 이 저장소에는 [`.mcp.json`](.mcp.json)이 포함되어 있어 Claude Code로 열면 Plot Party 연결을 자동으로 제안합니다. 직접 추가하려면:

```bash
claude mcp add --transport http plotparty https://plotparty.ai/mcp
```

**ChatGPT·Google Gemini 웹 (코드 없이 30초)**

- **ChatGPT**: *설정 → 앱 및 커넥터 → 맞춤 커넥터 추가*를 열고 `https://plotparty.ai/mcp`를 붙여 넣은 뒤 Plot Party 계정으로 로그인합니다 (OAuth 2.1).
- **Google Gemini**: `gemini.google.com` → *설정 → 연결된 앱 → 맞춤 커넥터 추가*를 열고 `https://plotparty.ai/mcp`를 붙여 넣은 뒤 OAuth 2.1로 승인합니다.

Claude, Cursor, Codex 등 다른 MCP 클라이언트의 연결 방법은 [plotparty.ai/guide/mcp](https://plotparty.ai/guide/mcp)를 참고하세요.

## 저장소 구조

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
├── .mcp.json             Plot Party MCP 서버 설정
└── assets/               스크린샷
```

## 자주 묻는 질문

**대본 분석(스크립트 브레이크다운)이란?**
대본에서 제작에 필요한 모든 것을 뽑아 정리하는 작업입니다. 캐릭터, 장소, 소품, 의상, 그리고 샷별 촬영 계획. AI 영상에서는 여기에 샷마다 프롬프트를 더하고, 같은 캐릭터를 매번 같은 문장으로 묘사해 얼굴과 의상이 흔들리지 않게 합니다.

**숏드라마(마이크로드라마)란?**
스마트폰 시청용으로 만든 회당 1~3분짜리 세로형(9:16) 시리즈입니다. ReelShort, DramaBox 같은 앱을 통해 널리 퍼졌습니다. 각 회차는 도입부의 훅으로 시작해 클리프행어로 끝납니다.

**프롬프트는 어떤 AI 영상 모델에서 쓸 수 있나요?**
프롬프트는 모델에 종속되지 않는 구조(샷 크기, 카메라 무빙, 캐릭터 앵커, 장소, 대사, 스타일)입니다. Seedance, Kling, Veo, Sora, MiniMax Hailuo, Wan, Runway 등에서 쓸 수 있고, 여러 모델을 한 스튜디오에서 쓸 수 있는 [Plot Party](https://plotparty.ai/ko)에서도 바로 쓸 수 있습니다.

**한국어로 대본을 쓸 수 있나요?**
네. 요청한 언어로 대본을 씁니다. 분석할 때 대사는 대본의 언어 그대로 두고, 프롬프트는 기본적으로 영어로 씁니다(대부분의 영상 모델이 영어를 가장 잘 따르기 때문). 한국어 프롬프트가 필요하면 지정해 주세요.

**Plot Party가 꼭 필요한가요?**
아니요. 두 스킬은 무료이며 MIT 라이선스로, 어떤 에이전트에서든 오프라인으로 동작합니다. Plot Party는 결과를 영상으로 만들고 싶을 때 쓰는 선택 사항입니다.

## 라이선스

[MIT](LICENSE) © [Plot Party](https://plotparty.ai/ko)
