---
name: nodejs-keccak256
description: 防止 JavaScript 和 TypeScript 中的 Ethereum 雜湊錯誤。Node 的 sha3-256 是 NIST SHA3，而非 Ethereum Keccak-256，會靜默破壞 selector、簽名、儲存槽和地址推導。
origin: ECC direct-port adaptation
version: "1.0.0"
---

# Node.js Keccak-256

Ethereum 使用 Keccak-256，而非 Node 的 `crypto.createHash('sha3-256')` 所提供的 NIST 標準化 SHA3 變體。

## 使用時機

- 計算 Ethereum function selector 或 event topic
- 在 JS/TS 中建立 EIP-712、簽名、Merkle 或儲存槽輔助程式
- 審查任何直接使用 Node crypto 雜湊 Ethereum 資料的程式碼

## 如何運作

兩個演算法對相同輸入產生不同輸出，且 Node 不會警告你。

```javascript
import crypto from 'crypto';
import { keccak256, toUtf8Bytes } from 'ethers';

const data = 'hello';
const nistSha3 = crypto.createHash('sha3-256').update(data).digest('hex');
const keccak = keccak256(toUtf8Bytes(data)).slice(2);

console.log(nistSha3 === keccak); // false
```

## 範例

### ethers v6

```typescript
import { keccak256, toUtf8Bytes, solidityPackedKeccak256, id } from 'ethers';

const hash = keccak256(new Uint8Array([0x01, 0x02]));
const hash2 = keccak256(toUtf8Bytes('hello'));
const topic = id('Transfer(address,address,uint256)');
const packed = solidityPackedKeccak256(
  ['address', 'uint256'],
  ['0x742d35Cc6634C0532925a3b8D4C9B569890FaC1c', 100n],
);
```

### viem

```typescript
import { keccak256, toBytes } from 'viem';

const hash = keccak256(toBytes('hello'));
```

### web3.js

```javascript
const hash = web3.utils.keccak256('hello');
const packed = web3.utils.soliditySha3(
  { type: 'address', value: '0x742d35Cc6634C0532925a3b8D4C9B569890FaC1c' },
  { type: 'uint256', value: '100' },
);
```

### 常見模式

```typescript
import { id, keccak256, AbiCoder } from 'ethers';

const selector = id('transfer(address,uint256)').slice(0, 10);
const typeHash = keccak256(toUtf8Bytes('Transfer(address from,address to,uint256 value)'));

function getMappingSlot(key: string, mappingSlot: number): string {
  return keccak256(
    AbiCoder.defaultAbiCoder().encode(['address', 'uint256'], [key, mappingSlot]),
  );
}
```

### 從公鑰推導地址

```typescript
import { keccak256 } from 'ethers';

function pubkeyToAddress(pubkeyBytes: Uint8Array): string {
  const hash = keccak256(pubkeyBytes.slice(1));
  return '0x' + hash.slice(-40);
}
```

### 稽核你的程式碼庫

```bash
grep -rn "createHash.*sha3" --include="*.ts" --include="*.js" --exclude-dir=node_modules .
grep -rn "keccak256" --include="*.ts" --include="*.js" . | grep -v node_modules
```

## 規則

在 Ethereum 上下文中，絕不使用 `crypto.createHash('sha3-256')`。使用來自 `ethers`、`viem`、`web3` 或另一個明確 Keccak 實作的 Keccak 感知輔助程式。
