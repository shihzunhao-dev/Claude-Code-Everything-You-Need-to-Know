---
name: click-path-audit
description: "追蹤每個面向用戶的按鈕/觸控點通過其完整的狀態變更序列，以找到函式單獨工作但相互取消、產生錯誤最終狀態或讓 UI 處於不一致狀態的 bug。使用時機：系統性除錯未發現 bug 但用戶回報按鈕損壞，或在任何觸及共享狀態儲存的重大重構後。"
origin: community
---

# /click-path-audit — 行為流程審計

找到靜態程式碼閱讀遺漏的 bug：狀態互動副作用、順序調用之間的競態條件，以及靜默撤銷彼此的 handler。

## 此工具解決的問題

傳統除錯檢查：
- 函式是否存在？（缺少連接）
- 是否崩潰？（執行時錯誤）
- 是否回傳正確的類型？（資料流）

但它**不**檢查：
- **最終 UI 狀態是否符合按鈕標籤的承諾？**
- **函式 B 是否靜默撤銷了函式 A 剛做的事？**
- **共享狀態（Zustand/Redux/context）是否有取消預期動作的副作用？**

真實範例：「New Email」按鈕調用了 `setComposeMode(true)` 然後 `selectThread(null)`。兩者單獨都有效。但 `selectThread` 有將 `composeMode: false` 重置的副作用。按鈕什麼都沒做。系統性除錯找到了 54 個 bug——這個被遺漏了。

---

## 運作方式

對目標區域中的**每個**互動觸控點：

```
1. 識別 handler（onClick、onSubmit、onChange 等）
2. 按順序追蹤 handler 中的每個函式調用
3. 對每個函式調用：
   a. 它讀取什麼狀態？
   b. 它寫入什麼狀態？
   c. 它對共享狀態是否有副作用？
   d. 它是否作為副作用重置/清除任何狀態？
4. 檢查：後面的調用是否撤銷了前面調用的狀態變更？
5. 檢查：最終狀態是否符合用戶對按鈕標籤的期望？
6. 檢查：是否有競態條件（非同步調用以錯誤順序解析）？
```

---

## 執行步驟

### 步驟 1：映射狀態儲存

在審計任何觸控點之前，建立每個狀態儲存動作的副作用映射：

```
對每個 Zustand store / React context 範圍內：
  對每個 action/setter：
    - 它設定了哪些欄位？
    - 它是否作為副作用重置了其他欄位？
    - 文件：actionName → {sets: [...], resets: [...]}
```

這是關鍵參考。「New Email」bug 在不知道 `selectThread` 重置 `composeMode` 的情況下是不可見的。

**輸出格式：**
```
STORE: emailStore
  setComposeMode(bool) → sets: {composeMode}
  selectThread(thread|null) → sets: {selectedThread, selectedThreadId, messages, drafts, selectedDraft, summary} RESETS: {composeMode: false, composeData: null, redraftOpen: false}
  setDraftGenerating(bool) → sets: {draftGenerating}
  ...

危險的重置（重置它們不擁有的狀態的動作）：
  selectThread → 重置 composeMode（由 setComposeMode 擁有）
  reset → 重置一切
```

### 步驟 2：審計每個觸控點

對目標區域中的每個按鈕/切換/表單提交：

```
觸控點：[按鈕標籤] 在 [Component:line]
  HANDLER: onClick → {
    調用 1: functionA() → sets {X: true}
    調用 2: functionB() → sets {Y: null} RESETS {X: false}  ← 衝突
  }
  期望：用戶看到[按鈕標籤承諾的描述]
  實際：X 是 false 因為 functionB 重置了它
  判斷：BUG — [描述]
```

**檢查每個 bug 模式：**

#### 模式 1：順序撤銷
```
handler() {
  setState_A(true)     // sets X = true
  setState_B(null)     // 副作用：重置 X = false
}
// 結果：X 是 false。第一個調用是無意義的。
```

#### 模式 2：非同步競態
```
handler() {
  fetchA().then(() => setState({ loading: false }))
  fetchB().then(() => setState({ loading: true }))
}
// 結果：最終 loading 狀態取決於哪個先解析
```

#### 模式 3：過時的閉包
```
const [count, setCount] = useState(0)
const handler = useCallback(() => {
  setCount(count + 1)  // 捕獲過時的 count
  setCount(count + 1)  // 相同的過時 count——增加 1 而不是 2
}, [count])
```

#### 模式 4：缺少狀態轉換
```
// 按鈕說「儲存」但 handler 只驗證，從不實際儲存
// 按鈕說「刪除」但 handler 設定 flag 而不調用 API
// 按鈕說「發送」但 API endpoint 被移除/損壞
```

#### 模式 5：條件死路
```
handler() {
  if (someState) {        // someState 在此時總是 false
    doTheActualThing()    // 從不到達
  }
}
```

#### 模式 6：useEffect 干擾
```
// 按鈕設定 stateX = true
// 一個 useEffect 監視 stateX 並將其重置為 false
// 用戶看到什麼都沒發生
```

### 步驟 3：報告

對發現的每個 bug：

```
CLICK-PATH-NNN: [嚴重度：CRITICAL/HIGH/MEDIUM/LOW]
  觸控點：[按鈕標籤] 在 [file:line]
  模式：[順序撤銷 / 非同步競態 / 過時閉包 / 缺少轉換 / 死路 / useEffect 干擾]
  Handler：[函式名稱或內聯]
  追蹤：
    1. [調用] → sets {field: value}
    2. [調用] → RESETS {field: value}  ← 衝突
  期望：[用戶期望的]
  實際：[實際發生的]
  修復：[具體修復]
```

---

## 範圍控制

此審計成本很高。適當地控制範圍：

- **完整應用審計：** 在發布或重大重構後使用。按頁面啟動並行 agent。
- **單頁審計：** 建立新頁面後或用戶回報按鈕損壞後使用。
- **儲存聚焦審計：** 修改 Zustand 儲存後使用——審計修改動作的所有使用者。

### 完整應用的推薦 agent 分割：

```
Agent 1：映射所有狀態儲存（步驟 1）——這是所有其他 agent 的共享 context
Agent 2：儀表板（任務、筆記、日誌、想法）
Agent 3：聊天（DanteChatColumn、JustChatPage）
Agent 4：電子郵件（ThreadList、DraftArea、EmailsPage）
Agent 5：專案（ProjectsPage、ProjectOverviewTab、NewProjectWizard）
Agent 6：CRM（所有子標籤）
Agent 7：Profile、Settings、Vault、Notifications
Agent 8：Management Suite（所有頁面）
```

Agent 1 必須先完成。其輸出是所有其他 agent 的輸入。

---

## 何時使用

- 系統性除錯發現「沒有 bug」但用戶回報 UI 損壞後
- 修改任何 Zustand store 動作後（檢查所有調用者）
- 任何觸及共享狀態的重構後
- 發布前，在關鍵用戶流程上
- 當按鈕「什麼都沒做」時——這是解決這個問題的工具

## 何時不使用

- 對於 API 級 bug（錯誤的回應形狀、缺少 endpoint）——使用 systematic-debugging
- 對於樣式/佈局問題——視覺檢查
- 對於效能問題——效能分析工具

---

## 與其他 Skill 的整合

- 在 `/superpowers:systematic-debugging` 後執行（它找到其他 54 種 bug 類型）
- 在 `/superpowers:verification-before-completion` 前執行（它驗證修復是否有效）
- 輸入到 `/superpowers:test-driven-development`——這裡發現的每個 bug 都應該有測試

---

## 範例：啟發此 Skill 的 Bug

**ThreadList.tsx「New Email」按鈕：**
```
onClick={() => {
  useEmailStore.getState().setComposeMode(true)   // ✓ 設定 composeMode = true
  useEmailStore.getState().selectThread(null)      // ✗ 重置 composeMode = false
}}
```

儲存定義：
```
selectThread: (thread) => set({
  selectedThread: thread,
  selectedThreadId: thread?.id ?? null,
  messages: [],
  drafts: [],
  selectedDraft: null,
  summary: null,
  composeMode: false,     // ← 這個靜默重置毀了按鈕
  composeData: null,
  redraftOpen: false,
})
```

**系統性除錯遺漏了它**因為：
- 按鈕有 onClick handler（不是死的）
- 兩個函式都存在（沒有缺少連接）
- 兩個函式都沒有崩潰（沒有執行時錯誤）
- 資料類型是正確的（沒有類型不匹配）

**Click-path 審計捕獲了它**因為：
- 步驟 1 映射 `selectThread` 重置 `composeMode`
- 步驟 2 追蹤 handler：調用 1 設定 true，調用 2 重置 false
- 判斷：順序撤銷——最終狀態與按鈕意圖相矛盾
