---
name: frontend-design
description: 建立獨特、具生產品質的前端介面。當用戶需要設計或實作具視覺衝擊力、超越通用模板外觀的 UI 時使用。
origin: ECC
---

# Frontend Design

## 何時使用

- 建立需要有視覺特色的前端介面
- 超越「預設 Tailwind/shadcn 模板」的外觀
- 設計需要有品牌個性的產品頁面
- 建立有強烈設計意圖的展示頁或 landing page

## 反模板宣言

不要交付通用的模板外觀。每個有意義的前端介面應展現：
- 明確的視覺層次（不是均勻的排版）
- 刻意的節奏感（不是到處相同的 padding）
- 深度或分層（重疊、陰影、表面或動作）
- 有個性的排版（有真實配對策略）
- 語義化的顏色使用（不只是裝飾）
- 精心設計的 hover/focus/active 狀態

## 開始之前

在寫任何程式碼之前：

1. 選擇具體的風格方向（避免模糊的「簡潔極簡主義」）
2. 刻意定義調色盤
3. 深思熟慮地選擇排版
4. 收集至少幾個參考來源

## 風格方向

**值得考慮的方向：**
- 編輯/雜誌風格
- Neo-brutalism（新野獸派）
- 有真實深度的 glassmorphism
- 暗色奢華或明色奢華（嚴格的對比度）
- Bento 佈局
- Scrollytelling（捲動敘事）
- 3D 整合
- 瑞士/國際風格
- 復古未來主義

不要自動預設深色模式。選擇產品真正需要的視覺方向。

## 設計 Token

使用 CSS 自訂屬性定義設計 token：

```css
:root {
  /* 調色盤 */
  --color-surface: oklch(98% 0 0);
  --color-surface-elevated: oklch(100% 0 0);
  --color-text: oklch(18% 0 0);
  --color-text-secondary: oklch(45% 0 0);
  --color-accent: oklch(68% 0.21 250);
  --color-accent-subtle: oklch(94% 0.05 250);
  
  /* 間距節奏 */
  --space-xs: clamp(0.25rem, 0.5vw, 0.5rem);
  --space-sm: clamp(0.5rem, 1vw, 1rem);
  --space-md: clamp(1rem, 2vw, 2rem);
  --space-lg: clamp(2rem, 4vw, 4rem);
  --space-xl: clamp(3rem, 6vw, 8rem);
  
  /* 排版 */
  --font-display: 'Editorial New', serif;
  --font-body: 'Inter', sans-serif;
  --font-mono: 'JetBrains Mono', monospace;
  
  --text-xs: clamp(0.75rem, 1.5vw, 0.875rem);
  --text-sm: clamp(0.875rem, 1.75vw, 1rem);
  --text-base: clamp(1rem, 2vw, 1.125rem);
  --text-lg: clamp(1.125rem, 2.5vw, 1.5rem);
  --text-xl: clamp(1.5rem, 3vw, 2rem);
  --text-hero: clamp(3rem, 8vw, 8rem);
  
  /* 動畫 */
  --ease-out-expo: cubic-bezier(0.16, 1, 0.3, 1);
  --ease-spring: cubic-bezier(0.175, 0.885, 0.32, 1.275);
  --duration-fast: 150ms;
  --duration-base: 300ms;
  --duration-slow: 600ms;
}
```

## Hero 設計（避免平庸）

```tsx
// 平庸的 Hero（不要這樣做）
<section className="flex flex-col items-center justify-center py-20 text-center">
  <h1 className="text-5xl font-bold mb-4">Your Amazing Product</h1>
  <p className="text-gray-500 mb-8">A brief description of your product</p>
  <button className="bg-blue-500 text-white px-8 py-3 rounded-lg">Get Started</button>
</section>

// 有意圖的 Hero（應該做的）
<section className="hero-section">
  <div className="hero-eyebrow">
    <span className="label">Now in beta</span>
    <span className="divider" aria-hidden="true" />
    <span className="count">1,200+ teams</span>
  </div>
  
  <h1 className="hero-headline">
    <span className="headline-main">Build faster.</span>
    <span className="headline-accent">Ship better.</span>  {/* 顏色對比 */}
  </h1>
  
  <p className="hero-description">
    {/* 具體的產品承諾，不是通用描述 */}
  </p>
  
  <div className="hero-actions">
    <Button variant="primary" size="lg">Start free trial</Button>
    <Button variant="ghost" size="lg">See how it works →</Button>
  </div>
  
  {/* 打破網格的視覺元素 */}
  <div className="hero-visual" aria-hidden="true">
    <ProductScreenshot className="floating" />
    <BackgroundGlow />
  </div>
</section>
```

## 動畫原則

只使用合成器友好的屬性進行動畫：

```css
/* 可以 */
.animated {
  transition: transform var(--duration-base) var(--ease-out-expo),
              opacity var(--duration-base) var(--ease-out-expo);
}

/* 避免（會觸發 layout）*/
.bad-animation {
  transition: width 300ms, height 300ms, top 300ms, margin 300ms;
}
```

```tsx
// 進入動畫
const fadeInUp = {
  initial: { opacity: 0, y: 20 },
  animate: { opacity: 1, y: 0 },
  transition: { duration: 0.6, ease: [0.16, 1, 0.3, 1] }
};

// 交錯子元素動畫
const staggerContainer = {
  animate: {
    transition: { staggerChildren: 0.08 }
  }
};
```

## 互動狀態

每個互動元素都應有精心設計的狀態：

```css
.button-primary {
  /* 預設狀態 */
  background: var(--color-accent);
  color: white;
  padding: 0.75rem 1.5rem;
  border-radius: 0.5rem;
  font-weight: 600;
  transition: all var(--duration-fast) var(--ease-out-expo);
  box-shadow: 0 1px 2px rgba(0,0,0,0.1);
  
  /* Hover - 要感覺有回應，不只是換顏色 */
  &:hover {
    transform: translateY(-1px);
    box-shadow: 0 4px 12px rgba(var(--accent-rgb), 0.3);
    background: color-mix(in oklab, var(--color-accent) 90%, white);
  }
  
  /* Active - 按下的感覺 */
  &:active {
    transform: translateY(0);
    box-shadow: 0 1px 2px rgba(0,0,0,0.1);
  }
  
  /* Focus - 鍵盤使用者可見 */
  &:focus-visible {
    outline: 2px solid var(--color-accent);
    outline-offset: 3px;
  }
  
  /* Disabled - 清楚但不突兀 */
  &:disabled {
    opacity: 0.5;
    cursor: not-allowed;
    transform: none;
  }
}
```

## 元件品質檢查

- [ ] 是否避免了預設 Tailwind 或 shadcn 模板的外觀？
- [ ] 是否有精心設計的 hover/focus/active 狀態？
- [ ] 是否使用層次感而非均勻強調？
- [ ] 放在真實產品截圖中看起來可信嗎？
- [ ] 如果支援兩種主題，明亮和深色模式都有意圖嗎？
- [ ] 動畫是否使用合成器友好的屬性？
- [ ] 響應式設計是否有真實的斷點意圖？
