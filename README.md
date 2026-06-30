# AI Coding Skills

面向 `Claude Code` / `Codex` 的 skills 仓库。

这个仓库用于集中管理多种可复用 skill，每个 skill 独立放在 `skills/<skill-name>/` 下，包含：

- `SKILL.md`
- `README.md`
- 可选模板或辅助文件

## Skills

| Skill | 说明 |
| --- | --- |
| `codex-planner` | Codex 只读分析代码库并输出方案，Claude Code 负责执行编辑 |
| `session-handoff` | 为项目维护 `.ai-context/`，支持 topic 级会话交接与恢复 |
| `ui-concept-designer` | 根据业务需求生成可预览的 UI 视觉原型，不绑定最终技术栈 |

## 通用目录结构

```text
skills/
  codex-planner/
    README.md
    SKILL.md
  session-handoff/
    README.md
    SKILL.md
    templates/
  ui-concept-designer/
    SKILL.md
    agents/
```

## 通用安装

### Codex

把某个 skill 目录复制到你的 Codex skills 目录。

例如安装 `session-handoff`：

```text
skills/session-handoff
```

复制到：

```text
$CODEX_HOME/skills/session-handoff/
```

### Claude Code

如果某个 skill 提供 Claude Code commands，把该 skill 下的命令模板复制到项目的：

```text
.claude/commands/
```

具体复制哪些文件，看该 skill 自己的 `README.md`。

## 通用使用

1. 进入你要工作的项目
2. 安装对应 skill
3. 按该 skill 的 README 完成项目内初始化
4. 按该 skill 提供的命令或提示词使用

## 使用偏好

- `Codex` 更适合自然语言触发，例如“保存当前会话”“继续上次”
- `Claude Code` 更适合通过 `/project:*` 命令列表发现和选择入口
- 同一个 skill 可以同时支持这两种用法

## Skill 说明入口

- [codex-planner](./skills/codex-planner/README.md)
- [session-handoff](./skills/session-handoff/README.md)
- [ui-concept-designer](./skills/ui-concept-designer/SKILL.md)

## 上传到 GitHub

在仓库根目录执行：

```bash
git init
git add .
git commit -m "feat: add coding skills repository"
git branch -M main
git remote add origin <your-github-repo-url>
git push -u origin main
```
