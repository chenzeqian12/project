---
name: claw-mcp-integration
description: Model Context Protocol 集成方案，包含 MCP client/server 实现、工具池管理和插件发现机制
---

# MCP Integration

Model Context Protocol (MCP) 集成方案，用于扩展 agent 能力。

## MCP 架构

```
┌─────────────┐         ┌─────────────┐
│   Host      │◄───────►│   Client    │
│  (Runtime)  │  JSON-RPC│   (本地)    │
└─────────────┘         └─────────────┘
                              │
                              ▼
                        ┌─────────────┐
                        │   Server    │
                        │  (MCP Tool) │
                        └─────────────┘
```

## 核心组件

### 1. MCP Client
- 连接管理（stdio、HTTP/SSE）
- 工具发现与调用
- 资源订阅
- 生命周期管理

### 2. Tool Pool
```python
class ToolPool:
    def register(self, tool: Tool, source: str)
    def get(self, name: str) -> Tool
    def list() -> List[Tool]
    def execute(name: str, **kwargs) -> Result
```

### 3. Plugin Discovery
插件目录扫描和动态加载：
```
~/.claude/plugins/
├── plugin-name/
│   ├── manifest.json
│   └── index.js
```

## 集成流程

### 1. 安装 MCP Server
```bash
npx @modelcontextprotocol/server-filesystem
```

### 2. 配置连接
在 `.claw/settings.json` 中添加：
```json
{
  "mcp": {
    "servers": {
      "filesystem": {
        "command": "npx",
        "args": ["@modelcontextprotocol/server-filesystem", "./workspace"]
      }
    }
  }
}
```

### 3. 使用工具
通过 runtime 调用 MCP 工具：
```python
result = runtime.execute_tool(
    "mcp__filesystem__read",
    {"path": "./README.md"}
)
```

## 工具注册

MCP 工具通过 `mcp__` 前缀区分：
- `mcp__websearch__search` — 网页搜索
- `mcp__filesystem__read` — 文件读取
- `mcp__git__commit` — Git 操作

## 最佳实践

1. **按需加载** — 不要一次性连接所有 MCP servers
2. **错误处理** — MCP 调用需要超时和重试机制
3. **安全审查** — 第三方 MCP tools 需要权限控制
