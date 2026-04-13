---
name: design-system
description: 產生或審計 design system。當用戶需要建立元件庫、設計 token、建立使用指南，或審查現有 design system 的一致性與完整性時使用。
origin: ECC
---

# Design System

## 何時使用

- 從頭建立 design system 或元件庫
- 審計現有 design system 的一致性
- 標準化設計 token（顏色、間距、字體）
- 建立元件使用文件
- 評估是否遵循設計規範

## 核心元素

### 設計 Token

Token 是 design system 的基礎層：

```js
// tokens.js
export const tokens = {
  color: {
    brand: {
      primary: '#0066CC',
      secondary: '#00AA44',
    },
    semantic: {
      success: '#22C55E',
      warning: '#F59E0B',
      error: '#EF4444',
      info: '#3B82F6',
    },
    neutral: {
      50: '#F9FAFB',
      // ... 100-900
      900: '#111827',
    },
  },
  spacing: {
    xs: '4px',
    sm: '8px',
    md: '16px',
    lg: '24px',
    xl: '32px',
    '2xl': '48px',
    '3xl': '64px',
  },
  typography: {
    fontFamily: {
      sans: "'Inter', sans-serif",
      mono: "'JetBrains Mono', monospace",
    },
    fontSize: {
      xs: '12px',
      sm: '14px',
      base: '16px',
      lg: '18px',
      xl: '20px',
      '2xl': '24px',
      '3xl': '30px',
    },
    fontWeight: {
      normal: 400,
      medium: 500,
      semibold: 600,
      bold: 700,
    },
  },
  borderRadius: {
    sm: '4px',
    md: '8px',
    lg: '12px',
    full: '9999px',
  },
  shadow: {
    sm: '0 1px 2px rgba(0,0,0,0.05)',
    md: '0 4px 6px rgba(0,0,0,0.07)',
    lg: '0 10px 15px rgba(0,0,0,0.1)',
  },
};
```

### 元件結構

每個元件應包含：

```
Button/
├── Button.tsx       — 元件實作
├── Button.test.tsx  — 測試
├── Button.stories.tsx — Storybook 故事
└── index.ts         — 匯出
```

### 元件 API 設計原則

- **變體（Variants）**：語義化命名（`primary`、`secondary`、`danger`），非視覺命名（`blue`、`red`）
- **尺寸（Sizes）**：一致的尺寸尺度（`sm`、`md`、`lg`）
- **狀態（States）**：明確處理 loading、disabled、error 狀態
- **無障礙性（Accessibility）**：ARIA 屬性為必要，非選配

```tsx
interface ButtonProps {
  variant?: 'primary' | 'secondary' | 'ghost' | 'danger';
  size?: 'sm' | 'md' | 'lg';
  loading?: boolean;
  disabled?: boolean;
  onClick?: () => void;
  children: React.ReactNode;
  'aria-label'?: string;
}
```

## 審計工作流程

### 視覺一致性審計

檢查下列項目是否使用 token 而非硬編碼值：
- 顏色值（任何 hex/rgb 直接出現）
- 間距值（px 值與 token 不符）
- 字體大小（不在字體尺度內的值）
- 圓角（不在 token 中的值）

### 元件完整性審計

```
對每個元件確認：
□ 所有變體都已記錄
□ 所有互動狀態已視覺化（hover、focus、active、disabled）
□ 深色模式支援（若適用）
□ 響應式行為已定義
□ 無障礙性需求已滿足（對比度、鍵盤導覽、ARIA）
□ 使用範例與注意事項已記錄
```

### 使用一致性審計

掃描程式碼庫中：
- 使用自訂元件而非系統元件的位置
- 直接使用 CSS 顏色/間距而非 token
- 元件 API 的不一致使用

## 文件結構

良好的 design system 文件包含：

```
docs/
├── getting-started/
│   ├── installation.md
│   └── usage.md
├── foundations/
│   ├── colors.md
│   ├── typography.md
│   ├── spacing.md
│   └── icons.md
├── components/
│   └── {component}/
│       ├── overview.md
│       ├── api.md
│       └── examples.md
└── patterns/
    ├── forms.md
    └── navigation.md
```

## 輸出格式

```
DESIGN SYSTEM 審計摘要

覆蓋率：
- Token 使用率：[X%]
- 已記錄的元件：[X/Y]
- 無障礙性合規：[X/Y]

發現問題：
- CRITICAL：[影響整個系統的問題]
- HIGH：[重要缺失]
- MEDIUM：[不一致處]
- LOW：[改善建議]

建議優先工作：
1. [最重要的修正]
2. [...]
```
