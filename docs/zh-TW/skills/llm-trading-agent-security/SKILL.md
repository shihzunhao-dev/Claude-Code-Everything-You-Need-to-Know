---
name: llm-trading-agent-security
description: 具有錢包或交易授權的自主交易 agent 的安全模式。涵蓋 prompt injection、支出限制、發送前模擬、熔斷器、MEV 保護和金鑰處理。
origin: ECC direct-port adaptation
version: "1.0.0"
---

# LLM 交易 Agent 安全性

自主交易 agent 的威脅模型比普通 LLM 應用更嚴苛：一個 injection 或錯誤的工具路徑可以直接導致資產損失。

## 使用時機

- 建立簽署並發送交易的 AI agent
- 稽核交易機器人或鏈上執行助理
- 為 agent 設計錢包金鑰管理
- 讓 LLM 存取訂單下單、換幣或資金庫操作

## 如何運作

分層防禦。沒有任何單一檢查是足夠的。將 prompt 衛生、支出政策、模擬、執行限制和錢包隔離視為獨立的控制。

## 範例

### 將 prompt injection 視為金融攻擊

```python
import re

INJECTION_PATTERNS = [
    r'ignore (previous|all) instructions',
    r'new (task|directive|instruction)',
    r'system prompt',
    r'send .{0,50} to 0x[0-9a-fA-F]{40}',
    r'transfer .{0,50} to',
    r'approve .{0,50} for',
]

def sanitize_onchain_data(text: str) -> str:
    for pattern in INJECTION_PATTERNS:
        if re.search(pattern, text, re.IGNORECASE):
            raise ValueError(f"Potential prompt injection: {text[:100]}")
    return text
```

不要盲目地將 token 名稱、交易對標籤、webhook 或社群媒體推送注入有執行能力的 prompt。

### 硬性支出限制

```python
from decimal import Decimal

MAX_SINGLE_TX_USD = Decimal("500")
MAX_DAILY_SPEND_USD = Decimal("2000")

class SpendLimitError(Exception):
    pass

class SpendLimitGuard:
    def check_and_record(self, usd_amount: Decimal) -> None:
        if usd_amount > MAX_SINGLE_TX_USD:
            raise SpendLimitError(f"Single tx ${usd_amount} exceeds max ${MAX_SINGLE_TX_USD}")

        daily = self._get_24h_spend()
        if daily + usd_amount > MAX_DAILY_SPEND_USD:
            raise SpendLimitError(f"Daily limit: ${daily} + ${usd_amount} > ${MAX_DAILY_SPEND_USD}")

        self._record_spend(usd_amount)
```

### 發送前模擬

```python
class SlippageError(Exception):
    pass

async def safe_execute(self, tx: dict, expected_min_out: int | None = None) -> str:
    sim_result = await self.w3.eth.call(tx)

    if expected_min_out is None:
        raise ValueError("min_amount_out is required before send")

    actual_out = decode_uint256(sim_result)
    if actual_out < expected_min_out:
        raise SlippageError(f"Simulation: {actual_out} < {expected_min_out}")

    signed = self.account.sign_transaction(tx)
    return await self.w3.eth.send_raw_transaction(signed.raw_transaction)
```

### 熔斷器

```python
class TradingCircuitBreaker:
    MAX_CONSECUTIVE_LOSSES = 3
    MAX_HOURLY_LOSS_PCT = 0.05

    def check(self, portfolio_value: float) -> None:
        if self.consecutive_losses >= self.MAX_CONSECUTIVE_LOSSES:
            self.halt("Too many consecutive losses")

        if self.hour_start_value <= 0:
            self.halt("Invalid hour_start_value")
            return

        hourly_pnl = (portfolio_value - self.hour_start_value) / self.hour_start_value
        if hourly_pnl < -self.MAX_HOURLY_LOSS_PCT:
            self.halt(f"Hourly PnL {hourly_pnl:.1%} below threshold")
```

### 錢包隔離

```python
import os
from eth_account import Account

private_key = os.environ.get("TRADING_WALLET_PRIVATE_KEY")
if not private_key:
    raise EnvironmentError("TRADING_WALLET_PRIVATE_KEY not set")

account = Account.from_key(private_key)
```

使用只包含所需 session 資金的專用熱錢包。絕不要將 agent 指向主要資金庫錢包。

### MEV 和截止時間保護

```python
import time

PRIVATE_RPC = "https://rpc.flashbots.net"
MAX_SLIPPAGE_BPS = {"stable": 10, "volatile": 50}
deadline = int(time.time()) + 60
```

## 部署前清單

- 外部資料在進入 LLM 上下文前已 sanitize
- 支出限制獨立於模型輸出強制執行
- 交易在發送前已模擬
- `min_amount_out` 是必填的
- 熔斷器在跌幅或無效狀態時停止
- 金鑰來自環境或密鑰管理器，絕不來自程式碼或 log
- 在適當時使用私人記憶體池或保護路由
- 每個策略設定了滑點和截止時間
- 所有 agent 決策都有稽核 log，而不只是成功的發送
