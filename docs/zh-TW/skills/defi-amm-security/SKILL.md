---
name: defi-amm-security
description: Solidity AMM 安全性：重入攻擊、CEI 模式、捐贈攻擊、預言機操縱。當用戶需要審查或實作去中心化交易所（DEX）或自動做市商（AMM）的安全程式碼時使用。
origin: ECC
---

# DeFi AMM Security

## 何時使用

- 審查 AMM 或 DEX 的 Solidity 程式碼
- 識別流動性池合約中的安全漏洞
- 實作防禦性的 AMM 設計模式
- 分析閃電貸攻擊向量
- 設計安全的預言機整合

## 核心安全模式

### CEI 模式（Checks-Effects-Interactions）

永遠按這個順序執行操作，防止重入攻擊：

```solidity
// 危險：違反 CEI 模式
function withdraw(uint256 amount) external {
    require(balances[msg.sender] >= amount, "Insufficient balance");
    // 先與外部合約互動（危險！）
    (bool success,) = msg.sender.call{value: amount}("");
    require(success, "Transfer failed");
    // 後更新狀態（太晚了！可能被重入）
    balances[msg.sender] -= amount;
}

// 安全：遵循 CEI 模式
function withdraw(uint256 amount) external {
    // Checks：檢查
    require(balances[msg.sender] >= amount, "Insufficient balance");
    
    // Effects：更新狀態（先於外部呼叫）
    balances[msg.sender] -= amount;
    
    // Interactions：外部呼叫放最後
    (bool success,) = msg.sender.call{value: amount}("");
    require(success, "Transfer failed");
}
```

### 重入防護

```solidity
// 使用 ReentrancyGuard
import "@openzeppelin/contracts/security/ReentrancyGuard.sol";

contract LiquidityPool is ReentrancyGuard {
    function swap(
        address tokenIn,
        uint256 amountIn,
        uint256 minAmountOut
    ) external nonReentrant returns (uint256 amountOut) {
        // 函數主體
    }
    
    function addLiquidity(
        uint256 amount0,
        uint256 amount1
    ) external nonReentrant returns (uint256 liquidity) {
        // 函數主體
    }
}
```

## AMM 特定漏洞

### 捐贈攻擊（Donation Attack）

攻擊者直接向池合約轉入代幣（繞過正常的 swap 機制）：

```solidity
// 漏洞：直接使用 balanceOf 計算儲備量
function getReserves() public view returns (uint256, uint256) {
    return (
        IERC20(token0).balanceOf(address(this)),  // 可被操縱！
        IERC20(token1).balanceOf(address(this))   // 可被操縱！
    );
}

// 防護：使用追蹤的儲備量，而非即時餘額
contract SafeAMM {
    uint256 private reserve0;  // 追蹤的儲備量
    uint256 private reserve1;
    
    function _update(uint256 balance0, uint256 balance1) private {
        reserve0 = balance0;
        reserve1 = balance1;
    }
    
    function swap(address tokenIn, uint256 amountIn) external nonReentrant {
        // 使用追蹤的儲備量進行計算
        (uint256 _reserve0, uint256 _reserve1) = (reserve0, reserve1);
        
        // 計算輸出金額
        uint256 amountOut = getAmountOut(amountIn, _reserve0, _reserve1);
        
        // 執行轉帳
        IERC20(tokenIn).transferFrom(msg.sender, address(this), amountIn);
        IERC20(tokenOut).transfer(msg.sender, amountOut);
        
        // 更新儲備量（使用實際餘額，但在轉帳後）
        _update(
            IERC20(token0).balanceOf(address(this)),
            IERC20(token1).balanceOf(address(this))
        );
    }
}
```

### 價格預言機操縱

```solidity
// 危險：使用即時 AMM 價格作為預言機（可被閃電貸操縱）
function getPrice() external view returns (uint256) {
    return reserve1 * 1e18 / reserve0;  // 單一區塊可被操縱！
}

// 安全：使用時間加權平均價格（TWAP）
contract TWAPOracle {
    struct Observation {
        uint256 timestamp;
        uint256 price0Cumulative;
        uint256 price1Cumulative;
    }
    
    Observation[] public observations;
    
    function update() external {
        // 記錄累積價格
        observations.push(Observation({
            timestamp: block.timestamp,
            price0Cumulative: price0CumulativeLast,
            price1Cumulative: price1CumulativeLast
        }));
    }
    
    function getTWAP(uint256 period) external view returns (uint256) {
        Observation memory oldest = _getOldestObservation(period);
        Observation memory latest = observations[observations.length - 1];
        
        uint256 elapsed = latest.timestamp - oldest.timestamp;
        require(elapsed >= period, "Insufficient observation period");
        
        return (latest.price0Cumulative - oldest.price0Cumulative) / elapsed;
    }
}
```

### 閃電貸攻擊防護

```solidity
// 在跨函數操作中添加鎖定機制
contract SecurePool {
    bool private _locked;
    
    modifier noFlashLoan() {
        require(!_locked, "Reentrant call");
        _locked = true;
        _;
        _locked = false;
    }
    
    // 也可以使用 block.number 追蹤
    uint256 private _lastUpdateBlock;
    
    modifier sameBlockProtection() {
        require(block.number > _lastUpdateBlock, "Same block manipulation");
        _lastUpdateBlock = block.number;
        _;
    }
}
```

## 滑點保護

```solidity
function swap(
    address tokenIn,
    uint256 amountIn,
    uint256 minAmountOut,      // 最小輸出（防滑點）
    uint256 deadline           // 截止時間（防過時交易）
) external nonReentrant {
    require(block.timestamp <= deadline, "Transaction expired");
    
    uint256 amountOut = _calculateOutput(amountIn);
    require(amountOut >= minAmountOut, "Slippage too high");
    
    // 執行 swap
}
```

## 安全審查清單

### AMM 合約審查

```
重入安全：
□ 所有改變狀態的函數使用 nonReentrant
□ 遵循 CEI 模式（Checks-Effects-Interactions）
□ 外部呼叫後不依賴過時的狀態

預言機安全：
□ 不使用即時 AMM 價格作為預言機
□ TWAP 使用足夠的時間窗口（>= 30 分鐘）
□ 多個預言機來源或 Chainlink 整合

數學安全：
□ 使用 SafeMath 或 Solidity 0.8+（自帶溢位保護）
□ 精度損失已考慮並有注釋說明
□ 費用計算正確（避免四捨五入錯誤有利於攻擊者）

存取控制：
□ 管理員函數有多簽或 timelock
□ 緊急暫停機制存在但有限制
□ 升級代理有充分的延遲

流動性操縱：
□ 追蹤儲備量而非使用 balanceOf
□ 防止首次存款攻擊（最小流動性要求）
□ LP token 無法被捐贈攻擊影響
```

## 測試策略

```solidity
// Foundry 測試範例
contract AMMSecurityTest is Test {
    function testDonationAttack() public {
        // 設定初始狀態
        vm.startPrank(attacker);
        
        // 嘗試直接捐贈代幣
        token0.transfer(address(pool), 1000 ether);
        
        // 驗證儲備量未被操縱
        (uint256 r0, uint256 r1) = pool.getReserves();
        assertEq(r0, initialReserve0);  // 應保持不變
        
        vm.stopPrank();
    }
    
    function testFlashLoanProtection() public {
        vm.expectRevert("Reentrant call");
        // 嘗試在 callback 中重入
        flashLoanAttacker.attack(address(pool));
    }
}
```
