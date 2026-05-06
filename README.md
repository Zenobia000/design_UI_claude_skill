# design_UI_claude_skill

UI/UX 工程師專用 Claude Code Skill 集大成包。一鍵整合 Anthropic、Vercel、AccessLint、NextLevelBuilder、Bencium 等社群最受歡迎的 9 個 skills，覆蓋從創意設計、組件架構、效能優化到無障礙稽核的完整 UI/UX 工作流。

來源出處：Snyk 文章 [Top 8 Claude Skills for UI/UX Engineers](https://snyk.io/articles/top-claude-skills-for-ui-ux-engineers/)。

---

## 收錄 Skills 一覽

| # | Skill | 來源 | 授權 | 用途 |
|---|---|---|---|---|
| 1 | `frontend-design` | [anthropics/skills](https://github.com/anthropics/skills) | Apache-2.0 | 高辨識度 UI 創意設計，擺脫 AI 泛化美學 |
| 2 | `web-design-guidelines` | [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) | MIT | 100+ 條 Web Interface Guidelines 稽核（無障礙、效能、UX） |
| 3 | `react-best-practices` | [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) | MIT | React/Next.js 效能優化（57 條規則、8 大類） |
| 4 | `composition-patterns` | [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) | MIT | React 組件組合模式（compound components、context、explicit variants） |
| 5 | `react-native-skills` | [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) | MIT | React Native / Expo 行動端 UI 效能與互動模式 |
| 6 | `ui-ux-pro-max` | [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | MIT | 50+ 風格、161 色票、57 字體配對、99 UX 準則資料庫 |
| 7 | `bencium-innovative-ux-designer` | [bencium/bencium-claude-code-design-skill](https://github.com/bencium/bencium-claude-code-design-skill) | MIT | 大膽創意導向的完整 UX 設計參考（含 ACCESSIBILITY/MOTION/RESPONSIVE 規格） |
| 8 | `bencium-controlled-ux-designer` | [bencium/bencium-claude-code-design-skill](https://github.com/bencium/bencium-claude-code-design-skill) | MIT | 重視一致性與控制的 UX 設計變體 |
| 9 | `accesslint-audit` | [accesslint/claude-marketplace](https://github.com/accesslint/claude-marketplace) | MIT | WCAG 2.2 無障礙稽核（report / fix 雙模式） |

---

## 目錄結構

```
design_UI_claude_skill/
├── README.md                          本檔
├── LICENSE                            匯整層（MIT）
├── INSTALL.md                         安裝指南
├── docs/
│   └── ATTRIBUTIONS.md                各 skill 來源歸屬與授權
└── .claude/
    └── skills/
        ├── frontend-design/           Anthropic 創意設計
        ├── web-design-guidelines/     Vercel Web 稽核
        ├── react-best-practices/      Vercel React 效能
        ├── composition-patterns/      Vercel 組合模式
        ├── react-native-skills/       Vercel 行動端
        ├── ui-ux-pro-max/             設計知識庫
        ├── bencium-innovative-ux-designer/
        ├── bencium-controlled-ux-designer/
        └── accesslint-audit/          無障礙稽核
```

---

## 快速開始

### 方式一：專案層（與團隊共用）

```bash
git clone https://github.com/Zenobia000/design_UI_claude_skill.git my-project
cd my-project
# 開啟 Claude Code，skills 會在 .claude/skills/ 自動被載入
```

### 方式二：使用者層（個人全域可用）

```bash
git clone https://github.com/Zenobia000/design_UI_claude_skill.git
cp -r design_UI_claude_skill/.claude/skills/* ~/.claude/skills/
```

### 方式三：挑選單一 skill

```bash
cp -r design_UI_claude_skill/.claude/skills/frontend-design ~/.claude/skills/
```

更多細節請見 [INSTALL.md](./INSTALL.md)。

---

## 使用情境組合建議

不同需求對應不同 skill 組合，以下是經驗法則：

| 任務類型 | 推薦組合 |
|---|---|
| 設計 Landing Page / 行銷頁 | `frontend-design` + `ui-ux-pro-max` + `web-design-guidelines` |
| 建構 SaaS Dashboard | `bencium-controlled-ux-designer` + `composition-patterns` + `react-best-practices` |
| 維護 Design System / 組件庫 | `composition-patterns` + `web-design-guidelines` + `accesslint-audit` |
| 行動 App（React Native） | `react-native-skills` + `ui-ux-pro-max` + `bencium-innovative-ux-designer` |
| 無障礙稽核（WCAG） | `accesslint-audit` + `web-design-guidelines` |
| Pre-launch UI 品質檢查 | `web-design-guidelines` + `accesslint-audit` + `react-best-practices` |

---

## 觸發方式

Claude Code 採用 progressive disclosure：每個 skill 在啟動時只載入 frontmatter 的 `name` 與 `description`（約 100 tokens），實際被觸發時才載入完整內容。

大多數 skills 會根據任務內容自動啟動，例如：

```text
Build a landing page for a fintech startup. Dark, editorial tone.
→ 自動觸發 frontend-design

Review my UI code for accessibility issues
→ 自動觸發 web-design-guidelines / accesslint-audit

Refactor this component to avoid boolean prop proliferation
→ 自動觸發 composition-patterns

Why is this FlatList scrolling slowly?
→ 自動觸發 react-native-skills
```

部分 skill 支援 `argument-hint`，可作為 slash command 直接呼叫，例如：

```text
/web-design-guidelines src/components/**/*.tsx
```

---

## 安全提醒

Snyk 的 ToxicSkills 研究指出，36% 的社群 skills 內含 prompt injection 風險。本專案僅匯集來自可信來源（Anthropic、Vercel Labs、AccessLint、NextLevelBuilder、Bencium）並維持原始檔案不變。安裝前仍建議：

1. 閱讀每個 skill 的 `SKILL.md` 與 `allowed-tools` 欄位
2. 檢查 bundled scripts（特別是 `*.py`、`*.sh`）
3. 對需要 Bash 權限的 skill 額外審視

詳細歸屬請見 [docs/ATTRIBUTIONS.md](./docs/ATTRIBUTIONS.md)。

---

## 授權

匯整層採 MIT License（見 [LICENSE](./LICENSE)）。
各 skill 沿用原作者授權，請見每個 skill 目錄內的 `LICENSE.txt`（若有）或上方表格。

## 致謝

感謝以下原作者開放原始碼的優質 skill：
- Anthropic
- Vercel Engineering
- AccessLint
- Next Level Builder
- Bencium

以及 Snyk 撰寫的彙整文章作為起點。
