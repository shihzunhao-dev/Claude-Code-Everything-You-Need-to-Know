---
name: database-migrations
description: PostgreSQL、Prisma、Drizzle、Kysely、Django、golang-migrate 的資料庫遷移模式。當用戶需要設計、實作或除錯資料庫 schema 變更時使用。
origin: ECC
---

# Database Migrations

## 何時使用

- 設計新的資料庫 schema 變更
- 為現有遷移工具（Prisma、Drizzle 等）撰寫遷移腳本
- 審查遷移策略的安全性與可回滾性
- 規劃零停機資料庫更新
- 除錯失敗的遷移

## 核心原則

### 安全遷移的黃金規則

1. **每次遷移只做一件事** — 易於除錯、回滾
2. **向後相容** — 新程式碼要能和舊 schema 共存
3. **永遠可回滾** — 每個 `up` 要有對應的 `down`
4. **先遷移，後部署** — 資料庫變更先行
5. **在測試資料庫先驗證** — 不要在生產環境試驗

### 危險操作清單

```sql
-- 危險：立即鎖定整張表
ALTER TABLE large_table ADD COLUMN new_col TEXT NOT NULL DEFAULT 'value';

-- 安全：分步驟進行
-- 步驟 1：新增可為 null 的欄位（無預設值 = 無鎖定）
ALTER TABLE large_table ADD COLUMN new_col TEXT;

-- 步驟 2：批次填充資料（避免長時間鎖定）
UPDATE large_table SET new_col = 'value' WHERE id BETWEEN 1 AND 10000;
-- ... 繼續批次更新 ...

-- 步驟 3：設定 NOT NULL 約束（驗證所有行都有值後）
ALTER TABLE large_table ALTER COLUMN new_col SET NOT NULL;
```

## Prisma 遷移

```bash
# 建立新遷移
npx prisma migrate dev --name add_user_profile

# 生成 SQL 預覽（不執行）
npx prisma migrate dev --create-only --name my_migration

# 生產環境部署
npx prisma migrate deploy

# 重置（開發環境）
npx prisma migrate reset
```

```prisma
// schema.prisma
model User {
  id        String   @id @default(cuid())
  email     String   @unique
  name      String?
  profile   Profile?
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt
}

model Profile {
  id     String @id @default(cuid())
  bio    String?
  userId String @unique
  user   User   @relation(fields: [userId], references: [id], onDelete: Cascade)
}
```

## Drizzle ORM 遷移

```typescript
// schema.ts
import { pgTable, text, timestamp, uuid } from 'drizzle-orm/pg-core';

export const users = pgTable('users', {
  id: uuid('id').primaryKey().defaultRandom(),
  email: text('email').notNull().unique(),
  name: text('name'),
  createdAt: timestamp('created_at').defaultNow().notNull(),
});

// 生成遷移
// npx drizzle-kit generate:pg
// npx drizzle-kit push:pg（開發環境）
// npx drizzle-kit migrate（生產環境）
```

## Django 遷移

```python
# models.py
from django.db import models

class UserProfile(models.Model):
    user = models.OneToOneField(
        'auth.User',
        on_delete=models.CASCADE,
        related_name='profile'
    )
    bio = models.TextField(blank=True)
    avatar_url = models.URLField(blank=True)
    created_at = models.DateTimeField(auto_now_add=True)

    class Meta:
        db_table = 'user_profiles'
```

```bash
# 建立遷移
python manage.py makemigrations

# 檢查 SQL（不執行）
python manage.py sqlmigrate app_name 0001

# 套用遷移
python manage.py migrate

# 回滾到特定版本
python manage.py migrate app_name 0005
```

### Django 自訂遷移

```python
# migrations/0002_populate_slug.py
from django.db import migrations
from django.utils.text import slugify

def generate_slugs(apps, schema_editor):
    Article = apps.get_model('blog', 'Article')
    for article in Article.objects.all():
        article.slug = slugify(article.title)
        article.save(update_fields=['slug'])

def reverse_slugs(apps, schema_editor):
    Article = apps.get_model('blog', 'Article')
    Article.objects.all().update(slug='')

class Migration(migrations.Migration):
    dependencies = [
        ('blog', '0001_add_slug_field'),
    ]

    operations = [
        migrations.RunPython(generate_slugs, reverse_slugs),
    ]
```

## golang-migrate

```bash
# 建立遷移檔案
migrate create -ext sql -dir migrations -seq add_user_profile

# 套用遷移
migrate -path migrations -database "postgres://user:pass@localhost/db?sslmode=disable" up

# 回滾一步
migrate -path migrations -database "..." down 1

# 查看目前版本
migrate -path migrations -database "..." version
```

```sql
-- migrations/000002_add_user_profile.up.sql
CREATE TABLE user_profiles (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    bio TEXT,
    avatar_url TEXT,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE(user_id)
);

CREATE INDEX idx_user_profiles_user_id ON user_profiles(user_id);

-- migrations/000002_add_user_profile.down.sql
DROP TABLE IF EXISTS user_profiles;
```

## 零停機遷移策略

### 重新命名欄位（安全做法）

```
階段 1：新增新欄位（向後相容）
  ALTER TABLE t ADD COLUMN new_name TEXT;

階段 2：雙重寫入（新舊欄位同時更新）
  -- 部署更新後的應用程式程式碼

階段 3：回填舊資料
  UPDATE t SET new_name = old_name WHERE new_name IS NULL;

階段 4：切換讀取來源（讀新欄位）
  -- 部署更新後的應用程式程式碼

階段 5：移除舊欄位
  ALTER TABLE t DROP COLUMN old_name;
```

### 大表格加索引

```sql
-- PostgreSQL：使用 CONCURRENTLY 避免鎖定
CREATE INDEX CONCURRENTLY idx_users_email ON users(email);

-- 驗證索引建立狀態
SELECT schemaname, tablename, indexname, idx_scan
FROM pg_stat_user_indexes
WHERE indexname = 'idx_users_email';
```

## 遷移檢查清單

- [ ] 遷移腳本已在本地資料庫測試
- [ ] 包含 `down` 回滾腳本
- [ ] 估算了遷移執行時間（大表格需特別注意）
- [ ] 確認不會造成長時間鎖定
- [ ] 已在 staging 環境驗證
- [ ] 已通知相關團隊計畫停機（若有）
- [ ] 部署前已備份生產資料庫
