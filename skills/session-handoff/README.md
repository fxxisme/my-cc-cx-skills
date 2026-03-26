# Session Handoff

用于 `Codex` / `Claude Code` 的项目级会话交接 skill。

这个 skill 解决两个问题：

- 上下文满了以后，如何把当前进度压缩成一个可恢复的文件
- 同一个项目里有多个任务时，如何避免不同任务的上下文互相污染

## 能力

- 按项目隔离：每个项目根目录使用自己的 `.ai-context/`
- 按 topic 隔离：同一项目下可并行维护多个任务上下文
- 默认恢复只读 `current.md`
- 通过滚动 `history/` 控制摘要增长
- 不依赖额外 CLI，由 Claude Code / Codex 直接创建和维护这些文件

## 目录结构

```text
.ai-context/
  index.json
  sessions/
    auth-refactor/
      current.md
      history/
    payment-bugfix/
      current.md
      history/
```

## 安装

### Codex

把下面这个目录拷贝到你的 Codex skills 目录：

```text
skills/session-handoff
```

目标位置示例：

```text
$CODEX_HOME/skills/session-handoff/
```

### Claude Code

把下面目录中的命令模板复制到项目内：

```text
skills/session-handoff/templates/claude-commands/project/
```

目标位置：

```text
.claude/commands/project/
```

需要复制的文件：

```text
start.md
handoff.md
resume.md
list.md
status.md
```

## 项目初始化

第一次在项目中使用时，建立：

```text
.ai-context/
  index.json
  sessions/
```

如果项目里已有 `.gitignore`，建议加上：

```gitignore
.ai-context/
```

可以直接参考：

- `templates/context/current.md`
- `templates/context/index.json`

## 使用

### 开始一个 topic

Claude Code：

```text
/project:start auth-refactor 拆分认证与会话逻辑，并补 refresh token 测试
```

Codex：

```text
请按 session-handoff skill 开始一个新 topic：auth-refactor。目标是拆分认证与会话逻辑，并补 refresh token 测试。
```

### handoff

Claude Code：

```text
/project:handoff auth-refactor
```

Codex：

```text
请按 session-handoff skill 总结当前 topic auth-refactor，并直接更新 .ai-context 下的 current.md、history 和 index.json。
```

### resume

Claude Code：

```text
/project:resume auth-refactor
```

Codex：

```text
请按 session-handoff skill 读取 auth-refactor 的 current.md，并继续工作。
```

### list

Claude Code：

```text
/project:list
```

Codex：

```text
请读取 .ai-context/index.json，列出当前项目已有的 topics，并标出 active topic。
```

### status

Claude Code：

```text
/project:status
```

Codex：

```text
请读取当前 active topic 的 current.md，给我一个简短状态摘要。
```

## 文件格式

`current.md` 示例：

```md
---
topic: "auth-refactor"
title: "Auth Refactor"
status: "active"
updated_at: "2026-03-26T00:00:00Z"
---

## Goal
拆分认证与会话逻辑，并补 refresh token 测试

## Done
- 已抽出 token service
- 登录 API 已切到新 service

## Decisions
- Redis 继续作为 session 存储

## Files
- src/auth/token-service.ts
- src/api/login.ts

## Next
- 先补 refresh token rotation 集成测试

## Risks
- 旧登录逻辑还有 2 处调用未迁移

## Notes
- 当前 topic 还未验证 Redis key 兼容性
```

`index.json` 参考结构：

```json
{
  "version": 1,
  "active_topic": "auth-refactor",
  "topics": {
    "auth-refactor": {
      "title": "Auth Refactor",
      "status": "active",
      "updated_at": "2026-03-26T00:00:00Z",
      "current_path": ".ai-context/sessions/auth-refactor/current.md",
      "last_history_path": ".ai-context/sessions/auth-refactor/history/2026-03-26T00-00-00Z.md",
      "goal": "拆分认证与会话逻辑，并补 refresh token 测试",
      "next": [
        "先补 refresh token rotation 集成测试"
      ]
    }
  }
}
```

## 设计边界

这套方案默认是显式触发，不是后台监听器。

- 不会自动监听项目打开/关闭
- 不会自动检测上下文是否将满
- 不会自动执行 handoff

它的定位是：

- 用 `skill` 约束总结/恢复格式
- 用 `commands` 提供固定入口
- 用项目内文件保存可恢复状态
