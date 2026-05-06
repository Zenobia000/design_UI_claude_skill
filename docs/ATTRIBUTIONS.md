# Attributions

本專案為 Claude Code Skills 的整合包（aggregation），所有 skill 內容皆來自原作者。本檔列出每個 skill 的來源、授權與引用版本。

匯整層（README/INSTALL/docs/.gitignore）採 MIT License，詳見專案根目錄 `LICENSE`。

---

## 1. frontend-design

- 作者：Anthropic
- 來源：https://github.com/anthropics/skills
- 取用路徑：`skills/frontend-design/`
- 授權：Apache License 2.0（原 LICENSE.txt 已保留於 `.claude/skills/frontend-design/LICENSE.txt`）
- 取用日期：2026-05-06

## 2. web-design-guidelines

- 作者：Vercel Labs
- 來源：https://github.com/vercel-labs/agent-skills
- 取用路徑：`skills/web-design-guidelines/`
- 授權：MIT
- 取用日期：2026-05-06

## 3. react-best-practices

- 作者：Vercel Engineering
- 來源：https://github.com/vercel-labs/agent-skills
- 取用路徑：`skills/react-best-practices/`
- 授權：MIT
- 取用日期：2026-05-06

## 4. composition-patterns

- 作者：Vercel Engineering
- 來源：https://github.com/vercel-labs/agent-skills
- 取用路徑：`skills/composition-patterns/`
- 授權：MIT
- 取用日期：2026-05-06

## 5. react-native-skills

- 作者：Vercel Engineering
- 來源：https://github.com/vercel-labs/agent-skills
- 取用路徑：`skills/react-native-skills/`
- 授權：MIT
- 取用日期：2026-05-06

## 6. ui-ux-pro-max

- 作者：Next Level Builder
- 來源：https://github.com/nextlevelbuilder/ui-ux-pro-max-skill
- 取用路徑：`.claude/skills/ui-ux-pro-max/`
- 授權：MIT (Copyright (c) 2024 Next Level Builder)
- 取用日期：2026-05-06
- 包含內容：SKILL.md 主檔、data/（10+ CSV 資料集，含 styles、colors、typography、products 等）、scripts/（Python 搜尋工具：search.py / design_system.py / core.py）、templates/（HTML/CSS 模板）
- 備註：原 repo 透過 symlink 引用 `src/ui-ux-pro-max/`，本整合包已解開為實體檔案。如需另一個獨立的 npm CLI（`cli/`），請至原 repo 取得。

## 7. bencium-innovative-ux-designer

- 作者：Bencium
- 來源：https://github.com/bencium/bencium-claude-code-design-skill
- 取用路徑：`bencium-innovative-ux-designer/skills/bencium-innovative-ux-designer/`
- 授權：MIT
- 取用日期：2026-05-06
- 包含參考文件：ACCESSIBILITY.md、MOTION-SPEC.md、RESPONSIVE-DESIGN.md、DESIGN-SYSTEM-TEMPLATE.md
- 備註：原始結構為 plugin 包裝（`bencium-innovative-ux-designer/skills/...`），本整合包扁平化為標準 skill 結構以利 Claude Code 直接識別。

## 8. bencium-controlled-ux-designer

- 作者：Bencium
- 來源：https://github.com/bencium/bencium-claude-code-design-skill
- 取用路徑：`bencium-controlled-ux-designer/skills/bencium-controlled-ux-designer/`
- 授權：MIT
- 取用日期：2026-05-06
- 包含參考文件：ACCESSIBILITY.md、MOTION-SPEC.md、RESPONSIVE-DESIGN.md、DESIGN-SYSTEM-TEMPLATE.md
- 備註：與 innovative 版本同 repo，扁平化處理同上。

## 9. accesslint-audit

- 作者：AccessLint
- 來源：https://github.com/accesslint/claude-marketplace
- 取用路徑：`plugins/accesslint/skills/audit/`
- 授權：MIT
- 取用日期：2026-05-06
- 備註：原 skill 名稱為 `audit`，為避免命名過於通用造成衝突，整合包改命名為 `accesslint-audit`。SKILL.md 內 `name: audit` 維持原樣。原 repo 另附 MCP server（`@accesslint/mcp`）提供色彩對比計算工具，需另行依其 README 安裝。

---

## 來源文章

本整合包的選材依據：
[Top 8 Claude Skills for UI/UX Engineers — Snyk](https://snyk.io/articles/top-claude-skills-for-ui-ux-engineers/)
作者：Stephen Thoemmes

---

## 變更聲明

依照 Apache 2.0 與 MIT 授權之要求，本整合包僅做以下調整：

1. 將部分 plugin 結構扁平化為標準 skill 結構（Bencium）
2. 重新命名一個過於通用的 skill 名稱（`audit` → `accesslint-audit`）作為資料夾名稱，但 SKILL.md 內部 `name` 欄位維持原作者命名
3. 新增頂層整合層文件（README、INSTALL、本檔、LICENSE）

各 skill 的 SKILL.md 與相關原始檔案內容均維持原樣，未做任何修改。
