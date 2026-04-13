# 效能優化

## 模型選擇策略

**Haiku 4.5**（Sonnet 90% 能力，3 倍成本節省）：
- 頻繁呼叫的輕量 agents
- 配對程式設計和程式碼產生
- 多 agent 系統中的 worker agents

**Sonnet 4.6**（最佳程式碼模型）：
- 主要開發工作
- 協調多 agent 工作流程
- 複雜程式碼任務

**Opus 4.5**（最深度推理）：
- 複雜架構決策
- 最大推理需求
- 研究和分析任務

## 上下文視窗管理

避免在上下文視窗的最後 20% 進行：
- 大規模重構
- 跨多個檔案的功能實作
- 除錯複雜互動

較低上下文敏感度任務：
- 單檔案編輯
- 獨立工具建立
- 文件更新
- 簡單 Bug 修復

## Extended Thinking + Plan 模式

Extended thinking 預設啟用，為內部推理保留最多 31,999 個 token。

透過以下方式控制 extended thinking：
- **切換**：Option+T（macOS）/ Alt+T（Windows/Linux）
- **設定**：在 `~/.claude/settings.json` 中設定 `alwaysThinkingEnabled`
- **預算上限**：`export MAX_THINKING_TOKENS=10000`
- **詳細模式**：Ctrl+O 查看思考輸出

對於需要深度推理的複雜任務：
1. 確保 extended thinking 已啟用（預設開啟）
2. 啟用 **Plan 模式** 以結構化方法
3. 使用多輪批評進行徹底分析
4. 使用分角色子 agents 進行多元分析

## 建置疑難排解

如果建置失敗：
1. 使用 **build-error-resolver** Agent
2. 分析錯誤訊息
3. 增量修復
4. 每次修復後驗證
