# PM2 Init

自動分析專案並產生 PM2 服務指令。

**指令**：`$ARGUMENTS`

---

## 工作流程

1. 檢查 PM2（若缺少則透過 `npm install -g pm2` 安裝）
2. 掃描專案以識別服務（前端/後端/資料庫）
3. 產生設定檔與個別指令檔案

---

## 服務偵測

| 類型 | 偵測方式 | 預設 Port |
|------|-----------|--------------|
| Vite | vite.config.* | 5173 |
| Next.js | next.config.* | 3000 |
| Nuxt | nuxt.config.* | 3000 |
| CRA | package.json 中的 react-scripts | 3000 |
| Express/Node | server/backend/api 資料夾 + package.json | 3000 |
| FastAPI/Flask | requirements.txt / pyproject.toml | 8000 |
| Go | go.mod / main.go | 8080 |

**Port 偵測優先順序**：使用者指定 > .env > 設定檔 > scripts 引數 > 預設 port

---

## 產生的檔案

```
project/
├── ecosystem.config.cjs              # PM2 設定
├── {backend}/start.cjs               # Python wrapper（若適用）
└── .claude/
    ├── commands/
    │   ├── pm2-all.md                # 啟動全部 + monit
    │   ├── pm2-all-stop.md           # 停止全部
    │   ├── pm2-all-restart.md        # 重啟全部
    │   ├── pm2-{port}.md             # 啟動單一服務 + logs
    │   ├── pm2-{port}-stop.md        # 停止單一服務
    │   ├── pm2-{port}-restart.md     # 重啟單一服務
    │   ├── pm2-logs.md               # 檢視所有 logs
    │   └── pm2-status.md             # 檢視狀態
    └── scripts/
        ├── pm2-logs-{port}.ps1       # 單一服務 logs
        └── pm2-monit.ps1             # PM2 監控
```

---

## Windows 設定（重要）

### ecosystem.config.cjs

**必須使用 `.cjs` 副檔名**

```javascript
module.exports = {
  apps: [
    // Node.js (Vite/Next/Nuxt)
    {
      name: 'project-3000',
      cwd: './packages/web',
      script: 'node_modules/vite/bin/vite.js',
      args: '--port 3000',
      interpreter: 'C:/Program Files/nodejs/node.exe',
      env: { NODE_ENV: 'development' }
    },
    // Python
    {
      name: 'project-8000',
      cwd: './backend',
      script: 'start.cjs',
      interpreter: 'C:/Program Files/nodejs/node.exe',
      env: { PYTHONUNBUFFERED: '1' }
    }
  ]
}
```

**框架 script 路徑：**

| 框架 | script | args |
|-----------|--------|------|
| Vite | `node_modules/vite/bin/vite.js` | `--port {port}` |
| Next.js | `node_modules/next/dist/bin/next` | `dev -p {port}` |
| Nuxt | `node_modules/nuxt/bin/nuxt.mjs` | `dev --port {port}` |
| Express | `src/index.js` 或 `server.js` | - |

### Python Wrapper Script (start.cjs)

```javascript
const { spawn } = require('child_process');
const proc = spawn('python', ['-m', 'uvicorn', 'app.main:app', '--host', '0.0.0.0', '--port', '8000', '--reload'], {
  cwd: __dirname, stdio: 'inherit', windowsHide: true
});
proc.on('close', (code) => process.exit(code));
```

---

## 指令檔案範本（最小內容）

### pm2-all.md（啟動全部 + monit）
````markdown
Start all services and open PM2 monitor.
```bash
cd "{PROJECT_ROOT}" && pm2 start ecosystem.config.cjs && start wt.exe -d "{PROJECT_ROOT}" pwsh -NoExit -c "pm2 monit"
```
````

### pm2-all-stop.md
````markdown
Stop all services.
```bash
cd "{PROJECT_ROOT}" && pm2 stop all
```
````

### pm2-all-restart.md
````markdown
Restart all services.
```bash
cd "{PROJECT_ROOT}" && pm2 restart all
```
````

### pm2-{port}.md（啟動單一服務 + logs）
````markdown
Start {name} ({port}) and open logs.
```bash
cd "{PROJECT_ROOT}" && pm2 start ecosystem.config.cjs --only {name} && start wt.exe -d "{PROJECT_ROOT}" pwsh -NoExit -c "pm2 logs {name}"
```
````

### pm2-{port}-stop.md
````markdown
Stop {name} ({port}).
```bash
cd "{PROJECT_ROOT}" && pm2 stop {name}
```
````

### pm2-{port}-restart.md
````markdown
Restart {name} ({port}).
```bash
cd "{PROJECT_ROOT}" && pm2 restart {name}
```
````

### pm2-logs.md
````markdown
View all PM2 logs.
```bash
cd "{PROJECT_ROOT}" && pm2 logs
```
````

### pm2-status.md
````markdown
View PM2 status.
```bash
cd "{PROJECT_ROOT}" && pm2 status
```
````

### PowerShell Scripts (pm2-logs-{port}.ps1)
```powershell
Set-Location "{PROJECT_ROOT}"
pm2 logs {name}
```

### PowerShell Scripts (pm2-monit.ps1)
```powershell
Set-Location "{PROJECT_ROOT}"
pm2 monit
```

---

## 核心規則

1. **設定檔**：`ecosystem.config.cjs`（不是 .js）
2. **Node.js**：直接指定 bin 路徑 + interpreter
3. **Python**：Node.js wrapper script + `windowsHide: true`
4. **開啟新視窗**：`start wt.exe -d "{path}" pwsh -NoExit -c "command"`
5. **最小內容**：每個指令檔案只有 1-2 行描述 + bash 區塊
6. **直接執行**：無需 AI 解析，直接執行 bash 指令

---

## 執行

根據 `$ARGUMENTS` 執行初始化：

1. 掃描專案中的服務
2. 產生 `ecosystem.config.cjs`
3. 為 Python 服務產生 `{backend}/start.cjs`（若適用）
4. 在 `.claude/commands/` 中產生指令檔案
5. 在 `.claude/scripts/` 中產生 script 檔案
6. **更新專案的 CLAUDE.md**，加入 PM2 資訊（見下方）
7. **顯示完成摘要**，附帶終端機指令

---

## 初始化後：更新 CLAUDE.md

產生檔案後，在專案的 `CLAUDE.md` 末尾附加 PM2 區段（若不存在則建立）：

````markdown
## PM2 Services

| Port | Name | Type |
|------|------|------|
| {port} | {name} | {type} |

**Terminal Commands:**
```bash
pm2 start ecosystem.config.cjs   # 首次啟動
pm2 start all                    # 首次後使用
pm2 stop all / pm2 restart all
pm2 start {name} / pm2 stop {name}
pm2 logs / pm2 status / pm2 monit
pm2 save                         # 儲存程序清單
pm2 resurrect                    # 還原已儲存的清單
```
````

**CLAUDE.md 更新規則：**
- 若 PM2 區段已存在，替換它
- 若不存在，附加至末尾
- 保持內容精簡且重要

---

## 初始化後：顯示摘要

所有檔案產生後，輸出：

```
## PM2 Init Complete

**Services:**

| Port | Name | Type |
|------|------|------|
| {port} | {name} | {type} |

**Claude Commands:** /pm2-all, /pm2-all-stop, /pm2-{port}, /pm2-{port}-stop, /pm2-logs, /pm2-status

**Terminal Commands:**
## 首次啟動（含設定檔）
pm2 start ecosystem.config.cjs && pm2 save

## 首次後（簡化）
pm2 start all          # 啟動全部
pm2 stop all           # 停止全部
pm2 restart all        # 重啟全部
pm2 start {name}       # 啟動單一服務
pm2 stop {name}        # 停止單一服務
pm2 logs               # 檢視 logs
pm2 monit              # 監控面板
pm2 resurrect          # 還原已儲存的程序

**提示：** 首次啟動後執行 `pm2 save` 以啟用簡化指令。
```
