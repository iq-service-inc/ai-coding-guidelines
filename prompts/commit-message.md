# Commit 訊息 prompt（Conventional Commits）

改完 code、準備 commit 前，**把下面整段貼給 Claude**。它會讀實際的 diff、判斷這批變更該不該拆，然後產出符合 [Conventional Commits](https://www.conventionalcommits.org/zh-hant/) 的訊息。

> 重點不在格式。多數爛 commit 不是格式錯，是**一個 commit 裡塞了三件事**——所以 prompt 第一段是要它先檢查該不該拆，格式才有意義。

---

## 直接複製以下全部

```text
看 git diff --staged（沒 stage 就看 git status + git diff），依 Conventional Commits 產出 commit message。

【先做這件事】
檢查這批變更是不是同一件事。如果混了兩件以上（順手的格式化、不相關的重構、
兩個獨立功能），不要硬塞成一個 commit —— 列出該拆成幾個 commit、各自 stage
哪些檔，等我確認再繼續。

【格式規則】
1. <type>(<scope>): <描述>
   type 只用：feat fix docs refactor perf test build ci chore revert
2. scope 用實際模組或目錄名（例：api、KBCore、S6-frontend），不確定就省略
3. 描述用祈使句、句尾不加句號、≤ 50 字元（中文 ≤ 25 字）
   寫「達成了什麼」，不是「改了哪個檔案」
4. 破壞性變更：type 後加 !，並在 footer 寫 BREAKING CHANGE: <說明>
5. body（每行 ≤ 72 字元）只在需要時寫，且只寫「為什麼這樣改」與「取捨」，
   不要重述 diff —— diff 我自己看得到
6. footer 關聯 issue：Refs: #<id>；這個 commit 真的修掉的才用 Closes: #<id>

【輸出】
- 單一 commit → 給完整 commit message，純文字可直接貼
- 該拆 → 給拆分方案 + 每個 commit 的訊息與要 stage 的檔案

不要自己執行 git commit 或 git push，等我確認。
```

---

## 格式速查

```
<type>(<scope>): <描述>

<body：為什麼這樣改，不是改了什麼>

<footer：BREAKING CHANGE / Refs: #123>
```

| type | 用在 | type | 用在 |
|---|---|---|---|
| `feat` | 新功能（SemVer MINOR） | `test` | 測試 |
| `fix` | 修 bug（SemVer PATCH） | `build` | 建置 / 相依套件 |
| `docs` | 文件 | `ci` | pipeline |
| `refactor` | 重構，行為不變 | `chore` | 雜項 |
| `perf` | 效能 | `revert` | 還原 |

規格只強制 `feat` 與 `fix`（對應 SemVer 的 MINOR / PATCH），其餘是 [commitlint 通行慣例](https://github.com/conventional-changelog/commitlint/tree/master/%40commitlint/config-conventional)。

**範例**

```
feat(api): 支援批次匯入客戶備註

Refs: #7542
```

```
fix(KBCore)!: 改用 Passportcode.Decode 取得 ao_sid

原本直接讀 cookie，租戶切換時會取到上一個租戶的 sid。
取不到一律回錯誤，不再 fallback 到預設值。

BREAKING CHANGE: 呼叫端必須帶合法 passportcode，否則回 401
Refs: #7601
```

---

## 為什麼值得換

現行的「`MMDD 工作項目` + `(A)/(M)` 條列」寫的是**改了哪些檔**，那是 diff 已經有的資訊。Conventional Commits 寫的是**這個 commit 達成什麼**，差別在：

- changelog 與版號可以自動產生（`feat` → MINOR、`fix` → PATCH、`BREAKING CHANGE` → MAJOR）
- 可以用 commitlint 在 CI 擋掉不合格式的訊息，不用靠人盯
- 半年後查「這個功能什麼時候進去的」，`git log --grep="^feat"` 一行就找得到

⚠️ **要保留的**：`Refs: #<GitLab issue id>` footer。處內的追溯性靠這個，換格式不能換掉它。

---

## 相關

- [Conventional Commits v1.0.0 規格書](https://www.conventionalcommits.org/zh-hant/v1.0.0/)
- [CLAUDE.md 補漏檢查表](claude-md-gap-check.md)
- 全域行為規範（AI 協作四原則）：本 repo 的 [`CLAUDE.md`](../CLAUDE.md)
