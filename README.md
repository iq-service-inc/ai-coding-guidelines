# ai-coding-guidelines

IQS 的 **AI 協作全域行為規範**。一份 `CLAUDE.md`，四個原則，裝一次全部專案生效。

改寫自 [Andrej Karpathy 對 LLM 寫程式失敗模式的觀察](https://x.com/karpathy/status/2015883857489522876)，
以及 [multica-ai/andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills)（MIT）。

## 為什麼需要這一份

各 repo 的 `CLAUDE.md` 解決的是「**AI 不知道我們的事**」——技術棧、慣例、禁區、地雷。
這一份解決的是「**AI 的通病**」——它在所有專案、所有人身上都會犯的同一批錯：

1. **沉默的錯誤假設** — 猜了不確認，用很有自信的語氣執行一個錯誤前提。等你發現，diff 已經 300 行。
2. **什麼都要搞複雜** — 100 行能解決的事寫成 1000 行，抽象層越疊越肥，死碼不清。
3. **亂動不相干的東西** — 改掉或刪掉自己沒完全理解的註解和程式碼，就算跟任務無關。

|  | 本 repo（全域行為規範） | 專案 `CLAUDE.md` |
|---|---|---|
| 內容 | AI 該怎麼跟你協作 | 這個專案是什麼、有什麼規矩 |
| 變動 | 幾乎不變 | 隨專案演進持續補 |
| 放哪 | 一份，全域 | 每個 repo 根目錄各一份 |
| 誰維護 | 技術長統一維護 | 各 repo 主責者 |

⚠️ **不要把四原則複製進每個 repo 的 `CLAUDE.md`。** 複製 10 份就會漂移成 10 個版本，之後改不動。

## 安裝（一個指令）

裝完所有專案立刻生效，不用每個 repo 再設定。指令是 **append**，你既有的全域 `CLAUDE.md` 內容會保留。

**Windows（PowerShell）**

```powershell
$d="$env:USERPROFILE\.claude"; ni -ItemType Directory -Force $d | Out-Null; [IO.File]::AppendAllText("$d\CLAUDE.md", "`n" + (irm https://raw.githubusercontent.com/iq-service-inc/ai-coding-guidelines/HEAD/CLAUDE.md), (New-Object Text.UTF8Encoding $false))
```

**macOS / Linux**

```bash
mkdir -p ~/.claude && curl -sL https://raw.githubusercontent.com/iq-service-inc/ai-coding-guidelines/HEAD/CLAUDE.md >> ~/.claude/CLAUDE.md
```

裝好之後重開 Claude Code，用 `/memory` 可以確認內容有進去。

### 其他工具

同一份內容跟工具無關，直接貼進去就能用：

| 工具 | 放哪 |
|---|---|
| Claude Code | `~/.claude/CLAUDE.md`（Windows：`%USERPROFILE%\.claude\CLAUDE.md`） |
| Cowork / Claude Desktop | 專案資料夾 `CLAUDE.md` 最上方 |
| GitHub Copilot | `.github/copilot-instructions.md` |
| Cursor | `.cursor/rules/` |

## 專案層：怎麼幫一個 repo 寫 `CLAUDE.md`

本 repo 這份是**全域行為規範**，管的是 AI 的通病。各 repo 自己的 `CLAUDE.md` 管的是「AI 不知道我們的事」，兩步就能生出來：

1. 在 repo 根目錄開 Claude Code，跑 **`/init`** —— 它掃描 codebase 產出草稿（技術棧、build/test 指令、目錄結構，連 `.cursorrules` 與 `.github/copilot-instructions.md` 也會讀進來整併）
2. 貼上 **[補漏檢查表 prompt](prompts/claude-md-gap-check.md)** —— 讓它自己砍廢話、補上 `/init` 掃不出來的（核心流程、規格出處、高風險區、禁區、已知地雷），並把不確定的一次問完

> 已經有 `CLAUDE.md` 的 repo 也可以跑 `/init`，它會提出建議而不是覆蓋；但變更要當成 MR 來審。

### Prompt 索引

| Prompt | 什麼時候用 |
|---|---|
| [`prompts/claude-md-gap-check.md`](prompts/claude-md-gap-check.md) | 跑完 `/init` 之後，補上它掃不出來的禁區、地雷、規格出處 |
| [`prompts/commit-message.md`](prompts/commit-message.md) | 改完 code 要 commit 前，產出 Conventional Commits 訊息 |

## 更新

再跑一次安裝指令會**重複附加**。要更新請先把舊的段落從 `~/.claude/CLAUDE.md` 刪掉，再重跑。

## 維護

由技術長室統一維護。有想法走 issue 或 PR，不要各自在本機改 —— 改本機就等於沒有全域規範了。

## 授權

MIT。四原則原始出處為 [multica-ai/andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills)（MIT），本 repo 為中文化與在地化改寫。
