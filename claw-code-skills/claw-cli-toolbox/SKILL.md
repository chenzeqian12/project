---
name: claw-cli-toolbox
description: 构建现代化 CLI 工具的完整方案，包含命令注册系统、交互式 REPL、markdown 渲染和权限控制
---

# CLI Toolbox

构建现代化命令行工具的完整方案。

## 核心组件

### 1. 命令注册系统

```python
class CommandRegistry:
    def register(self, name: str, handler: Callable, **metadata)
    def dispatch(self, input: str) -> Result
    def list() -> List[Command]
```

Slash command 结构：
```python
@dataclass
class Command:
    name: str           # /branch
    description: str    # 简短描述
    handler: Callable  # 处理函数
    aliases: List[str] # 别名
    flags: List[Flag]   # 支持的 flags
```

### 2. 交互式 REPL

```python
class REPL:
    def __init__(self, runtime: Runtime, renderer: Renderer)
    def run(self)  # 启动交互循环
    def execute(self, line: str) -> Response
    def render(self, response: Response) -> None
```

特性：
- 多行输入支持
- 命令历史（↑↓）
- 自动补全（Tab）
- 语法高亮

### 3. Markdown 渲染

支持渲染 markdown 为终端输出：
- 标题层级
- 代码块（语法高亮）
- 表格
- 进度条
- 折叠面板

### 4. 权限系统

```python
class PermissionContext:
    level: PermissionLevel  # read-only | workspace-write | danger-full-access
    allowed_tools: Set[str]
    denied_tools: Set[str]
```

## 实现模式

### Subcommand CLI

```python
# main.py
cli.add_command("init", cmd_init)
cli.add_command("run", cmd_run)
cli.add_command("tools", cmd_tools_list)

@cli.command("run")
def cmd_run(args):
    """执行任务"""
    runtime.run(args.prompt)
```

### Hook Pipeline

```python
class HookPipeline:
    def before_tool(self, tool: Tool, args: dict) -> dict
    def after_tool(self, tool: Tool, result: Result) -> Result
    def on_error(self, error: Exception) -> Response
```

内置 hooks：
- `pre_tool` — 工具执行前
- `post_tool` — 工具执行后
- `on_error` — 错误处理

### 配置文件

支持多级配置（从低到高优先级）：
1. 系统默认 `.claw/defaults.json`
2. 项目配置 `CLAW.md`
3. 用户配置 `~/.claw/settings.json`
4. 本地覆盖 `~/.claw/settings.local.json`

## 最佳实践

1. **单一入口** — 通过 subcommands 组织功能
2. **统一错误处理** — 所有错误返回统一格式
3. **进度反馈** — 长时间操作显示进度条
4. **优雅退出** — 支持 Ctrl+C 取消
