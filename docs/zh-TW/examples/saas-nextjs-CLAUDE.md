# SaaS 應用程式 — 專案 CLAUDE.md

> Next.js + Supabase + Stripe SaaS 應用程式的實際範例。
> 複製此檔案到你的專案根目錄並依技術棧自訂。

## 專案概覽

**技術棧：** Next.js 15（App Router）、TypeScript、Supabase（auth + DB）、Stripe（計費）、Tailwind CSS、Playwright（E2E）

**架構：** 預設使用 Server Component。Client Component 僅用於互動性。API route 用於 webhook，server action 用於資料變更。

## 重要規則

### 資料庫

- 所有查詢使用啟用 RLS 的 Supabase client——絕不繞過 RLS
- Migration 放在 `supabase/migrations/`——絕不直接修改資料庫
- 使用 `select()` 搭配明確的欄位清單，不使用 `select('*')`
- 所有使用者端查詢必須包含 `.limit()` 以防止無界限結果

### 認證

- Server Component 中使用 `@supabase/ssr` 的 `createServerClient()`
- Client Component 中使用 `@supabase/ssr` 的 `createBrowserClient()`
- 受保護的路由檢查 `getUser()`——單靠 `getSession()` 不足以驗證 auth
- `middleware.ts` 在每次請求時刷新 auth token

### 計費

- Stripe webhook handler 位於 `app/api/webhooks/stripe/route.ts`
- 絕不信任客戶端的價格資料——永遠從伺服器端 Stripe 取得
- 訂閱狀態透過 webhook 同步的 `subscription_status` 欄位檢查
- 免費方案使用者：3 個專案，每天 100 次 API 呼叫

### 程式碼風格

- 程式碼或註解中不使用 emoji
- 只使用不可變模式——spread operator，絕不 mutate
- Server Component：不使用 `'use client'` 指令，不使用 `useState`/`useEffect`
- Client Component：頂部加上 `'use client'`，保持精簡——將邏輯提取到 hook
- 所有輸入驗證（API route、表單、環境變數）優先使用 Zod schema

## 檔案結構

```
src/
  app/
    (auth)/          # 認證頁面（登入、註冊、忘記密碼）
    (dashboard)/     # 受保護的 dashboard 頁面
    api/
      webhooks/      # Stripe、Supabase webhook
    layout.tsx       # 含 provider 的根 layout
  components/
    ui/              # Shadcn/ui 元件
    forms/           # 含驗證的表單元件
    dashboard/       # Dashboard 專用元件
  hooks/             # 自訂 React hook
  lib/
    supabase/        # Supabase client factory
    stripe/          # Stripe client 和輔助函式
    utils.ts         # 通用工具函式
  types/             # 共用 TypeScript 型別
supabase/
  migrations/        # 資料庫 migration
  seed.sql           # 開發環境種子資料
```

## 主要模式

### API 回應格式

```typescript
type ApiResponse<T> =
  | { success: true; data: T }
  | { success: false; error: string; code?: string }
```

### Server Action 模式

```typescript
'use server'

import { z } from 'zod'
import { createServerClient } from '@/lib/supabase/server'

const schema = z.object({
  name: z.string().min(1).max(100),
})

export async function createProject(formData: FormData) {
  const parsed = schema.safeParse({ name: formData.get('name') })
  if (!parsed.success) {
    return { success: false, error: parsed.error.flatten() }
  }

  const supabase = await createServerClient()
  const { data: { user } } = await supabase.auth.getUser()
  if (!user) return { success: false, error: 'Unauthorized' }

  const { data, error } = await supabase
    .from('projects')
    .insert({ name: parsed.data.name, user_id: user.id })
    .select('id, name, created_at')
    .single()

  if (error) return { success: false, error: 'Failed to create project' }
  return { success: true, data }
}
```

## 環境變數

```bash
# Supabase
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
SUPABASE_SERVICE_ROLE_KEY=     # 僅限伺服器端，絕不暴露給客戶端

# Stripe
STRIPE_SECRET_KEY=
STRIPE_WEBHOOK_SECRET=
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=

# App
NEXT_PUBLIC_APP_URL=http://localhost:3000
```

## 測試策略

```bash
/tdd                    # 新功能的單元 + 整合測試
/e2e                    # Playwright 測試，涵蓋 auth 流程、計費、dashboard
/test-coverage          # 驗證 80%+ 覆蓋率
```

### 關鍵 E2E 流程

1. 註冊 → 電子郵件驗證 → 建立第一個專案
2. 登入 → dashboard → CRUD 操作
3. 升級方案 → Stripe checkout → 訂閱啟用
4. Webhook：訂閱取消 → 降級至免費方案

## ECC 工作流程

```bash
# 規劃功能
/plan "Add team invitations with email notifications"

# 以 TDD 開發
/tdd

# commit 前
/code-review
/security-scan

# 發布前
/e2e
/test-coverage
```

## Git 工作流程

- `feat:` 新功能，`fix:` 錯誤修復，`refactor:` 程式碼變更
- 從 `main` 建立功能分支，需要 PR
- CI 執行：lint、型別檢查、單元測試、E2E 測試
- 部署：PR 時 Vercel preview，合併到 `main` 時正式部署
