---
name: claw-git-workflow
description: Git 工作流自动化，支持分支管理、commit、PR 创建、worktree 和 hooks
---

# Git Workflow

Git 工作流自动化方案。

## 核心命令

| 命令 | 功能 |
|------|------|
| `/branch` | 创建/切换分支 |
| `/commit` | 提交更改 |
| `/pr` | 创建 Pull Request |
| `/commit-push-pr` | 一站式 commit-push-PR |
| `/worktree` | 管理 git worktree |

## 分支管理

### 创建分支
```bash
git checkout -b feature/new-feature
```

### 切换分支
```bash
git checkout main
```

### 列出分支
```bash
git branch -a
```

## Commit 流程

### 标准 Commit
```
/commit -m "feat: 添加新功能"
```

### Commit Message 格式
```
<type>: <subject>

<body>

<footer>
```

Type:
- `feat` — 新功能
- `fix` — 修复
- `refactor` — 重构
- `docs` — 文档
- `test` — 测试
- `chore` — 杂项

## Pull Request

### 创建 PR
```bash
/gh pr create \
  --title "feat: 新功能" \
  --body "## Summary\n- 添加..."
```

### PR 模板
```markdown
## Summary
<1-3 bullet points>

## Test plan
- [ ] 测试 A
- [ ] 测试 B
```

## Worktree

### 创建 worktree
```bash
git worktree add ../feature-branch feature/new-feature
```

### 列出 worktrees
```bash
git worktree list
```

### 清理 worktree
```bash
git worktree remove ../feature-branch
```

## Hooks

### Pre-commit Hook
```python
def pre_commit_hook(context: HookContext) -> HookResult:
    # 检查代码格式
    # 运行 lint
    # 执行测试
    return HookResult(approved=True)
```

### Post-commit Hook
```python
def post_commit_hook(context: HookContext) -> None:
    # 同步远端
    # 通知集成
    # 更新状态
```

## 最佳实践

1. **小步提交** — 每次 commit 聚焦单一变更
2. **描述性消息** — commit message 说明"为什么"
3. **PR 小而精** — 避免大范围 PR
4. **定期清理** — 删除已合并的分支和 worktree
