---
name: data-scraper-agent
description: AI 驅動的資料收集 agent（Python、Gemini、GitHub Actions）。當用戶需要自動化從網站、API 或文件中提取結構化資料時使用。
origin: ECC
---

# Data Scraper Agent

## 何時使用

- 自動化從多個來源收集結構化資料
- 建立定期執行的資料擷取流水線
- 從非結構化網頁內容提取資料
- 整合多個資料來源並標準化輸出
- 監控網站變化並觸發通知

## 技術棧

- **Python** — 核心執行環境
- **Gemini API** — 使用 LLM 進行智能資料提取
- **GitHub Actions** — 排程執行與 CI/CD
- **BeautifulSoup / Playwright** — 網頁解析
- **Pydantic** — 資料驗證與結構化

## 架構設計

### 基本 Scraper Agent 結構

```python
from dataclasses import dataclass
from typing import Optional
import httpx
from bs4 import BeautifulSoup
import google.generativeai as genai
from pydantic import BaseModel

# 資料模型
class ScrapedProduct(BaseModel):
    name: str
    price: Optional[float]
    description: str
    url: str
    scraped_at: str

# Agent 主類別
class DataScraperAgent:
    def __init__(self, gemini_api_key: str):
        genai.configure(api_key=gemini_api_key)
        self.model = genai.GenerativeModel('gemini-1.5-flash')
        self.client = httpx.AsyncClient(
            timeout=30.0,
            headers={'User-Agent': 'Mozilla/5.0 (Research Bot 1.0)'}
        )
    
    async def fetch_page(self, url: str) -> str:
        """取得頁面 HTML"""
        response = await self.client.get(url)
        response.raise_for_status()
        return response.text
    
    async def extract_data(self, html: str, schema: type[BaseModel]) -> BaseModel:
        """使用 Gemini 從 HTML 中提取結構化資料"""
        soup = BeautifulSoup(html, 'html.parser')
        # 移除不必要的元素以減少 token 使用
        for tag in soup(['script', 'style', 'nav', 'footer']):
            tag.decompose()
        clean_text = soup.get_text(separator='\n', strip=True)
        
        prompt = f"""
        從以下文字中提取資料，以 JSON 格式返回，符合這個結構：
        {schema.model_json_schema()}
        
        文字內容：
        {clean_text[:10000]}  # 限制 token 使用
        
        只返回有效的 JSON，不要其他文字。
        """
        
        response = self.model.generate_content(prompt)
        return schema.model_validate_json(response.text)
    
    async def scrape(self, urls: list[str]) -> list[ScrapedProduct]:
        """批次抓取多個 URL"""
        results = []
        for url in urls:
            try:
                html = await self.fetch_page(url)
                data = await self.extract_data(html, ScrapedProduct)
                data.url = url
                results.append(data)
            except Exception as e:
                print(f"Failed to scrape {url}: {e}")
        return results
```

### 動態網頁（JavaScript 渲染）

```python
from playwright.async_api import async_playwright

async def fetch_dynamic_page(url: str) -> str:
    async with async_playwright() as p:
        browser = await p.chromium.launch(headless=True)
        page = await browser.new_page()
        
        # 攔截不必要的資源以加速
        await page.route(
            "**/*.{png,jpg,jpeg,gif,svg,css,font}",
            lambda route: route.abort()
        )
        
        await page.goto(url, wait_until='networkidle')
        
        # 處理懶載入
        await page.evaluate("window.scrollTo(0, document.body.scrollHeight)")
        await page.wait_for_timeout(2000)
        
        content = await page.content()
        await browser.close()
        return content
```

## GitHub Actions 排程執行

```yaml
# .github/workflows/data-scraper.yml
name: Data Scraper

on:
  schedule:
    - cron: '0 9 * * 1-5'  # 工作日早上 9 點（UTC）
  workflow_dispatch:         # 允許手動觸發

jobs:
  scrape:
    runs-on: ubuntu-latest
    
    steps:
      - uses: actions/checkout@v4
      
      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: '3.12'
      
      - name: Install dependencies
        run: |
          pip install -r requirements.txt
          playwright install chromium
      
      - name: Run scraper
        env:
          GEMINI_API_KEY: ${{ secrets.GEMINI_API_KEY }}
        run: python scraper/main.py
      
      - name: Upload results
        uses: actions/upload-artifact@v4
        with:
          name: scraped-data-${{ github.run_number }}
          path: output/
          retention-days: 30
      
      - name: Commit results to repo
        run: |
          git config user.name 'Data Scraper Bot'
          git config user.email 'bot@example.com'
          git add data/
          git diff --staged --quiet || git commit -m "chore: update scraped data $(date +%Y-%m-%d)"
          git push
```

## 資料驗證與清理

```python
from pydantic import BaseModel, validator, Field
from datetime import datetime

class ProductData(BaseModel):
    name: str = Field(min_length=1, max_length=500)
    price: Optional[float] = Field(None, ge=0)
    currency: str = Field(default='USD', pattern=r'^[A-Z]{3}$')
    url: str
    scraped_at: datetime = Field(default_factory=datetime.utcnow)
    
    @validator('price', pre=True)
    def parse_price(cls, v):
        if isinstance(v, str):
            # 移除貨幣符號和逗號
            cleaned = v.replace('$', '').replace(',', '').strip()
            return float(cleaned) if cleaned else None
        return v

class ScraperOutput(BaseModel):
    source: str
    total_found: int
    successfully_scraped: int
    items: list[ProductData]
    errors: list[dict]
    timestamp: datetime = Field(default_factory=datetime.utcnow)
```

## 速率限制與禮貌爬取

```python
import asyncio
import random

class PoliteScraper:
    def __init__(self, min_delay: float = 1.0, max_delay: float = 3.0):
        self.min_delay = min_delay
        self.max_delay = max_delay
        self._request_count = 0
    
    async def polite_fetch(self, url: str) -> str:
        # 隨機延遲以避免速率限制
        await asyncio.sleep(random.uniform(self.min_delay, self.max_delay))
        
        # 每 100 個請求增加額外延遲
        self._request_count += 1
        if self._request_count % 100 == 0:
            await asyncio.sleep(10)
        
        return await self.fetch_page(url)
```

## 輸出格式

```python
import json
import csv
from pathlib import Path

def save_results(items: list[BaseModel], output_dir: str):
    output_path = Path(output_dir)
    output_path.mkdir(exist_ok=True)
    
    timestamp = datetime.now().strftime('%Y%m%d_%H%M%S')
    
    # JSON 輸出
    json_file = output_path / f'results_{timestamp}.json'
    json_file.write_text(
        json.dumps([item.model_dump() for item in items], 
                   ensure_ascii=False, indent=2, default=str)
    )
    
    # CSV 輸出
    if items:
        csv_file = output_path / f'results_{timestamp}.csv'
        with csv_file.open('w', newline='', encoding='utf-8') as f:
            writer = csv.DictWriter(f, fieldnames=items[0].model_fields.keys())
            writer.writeheader()
            writer.writerows([item.model_dump() for item in items])
```

## 重要注意事項

- 始終檢查目標網站的 `robots.txt`
- 遵守使用條款，不要爬取明確禁止的內容
- 使用合理的延遲，不要對伺服器造成過大負擔
- 對個人資料的收集需符合 GDPR/隱私法規
- 儲存爬取日誌以便除錯和審計
- 設定明確的錯誤處理和失敗通知
