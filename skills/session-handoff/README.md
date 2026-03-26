# Session Handoff

用于 `Codex` / `Claude Code` 的项目级会话交接 skill。

这个 skill 解决两个问题：

- 上下文满了以后，如何把当前进度压缩成一个可恢复的文件
- 同一个项目里有多个任务时，如何避免不同任务的上下文互相污染

## 能力

- 按项目隔离：每个项目根目录使用自己的 `.ai-context/`
- 按名称隔离：同一项目下可并行维护多个会话
- 恢复只读指定名称对应的 `current.md`
- 通过滚动 `history/` 控制摘要增长
- 不依赖额外 CLI，由 Claude Code / Codex 直接创建和维护这些文件

## 目录结构

```text
.ai-context/
  index.json
  sessions/
    homepage-bugfix/
      current.md
      history/
    payment-timeout/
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

说明：

- `Claude Code` 的优势是可以通过命令列表直接看到 `/project:handoff`、`/project:resume`
- 如果你记不住命令名，直接输入 `/project:` 看列表即可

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

## 推荐实际用法

### 核心原则

- 开始时默认就是新会话，不要求先触发 skill
- 结束时再执行一次保存
- 保存时可以显式给名称；不给就自动生成一个简短名称
- 恢复时必须显式给名称
- 名称匹配不上，就按新会话处理，不默认恢复旧记录

### 开始一个新会话

开始时你正常工作即可，不需要先说 skill，也不需要先创建记录。

例如你可以直接说：

```text
首页按钮点击失效，帮我定位并修复。
```

### 会话结束前保存

Codex：

```text
保存当前会话。
```

或：

```text
保存当前会话，名称：homepage-bugfix
```

Claude Code：

```text
/project:handoff
```

或：

```text
/project:handoff homepage-bugfix
```

保存规则：

- 给了名称：就用这个名称保存
- 没给名称：根据本次任务内容自动总结一个简短名称
- 保存后把这个名称写进 `.ai-context/index.json`

### 下次回来恢复

Codex：

```text
恢复会话：homepage-bugfix
```

或：

```text
恢复会话：homepage-bugfix
这次重点看按钮点击失效。
```

Claude Code：

```text
/project:resume homepage-bugfix
```

恢复规则：

- 必须显式给名称
- 只按这个名称去找对应会话
- 如果找不到，明确提示“未找到该会话，按新会话处理”
- 不默认恢复 `active_topic`

### 查看项目里都有哪些会话

Claude Code：

```text
/project:list
```

Codex：

```text
列出这个项目里已经保存的会话名称。
```

### 查看某个会话状态

Claude Code：

```text
/project:status homepage-bugfix
```

Codex：

```text
给我一个指定会话的简短状态摘要：homepage-bugfix
```

## Codex 最小流程

结束前：

```text
保存当前会话。
```

或：

```text
保存当前会话，名称：homepage-bugfix
```

下次恢复：

```text
恢复会话：homepage-bugfix
```

## Claude Code 最小流程

结束前：

```text
/project:handoff
```

或：

```text
/project:handoff homepage-bugfix
```

下次恢复：

```text
/project:resume homepage-bugfix
```

## 文件格式

`current.md` 示例：

```md
---
topic: "homepage-bugfix"
title: "Homepage Bugfix"
status: "active"
updated_at: "2026-03-26T00:00:00Z"
---

## Goal
修复首页列表重复渲染和按钮点击失效

## Done
- 已确认列表重复渲染来自重复订阅

## Decisions
- 按现有事件流方案修复，不重构页面结构

## Files
- src/pages/home.tsx
- src/components/home-list.tsx

## Next
- 继续检查按钮点击事件为什么丢失

## Risks
- 可能还存在旧状态同步逻辑残留

## Notes
- 当前会话未覆盖移动端点击路径
```

`index.json` 参考结构：

```json
{
  "version": 1,
  "active_topic": "homepage-bugfix",
  "topics": {
    "homepage-bugfix": {
      "title": "Homepage Bugfix",
      "status": "active",
      "updated_at": "2026-03-26T00:00:00Z",
      "current_path": ".ai-context/sessions/homepage-bugfix/current.md",
      "last_history_path": ".ai-context/sessions/homepage-bugfix/history/2026-03-26T00-00-00Z.md",
      "goal": "修复首页列表重复渲染和按钮点击失效",
      "next": [
        "继续检查按钮点击事件为什么丢失"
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
- 开始时不会自动恢复任何旧会话
- 恢复时必须显式提供名称
- 找不到名称时，应按新会话处理

它的定位是：

- 用 `skill` 约束总结/恢复格式
- 用 `commands` 提供固定入口
- 用项目内文件保存可恢复状态
