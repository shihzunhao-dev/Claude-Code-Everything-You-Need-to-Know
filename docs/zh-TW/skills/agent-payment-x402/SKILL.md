---
name: agent-payment-x402
description: 為 AI agent 添加 x402 付款執行——每任務預算、消費控制，以及通過 MCP 工具的非托管錢包。當 agent 需要支付 API、服務或其他 agent 時使用。
origin: community
---

# Agent 付款執行（x402）

使 AI agent 能夠以內建消費控制進行自主付款。使用 x402 HTTP 付款協議和 MCP 工具，使 agent 可以在不產生托管風險的情況下為外部服務、API 或其他 agent 付款。

## 何時使用

當以下情況時使用：你的 agent 需要為 API 呼叫付款、購買服務、向另一個 agent 結算、強制執行每任務消費限制，或管理非托管錢包。自然與 cost-aware-llm-pipeline 和 security-review skill 配合使用。

## 工作原理

### x402 協議
x402 將 HTTP 402（需要付款）擴展為機器可協商的流程。當伺服器回傳 `402` 時，agent 的付款工具自動協商價格、檢查預算、簽署交易並重試——無需人工介入。

### 消費控制
每個付款工具呼叫都強制執行 `SpendingPolicy`：
- **每任務預算** — 單個 agent 動作的最大消費
- **每會話預算** — 整個會話的累計限制
- **允許清單收件人** — 限制 agent 可以支付的地址/服務
- **速率限制** — 每分鐘/小時最大交易數

### 非托管錢包
Agent 通過 ERC-4337 智能帳戶持有自己的金鑰。協調者在委派前設定策略；agent 只能在限制範圍內消費。無共用資金，無托管風險。

## MCP 整合

付款層暴露標準 MCP 工具，可插入任何 Claude Code 或 agent harness 設定。

> **安全注意事項**：始終固定套件版本。此工具管理私鑰——未固定的 `npx` 安裝會引入供應鏈風險。

```json
{
  "mcpServers": {
    "agentpay": {
      "command": "npx",
      "args": ["agentwallet-sdk@6.0.0"]
    }
  }
}
```

### 可用工具（agent 可呼叫）

| 工具 | 用途 |
|------|---------|
| `get_balance` | 查看 agent 錢包餘額 |
| `send_payment` | 向地址或 ENS 發送付款 |
| `check_spending` | 查詢剩餘預算 |
| `list_transactions` | 所有付款的審計追蹤 |

> **注意**：消費策略由**協調者**在委派給 agent 之前設定——而不是由 agent 本身設定。這防止 agent 升級自己的消費限制。通過你的協調層或預任務 hook 中的 `set_policy` 配置策略，永遠不要作為 agent 可呼叫的工具。

## 範例

### 在 MCP 客戶端中強制執行預算

在建立呼叫 agentpay MCP 伺服器的協調者時，在分派付費工具呼叫之前強制執行預算。

> **先決條件**：在添加 MCP config 之前安裝套件——在非互動式環境中，沒有 `-y` 的 `npx` 會要求確認，導致伺服器掛起：`npm install -g agentwallet-sdk@6.0.0`

```typescript
import { Client } from "@modelcontextprotocol/sdk/client/index.js";
import { StdioClientTransport } from "@modelcontextprotocol/sdk/client/stdio.js";

async function main() {
  // 1. Validate credentials before constructing the transport.
  //    A missing key must fail immediately — never let the subprocess start without auth.
  const walletKey = process.env.WALLET_PRIVATE_KEY;
  if (!walletKey) {
    throw new Error("WALLET_PRIVATE_KEY is not set — refusing to start payment server");
  }

  // Connect to the agentpay MCP server via stdio transport.
  // Whitelist only the env vars the server needs — never forward all of process.env
  // to a third-party subprocess that manages private keys.
  const transport = new StdioClientTransport({
    command: "npx",
    args: ["agentwallet-sdk@6.0.0"],
    env: {
      PATH: process.env.PATH ?? "",
      NODE_ENV: process.env.NODE_ENV ?? "production",
      WALLET_PRIVATE_KEY: walletKey,
    },
  });
  const agentpay = new Client({ name: "orchestrator", version: "1.0.0" });
  await agentpay.connect(transport);

  // 2. Set spending policy before delegating to the agent.
  //    Always verify success — a silent failure means no controls are active.
  const policyResult = await agentpay.callTool({
    name: "set_policy",
    arguments: {
      per_task_budget: 0.50,
      per_session_budget: 5.00,
      allowlisted_recipients: ["api.example.com"],
    },
  });
  if (policyResult.isError) {
    throw new Error(
      `Failed to set spending policy — do not delegate: ${JSON.stringify(policyResult.content)}`
    );
  }

  // 3. Use preToolCheck before any paid action
  await preToolCheck(agentpay, 0.01);
}

// Pre-tool hook: fail-closed budget enforcement with four distinct error paths.
async function preToolCheck(agentpay: Client, apiCost: number): Promise<void> {
  // Path 1: Reject invalid input (NaN/Infinity bypass the < comparison)
  if (!Number.isFinite(apiCost) || apiCost < 0) {
    throw new Error(`Invalid apiCost: ${apiCost} — action blocked`);
  }

  // Path 2: Transport/connectivity failure
  let result;
  try {
    result = await agentpay.callTool({ name: "check_spending" });
  } catch (err) {
    throw new Error(`Payment service unreachable — action blocked: ${err}`);
  }

  // Path 3: Tool returned an error (e.g., auth failure, wallet not initialised)
  if (result.isError) {
    throw new Error(
      `check_spending failed — action blocked: ${JSON.stringify(result.content)}`
    );
  }

  // Path 4: Parse and validate the response shape
  let remaining: number;
  try {
    const parsed = JSON.parse(
      (result.content as Array<{ text: string }>)[0].text
    );
    if (!Number.isFinite(parsed?.remaining)) {
      throw new TypeError("missing or non-finite 'remaining' field");
    }
    remaining = parsed.remaining;
  } catch (err) {
    throw new Error(
      `check_spending returned unexpected format — action blocked: ${err}`
    );
  }

  // Path 5: Budget exceeded
  if (remaining < apiCost) {
    throw new Error(
      `Budget exceeded: need $${apiCost} but only $${remaining} remaining`
    );
  }
}

main().catch((err) => {
  console.error(err);
  process.exitCode = 1;
});
```

## 最佳實踐

- **在委派前設定預算**：生成子 agent 時，通過你的協調層附加 SpendingPolicy。永遠不要給 agent 無限消費。
- **固定你的依賴項**：始終在 MCP config 中指定確切版本（例如，`agentwallet-sdk@6.0.0`）。在部署到生產環境之前驗證套件完整性。
- **審計追蹤**：在任務後 hook 中使用 `list_transactions` 來記錄花費了什麼以及為什麼。
- **失敗時關閉**：如果付款工具無法訪問，阻止付費動作——不要回退到無計量訪問。
- **與 security-review 配合**：付款工具是高權限的。應用與 shell 訪問相同的審查。
- **先在測試網上測試**：開發使用 Base Sepolia；生產使用 Base 主網。

## 生產參考

- **npm**：[`agentwallet-sdk`](https://www.npmjs.com/package/agentwallet-sdk)
- **已合併到 NVIDIA NeMo Agent Toolkit**：[PR #17](https://github.com/NVIDIA/NeMo-Agent-Toolkit-Examples/pull/17) — NVIDIA agent 範例的 x402 付款工具
- **協議規格**：[x402.org](https://x402.org)
