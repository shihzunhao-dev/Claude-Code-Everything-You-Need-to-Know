---
name: claude-devfleet
description: 通過 Claude DevFleet 協調多 agent 程式設計任務——規劃專案、在隔離的 worktree 中並行派送 agent、監控進度並讀取結構化報告。
origin: community
---

# Claude DevFleet 多 Agent 協調

## 何時使用

當你需要派送多個 Claude Code agent 並行處理程式設計任務時使用此 skill。每個 agent 在隔離的 git worktree 中以完整工具執行。

需要通過 MCP 連接的運行中 Claude DevFleet 實例：
```bash
claude mcp add devfleet --transport http http://localhost:18801/mcp
```

## 運作方式

```
用戶 → "建立帶認證和測試的 REST API"
  ↓
plan_project(prompt) → project_id + mission DAG
  ↓
向用戶展示計劃 → 獲得批准
  ↓
dispatch_mission(M1) → Agent 1 在 worktree 中生成
  ↓
M1 完成 → 自動合併 → 自動派送 M2（依賴 M1）
  ↓
M2 完成 → 自動合併
  ↓
get_report(M2) → files_changed、what_done、errors、next_steps
  ↓
向用戶回報
```

### 工具

| 工具 | 用途 |
|------|---------|
| `plan_project(prompt)` | AI 將描述分解為帶鏈式 mission 的專案 |
| `create_project(name, path?, description?)` | 手動建立專案，回傳 `project_id` |
| `create_mission(project_id, title, prompt, depends_on?, auto_dispatch?)` | 添加 mission。`depends_on` 是 mission ID 字串的清單（如 `["abc-123"]`）。設定 `auto_dispatch=true` 以在依賴滿足時自動啟動。 |
| `dispatch_mission(mission_id, model?, max_turns?)` | 在 mission 上啟動 agent |
| `cancel_mission(mission_id)` | 停止運行中的 agent |
| `wait_for_mission(mission_id, timeout_seconds?)` | 阻塞直到 mission 完成（見下方注意） |
| `get_mission_status(mission_id)` | 無阻塞地檢查 mission 進度 |
| `get_report(mission_id)` | 讀取結構化報告（變更的檔案、已測試、錯誤、下一步） |
| `get_dashboard()` | 系統概覽：運行中的 agent、統計、最近活動 |
| `list_projects()` | 瀏覽所有專案 |
| `list_missions(project_id, status?)` | 列出專案中的 mission |

> **關於 `wait_for_mission` 的注意事項：** 這會阻塞對話長達 `timeout_seconds`（預設 600）。對於長時間運行的 mission，優先使用每 30-60 秒輪詢 `get_mission_status`，這樣用戶可以看到進度更新。

### 工作流程：計劃 → 派送 → 監控 → 報告

1. **計劃**：調用 `plan_project(prompt="...")`→ 回傳 `project_id` + 帶 `depends_on` 鏈和 `auto_dispatch=true` 的 mission 清單。
2. **展示計劃**：向用戶呈現 mission 標題、類型和依賴鏈。
3. **派送**：在根 mission（空的 `depends_on`）上調用 `dispatch_mission(mission_id=<first_mission_id>)`。其餘 mission 在依賴完成時自動派送（因為 `plan_project` 在它們上設定了 `auto_dispatch=true`）。
4. **監控**：調用 `get_mission_status(mission_id=...)` 或 `get_dashboard()` 檢查進度。
5. **報告**：mission 完成後調用 `get_report(mission_id=...)`。與用戶分享要點。

### 並發性

DevFleet 預設最多執行 3 個並發 agent（通過 `DEVFLEET_MAX_AGENTS` 設定）。當所有槽都滿時，帶 `auto_dispatch=true` 的 mission 在 mission watcher 中排隊，並在槽空出時自動派送。檢查 `get_dashboard()` 查看當前槽使用情況。

## 範例

### 完全自動：計劃並啟動

1. `plan_project(prompt="...")`→ 展示帶 mission 和依賴的計劃。
2. 派送第一個 mission（空 `depends_on` 的那個）。
3. 其餘 mission 在依賴解決時自動派送（它們有 `auto_dispatch=true`）。
4. 回報專案 ID 和 mission 數量，讓用戶知道啟動了什麼。
5. 定期用 `get_mission_status` 或 `get_dashboard()` 輪詢，直到所有 mission 達到終態（`completed`、`failed` 或 `cancelled`）。
6. 對每個終態 mission 調用 `get_report(mission_id=...)`——摘要成功並指出帶錯誤和下一步的失敗。

### 手動：逐步控制

1. `create_project(name="My Project")` → 回傳 `project_id`。
2. 對第一個（根）mission 調用 `create_mission(project_id=project_id, title="...", prompt="...", auto_dispatch=true)` → 捕獲 `root_mission_id`。
   對每個後續任務調用 `create_mission(project_id=project_id, title="...", prompt="...", auto_dispatch=true, depends_on=["<root_mission_id>"])`。
3. 在第一個 mission 上調用 `dispatch_mission(mission_id=...)` 以啟動鏈。
4. 完成後調用 `get_report(mission_id=...)`。

### 帶審查的順序

1. `create_project(name="...")` → 獲取 `project_id`。
2. `create_mission(project_id=project_id, title="Implement feature", prompt="...")` → 獲取 `impl_mission_id`。
3. `dispatch_mission(mission_id=impl_mission_id)`，然後用 `get_mission_status` 輪詢直到完成。
4. `get_report(mission_id=impl_mission_id)` 審查結果。
5. `create_mission(project_id=project_id, title="Review", prompt="...", depends_on=[impl_mission_id], auto_dispatch=true)` — 因為依賴已滿足而自動啟動。

## 準則

- 在派送前始終向用戶確認計劃，除非他們說可以繼續。
- 在回報狀態時包含 mission 標題和 ID。
- 如果 mission 失敗，在重試前讀取其報告。
- 在批量派送前檢查 `get_dashboard()` 的 agent 槽可用性。
- Mission 依賴形成 DAG——不要建立循環依賴。
- 每個 agent 在隔離的 git worktree 中執行，並在完成後自動合併。如果發生合併衝突，變更保留在 agent 的 worktree 分支上以供手動解決。
- 手動建立 mission 時，如果希望在依賴完成時自動觸發，始終設定 `auto_dispatch=true`。沒有此 flag，mission 保持在 `draft` 狀態。
