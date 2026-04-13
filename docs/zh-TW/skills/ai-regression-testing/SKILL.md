---
name: ai-regression-testing
description: AI 輔助開發的回歸測試策略。沙盒模式 API 測試無需資料庫依賴、自動化 bug 檢查工作流程，以及捕獲相同模型同時編寫和審查程式碼的 AI 盲點的模式。
origin: ECC
---

# AI 回歸測試

專為 AI 輔助開發設計的測試模式，其中相同的模型同時編寫程式碼並審查它——產生系統性盲點，只有自動化測試才能捕獲。

## 何時啟用

- AI agent（Claude Code、Cursor、Codex）已修改 API 路由或後端邏輯
- 發現並修復了 bug——需要防止重新引入
- 專案有可利用的沙盒/mock 模式進行無 DB 測試
- 在程式碼更改後執行 `/bug-check` 或類似的審查命令
- 存在多個程式碼路徑（沙盒 vs 生產、功能旗標等）

## 核心問題

當 AI 編寫程式碼然後審查自己的工作時，它在兩個步驟中都帶入相同的假設。這創造了可預測的失敗模式：

```
AI writes fix → AI reviews fix → AI says "looks correct" → Bug still exists
```

**真實案例**（在生產中觀察到）：

```
Fix 1: Added notification_settings to API response
  → Forgot to add it to the SELECT query
  → AI reviewed and missed it (same blind spot)

Fix 2: Added it to SELECT query
  → TypeScript build error (column not in generated types)
  → AI reviewed Fix 1 but didn't catch the SELECT issue

Fix 3: Changed to SELECT *
  → Fixed production path, forgot sandbox path
  → AI reviewed and missed it AGAIN (4th occurrence)

Fix 4: Test caught it instantly on first run PASS:
```

模式：**沙盒/生產路徑不一致**是 #1 AI 引入的回歸。

## 沙盒模式 API 測試

大多數具有 AI 友好架構的專案都有沙盒/mock 模式。這是快速、無 DB API 測試的關鍵。

### 設定（Vitest + Next.js App Router）

```typescript
// vitest.config.ts
import { defineConfig } from "vitest/config";
import path from "path";

export default defineConfig({
  test: {
    environment: "node",
    globals: true,
    include: ["__tests__/**/*.test.ts"],
    setupFiles: ["__tests__/setup.ts"],
  },
  resolve: {
    alias: {
      "@": path.resolve(__dirname, "."),
    },
  },
});
```

```typescript
// __tests__/setup.ts
// Force sandbox mode — no database needed
process.env.SANDBOX_MODE = "true";
process.env.NEXT_PUBLIC_SUPABASE_URL = "";
process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY = "";
```

### Next.js API 路由的測試輔助工具

```typescript
// __tests__/helpers.ts
import { NextRequest } from "next/server";

export function createTestRequest(
  url: string,
  options?: {
    method?: string;
    body?: Record<string, unknown>;
    headers?: Record<string, string>;
    sandboxUserId?: string;
  },
): NextRequest {
  const { method = "GET", body, headers = {}, sandboxUserId } = options || {};
  const fullUrl = url.startsWith("http") ? url : `http://localhost:3000${url}`;
  const reqHeaders: Record<string, string> = { ...headers };

  if (sandboxUserId) {
    reqHeaders["x-sandbox-user-id"] = sandboxUserId;
  }

  const init: { method: string; headers: Record<string, string>; body?: string } = {
    method,
    headers: reqHeaders,
  };

  if (body) {
    init.body = JSON.stringify(body);
    reqHeaders["content-type"] = "application/json";
  }

  return new NextRequest(fullUrl, init);
}

export async function parseResponse(response: Response) {
  const json = await response.json();
  return { status: response.status, json };
}
```

### 編寫回歸測試

關鍵原則：**為發現的 bug 編寫測試，而不是為有效的程式碼**。

```typescript
// __tests__/api/user/profile.test.ts
import { describe, it, expect } from "vitest";
import { createTestRequest, parseResponse } from "../../helpers";
import { GET, PATCH } from "@/app/api/user/profile/route";

// Define the contract — what fields MUST be in the response
const REQUIRED_FIELDS = [
  "id",
  "email",
  "full_name",
  "phone",
  "role",
  "created_at",
  "avatar_url",
  "notification_settings",  // ← Added after bug found it missing
];

describe("GET /api/user/profile", () => {
  it("returns all required fields", async () => {
    const req = createTestRequest("/api/user/profile");
    const res = await GET(req);
    const { status, json } = await parseResponse(res);

    expect(status).toBe(200);
    for (const field of REQUIRED_FIELDS) {
      expect(json.data).toHaveProperty(field);
    }
  });

  // Regression test — this exact bug was introduced by AI 4 times
  it("notification_settings is not undefined (BUG-R1 regression)", async () => {
    const req = createTestRequest("/api/user/profile");
    const res = await GET(req);
    const { json } = await parseResponse(res);

    expect("notification_settings" in json.data).toBe(true);
    const ns = json.data.notification_settings;
    expect(ns === null || typeof ns === "object").toBe(true);
  });
});
```

### 測試沙盒/生產一致性

最常見的 AI 回歸：修復生產路徑但忘記沙盒路徑（反之亦然）。

```typescript
// Test that sandbox responses match the expected contract
describe("GET /api/user/messages (conversation list)", () => {
  it("includes partner_name in sandbox mode", async () => {
    const req = createTestRequest("/api/user/messages", {
      sandboxUserId: "user-001",
    });
    const res = await GET(req);
    const { json } = await parseResponse(res);

    // This caught a bug where partner_name was added
    // to production path but not sandbox path
    if (json.data.length > 0) {
      for (const conv of json.data) {
        expect("partner_name" in conv).toBe(true);
      }
    }
  });
});
```

## 將測試整合到 Bug 檢查工作流程

### 自訂命令定義

```markdown
<!-- .claude/commands/bug-check.md -->
# Bug Check

## Step 1: Automated Tests (mandatory, cannot skip)

Run these commands FIRST before any code review:

    npm run test       # Vitest test suite
    npm run build      # TypeScript type check + build

- If tests fail → report as highest priority bug
- If build fails → report type errors as highest priority
- Only proceed to Step 2 if both pass

## Step 2: Code Review (AI review)

1. Sandbox / production path consistency
2. API response shape matches frontend expectations
3. SELECT clause completeness
4. Error handling with rollback
5. Optimistic update race conditions

## Step 3: For each bug fixed, propose a regression test
```

### 工作流程

```
User: "バグチェックして" (or "/bug-check")
  │
  ├─ Step 1: npm run test
  │   ├─ FAIL → Bug found mechanically (no AI judgment needed)
  │   └─ PASS → Continue
  │
  ├─ Step 2: npm run build
  │   ├─ FAIL → Type error found mechanically
  │   └─ PASS → Continue
  │
  ├─ Step 3: AI code review (with known blind spots in mind)
  │   └─ Findings reported
  │
  └─ Step 4: For each fix, write a regression test
      └─ Next bug-check catches if fix breaks
```

## 常見 AI 回歸模式

### 模式 1：沙盒/生產路徑不匹配

**頻率**：最常見（在 4 個回歸中觀察到 3 個）

```typescript
// FAIL: AI adds field to production path only
if (isSandboxMode()) {
  return { data: { id, email, name } };  // Missing new field
}
// Production path
return { data: { id, email, name, notification_settings } };

// PASS: Both paths must return the same shape
if (isSandboxMode()) {
  return { data: { id, email, name, notification_settings: null } };
}
return { data: { id, email, name, notification_settings } };
```

**捕獲它的測試**：

```typescript
it("sandbox and production return same fields", async () => {
  // In test env, sandbox mode is forced ON
  const res = await GET(createTestRequest("/api/user/profile"));
  const { json } = await parseResponse(res);

  for (const field of REQUIRED_FIELDS) {
    expect(json.data).toHaveProperty(field);
  }
});
```

### 模式 2：SELECT 子句遺漏

**頻率**：在添加新列時，與 Supabase/Prisma 一起很常見

```typescript
// FAIL: New column added to response but not to SELECT
const { data } = await supabase
  .from("users")
  .select("id, email, name")  // notification_settings not here
  .single();

return { data: { ...data, notification_settings: data.notification_settings } };
// → notification_settings is always undefined

// PASS: Use SELECT * or explicitly include new columns
const { data } = await supabase
  .from("users")
  .select("*")
  .single();
```

### 模式 3：錯誤狀態洩漏

**頻率**：中等——在向現有組件添加錯誤處理時

```typescript
// FAIL: Error state set but old data not cleared
catch (err) {
  setError("Failed to load");
  // reservations still shows data from previous tab!
}

// PASS: Clear related state on error
catch (err) {
  setReservations([]);  // Clear stale data
  setError("Failed to load");
}
```

### 模式 4：樂觀更新沒有適當回滾

```typescript
// FAIL: No rollback on failure
const handleRemove = async (id: string) => {
  setItems(prev => prev.filter(i => i.id !== id));
  await fetch(`/api/items/${id}`, { method: "DELETE" });
  // If API fails, item is gone from UI but still in DB
};

// PASS: Capture previous state and rollback on failure
const handleRemove = async (id: string) => {
  const prevItems = [...items];
  setItems(prev => prev.filter(i => i.id !== id));
  try {
    const res = await fetch(`/api/items/${id}`, { method: "DELETE" });
    if (!res.ok) throw new Error("API error");
  } catch {
    setItems(prevItems);  // Rollback
    alert("削除に失敗しました");
  }
};
```

## 策略：在發現 Bug 的地方編寫測試

不要目標 100% 覆蓋率。相反：

```
Bug found in /api/user/profile     → Write test for profile API
Bug found in /api/user/messages    → Write test for messages API
Bug found in /api/user/favorites   → Write test for favorites API
No bug in /api/user/notifications  → Don't write test (yet)
```

**為什麼這在 AI 開發中有效：**

1. AI 傾向於重複犯**同類錯誤**
2. Bug 集中在複雜區域（身份驗證、多路徑邏輯、狀態管理）
3. 一旦測試，確切的回歸**不會再發生**
4. 測試數量隨 bug 修復有機增長——無浪費精力

## 快速參考

| AI 回歸模式 | 測試策略 | 優先級 |
|---|---|---|
| 沙盒/生產不匹配 | 在沙盒模式中斷言相同的回應結構 | 高 |
| SELECT 子句遺漏 | 斷言回應中的所有必要欄位 | 高 |
| 錯誤狀態洩漏 | 斷言錯誤時的狀態清理 | 中 |
| 缺少回滾 | 斷言 API 失敗時狀態恢復 | 中 |
| 類型轉換掩蓋 null | 斷言欄位不是 undefined | 中 |

## 應做/不應做

**應做：**
- 在發現 bug 後立即編寫測試（如果可能，在修復之前）
- 測試 API 回應結構，而不是實作
- 將測試作為每次 bug 檢查的第一步執行
- 保持測試快速（沙盒模式下總計 < 1 秒）
- 以測試防止的 bug 命名測試（例如，「BUG-R1 regression」）

**不應做：**
- 為從未有過 bug 的程式碼編寫測試
- 將 AI 自我審查作為自動化測試的替代品
- 因為「只是 mock 資料」就跳過沙盒路徑測試
- 當單元測試足夠時編寫整合測試
- 以覆蓋率百分比為目標——以回歸防範為目標
