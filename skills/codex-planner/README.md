# Codex Planner

用于 `Claude Code` 的"Codex 分析 + Claude Code 执行"协作 skill。

## 解决的问题

- 日常开发中，需求分析、方案设计阶段需要阅读大量代码，Claude Code 上下文有限
- Codex 更适合做代码库分析和方案规划，Claude Code 更适合做精确编辑
- 这个 skill 把两者串联：Codex 只读分析 → 出方案 → Claude Code 执行

## 能力

- 需求模糊时先和用户澄清，不盲目分析
- 调用 `codex exec --sandbox read-only` 只读分析代码库
- 输出结构化方案（问题分析 → 方案建议 → 具体步骤 → 风险点）
- 用户确认后由 Claude Code 执行编辑

## 安装

### Claude Code

将 skill 目录复制到 Claude Code 的 skills 目录：

```bash
cp -r skills/codex-planner ~/.claude/skills/codex-planner/
```

或直接软链接：

```bash
ln -s $(pwd)/skills/codex-planner ~/.claude/skills/codex-planner
```

### 前置依赖

- 已安装 `codex` CLI（`npm install -g @openai/codex`）
- `codex` 已登录或配置好 API key

## 使用方式

在 Claude Code 中自然表达即可触发，无需记忆命令：

| 场景 | 示例 |
|---|---|
| 需求分析 | "分析下这个登录模块怎么加二步验证" |
| 功能设计 | "我想加一个导出功能，但还没想清楚怎么做" |
| 改动规划 | "我想把用户表加个软删除字段" |
| 快速模式 | "分析下 xxx --quick"（跳过澄清，直接出方案） |

## 工作流

```
用户需求 → 需求澄清（必要时） → Codex 只读分析 → 方案审查确认 → Claude Code 执行
```

## 设计边界

- 这个 skill 只适用于 Claude Code（依赖 Bash 工具调用 codex CLI）
- Codex 分析期间不修改任何文件（`--sandbox read-only`）
- 如果 codex 不可用，自动回退到 Claude Code 自己分析
- 方案确认后才执行，不会自动开始修改代码