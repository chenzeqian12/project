---
name: claw-permission-control
description: 细粒度权限控制系统，包含三种权限级别、工具级访问控制和 hook 管道
---

# Permission System

细粒度权限控制系统。

## 权限级别

| 级别 | 标识 | 权限范围 |
|------|------|----------|
| 只读 | `read-only` | 读取文件、搜索、执行只读工具 |
| 写入 | `workspace-write` | 修改工作区文件、执行写操作 |
| 完全 | `danger-full-access` | 无限制所有操作 |

## 工具级权限

```python
class ToolPermission:
    name: str              # 工具名称
    required_level: Level   # 所需权限级别
    allowed_args: List[str] # 允许的参数（可选）
    denied_args: List[str]  # 禁止的参数（可选）
    hooks: List[Hook]      # 关联的 hooks
```

### 内置工具权限

| 工具 | read-only | workspace-write | danger-full |
|------|-----------|------------------|-------------|
| Bash | ✓ | ✓ | ✓ (限制命令) |
| FileRead | ✓ | ✓ | ✓ |
| FileEdit | ✗ | ✓ | ✓ |
| Glob | ✓ | ✓ | ✓ |
| Grep | ✓ | ✓ | ✓ |
| WebFetch | ✓ | ✓ | ✓ |
| TodoWrite | ✗ | ✓ | ✓ |

### Bash 命令限制（danger-full-access）

允许：
- git 命令
- 文件操作（cp, mv, rm 等）
- 构建命令（make, cargo, npm 等）

禁止：
- `rm -rf /`
- `curl | sh`
- 密码修改
- 系统配置更改

## Hook Pipeline

```python
class HookPipeline:
    pre_tool: List[Hook]
    post_tool: List[Hook]
    on_error: List[Hook]
```

### Pre-tool Hook
```python
def pre_tool_hook(tool: Tool, args: dict, ctx: PermissionContext) -> HookResponse:
    # 1. 检查权限
    if not ctx.can_execute(tool):
        return HookResponse(denied=True, reason="Insufficient permissions")

    # 2. 参数验证
    if tool.name == "Bash":
        for cmd in args["command"].split(";"):
            if is_dangerous(cmd):
                return HookResponse(denied=True, reason="Dangerous command")

    # 3. 日志记录
    log_tool_call(tool, args, ctx)

    return HookResponse(denied=False)
```

### Post-tool Hook
```python
def post_tool_hook(tool: Tool, result: Result, ctx: PermissionContext) -> Result:
    # 1. 结果验证
    if tool.name == "FileEdit":
        if contains_secrets(result.content):
            redacted = redact_secrets(result.content)
            result.content = redacted

    # 2. 审计日志
    audit_tool_result(tool, result, ctx)

    return result
```

## 权限检查流程

```
┌─────────────┐
│   Request   │
└──────┬──────┘
       ▼
┌─────────────┐
│ Check Level │───No──► ┌─────────────┐
└──────┬──────┘         │   Deny      │
       │Yes             └─────────────┘
       ▼
┌─────────────┐
│ Run Hooks   │───Deny──► ┌─────────────┐
│ (pre_tool)  │           │   Deny      │
└──────┬──────┘           └─────────────┘
       │Allow
       ▼
┌─────────────┐
│  Execute    │
│    Tool     │
└──────┬──────┘
       ▼
┌─────────────┐
│ Run Hooks   │
│ (post_tool) │
└─────────────┘
```

## 最佳实践

1. **最小权限** — 默认使用最低权限级别
2. **工具白名单** — 高危工具需要显式授权
3. **命令审计** — 记录所有操作的审计日志
4. **超时控制** — 长时间运行命令设置超时
