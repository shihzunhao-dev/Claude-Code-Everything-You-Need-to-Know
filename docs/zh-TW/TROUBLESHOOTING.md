# 疑難排解指南

Everything Claude Code (ECC) plugin 的常見問題與解決方案。

## 目錄

- [記憶體與 Context 問題](#記憶體與-context-問題)
- [Agent Harness 失敗](#agent-harness-失敗)
- [Hook 與 Workflow 錯誤](#hook-與-workflow-錯誤)
- [安裝與設定](#安裝與設定)
- [效能問題](#效能問題)
- [常見錯誤訊息](#常見錯誤訊息)
- [取得協助](#取得協助)

---

## 記憶體與 Context 問題

### Context Window 溢出

**症狀：** 出現「Context too long」錯誤或回應不完整

**原因：**
- 上傳的大型檔案超過 token 限制
- 累積的對話歷史
- 單次 session 中多個大型工具輸出

**解決方案：**
```bash
# 1. 清除對話歷史並重新開始
# 使用 Claude Code: "New Chat" 或 Cmd/Ctrl+Shift+N

# 2. 分析前先縮小檔案大小
head -n 100 large-file.log > sample.log

# 3. 對大型輸出使用串流
head -n 50 large-file.txt

# 4. 將任務拆分為較小的區塊
# 不要用：「分析全部 50 個檔案」
# 改用：「分析 src/components/ 資料夾中的檔案」
```

### 記憶體持久化失敗

**症狀：** Agent 不記得之前的 context 或觀察結果

**原因：**
- 停用了 continuous-learning hook
- 觀察記錄檔案損毀
- 專案偵測失敗

**解決方案：**
```bash
# 檢查觀察記錄是否正在寫入
ls ~/.claude/homunculus/projects/*/observations.jsonl

# 取得目前專案的 hash id
python3 - <<'PY'
import json, os
registry_path = os.path.expanduser("~/.claude/homunculus/projects.json")
with open(registry_path) as f:
    registry = json.load(f)
for project_id, meta in registry.items():
    if meta.get("root") == os.getcwd():
        print(project_id)
        break
else:
    raise SystemExit("Project hash not found in ~/.claude/homunculus/projects.json")
PY

# 查看該專案的最近觀察記錄
tail -20 ~/.claude/homunculus/projects/<project-hash>/observations.jsonl

# 重建前先備份損毀的觀察記錄檔案
mv ~/.claude/homunculus/projects/<project-hash>/observations.jsonl \
  ~/.claude/homunculus/projects/<project-hash>/observations.jsonl.bak.$(date +%Y%m%d-%H%M%S)

# 確認 hook 已啟用
grep -r "observe" ~/.claude/settings.json
```

---

## Agent Harness 失敗

### 找不到 Agent

**症狀：** 出現「Agent not loaded」或「Unknown agent」錯誤

**原因：**
- Plugin 安裝不正確
- Agent 路徑設定錯誤
- Marketplace 安裝與手動安裝不相符

**解決方案：**
```bash
# 檢查 plugin 安裝狀態
ls ~/.claude/plugins/cache/

# 確認 agent 存在（marketplace 安裝）
ls ~/.claude/plugins/cache/*/agents/

# 手動安裝時，agents 應位於：
ls ~/.claude/agents/  # 僅限自訂 agents

# 重新載入 plugin
# Claude Code → Settings → Extensions → Reload
```

### Workflow 執行掛起

**症狀：** Agent 啟動但永遠無法完成

**原因：**
- Agent 邏輯中出現無限迴圈
- 等待使用者輸入而被阻塞
- 等待 API 時網路逾時

**解決方案：**
```bash
# 1. 檢查卡住的程序
ps aux | grep claude

# 2. 啟用除錯模式
export CLAUDE_DEBUG=1

# 3. 設定較短的逾時時間
export CLAUDE_TIMEOUT=30

# 4. 檢查網路連線
curl -I https://api.anthropic.com
```

### 工具使用錯誤

**症狀：** 出現「Tool execution failed」或權限被拒絕

**原因：**
- 缺少相依套件（npm、python 等）
- 檔案權限不足
- 找不到路徑

**解決方案：**
```bash
# 確認必要工具已安裝
which node python3 npm git

# 修正 hook script 的權限
chmod +x ~/.claude/plugins/cache/*/hooks/*.sh
chmod +x ~/.claude/plugins/cache/*/skills/*/hooks/*.sh

# 確認 PATH 包含必要的執行檔
echo $PATH
```

---

## Hook 與 Workflow 錯誤

### Hook 未觸發

**症狀：** Pre/post hook 未執行

**原因：**
- Hook 未在 settings.json 中註冊
- Hook 語法無效
- Hook script 無法執行

**解決方案：**
```bash
# 確認 hook 已註冊
grep -A 10 '"hooks"' ~/.claude/settings.json

# 確認 hook 檔案存在且可執行
ls -la ~/.claude/plugins/cache/*/hooks/

# 手動測試 hook
bash ~/.claude/plugins/cache/*/hooks/pre-bash.sh <<< '{"command":"echo test"}'

# 重新註冊 hook（若使用 plugin）
# 在 Claude Code 設定中停用再重新啟用 plugin
```

### Python/Node 版本不相符

**症狀：** 出現「python3 not found」或「node: command not found」

**原因：**
- 缺少 Python/Node 安裝
- PATH 未設定
- Python 版本錯誤（Windows）

**解決方案：**
```bash
# 安裝 Python 3（若缺少）
# macOS: brew install python3
# Ubuntu: sudo apt install python3
# Windows: 從 python.org 下載

# 安裝 Node.js（若缺少）
# macOS: brew install node
# Ubuntu: sudo apt install nodejs npm
# Windows: 從 nodejs.org 下載

# 確認安裝成功
python3 --version
node --version
npm --version

# Windows: 確認 python（非 python3）可用
python --version
```

### Dev Server Blocker 誤判

**症狀：** Hook 封鎖了提到「dev」的合法指令

**原因：**
- Heredoc 內容觸發了模式比對
- 非 dev 指令的參數中含有「dev」

**解決方案：**
```bash
# 此問題已在 v1.8.0+ 修復（PR #371）
# 請將 plugin 升級至最新版本

# 暫時解決方案：將 dev server 包在 tmux 中執行
tmux new-session -d -s dev "npm run dev"
tmux attach -t dev

# 如有需要，暫時停用 hook
# 編輯 ~/.claude/settings.json 並移除 pre-bash hook
```

---

## 安裝與設定

### Plugin 無法載入

**症狀：** 安裝後 plugin 功能不可用

**原因：**
- Marketplace cache 未更新
- Claude Code 版本不相容
- Plugin 檔案損毀
- 本機 Claude 設定被清除或重設

**解決方案：**
```bash
# 先查看 ECC 對本機的了解狀況
ecc list-installed
ecc doctor
ecc repair

# 只有在 doctor/repair 無法還原缺少的檔案時才重新安裝

# 在修改前先查看 plugin cache
ls -la ~/.claude/plugins/cache/

# 備份 plugin cache 而非直接刪除
mv ~/.claude/plugins/cache ~/.claude/plugins/cache.backup.$(date +%Y%m%d-%H%M%S)
mkdir -p ~/.claude/plugins/cache

# 從 marketplace 重新安裝
# Claude Code → Extensions → Everything Claude Code → Uninstall
# 然後從 marketplace 重新安裝

# 如果問題是 marketplace/帳號存取，請單獨使用 ECC Tools billing/account recovery，不要把重新安裝當成帳號復原的替代方案

# 確認 Claude Code 版本
claude --version
# 需要 Claude Code 2.0+

# 手動安裝（若 marketplace 失敗）
git clone https://github.com/affaan-m/everything-claude-code.git
cp -r everything-claude-code ~/.claude/plugins/ecc
```

### 套件管理器偵測失敗

**症狀：** 使用了錯誤的套件管理器（應用 pnpm 卻用了 npm）

**原因：**
- 沒有 lock 檔案
- 未設定 CLAUDE_PACKAGE_MANAGER
- 多個 lock 檔案造成偵測混亂

**解決方案：**
```bash
# 全域設定偏好的套件管理器
export CLAUDE_PACKAGE_MANAGER=pnpm
# 加入 ~/.bashrc 或 ~/.zshrc

# 或針對特定專案設定
echo '{"packageManager": "pnpm"}' > .claude/package-manager.json

# 或使用 package.json 欄位
npm pkg set packageManager="pnpm@8.15.0"

# 警告：移除 lock 檔案可能會改變已安裝的相依套件版本。
# 請先提交或備份 lock 檔案，再執行全新安裝並重跑 CI。
# 僅在刻意切換套件管理器時才這樣做。
rm package-lock.json  # 若改用 pnpm/yarn/bun
```

---

## 效能問題

### 回應時間緩慢

**症狀：** Agent 需要 30 秒以上才回應

**原因：**
- 觀察記錄檔案過大
- 啟用了太多 hook
- 連接 API 的網路延遲

**解決方案：**
```bash
# 封存大型觀察記錄而非直接刪除
archive_dir="$HOME/.claude/homunculus/archive/$(date +%Y%m%d)"
mkdir -p "$archive_dir"
find ~/.claude/homunculus/projects -name "observations.jsonl" -size +10M -exec sh -c '
  for file do
    base=$(basename "$(dirname "$file")")
    gzip -c "$file" > "'"$archive_dir"'/${base}-observations.jsonl.gz"
    : > "$file"
  done
' sh {} +

# 暫時停用未使用的 hook
# 編輯 ~/.claude/settings.json

# 保持活動中的觀察記錄檔案小巧
# 大型封存應存放在 ~/.claude/homunculus/archive/
```

### CPU 使用率過高

**症狀：** Claude Code 消耗 100% CPU

**原因：**
- 無限的觀察迴圈
- 監看大型資料夾的檔案
- Hook 中的記憶體洩漏

**解決方案：**
```bash
# 檢查失控的程序
top -o cpu | grep claude

# 暫時停用 continuous learning
touch ~/.claude/homunculus/disabled

# 重新啟動 Claude Code
# Cmd/Ctrl+Q 然後重新開啟

# 檢查觀察記錄檔案大小
du -sh ~/.claude/homunculus/*/
```

---

## 常見錯誤訊息

### "EACCES: permission denied"

```bash
# 修正 hook 權限
find ~/.claude/plugins -name "*.sh" -exec chmod +x {} \;

# 修正觀察記錄資料夾權限
chmod -R u+rwX,go+rX ~/.claude/homunculus
```

### "MODULE_NOT_FOUND"

```bash
# 安裝 plugin 相依套件
cd ~/.claude/plugins/cache/ecc
npm install

# 或手動安裝
cd ~/.claude/plugins/ecc
npm install
```

### "spawn UNKNOWN"

```bash
# Windows 專用：確認 script 使用正確的換行符號
# 將 CRLF 轉換為 LF
find ~/.claude/plugins -name "*.sh" -exec dos2unix {} \;

# 或安裝 dos2unix
# macOS: brew install dos2unix
# Ubuntu: sudo apt install dos2unix
```

---

## 取得協助

如果問題仍然存在：

1. **查看 GitHub Issues**：[github.com/affaan-m/everything-claude-code/issues](https://github.com/affaan-m/everything-claude-code/issues)
2. **啟用除錯日誌**：
   ```bash
   export CLAUDE_DEBUG=1
   export CLAUDE_LOG_LEVEL=debug
   ```
3. **收集診斷資訊**：
   ```bash
   claude --version
   node --version
   python3 --version
   echo $CLAUDE_PACKAGE_MANAGER
   ls -la ~/.claude/plugins/cache/
   ```
4. **建立 Issue**：附上除錯日誌、錯誤訊息和診斷資訊

---

## 相關文件

- [README.md](./README.md) - 安裝與功能
- [CONTRIBUTING.md](./CONTRIBUTING.md) - 開發指南
- [docs/](./docs/) - 詳細文件
- [examples/](./examples/) - 使用範例
