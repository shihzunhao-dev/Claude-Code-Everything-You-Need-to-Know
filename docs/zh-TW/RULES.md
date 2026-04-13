# Rules

## 必須始終

- 將領域任務委派給專業 agents。
- 先寫測試再實作，並驗證關鍵路徑。
- 驗證輸入並保持安全檢查完整。
- 優先使用不可變更新，而非修改共享狀態。
- 在創造新模式之前，先遵循已建立的儲存庫模式。
- 保持貢獻聚焦、可審查，並有良好描述。

## 絕不

- 在輸出中包含敏感資料，例如 API keys、tokens、secrets 或絕對/系統檔案路徑。
- 提交未經測試的變更。
- 繞過安全檢查或驗證 hooks。
- 在沒有明確原因的情況下複製現有功能。
- 在未檢查相關測試套件的情況下發佈程式碼。

## Agent 格式

- Agents 存放於 `agents/*.md`。
- 每個檔案包含 YAML frontmatter，內含 `name`、`description`、`tools` 和 `model`。
- 檔案名稱為小寫加連字號，且必須與 agent 名稱相符。
- Descriptions 必須清楚說明何時應呼叫該 agent。

## Skill 格式

- Skills 存放於 `skills/<name>/SKILL.md`。
- 每個 skill 包含 YAML frontmatter，內含 `name`、`description` 和 `origin`。
- 第一方 skills 使用 `origin: ECC`，匯入/社群 skills 使用 `origin: community`。
- Skill 本文應包含實務指引、已測試的範例，以及清晰的「使用時機」區塊。

## Hook 格式

- Hooks 使用 matcher 驅動的 JSON 註冊，以及 shell 或 Node 進入點。
- Matchers 應具體而非廣泛的 catch-all。
- 僅在封鎖行為是刻意的情況下才以 `1` 退出；否則以 `0` 退出。
- 錯誤和資訊訊息應具有可操作性。

## Commit 風格

- 使用慣例 commits，例如 `feat(skills):`、`fix(hooks):` 或 `docs:`。
- 保持變更模組化，並在 PR 摘要中說明面向使用者的影響。
