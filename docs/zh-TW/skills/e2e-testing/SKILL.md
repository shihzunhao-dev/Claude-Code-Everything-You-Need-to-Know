---
name: e2e-testing
description: Playwright E2E 測試、Page Object Model、CI/CD 整合。當用戶需要撰寫端對端測試、設定 Playwright，或將 E2E 測試整合到 CI/CD 流水線時使用。
origin: ECC
---

# E2E Testing

## 何時使用

- 為關鍵使用者流程撰寫端對端測試
- 設定 Playwright 測試框架
- 實作 Page Object Model（POM）以組織測試
- 整合 E2E 測試到 CI/CD 流水線
- 除錯失敗的 E2E 測試

## Playwright 設定

```bash
# 安裝 Playwright
npm init playwright@latest

# 或在現有專案中
npm install -D @playwright/test
npx playwright install
```

```typescript
// playwright.config.ts
import { defineConfig, devices } from '@playwright/test';

export default defineConfig({
  testDir: './e2e',
  fullyParallel: true,
  forbidOnly: !!process.env.CI,
  retries: process.env.CI ? 2 : 0,
  workers: process.env.CI ? 1 : undefined,
  reporter: [
    ['html'],
    ['github'],  // CI 環境中的 GitHub Actions 整合
  ],
  
  use: {
    baseURL: process.env.BASE_URL ?? 'http://localhost:3000',
    trace: 'on-first-retry',
    screenshot: 'only-on-failure',
    video: 'retain-on-failure',
  },
  
  projects: [
    { name: 'chromium', use: { ...devices['Desktop Chrome'] } },
    { name: 'firefox', use: { ...devices['Desktop Firefox'] } },
    { name: 'webkit', use: { ...devices['Desktop Safari'] } },
    { name: 'Mobile Chrome', use: { ...devices['Pixel 5'] } },
  ],
  
  // 在測試前啟動開發伺服器
  webServer: {
    command: 'npm run dev',
    url: 'http://localhost:3000',
    reuseExistingServer: !process.env.CI,
  },
});
```

## Page Object Model（POM）

### 基礎 Page 類別

```typescript
// e2e/pages/BasePage.ts
import { Page, Locator } from '@playwright/test';

export abstract class BasePage {
  protected page: Page;
  
  constructor(page: Page) {
    this.page = page;
  }
  
  async navigate(path: string) {
    await this.page.goto(path);
  }
  
  async waitForPageLoad() {
    await this.page.waitForLoadState('networkidle');
  }
  
  async takeScreenshot(name: string) {
    await this.page.screenshot({ path: `screenshots/${name}.png` });
  }
}
```

### 具體 Page 物件

```typescript
// e2e/pages/LoginPage.ts
import { Page, Locator, expect } from '@playwright/test';
import { BasePage } from './BasePage';

export class LoginPage extends BasePage {
  private readonly emailInput: Locator;
  private readonly passwordInput: Locator;
  private readonly submitButton: Locator;
  private readonly errorMessage: Locator;
  
  constructor(page: Page) {
    super(page);
    this.emailInput = page.getByLabel('Email');
    this.passwordInput = page.getByLabel('Password');
    this.submitButton = page.getByRole('button', { name: 'Sign in' });
    this.errorMessage = page.getByRole('alert');
  }
  
  async goto() {
    await this.navigate('/login');
  }
  
  async login(email: string, password: string) {
    await this.emailInput.fill(email);
    await this.passwordInput.fill(password);
    await this.submitButton.click();
  }
  
  async expectError(message: string) {
    await expect(this.errorMessage).toContainText(message);
  }
  
  async expectRedirectToDashboard() {
    await expect(this.page).toHaveURL('/dashboard');
  }
}

// e2e/pages/ProductsPage.ts
export class ProductsPage extends BasePage {
  private readonly searchInput: Locator;
  private readonly productCards: Locator;
  
  constructor(page: Page) {
    super(page);
    this.searchInput = page.getByPlaceholder('Search products...');
    this.productCards = page.locator('[data-testid="product-card"]');
  }
  
  async goto() {
    await this.navigate('/products');
  }
  
  async search(query: string) {
    await this.searchInput.fill(query);
    await this.page.keyboard.press('Enter');
    await this.page.waitForResponse('**/api/products?**');
  }
  
  async getProductCount() {
    return await this.productCards.count();
  }
  
  async clickProduct(name: string) {
    await this.productCards
      .filter({ hasText: name })
      .first()
      .click();
  }
}
```

### 測試固件

```typescript
// e2e/fixtures/auth.ts
import { test as base } from '@playwright/test';
import { LoginPage } from '../pages/LoginPage';

type AuthFixtures = {
  loginPage: LoginPage;
  authenticatedPage: void;
};

export const test = base.extend<AuthFixtures>({
  loginPage: async ({ page }, use) => {
    const loginPage = new LoginPage(page);
    await use(loginPage);
  },
  
  authenticatedPage: async ({ page }, use) => {
    // 直接設定 auth state，跳過 UI 登入
    await page.request.post('/api/auth/login', {
      data: { email: 'test@example.com', password: 'password' }
    });
    await use();
  },
});
```

## 撰寫測試

```typescript
// e2e/tests/auth.spec.ts
import { test, expect } from '@playwright/test';
import { LoginPage } from '../pages/LoginPage';

test.describe('Authentication', () => {
  test.beforeEach(async ({ page }) => {
    await page.goto('/login');
  });
  
  test('successful login redirects to dashboard', async ({ page }) => {
    const loginPage = new LoginPage(page);
    
    await loginPage.login('user@example.com', 'correct-password');
    
    await expect(page).toHaveURL('/dashboard');
    await expect(page.getByText('Welcome back')).toBeVisible();
  });
  
  test('invalid credentials shows error', async ({ page }) => {
    const loginPage = new LoginPage(page);
    
    await loginPage.login('user@example.com', 'wrong-password');
    
    await loginPage.expectError('Invalid email or password');
    await expect(page).toHaveURL('/login');  // 保持在登入頁面
  });
  
  test('empty form shows validation errors', async ({ page }) => {
    const loginPage = new LoginPage(page);
    
    await page.getByRole('button', { name: 'Sign in' }).click();
    
    await expect(page.getByText('Email is required')).toBeVisible();
    await expect(page.getByText('Password is required')).toBeVisible();
  });
});
```

```typescript
// e2e/tests/checkout.spec.ts
import { test, expect } from '../fixtures/auth';

test.describe('Checkout Flow', () => {
  test.use({ storageState: 'e2e/.auth/user.json' });  // 使用儲存的認證狀態
  
  test('complete purchase flow', async ({ page }) => {
    // 加入購物車
    await page.goto('/products/widget-pro');
    await page.getByRole('button', { name: 'Add to Cart' }).click();
    
    // 前往結帳
    await page.goto('/cart');
    await expect(page.getByText('Widget Pro')).toBeVisible();
    await page.getByRole('button', { name: 'Proceed to Checkout' }).click();
    
    // 填寫配送資訊
    await page.getByLabel('Full Name').fill('Test User');
    await page.getByLabel('Address').fill('123 Test Street');
    await page.getByRole('button', { name: 'Continue to Payment' }).click();
    
    // 填寫付款資訊（測試卡號）
    await page.getByLabel('Card Number').fill('4242424242424242');
    await page.getByLabel('Expiry').fill('12/28');
    await page.getByLabel('CVV').fill('123');
    
    // 確認訂單
    await page.getByRole('button', { name: 'Place Order' }).click();
    
    // 驗證成功
    await expect(page.getByText('Order Confirmed')).toBeVisible({ timeout: 10000 });
    await expect(page.getByText('Order #')).toBeVisible();
  });
});
```

## CI/CD 整合

```yaml
# .github/workflows/e2e.yml
name: E2E Tests

on:
  push:
    branches: [main]
  pull_request:

jobs:
  e2e:
    runs-on: ubuntu-latest
    
    steps:
      - uses: actions/checkout@v4
      
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
      
      - name: Install dependencies
        run: npm ci
      
      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium firefox webkit
      
      - name: Start test server
        run: npm run build && npm start &
        env:
          DATABASE_URL: ${{ secrets.TEST_DATABASE_URL }}
      
      - name: Run E2E tests
        run: npx playwright test
        env:
          BASE_URL: http://localhost:3000
          CI: true
      
      - name: Upload test report
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: playwright-report
          path: playwright-report/
          retention-days: 30
```

## 除錯技巧

```bash
# 以有 UI 的模式執行（可以看到瀏覽器）
npx playwright test --headed

# 使用 Playwright Inspector 除錯
npx playwright test --debug

# 只執行特定測試
npx playwright test auth.spec.ts

# 只執行特定瀏覽器
npx playwright test --project=chromium

# 顯示測試報告
npx playwright show-report
```

## 測試撰寫準則

- 使用語義化選擇器（`getByRole`、`getByLabel`）而非 CSS 選擇器
- 避免硬編碼等待時間（`page.waitForTimeout`），改用等待元素或網路請求
- 使用 `data-testid` 屬性作為最後手段（語義選擇器優先）
- 每個測試獨立，不依賴其他測試的狀態
- 測試真實的使用者流程，而非實作細節
