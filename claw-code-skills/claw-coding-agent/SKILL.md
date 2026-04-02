---
name: claw-coding-agent
description: 本地 coding agent CLI 实现方案，灵感来自 Claude Code，支持交互式 REPL、多 LLM provider、任务编排和会话管理
---

# Coding Agent

基于 Claw Code 的本地 coding agent 实现方案。

## 核心特性

- **交互式 REPL** — 命令行交互界面，支持单次执行和持续对话
- **多 LLM Provider** — 支持 Anthropic、OpenAI 兼容接口、Grok 等
- **任务编排** — 任务拆解、规划、执行、状态跟踪
- **上下文管理** — 长会话压缩（compaction）优化 token 使用

## 架构设计

```
┌─────────────────────────────────────────────────┐
│                   CLI Entry                      │
├─────────────────────────────────────────────────┤
│  REPL │ Commands │ Tools │ Permissions │ Config │
├─────────────────────────────────────────────────┤
│              Runtime (Session State)             │
├─────────────────────────────────────────────────┤
│    Tools Pool │ MCP Client │ LSP Client │ API   │
└─────────────────────────────────────────────────┘
```

## 核心组件

### 1. Runtime（运行时）
- `Runtime` — 核心运行时，管理 session 状态
- `SessionStore` — 会话持久化
- `Compactor` — 长会话压缩

### 2. Tools（工具）
内置工具集：
- `BashTool` — 执行 shell 命令
- `FileReadTool` — 读取文件
- `FileEditTool` — 编辑文件
- `GlobTool` — 文件搜索
- `GrepTool` — 内容搜索
- `WebFetchTool` — 网页抓取
- `TodoWriteTool` — 任务管理

### 3. Commands（命令）
28+ 内置 slash commands：
- 核心：`/help`, `/status`, `/compact`, `/model`, `/cost`
- 工作区：`/config`, `/init`, `/diff`
- Git：`/branch`, `/commit`, `/pr`
- 自动化：`/bughunter`, `/ultraplan`

## 实现要点

### Provider 抽象

```python
class APIProvider:
    def complete(self, messages, model, **kwargs) -> Response
    def stream(self, messages, model, **kwargs) -> Iterator[Response]
```

### 权限级别

| 级别 | 权限 |
|------|------|
| `read-only` | 只读访问 |
| `workspace-write` | 可写工作区 |
| `danger-full-access` | 完全访问 |

### 会话压缩策略

当会话长度超过阈值时：
1. 提取关键决策和变更
2. 折叠重复操作
3. 保留最后 N 条关键消息
4. 生成压缩后的摘要

## 集成点

- **MCP** — 通过 MCP Client 扩展工具集
- **LSP** — 集成语言服务支持代码分析
- **Plugins** — 插件系统支持自定义 hooks
