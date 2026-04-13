---
name: continuous-agent-loop
description: 帶品質關卡、評估和復原控制的持續自主 agent 循環模式。
origin: ECC
---

# 持續 Agent 循環

這是 v1.8+ 的標準循環 skill 名稱。在保持相容性一個發布版本的同時，取代 `autonomous-loops`。

## 循環選擇流程

```text
開始
  |
  +-- 需要嚴格的 CI/PR 控制？-- 是 --> continuous-pr
  |
  +-- 需要 RFC 分解？-- 是 --> rfc-dag
  |
  +-- 需要探索性並行生成？-- 是 --> infinite
  |
  +-- 預設 --> sequential
```

## 組合模式

推薦的生產環境技術棧：
1. RFC 分解（`ralphinho-rfc-pipeline`）
2. 品質關卡（`plankton-code-quality` + `/quality-gate`）
3. 評估循環（`eval-harness`）
4. 會話持久化（`nanoclaw-repl`）

## 失敗模式

- 沒有可衡量進展的循環空轉
- 以相同根本原因重複重試
- 合併佇列停滯
- 無上限升級導致的成本漂移

## 復原

- 凍結循環
- 執行 `/harness-audit`
- 將範圍縮小至失敗的單元
- 以明確的接受標準重新執行
