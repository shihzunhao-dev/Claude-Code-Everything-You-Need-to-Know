---
name: skill-health
description: 顯示含圖表和分析的 skill 組合健康儀表板
command: true
---

# Skill Health 儀表板

顯示組合中所有 skill 的全面健康儀表板，含成功率迷你圖、失敗模式叢集、待處理修訂和版本歷史。

## 實作

以儀表板模式執行 skill health CLI：

```bash
ECC_ROOT="${CLAUDE_PLUGIN_ROOT:-$(node -e "var p=require('path'),f=require('fs'),h=require('os').homedir(),d=p.join(h,'.claude'),q=p.join('scripts','lib','utils.js');if(!f.existsSync(p.join(d,q))){try{var b=p.join(d,'plugins','cache','everything-claude-code');for(var o of f.readdirSync(b))for(var v of f.readdirSync(p.join(b,o))){var c=p.join(b,o,v);if(f.existsSync(p.join(c,q))){d=c;break}}}catch(x){}}console.log(d)")}"
node "$ECC_ROOT/scripts/skills-health.js" --dashboard
```

僅顯示特定面板：

```bash
ECC_ROOT="${CLAUDE_PLUGIN_ROOT:-$(node -e "var p=require('path'),f=require('fs'),h=require('os').homedir(),d=p.join(h,'.claude'),q=p.join('scripts','lib','utils.js');if(!f.existsSync(p.join(d,q))){try{var b=p.join(d,'plugins','cache','everything-claude-code');for(var o of f.readdirSync(b))for(var v of f.readdirSync(p.join(b,o))){var c=p.join(b,o,v);if(f.existsSync(p.join(c,q))){d=c;break}}}catch(x){}}console.log(d)")}"
node "$ECC_ROOT/scripts/skills-health.js" --dashboard --panel failures
```

機器可讀的輸出：

```bash
ECC_ROOT="${CLAUDE_PLUGIN_ROOT:-$(node -e "var p=require('path'),f=require('fs'),h=require('os').homedir(),d=p.join(h,'.claude'),q=p.join('scripts','lib','utils.js');if(!f.existsSync(p.join(d,q))){try{var b=p.join(d,'plugins','cache','everything-claude-code');for(var o of f.readdirSync(b))for(var v of f.readdirSync(p.join(b,o))){var c=p.join(b,o,v);if(f.existsSync(p.join(c,q))){d=c;break}}}catch(x){}}console.log(d)")}"
node "$ECC_ROOT/scripts/skills-health.js" --dashboard --json
```

## 使用方式

```
/skill-health                    # 完整儀表板視圖
/skill-health --panel failures   # 僅顯示失敗叢集面板
/skill-health --json             # 機器可讀的 JSON 輸出
```

## 操作步驟

1. 以 --dashboard 旗標執行 skills-health.js 腳本
2. 向使用者顯示輸出
3. 若有任何 skill 呈下降趨勢，醒目標示並建議執行 /evolve
4. 若有待處理的修訂，建議審查它們

## 面板

- **成功率（30 天）** — 每個 skill 每日成功率的迷你圖
- **失敗模式** — 叢集的失敗原因及水平長條圖
- **待處理修訂** — 等待審查的修訂提案
- **版本歷史** — 每個 skill 的版本快照時間軸
