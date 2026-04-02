---
name: claw-session-management
description: 长会话管理方案，包含会话持久化、上下文压缩、远程 session 支持和 token 优化
---

# Session Management

长会话管理方案，用于优化上下文窗口使用。

## 会话生命周期

```
┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐
│  Start  │─►│ Active  │─►│Compact  │─►│ Resume  │
└─────────┘  └─────────┘  └─────────┘  └─────────┘
                    │                         ▲
                    ▼                         │
               ┌─────────┐                    │
               │ Exported│────────────────────┘
               └─────────┘
```

## 核心组件

### 1. SessionStore

```python
class SessionStore:
    def save(self, session: Session) -> str  # 返回 session_id
    def load(self, session_id: str) -> Session
    def list(self) -> List[SessionSummary]
    def delete(self, session_id: str) -> None
```

存储结构：
```
~/.claude/sessions/
├── 2026-04-02_abc123/
│   ├── metadata.json
│   ├── messages.jsonl
│   └── state.json
```

### 2. Compactor（压缩器）

触发条件：
- 消息数超过阈值（默认 100）
- Token 计数超过阈值（默认 150k）
- 手动触发 `/compact`

压缩算法：
```python
def compact(session: Session) -> Session:
    # 1. 提取关键变更记录
    changes = extract_changes(session.messages)

    # 2. 提取关键决策
    decisions = extract_decisions(session.messages)

    # 3. 保留最近 N 条消息
    recent = session.messages[-50:]

    # 4. 生成摘要
    summary = generate_summary(changes, decisions)

    # 5. 返回压缩后的 session
    return Session(messages=[summary] + recent)
```

### 3. Transcript Handler

消息历史管理：
```python
class Transcript:
    def add(self, role: str, content: str) -> Message
    def get_messages(self) -> List[Message]
    def get_tokens(self) -> int
    def trim(self, max_tokens: int) -> None
```

## Token 优化策略

| 策略 | 说明 | 收益 |
|------|------|------|
| 压缩 | 会话压缩 | -60% tokens |
| 截断 | 超出部分丢弃 | -XX% tokens |
| 摘要 | 生成消息摘要 | -40% tokens |
| 工具内联 | 工具输出内联 | -20% tokens |

## 远程 Session

支持远程协作：

```python
class RemoteSession:
    def connect(self, url: str, token: str) -> None
    def push(self, session: Session) -> None
    def pull(self) -> Session
    def sync(self) -> None
```

模式：
- **remote mode** — 连接到远程 server
- **SSH mode** — 通过 SSH 隧道
- **teleport mode** — 临时共享会话

## 最佳实践

1. **定期压缩** — 不要等到 token 超限
2. **及时导出** — 重要会话导出备份
3. **命名会话** — 使用描述性名称便于检索
4. **增量保存** — 每次工具调用后保存状态
