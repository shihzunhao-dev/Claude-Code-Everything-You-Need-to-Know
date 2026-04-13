---
name: mcp-server-patterns
description: 使用 Node/TypeScript SDK 建立 MCP server — 工具、資源、prompt、Zod 驗證、stdio vs Streamable HTTP。使用 Context7 或官方 MCP 文件取得最新 API。
origin: ECC
---

# MCP Server 模式

Model Context Protocol（MCP）讓 AI 助理能夠從你的 server 呼叫工具、讀取資源和使用 prompt。在建立或維護 MCP server 時使用此 skill。SDK API 持續演進；查看 Context7（查詢「MCP」文件）或官方 MCP 文件以取得當前方法名稱和簽名。

關於能力應該是 rule、skill、MCP 還是普通 CLI/API 工作流程的更廣泛路由決策，請參見 [docs/capability-surface-selection.md](../../docs/capability-surface-selection.md)。

## 使用時機

使用時機：實作新的 MCP server、新增工具或資源、選擇 stdio vs HTTP、升級 SDK，或除錯 MCP 註冊和 transport 問題。

## 如何運作

### 核心概念

- **工具**：模型可以呼叫的操作（例如搜尋、執行命令）。根據 SDK 版本使用 `registerTool()` 或 `tool()` 註冊。
- **資源**：模型可以取得的唯讀資料（例如檔案內容、API 回應）。使用 `registerResource()` 或 `resource()` 註冊。處理器通常接收 `uri` 參數。
- **Prompt**：用戶端可以呈現的可重用參數化 prompt 範本（例如在 Claude Desktop 中）。使用 `registerPrompt()` 或等效方法註冊。
- **Transport**：本地用戶端使用 stdio（例如 Claude Desktop）；Streamable HTTP 是遠端（Cursor、雲端）的首選。舊版 HTTP/SSE 用於向後相容。

Node/TypeScript SDK 可能公開 `tool()` / `resource()` 或 `registerTool()` / `registerResource()`；官方 SDK 隨時間變化。務必根據當前 [MCP 文件](https://modelcontextprotocol.io) 或 Context7 驗證。

### 使用 stdio 連接

對於本地用戶端，建立 stdio transport 並將其傳遞給 server 的 connect 方法。確切的 API 因 SDK 版本而異（例如建構子 vs 工廠方法）。查看官方 MCP 文件或查詢 Context7「MCP stdio server」以取得當前模式。

保持 server 邏輯（工具 + 資源）獨立於 transport，這樣你可以在入口點插入 stdio 或 HTTP。

### 遠端（Streamable HTTP）

對於 Cursor、雲端或其他遠端用戶端，使用 **Streamable HTTP**（根據當前規範的單一 MCP HTTP endpoint）。只有在需要向後相容時才支援舊版 HTTP/SSE。

## 範例

### 安裝和 server 設定

```bash
npm install @modelcontextprotocol/sdk zod
```

```typescript
import { McpServer } from "@modelcontextprotocol/sdk/server/mcp.js";
import { z } from "zod";

const server = new McpServer({ name: "my-server", version: "1.0.0" });
```

使用你的 SDK 版本提供的 API 註冊工具和資源：某些版本使用 `server.tool(name, description, schema, handler)`（位置參數），其他版本使用 `server.tool({ name, description, inputSchema }, handler)` 或 `registerTool()`。資源也相同 — 當 API 提供時，在處理器中包含 `uri`。查看官方 MCP 文件或 Context7 取得當前 `@modelcontextprotocol/sdk` 簽名以避免複製貼上錯誤。

使用 **Zod**（或 SDK 的首選 schema 格式）進行輸入驗證。

## 最佳實踐

- **Schema 優先**：為每個工具定義輸入 schema；記錄參數和回傳形狀。
- **錯誤**：回傳模型可以解讀的結構化錯誤或訊息；避免原始堆疊追蹤。
- **冪等性**：盡可能偏好冪等工具，這樣重試是安全的。
- **速率和成本**：對於呼叫外部 API 的工具，考慮速率限制和成本；在工具說明中記錄。
- **版本控制**：在 package.json 中固定 SDK 版本；升級時查看版本說明。

## 官方 SDK 和文件

- **JavaScript/TypeScript**：`@modelcontextprotocol/sdk`（npm）。使用 Context7 加上庫名「MCP」取得當前的註冊和 transport 模式。
- **Go**：GitHub 上的官方 Go SDK（`modelcontextprotocol/go-sdk`）。
- **C#**：官方 C# SDK 適用於 .NET。
