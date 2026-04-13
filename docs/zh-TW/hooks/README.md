# Hooks

Hook 是事件驅動的自動化機制，在 Claude Code 工具執行前後觸發。它們能強制執行程式碼品質、及早發現錯誤，並自動化重複性的檢查。

## Hook 運作方式

```
使用者請求 → Claude 選擇工具 → PreToolUse hook 執行 → 工具執行 → PostToolUse hook 執行
```

- **PreToolUse** hook 在工具執行前運行。可以**封鎖**（exit code 2）或**警告**（stderr 不封鎖）。
- **PostToolUse** hook 在工具完成後運行。可以分析輸出，但無法封鎖。
- **Stop** hook 在每次 Claude 回應後運行。
- **SessionStart/SessionEnd** hook 在 session 生命週期邊界運行。
- **PreCompact** hook 在 context 壓縮前運行，適合用於儲存狀態。

## 此 Plugin 中的 Hook

### PreToolUse Hooks

| Hook | Matcher | 行為 | Exit Code |
|------|---------|------|-----------|
| **開發伺服器封鎖器** | `Bash` | 封鎖 tmux 以外的 `npm run dev` 等指令——確保 log 可存取 | 2（封鎖） |
| **Tmux 提醒** | `Bash` | 對長時間執行的指令（npm test、cargo build、docker）建議使用 tmux | 0（警告） |
| **Git push 提醒** | `Bash` | 在 `git push` 前提醒審查變更 | 0（警告） |
| **Pre-commit 品質檢查** | `Bash` | 在 `git commit` 前執行品質檢查：lint 已暫存的檔案、驗證透過 `-m/--message` 提供的 commit 訊息格式、偵測 console.log/debugger/secrets | 2（封鎖 critical）/ 0（警告） |
| **文件檔案警告** | `Write` | 警告非標準的 `.md`/`.txt` 檔案（允許 README、CLAUDE、CONTRIBUTING、CHANGELOG、LICENSE、SKILL、docs/、skills/）；跨平台路徑處理 | 0（警告） |
| **Strategic compact** | `Edit\|Write` | 在邏輯間隔（約每 50 次工具呼叫）建議手動執行 `/compact` | 0（警告） |

### PostToolUse Hooks

| Hook | Matcher | 功能 |
|------|---------|------|
| **PR logger** | `Bash` | 在 `gh pr create` 後記錄 PR URL 和 review 指令 |
| **Build 分析** | `Bash` | build 指令後在背景分析（async，不封鎖） |
| **Quality gate** | `Edit\|Write\|MultiEdit` | 編輯後執行快速品質檢查 |
| **Design 品質檢查** | `Edit\|Write\|MultiEdit` | 當前端編輯偏向通用模板風格的 UI 時發出警告 |
| **Prettier 格式化** | `Edit` | 編輯後自動以 Prettier 格式化 JS/TS 檔案 |
| **TypeScript 檢查** | `Edit` | 編輯 `.ts`/`.tsx` 檔案後執行 `tsc --noEmit` |
| **console.log 警告** | `Edit` | 警告已編輯檔案中的 `console.log` 陳述式 |

### 生命週期 Hooks

| Hook | 事件 | 功能 |
|------|------|------|
| **Session start** | `SessionStart` | 載入先前的 context 並偵測 package manager |
| **Pre-compact** | `PreCompact` | 在 context 壓縮前儲存狀態 |
| **Console.log 稽核** | `Stop` | 每次回應後檢查所有已修改檔案的 `console.log` |
| **Session 摘要** | `Stop` | 當 transcript 路徑可用時持久化 session 狀態 |
| **Pattern 擷取** | `Stop` | 評估 session 是否有可擷取的模式（continuous learning） |
| **Cost tracker** | `Stop` | 輸出輕量的執行成本遙測標記 |
| **桌面通知** | `Stop` | 發送包含任務摘要的 macOS 桌面通知（standard+） |
| **Session end marker** | `SessionEnd` | 生命週期標記與清理 log |

## 自訂 Hook

### 停用 Hook

移除或註解掉 `hooks.json` 中的 hook 項目。若以 plugin 安裝，可在 `~/.claude/settings.json` 中覆寫：

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Write",
        "hooks": [],
        "description": "覆寫：允許所有 .md 檔案建立"
      }
    ]
  }
}
```

### 執行時 Hook 控制（建議方式）

使用環境變數控制 hook 行為，無需編輯 `hooks.json`：

```bash
# minimal | standard | strict（預設：standard）
export ECC_HOOK_PROFILE=standard

# 停用特定 hook ID（逗號分隔）
export ECC_DISABLED_HOOKS="pre:bash:tmux-reminder,post:edit:typecheck"
```

Profile 說明：
- `minimal` — 僅保留必要的生命週期和安全 hook。
- `standard` — 預設；平衡品質與安全檢查。
- `strict` — 啟用額外提醒和更嚴格的防護機制。

### 撰寫自訂 Hook

Hook 是 shell 指令，透過 stdin 接收 JSON 格式的工具輸入，並必須透過 stdout 輸出 JSON。

**基本結構：**

```javascript
// my-hook.js
let data = '';
process.stdin.on('data', chunk => data += chunk);
process.stdin.on('end', () => {
  const input = JSON.parse(data);

  // 存取工具資訊
  const toolName = input.tool_name;        // "Edit", "Bash", "Write" 等
  const toolInput = input.tool_input;      // 工具特定參數
  const toolOutput = input.tool_output;    // 僅在 PostToolUse 中可用

  // 警告（不封鎖）：寫入 stderr
  console.error('[Hook] 顯示給 Claude 的警告訊息');

  // 封鎖（僅 PreToolUse）：以 exit code 2 退出
  // process.exit(2);

  // 永遠將原始資料輸出到 stdout
  console.log(data);
});
```

**Exit code：**
- `0` — 成功（繼續執行）
- `2` — 封鎖工具呼叫（僅 PreToolUse）
- 其他非零值 — 錯誤（記錄但不封鎖）

### Hook 輸入 Schema

```typescript
interface HookInput {
  tool_name: string;          // "Bash", "Edit", "Write", "Read" 等
  tool_input: {
    command?: string;         // Bash：執行的指令
    file_path?: string;       // Edit/Write/Read：目標檔案
    old_string?: string;      // Edit：被替換的文字
    new_string?: string;      // Edit：替換後的文字
    content?: string;         // Write：檔案內容
  };
  tool_output?: {             // 僅 PostToolUse
    output?: string;          // 指令/工具輸出
  };
}
```

### Async Hooks

對於不應封鎖主流程的 hook（例如背景分析）：

```json
{
  "type": "command",
  "command": "node my-slow-hook.js",
  "async": true,
  "timeout": 30
}
```

Async hook 在背景執行，無法封鎖工具執行。

## 常用 Hook 範例

### 警告 TODO 註解

```json
{
  "matcher": "Edit",
  "hooks": [{
    "type": "command",
    "command": "node -e \"let d='';process.stdin.on('data',c=>d+=c);process.stdin.on('end',()=>{const i=JSON.parse(d);const ns=i.tool_input?.new_string||'';if(/TODO|FIXME|HACK/.test(ns)){console.error('[Hook] New TODO/FIXME added - consider creating an issue')}console.log(d)})\""
  }],
  "description": "新增 TODO/FIXME 註解時發出警告"
}
```

### 封鎖大型檔案建立

```json
{
  "matcher": "Write",
  "hooks": [{
    "type": "command",
    "command": "node -e \"let d='';process.stdin.on('data',c=>d+=c);process.stdin.on('end',()=>{const i=JSON.parse(d);const c=i.tool_input?.content||'';const lines=c.split('\\n').length;if(lines>800){console.error('[Hook] BLOCKED: File exceeds 800 lines ('+lines+' lines)');console.error('[Hook] Split into smaller, focused modules');process.exit(2)}console.log(d)})\""
  }],
  "description": "封鎖超過 800 行的檔案建立"
}
```

### 以 ruff 自動格式化 Python 檔案

```json
{
  "matcher": "Edit",
  "hooks": [{
    "type": "command",
    "command": "node -e \"let d='';process.stdin.on('data',c=>d+=c);process.stdin.on('end',()=>{const i=JSON.parse(d);const p=i.tool_input?.file_path||'';if(/\\.py$/.test(p)){const{execFileSync}=require('child_process');try{execFileSync('ruff',['format',p],{stdio:'pipe'})}catch(e){}}console.log(d)})\""
  }],
  "description": "編輯後以 ruff 自動格式化 Python 檔案"
}
```

### 要求新原始碼檔案附有測試檔案

```json
{
  "matcher": "Write",
  "hooks": [{
    "type": "command",
    "command": "node -e \"const fs=require('fs');let d='';process.stdin.on('data',c=>d+=c);process.stdin.on('end',()=>{const i=JSON.parse(d);const p=i.tool_input?.file_path||'';if(/src\\/.*\\.(ts|js)$/.test(p)&&!/\\.test\\.|\\.spec\\./.test(p)){const testPath=p.replace(/\\.(ts|js)$/,'.test.$1');if(!fs.existsSync(testPath)){console.error('[Hook] No test file found for: '+p);console.error('[Hook] Expected: '+testPath);console.error('[Hook] Consider writing tests first (/tdd)')}}console.log(d)})\""
  }],
  "description": "新增原始碼檔案時提醒建立測試"
}
```

## 跨平台注意事項

Hook 邏輯以 Node.js script 實作，以達到在 Windows、macOS 和 Linux 上的跨平台行為。少數 shell wrapper 保留給 continuous-learning observer hook 使用；這些 wrapper 受 profile 控管，並具有 Windows 安全的 fallback 行為。

## 相關資源

- [rules/common/hooks.md](../rules/common/hooks.md) — Hook 架構指南
- [skills/strategic-compact/](../skills/strategic-compact/) — Strategic compaction skill
- [scripts/hooks/](../scripts/hooks/) — Hook script 實作
