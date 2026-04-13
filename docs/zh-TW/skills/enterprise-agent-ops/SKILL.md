---
name: enterprise-agent-ops
description: 具備可觀測性與生命週期管理的長時執行 agent 工作負載。當用戶需要設計、部署或操作在生產環境中運行的持久性 agent 系統時使用。
origin: ECC
---

# Enterprise Agent Ops

## 何時使用

- 設計需要持久運行超過單一對話的 agent 系統
- 實作需要可觀測性與監控的生產 agent
- 管理 agent 生命週期（啟動、暫停、恢復、終止）
- 協調多個並行 agent 工作負載
- 為 agent 系統建立錯誤處理與重試邏輯

## 企業級 Agent 的核心需求

### 1. 持久性狀態管理

長時執行的 agent 需要可以跨越生命週期的狀態：

```python
class AgentState:
    session_id: str
    task_id: str
    status: Literal['pending', 'running', 'paused', 'completed', 'failed']
    checkpoint: dict          # 當前進度快照
    created_at: datetime
    updated_at: datetime
    metadata: dict            # 任務特定上下文
```

**儲存策略：**
- Redis — 快速存取、適合短暫工作階段狀態
- PostgreSQL — 持久記錄、適合審計軌跡
- S3/Blob Storage — 大型 artifact 和 checkpoint

### 2. 可觀測性

每個 agent 動作都應該被可觀測：

```python
# 結構化日誌
logger.info("agent.action", extra={
    "agent_id": agent.id,
    "task_id": task.id,
    "action": "tool_call",
    "tool": tool_name,
    "duration_ms": elapsed,
    "tokens_used": token_count,
    "status": "success"
})

# 追蹤指標
metrics.record("agent.tool_calls", 1, tags={
    "tool": tool_name,
    "status": status
})
metrics.record("agent.tokens", token_count, tags={
    "type": "input"  # 或 "output"
})
```

**關鍵指標追蹤：**
- 任務完成率（成功 vs 失敗）
- 平均完成時間（依任務類型）
- Token 使用量（input/output 分開計算）
- 工具呼叫頻率與成功率
- 重試次數與回退觸發

### 3. 生命週期管理

```python
class AgentLifecycle:
    async def start(self, task: Task) -> AgentSession:
        """初始化並啟動 agent 工作階段"""
        
    async def pause(self, session_id: str) -> Checkpoint:
        """儲存當前狀態並暫停執行"""
        
    async def resume(self, session_id: str) -> AgentSession:
        """從 checkpoint 恢復執行"""
        
    async def terminate(self, session_id: str, reason: str):
        """優雅終止並清理資源"""
        
    async def get_status(self, session_id: str) -> AgentStatus:
        """取得當前狀態與進度"""
```

### 4. 錯誤處理與重試

```python
# 指數退避重試
@retry(
    stop=stop_after_attempt(3),
    wait=wait_exponential(min=1, max=10),
    retry=retry_if_exception_type(TransientError)
)
async def call_tool_with_retry(tool_name: str, args: dict):
    return await tool_registry[tool_name](**args)

# 斷路器模式
circuit_breaker = CircuitBreaker(
    failure_threshold=5,
    recovery_timeout=60,
    expected_exception=ExternalServiceError
)
```

### 5. 安全閘道

長時執行的 agent 需要額外的安全控制：

```python
class AgentSafetyGateway:
    # 成本限制
    max_tokens_per_session: int = 1_000_000
    max_tool_calls_per_session: int = 500
    
    # 時間限制
    max_session_duration: timedelta = timedelta(hours=8)
    
    # 人工審核觸發器
    requires_approval_for: list[str] = [
        "delete_production_data",
        "send_external_email",
        "deploy_to_production"
    ]
    
    async def check_action(self, action: AgentAction) -> ApprovalStatus:
        if action.tool in self.requires_approval_for:
            return await self.request_human_approval(action)
        if self.session_cost > self.max_tokens_per_session:
            raise BudgetExceededError()
        return ApprovalStatus.APPROVED
```

## 部署架構

### Worker 佇列模式

```yaml
# 適合非同步、可排程的任務
components:
  - api_server: 接受任務提交，返回 session_id
  - task_queue: Redis/RabbitMQ/SQS
  - agent_workers: 從佇列拉取並執行任務
  - state_store: PostgreSQL/Redis
  - monitoring: Prometheus + Grafana
```

### 注意事項

- Agent 應設計為冪等的（重試安全）
- 每個 checkpoint 都應包含完整的恢復資訊
- 外部 API 呼叫需要逾時設定
- 在適當位置實作人機協作（Human-in-the-loop）閘道
