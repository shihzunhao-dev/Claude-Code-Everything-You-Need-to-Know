---
name: security-bounty-hunter
description: 在 repo 中尋找可利用的、值得提交賞金的安全問題。專注於可遠端觸達的漏洞，這些漏洞符合真實報告資格，而非雜亂的本地端發現。
origin: ECC direct-port adaptation
version: "1.0.0"
---

# Security Bounty Hunter

當目標是為負責任的揭露或賞金提交而進行實際漏洞發現時使用，而非廣泛的最佳實踐審查。

## 使用時機

- 掃描 repo 以發現可利用的漏洞
- 準備 Huntr、HackerOne 或類似的賞金提交
- 分流——問題是「這真的有回報嗎？」而非「這在理論上是否不安全？」

## 運作方式

偏向可遠端觸達、使用者可控制的攻擊路徑，並丟棄平台通常以「資訊性」或「超出範圍」拒絕的模式。

## 範圍內模式

以下類型的問題一致地重要：

| 模式 | CWE | 典型影響 |
| --- | --- | --- |
| 透過使用者控制 URL 的 SSRF | CWE-918 | 內部網路存取、雲端 metadata 竊取 |
| middleware 或 API 守衛的 auth bypass | CWE-287 | 未授權帳號或資料存取 |
| 遠端反序列化或上傳到 RCE 路徑 | CWE-502 | 程式碼執行 |
| 可觸達端點的 SQL injection | CWE-89 | 資料外洩、auth bypass、資料破壞 |
| 請求處理器的 command injection | CWE-78 | 程式碼執行 |
| 檔案服務路徑的 path traversal | CWE-22 | 任意檔案讀取或寫入 |
| 自動觸發的 XSS | CWE-79 | session 竊取、管理員帳號入侵 |

## 跳過這些

除非賞金計畫另有說明，否則通常是低訊號或超出賞金範圍：

- 沒有遠端路徑的本地端 `pickle.loads`、`torch.load` 或等效操作
- 僅 CLI 工具中的 `eval()` 或 `exec()`
- 完全硬式編碼指令的 `shell=True`
- 單獨缺少安全標頭
- 沒有漏洞影響的一般速率限制抱怨
- 要求受害者手動貼上程式碼的 Self-XSS
- 不在目標程式範圍內的 CI/CD injection
- 僅用於 demo、範例或測試的程式碼

## 工作流程

1. 先確認範圍：計畫規則、SECURITY.md、揭露管道和排除項目。
2. 找到真實的進入點：HTTP handler、上傳、背景工作、webhook、parser 和整合端點。
3. 在有幫助時執行靜態工具，但僅將其作為分流輸入。
4. 端對端閱讀真實程式碼路徑。
5. 證明使用者控制觸達了有意義的 sink。
6. 以最小的安全 PoC 確認可利用性和影響。
7. 在起草報告前檢查是否有重複。

## 分流循環範例

```bash
semgrep --config=auto --severity=ERROR --severity=WARNING --json
```

然後手動過濾：

- 去除測試、demo、fixture、vendored 程式碼
- 去除本地端或不可觸達的路徑
- 只保留有明確網路或使用者控制路由的發現

## 報告結構

```markdown
## Description
[漏洞是什麼以及為何重要]

## Vulnerable Code
[檔案路徑、行範圍和小片段]

## Proof of Concept
[最小可運作請求或 script]

## Impact
[攻擊者能達成什麼]

## Affected Version
[測試的版本、commit 或部署目標]
```

## 品質關卡

提交前：

- 程式碼路徑可從真實使用者或網路邊界觸達
- 輸入是真正的使用者可控制
- sink 是有意義的且可利用的
- PoC 可運作
- 問題尚未被 advisory、CVE 或公開 ticket 涵蓋
- 目標確實在賞金計畫的範圍內
