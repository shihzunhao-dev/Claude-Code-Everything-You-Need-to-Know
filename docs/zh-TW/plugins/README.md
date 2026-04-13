# Plugin 與 Marketplace

Plugin 可為 Claude Code 擴充新工具與功能。本指南僅涵蓋安裝說明——關於使用時機與原因，請參閱[完整文章](https://x.com/affaanmustafa/status/2012378465664745795)。

---

## Marketplace

Marketplace 是可安裝 plugin 的倉庫集合。

### 新增 Marketplace

```bash
# 新增官方 Anthropic marketplace
claude plugin marketplace add https://github.com/anthropics/claude-plugins-official

# 新增社群 marketplace（mgrep by @mixedbread-ai）
claude plugin marketplace add https://github.com/mixedbread-ai/mgrep
```

### 推薦的 Marketplace

| Marketplace | 來源 |
|-------------|------|
| claude-plugins-official | `anthropics/claude-plugins-official` |
| claude-code-plugins | `anthropics/claude-code` |
| Mixedbread-Grep (@mixedbread-ai) | `mixedbread-ai/mgrep` |

---

## 安裝 Plugin

```bash
# 開啟 plugin 瀏覽器
/plugins

# 或直接安裝
claude plugin install typescript-lsp@claude-plugins-official
```

### 推薦 Plugin

**開發：**
- `typescript-lsp` - TypeScript 智慧型提示
- `pyright-lsp` - Python 型別檢查
- `hookify` - 以對話方式建立 hook
- `code-simplifier` - 重構程式碼

**程式碼品質：**
- `code-review` - 程式碼審查
- `pr-review-toolkit` - PR 自動化
- `security-guidance` - 安全性檢查

**搜尋：**
- `mgrep` - 增強搜尋（比 ripgrep 更強大）
- `context7` - 即時文件查詢

**工作流程：**
- `commit-commands` - Git 工作流程
- `frontend-design` - UI 模式
- `feature-dev` - 功能開發

---

## 快速設定

```bash
# 新增 marketplace
claude plugin marketplace add https://github.com/anthropics/claude-plugins-official
claude plugin marketplace add https://github.com/mixedbread-ai/mgrep

# 開啟 /plugins 並安裝所需項目
```

---

## Plugin 檔案位置

```
~/.claude/plugins/
|-- cache/                    # 已下載的 plugin
|-- installed_plugins.json    # 已安裝清單
|-- known_marketplaces.json   # 已新增的 marketplace
|-- marketplaces/             # Marketplace 資料
```
