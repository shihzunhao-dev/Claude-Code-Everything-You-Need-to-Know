---
name: evm-token-decimals
description: EVM token 小數位處理、執行時期查詢、跨鏈快取。當用戶需要在 EVM 相容鏈上正確處理 token 金額計算、小數位轉換，或跨鏈 token 資訊時使用。
origin: ECC
---

# EVM Token Decimals

## 何時使用

- 計算 ERC-20 token 金額（避免精度錯誤）
- 從鏈上查詢 token 的小數位數
- 在不同 EVM 鏈之間正確處理同名 token
- 實作跨鏈 token 金額標準化

## 核心概念

EVM token 的金額以整數形式儲存在鏈上，需要除以 10^decimals 才能得到人類可讀的值：

```
儲存值（uint256）：1000000000000000000
decimals：18（ETH/大多數 ERC-20）
人類可讀值：1.0 ETH

儲存值：1000000
decimals：6（USDC、USDT）
人類可讀值：1.0 USDC
```

## 常見 Token Decimals

| Token | Decimals | 說明 |
|-------|---------|------|
| ETH | 18 | 原生 Ether |
| WETH | 18 | Wrapped Ether |
| DAI | 18 | 穩定幣 |
| USDC | 6 | Circle 穩定幣 |
| USDT | 6 | Tether 穩定幣 |
| WBTC | 8 | Wrapped Bitcoin |
| BNB | 18 | Binance Coin |

**重要**：不要硬編碼 decimals！同一個 token 在不同鏈上可能有不同的小數位數。

## 從鏈上查詢 Decimals

### 使用 ethers.js

```typescript
import { ethers } from 'ethers';

const ERC20_ABI = [
  'function decimals() view returns (uint8)',
  'function symbol() view returns (string)',
  'function name() view returns (string)',
  'function balanceOf(address) view returns (uint256)',
];

async function getTokenDecimals(
  tokenAddress: string,
  provider: ethers.Provider
): Promise<number> {
  const contract = new ethers.Contract(tokenAddress, ERC20_ABI, provider);
  const decimals = await contract.decimals();
  return Number(decimals);
}

// 取得格式化的 token 餘額
async function getFormattedBalance(
  tokenAddress: string,
  walletAddress: string,
  provider: ethers.Provider
): Promise<string> {
  const contract = new ethers.Contract(tokenAddress, ERC20_ABI, provider);
  
  const [rawBalance, decimals] = await Promise.all([
    contract.balanceOf(walletAddress),
    contract.decimals()
  ]);
  
  return ethers.formatUnits(rawBalance, decimals);
}
```

### 使用 viem

```typescript
import { createPublicClient, http, formatUnits } from 'viem';
import { mainnet } from 'viem/chains';

const client = createPublicClient({
  chain: mainnet,
  transport: http(),
});

async function getTokenInfo(tokenAddress: `0x${string}`) {
  const [decimals, symbol, name] = await Promise.all([
    client.readContract({
      address: tokenAddress,
      abi: [{ name: 'decimals', type: 'function', inputs: [], outputs: [{ type: 'uint8' }] }],
      functionName: 'decimals',
    }),
    client.readContract({
      address: tokenAddress,
      abi: [{ name: 'symbol', type: 'function', inputs: [], outputs: [{ type: 'string' }] }],
      functionName: 'symbol',
    }),
    client.readContract({
      address: tokenAddress,
      abi: [{ name: 'name', type: 'function', inputs: [], outputs: [{ type: 'string' }] }],
      functionName: 'name',
    }),
  ]);
  
  return { decimals, symbol, name };
}
```

## 跨鏈快取

避免重複查詢同一個 token 的 decimals：

```typescript
interface TokenInfo {
  decimals: number;
  symbol: string;
  chainId: number;
  lastFetched: number;
}

class TokenDecimalsCache {
  private cache = new Map<string, TokenInfo>();
  private TTL = 24 * 60 * 60 * 1000; // 24 小時（decimals 很少改變）
  
  private getCacheKey(tokenAddress: string, chainId: number): string {
    return `${chainId}:${tokenAddress.toLowerCase()}`;
  }
  
  get(tokenAddress: string, chainId: number): TokenInfo | undefined {
    const key = this.getCacheKey(tokenAddress, chainId);
    const cached = this.cache.get(key);
    
    if (!cached) return undefined;
    
    // 檢查是否過期
    if (Date.now() - cached.lastFetched > this.TTL) {
      this.cache.delete(key);
      return undefined;
    }
    
    return cached;
  }
  
  set(tokenAddress: string, chainId: number, info: Omit<TokenInfo, 'lastFetched'>): void {
    const key = this.getCacheKey(tokenAddress, chainId);
    this.cache.set(key, { ...info, lastFetched: Date.now() });
  }
}

// 帶快取的查詢服務
class TokenService {
  private cache = new TokenDecimalsCache();
  
  async getDecimals(
    tokenAddress: string,
    chainId: number,
    provider: ethers.Provider
  ): Promise<number> {
    const cached = this.cache.get(tokenAddress, chainId);
    if (cached) return cached.decimals;
    
    const contract = new ethers.Contract(tokenAddress, ERC20_ABI, provider);
    const [decimals, symbol] = await Promise.all([
      contract.decimals(),
      contract.symbol(),
    ]);
    
    this.cache.set(tokenAddress, chainId, {
      decimals: Number(decimals),
      symbol,
      chainId,
    });
    
    return Number(decimals);
  }
}
```

## 安全的金額計算

```typescript
import { parseUnits, formatUnits } from 'ethers';

// 人類可讀金額 → 鏈上 uint256
function toOnChainAmount(humanAmount: string, decimals: number): bigint {
  return parseUnits(humanAmount, decimals);
}

// 鏈上 uint256 → 人類可讀金額
function toHumanAmount(onChainAmount: bigint, decimals: number): string {
  return formatUnits(onChainAmount, decimals);
}

// 安全的百分比計算（避免浮點數精度問題）
function calculatePercentage(amount: bigint, basisPoints: number): bigint {
  // basisPoints: 100 = 1%, 10000 = 100%
  return (amount * BigInt(basisPoints)) / BigInt(10000);
}

// 不同 token 之間的換算（需要相同 USD 價格）
function convertBetweenTokens(
  amountIn: bigint,
  decimalsIn: number,
  priceIn: number,  // USD price
  decimalsOut: number,
  priceOut: number  // USD price
): bigint {
  // 先轉換到 USD 值（使用高精度整數避免浮點誤差）
  const PRECISION = BigInt(1e18);
  const usdValue = amountIn * BigInt(Math.round(priceIn * 1e6)) / (10n ** BigInt(decimalsIn)) / BigInt(1e6);
  const amountOut = usdValue * (10n ** BigInt(decimalsOut)) / BigInt(Math.round(priceOut * 1e6)) * BigInt(1e6);
  return amountOut;
}
```

## 常見錯誤

```typescript
// 危險：使用 JavaScript number（會有精度問題）
const amount = 1.5 * 10 ** 18;  // 可能不精確！

// 安全：使用 BigInt
const amount = parseUnits('1.5', 18);  // 精確的 bigint

// 危險：假設所有 token 都是 18 decimals
const formatted = rawAmount / 10n ** 18n;  // USDC 會計算錯誤！

// 安全：動態取得 decimals
const decimals = await getTokenDecimals(tokenAddress, provider);
const formatted = formatUnits(rawAmount, decimals);

// 危險：在不同鏈上假設相同合約地址有相同的 decimals
// 一些橋接 token 在不同鏈上可能有不同的 decimals

// 安全：永遠包含 chainId 作為快取 key
const cacheKey = `${chainId}:${tokenAddress.toLowerCase()}`;
```
