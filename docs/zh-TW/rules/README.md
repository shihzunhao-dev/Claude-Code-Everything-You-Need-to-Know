# Rules
## 結構

Rules 依照 **common** 層與**語言專屬**資料夾來組織：

```
rules/
├── common/          # 語言無關的原則（一律安裝）
│   ├── coding-style.md
│   ├── git-workflow.md
│   ├── testing.md
│   ├── performance.md
│   ├── patterns.md
│   ├── hooks.md
│   ├── agents.md
│   └── security.md
├── typescript/      # TypeScript/JavaScript 專屬
├── python/          # Python 專屬
├── golang/          # Go 專屬
├── web/             # Web 與前端專屬
├── swift/           # Swift 專屬
└── php/             # PHP 專屬
```

- **common/** 包含通用原則，不含任何語言專屬的程式碼範例。
- **語言資料夾**以 framework 專屬的 patterns、工具與程式碼範例來擴充 common rules。每個檔案都會參照其對應的 common 版本。

## 安裝

### 選項 1：安裝 Script（建議）

```bash
# 安裝 common + 一個或多個語言專屬 rule 集合
./install.sh typescript
./install.sh python
./install.sh golang
./install.sh web
./install.sh swift
./install.sh php

# 一次安裝多種語言
./install.sh typescript python
```

### 選項 2：手動安裝

> **重要：** 複製整個資料夾，請勿使用 `/*` 展開。
> Common 與語言專屬資料夾包含同名的檔案。
> 將它們展開至同一個資料夾，會導致語言專屬檔案覆蓋 common rules，
> 並破壞語言專屬檔案所使用的相對路徑 `../common/` 參照。

```bash
# 安裝 common rules（所有專案必須）
cp -r rules/common ~/.claude/rules/common

# 依專案技術棧安裝語言專屬 rules
cp -r rules/typescript ~/.claude/rules/typescript
cp -r rules/python ~/.claude/rules/python
cp -r rules/golang ~/.claude/rules/golang
cp -r rules/web ~/.claude/rules/web
cp -r rules/swift ~/.claude/rules/swift
cp -r rules/php ~/.claude/rules/php

# 注意！！！請依實際專案需求設定；此處設定僅供參考。
```

## Rules 與 Skills 的差異

- **Rules** 定義廣泛適用的標準、慣例與檢查清單（例如「80% 測試覆蓋率」、「禁止硬編碼 secrets」）。
- **Skills**（`skills/` 資料夾）針對特定任務提供深度、可執行的參考資料（例如 `python-patterns`、`golang-testing`）。

語言專屬的 rule 檔案會在適當處參照相關 skills。Rules 告訴你*做什麼*；skills 告訴你*怎麼做*。

## 新增語言支援

若要新增語言支援（例如 `rust/`）：

1. 建立 `rules/rust/` 資料夾
2. 新增擴充 common rules 的檔案：
   - `coding-style.md` — 格式化工具、慣用寫法、錯誤處理 patterns
   - `testing.md` — 測試 framework、覆蓋率工具、測試組織方式
   - `patterns.md` — 語言專屬設計 patterns
   - `hooks.md` — 供格式化工具、linter、型別檢查器使用的 PostToolUse hooks
   - `security.md` — secret 管理、安全性掃描工具
3. 每個檔案的開頭應為：
   ```
   > This file extends [common/xxx.md](../common/xxx.md) with <Language> specific content.
   ```
4. 若有現成的 skills 可參照，請引用；否則在 `skills/` 下建立新的。

對於 `web/` 等非語言領域，當有足夠可重用的領域專屬指引，足以構成獨立 ruleset 時，同樣遵循分層 pattern。

## Rule 優先順序

當語言專屬 rules 與 common rules 發生衝突時，**語言專屬 rules 優先**（特定覆蓋通用）。這遵循標準分層設定 pattern（類似 CSS 特異性或 `.gitignore` 優先順序）。

- `rules/common/` 定義適用於所有專案的通用預設值。
- `rules/golang/`、`rules/python/`、`rules/swift/`、`rules/php/`、`rules/typescript/` 等在語言慣用寫法不同時覆蓋這些預設值。

### 範例

`common/coding-style.md` 建議以不可變性作為預設原則。語言專屬的 `golang/coding-style.md` 可以覆蓋此設定：

> Idiomatic Go uses pointer receivers for struct mutation — see [common/coding-style.md](../common/coding-style.md) for the general principle, but Go-idiomatic mutation is preferred here.

### 含覆蓋說明的 Common rules

`rules/common/` 中可能被語言專屬檔案覆蓋的 rules 會標示以下說明：

> **Language note**: This rule may be overridden by language-specific rules for languages where this pattern is not idiomatic.
