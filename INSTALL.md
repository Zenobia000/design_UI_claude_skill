# 安裝指南

本文件說明三種安裝方式、目錄階層、衝突優先序、以及驗證步驟。

---

## 安裝方式

Claude Code 支援三層 skills 來源，依優先序由高到低為：**enterprise > user > project**。

### 1. 專案層（建議用於團隊共享）

把整份 repo 作為專案的一部分，team 成員 `git clone` 後即可在該專案下使用全部 skills。

```bash
git clone https://github.com/Zenobia000/design_UI_claude_skill.git my-project
cd my-project
```

優點：版本控制、團隊一致、可隨專案演進。
缺點：僅在該專案目錄底下生效。

### 2. 使用者層（建議用於個人全域）

把 skills 複製到 `~/.claude/skills/`，所有專案皆可使用。

```bash
git clone https://github.com/Zenobia000/design_UI_claude_skill.git
mkdir -p ~/.claude/skills
cp -r design_UI_claude_skill/.claude/skills/* ~/.claude/skills/
```

優點：跨專案可用、個人偏好。
缺點：團隊成員需各自安裝。

### 3. 子集挑選（建議資源受限或專注特定領域）

只取需要的 skill：

```bash
# 例：只要 Anthropic frontend-design 與 Vercel react-best-practices
cp -r design_UI_claude_skill/.claude/skills/frontend-design ~/.claude/skills/
cp -r design_UI_claude_skill/.claude/skills/react-best-practices ~/.claude/skills/
```

---

## 標準目錄階層

Claude Code 對 skill 的辨識需符合以下結構（以 `frontend-design` 為例）：

```
.claude/skills/frontend-design/
├── SKILL.md          必要：YAML frontmatter + Markdown 指令
├── LICENSE.txt       選用：原始授權
├── references/       選用：參考文件
├── scripts/          選用：可執行腳本
└── ...               其他附帶資源
```

`SKILL.md` 開頭必須是 YAML frontmatter，至少包含 `name` 與 `description`：

```yaml
---
name: skill-name
description: 一句話描述觸發情境（精準的描述更容易被正確啟動）
---
```

---

## 驗證安裝

### 1. 檢查檔案就位

```bash
ls .claude/skills/    # 專案層
# 或
ls ~/.claude/skills/  # 使用者層
```

應看到 9 個資料夾：`accesslint-audit`、`bencium-controlled-ux-designer`、`bencium-innovative-ux-designer`、`composition-patterns`、`frontend-design`、`react-best-practices`、`react-native-skills`、`ui-ux-pro-max`、`web-design-guidelines`。

### 2. 檢查每個 SKILL.md 結構

```bash
find .claude/skills -name "SKILL.md" -exec head -5 {} \;
```

每份檔案應以 `---` 起頭、含 `name:` 與 `description:`。

### 3. 在 Claude Code 內驗證

開啟 Claude Code 後，輸入測試提示：

```text
Build a landing page for a fintech startup. Dark, editorial tone.
```

若 `frontend-design` 被自動觸發，會在回應中看到設計思考流程（purpose / tone / constraints / differentiation）。

---

## 命名衝突處理

若你已經有同名 skill，依優先序：enterprise > user > project。安裝前可先檢查：

```bash
ls ~/.claude/skills/ | sort > /tmp/user_skills.txt
ls .claude/skills/ | sort > /tmp/proj_skills.txt
diff /tmp/user_skills.txt /tmp/proj_skills.txt
```

若有衝突且想保留兩者，可將其中一份重新命名（修改資料夾名稱與 `SKILL.md` 內 `name:` 欄位需一致）。

---

## 移除

```bash
# 專案層
rm -rf .claude/skills/<skill-name>

# 使用者層
rm -rf ~/.claude/skills/<skill-name>
```

---

## 常見問題

**Q: skills 沒有被自動觸發？**
A: Claude Code 用 description 比對任務意圖，請確認你的提示有提到該 skill 描述中的關鍵字。也可在提示中明確指定，例如「use the frontend-design skill to build...」。

**Q: 多個 skill 同時觸發會衝突嗎？**
A: 不會。不同 skill 各管各的領域（創意 vs. 稽核 vs. 效能），互補而非衝突。

**Q: 我可以修改安裝後的 skill 嗎？**
A: 可以，但建議在 fork 或 user 層做修改，避免污染專案層的版本控制。
