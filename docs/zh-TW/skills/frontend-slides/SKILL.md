---
name: frontend-slides
description: 零依賴的 HTML 簡報製作。當用戶需要建立可在瀏覽器中展示的 HTML 投影片，而不依賴 PowerPoint 或 Keynote 時使用。
origin: ECC
---

# Frontend Slides

## 何時使用

- 建立無需安裝任何軟體即可在瀏覽器中展示的投影片
- 製作可嵌入網頁或作為靜態 HTML 分享的簡報
- 建立具有互動性、動畫或即時程式碼展示的技術簡報
- 需要版本控制友好的簡報格式（純文字/HTML）

## 核心架構

零依賴的 HTML 投影片使用原生 CSS 和 JavaScript：

```html
<!DOCTYPE html>
<html lang="zh-TW">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>簡報標題</title>
  <style>
    /* ====== Reset & Base ====== */
    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
    
    :root {
      --bg: #0f0f13;
      --surface: #1a1a24;
      --accent: #7c6af7;
      --text: #e8e8f0;
      --text-dim: #888899;
      --font-body: 'Inter', system-ui, sans-serif;
      --font-display: 'Cabinet Grotesk', 'Inter', sans-serif;
      --font-mono: 'JetBrains Mono', monospace;
    }
    
    html, body {
      width: 100%; height: 100%;
      background: var(--bg);
      color: var(--text);
      font-family: var(--font-body);
      overflow: hidden;
    }
    
    /* ====== 投影片容器 ====== */
    .deck {
      width: 100vw; height: 100vh;
      position: relative;
      overflow: hidden;
    }
    
    .slide {
      position: absolute;
      inset: 0;
      display: flex;
      flex-direction: column;
      justify-content: center;
      align-items: center;
      padding: 5vw;
      opacity: 0;
      pointer-events: none;
      transition: opacity 400ms ease, transform 400ms ease;
      transform: translateX(30px);
    }
    
    .slide.active {
      opacity: 1;
      pointer-events: all;
      transform: translateX(0);
    }
    
    .slide.prev {
      opacity: 0;
      transform: translateX(-30px);
    }
    
    /* ====== 進度指示器 ====== */
    .progress {
      position: fixed;
      bottom: 2rem;
      left: 50%;
      transform: translateX(-50%);
      display: flex;
      gap: 0.5rem;
      z-index: 100;
    }
    
    .dot {
      width: 6px; height: 6px;
      border-radius: 50%;
      background: var(--text-dim);
      transition: background 300ms, transform 300ms;
    }
    
    .dot.active {
      background: var(--accent);
      transform: scale(1.5);
    }
    
    /* ====== 鍵盤導覽提示 ====== */
    .hint {
      position: fixed;
      bottom: 1rem;
      right: 1.5rem;
      font-size: 0.75rem;
      color: var(--text-dim);
      opacity: 0.6;
    }
  </style>
</head>
<body>
  <div class="deck" id="deck">
    
    <!-- 投影片 1：標題 -->
    <section class="slide" id="s1">
      <div class="slide-content" style="text-align: center; max-width: 900px;">
        <p class="eyebrow">技術分享 · 2026</p>
        <h1 class="title">投影片標題</h1>
        <p class="subtitle">副標題說明文字</p>
        <p class="speaker">講者姓名 · 部門</p>
      </div>
    </section>
    
    <!-- 投影片 2：內容 -->
    <section class="slide" id="s2">
      <div class="slide-content">
        <h2>章節標題</h2>
        <ul class="bullet-list">
          <li>第一個重點</li>
          <li>第二個重點</li>
          <li>第三個重點</li>
        </ul>
      </div>
    </section>
    
    <!-- 投影片 3：程式碼 -->
    <section class="slide" id="s3">
      <div class="slide-content" style="width: 100%; max-width: 900px;">
        <h2>程式碼範例</h2>
        <pre class="code-block"><code>const greet = (name: string) => {
  return `Hello, ${name}!`;
};

console.log(greet('World'));</code></pre>
      </div>
    </section>
    
  </div>
  
  <!-- 導覽 UI -->
  <div class="progress" id="progress"></div>
  <div class="hint">← → 鍵或點擊切換</div>
  
  <script>
    const slides = document.querySelectorAll('.slide');
    const progress = document.getElementById('progress');
    let current = 0;
    
    // 建立進度點
    slides.forEach((_, i) => {
      const dot = document.createElement('div');
      dot.className = 'dot';
      dot.onclick = () => goTo(i);
      progress.appendChild(dot);
    });
    
    function goTo(index) {
      slides[current].classList.remove('active');
      slides[current].classList.add('prev');
      
      current = Math.max(0, Math.min(index, slides.length - 1));
      
      setTimeout(() => {
        document.querySelectorAll('.slide.prev').forEach(s => s.classList.remove('prev'));
      }, 400);
      
      slides[current].classList.add('active');
      
      // 更新進度點
      document.querySelectorAll('.dot').forEach((dot, i) => {
        dot.classList.toggle('active', i === current);
      });
    }
    
    // 鍵盤導覽
    document.addEventListener('keydown', (e) => {
      if (e.key === 'ArrowRight' || e.key === 'Space') goTo(current + 1);
      if (e.key === 'ArrowLeft') goTo(current - 1);
      if (e.key === 'Home') goTo(0);
      if (e.key === 'End') goTo(slides.length - 1);
    });
    
    // 點擊導覽（右半邊往前，左半邊往後）
    document.getElementById('deck').addEventListener('click', (e) => {
      if (e.target.closest('.progress')) return;
      e.clientX > window.innerWidth / 2 ? goTo(current + 1) : goTo(current - 1);
    });
    
    // 初始化
    goTo(0);
  </script>
</body>
</html>
```

## 常用投影片版型

### 標題投影片

```html
<section class="slide">
  <div style="text-align: center;">
    <span class="eyebrow">類別 · 年份</span>
    <h1 class="display-title">主標題</h1>
    <p class="subtitle">副標題或說明</p>
  </div>
</section>
```

### 兩欄佈局

```html
<section class="slide">
  <div class="two-col">
    <div class="col-text">
      <h2>標題</h2>
      <p>說明文字...</p>
    </div>
    <div class="col-visual">
      <!-- 圖表、圖片或程式碼 -->
    </div>
  </div>
</section>
```

### 數據卡片

```html
<section class="slide">
  <h2>關鍵指標</h2>
  <div class="stats-grid">
    <div class="stat-card">
      <div class="stat-value">98%</div>
      <div class="stat-label">準確率</div>
    </div>
    <div class="stat-card">
      <div class="stat-value">2.3ms</div>
      <div class="stat-label">平均延遲</div>
    </div>
    <div class="stat-card">
      <div class="stat-value">10K+</div>
      <div class="stat-label">每日請求</div>
    </div>
  </div>
</section>
```

## 匯出選項

```bash
# 使用 Puppeteer 匯出為 PDF
npx puppeteer-cli print slides.html slides.pdf --landscape

# 截圖每張投影片
# 可使用 playwright 腳本實現自動截圖
```

## 使用建議

- 保持每張投影片只有一個核心訊息
- 使用大字體（標題 ≥ 48px）確保可讀性
- 限制顏色使用（主色 + 強調色 + 中性色）
- 程式碼區塊使用等寬字體
- 加入鍵盤導覽支援（已包含）
- 測試在 1920×1080 和投影機解析度下的顯示效果
