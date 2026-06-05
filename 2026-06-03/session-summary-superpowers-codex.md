# Superpowers 和 Codex Plugin 机制会话总结

日期：2026-06-03

## 1. Superpowers 工作流如何运行

桌面上的 `superpowers` 仓库本质上是一套面向 coding agent 的工作流系统。它不是一个传统意义上的后台服务，而是由一组 Markdown skills、少量 harness 适配代码、插件 manifest 和 hooks 组成。

核心流程写在 `README.md`：

1. `brainstorming`：写代码前先澄清需求、探索方案、形成设计，并保存 spec。
2. `using-git-worktrees`：设计批准后创建隔离 worktree/分支。
3. `writing-plans`：把设计拆成非常具体的小任务。
4. `subagent-driven-development` 或 `executing-plans`：按计划执行。
5. `test-driven-development`：执行阶段强制 RED/GREEN/REFACTOR。
6. `requesting-code-review`：任务间进行代码审查。
7. `finishing-a-development-branch`：完成后验证测试，并选择 merge、PR、保留或丢弃。

关键点：Superpowers 让 agent 在每轮行动前检查是否有合适的 skill，并按 skill 里的流程执行，而不是直接凭直觉写代码。

## 2. `hooks/session-start` 注入机制如何理解

对于 Claude/Cursor/Copilot 类 harness，`hooks/session-start` 是一个会话启动 hook。它会读取：

```text
skills/using-superpowers/SKILL.md
```

然后把内容包装进一段额外上下文：

```text
<EXTREMELY_IMPORTANT>
You have superpowers.
...
</EXTREMELY_IMPORTANT>
```

再用不同 harness 支持的 JSON 字段输出：

- Claude Code：`hookSpecificOutput.additionalContext`
- Cursor：`additional_context`
- Copilot/其他 SDK 风格：`additionalContext`

也就是说，“注入会话”的意思是：agent 一开始就能看到 `using-superpowers` 的完整规则，从而知道要先检查技能、再行动。

## 3. Codex 是否也有类似机制

Codex 有类似能力，但 Superpowers 在 Codex 里主要不是靠 `hooks/session-start` 注入。

当前仓库里有 Codex 插件 manifest：

```text
.codex-plugin/plugin.json
```

其中关键字段是：

```json
"skills": "./skills/"
```

这表示 Superpowers 作为 Codex plugin 安装后，Codex 会把 `skills/` 目录注册为可用技能。

Codex 的技能机制是原生的：

- Codex 启动时知道可用 skill 的 `name`、`description` 和路径。
- 当用户任务匹配 skill 描述，或者用户显式调用某个 skill 时，Codex 再加载完整 `SKILL.md`。
- 这种按需加载叫 progressive disclosure，避免一开始把所有技能全文塞进上下文。

所以 Codex 的链路更像：

```text
.codex-plugin/plugin.json
-> 注册 ./skills/
-> Codex native skills discovery
-> 根据 description 隐式触发，或用户显式调用
-> 加载对应 SKILL.md
-> agent 按技能流程执行
```

而不是 Claude 那种：

```text
hooks/session-start
-> 读取 using-superpowers/SKILL.md
-> additionalContext 注入
```

## 4. Hooks 是否是 agent 通用机制

不是。

“hook”这个词很通用，但具体是否支持、支持哪些事件、配置文件放哪里、输出字段叫什么，都由不同 harness 决定。

本次讨论中涉及的区别：

- Claude Code 有自己的 plugin hooks，比如本仓库的 `hooks/hooks.json` 和 `hooks/session-start`。
- Codex 也支持 hooks，例如 `SessionStart`、`PreToolUse`、`PostToolUse`、`Stop` 等，但配置位置和语义是 Codex 自己的，例如 `~/.codex/hooks.json`、`.codex/hooks.json` 或 `config.toml` 的 `[hooks]`。
- OpenCode 不走这个 `hooks/session-start`，而是通过 `.opencode/plugins/superpowers.js` 的 message transform 把 bootstrap 注入第一条用户消息，并注册 skills 目录。

结论：Superpowers 的 workflow 是跨 harness 的，但自动加载和触发机制需要针对每个 harness 适配。

## 5. Codex Plugin 机制

Codex plugin 可以理解成一个“可安装的能力包”。它可以打包：

- skills
- app integrations
- MCP server 配置
- lifecycle hooks
- 图标、描述、展示信息

最小插件结构类似：

```text
my-plugin/
  .codex-plugin/
    plugin.json
  skills/
    hello/
      SKILL.md
```

最小 `plugin.json` 示例：

```json
{
  "name": "my-first-plugin",
  "version": "1.0.0",
  "description": "Reusable greeting workflow",
  "skills": "./skills/"
}
```

安装和发现通常通过 marketplace 完成。Marketplace 本质上是一个 JSON catalog，列出有哪些插件、插件源码在哪里。

Codex CLI 可以管理 marketplace：

```bash
codex plugin marketplace add owner/repo
codex plugin marketplace list
codex plugin marketplace upgrade
codex plugin marketplace remove marketplace-name
```

也可以用本地 marketplace：

```text
$REPO_ROOT/.agents/plugins/marketplace.json
~/.agents/plugins/marketplace.json
```

## 6. Superpowers 在 Codex 中的运行链路

结合本仓库，Superpowers 在 Codex 里的运行链路可以概括为：

```text
安装/启用 superpowers plugin
-> Codex 读取 .codex-plugin/plugin.json
-> 发现 "skills": "./skills/"
-> 注册 using-superpowers、brainstorming、TDD 等 skills
-> 用户提出任务
-> Codex 根据 skill description 匹配合适的 skill
-> 加载对应 SKILL.md
-> agent 按 skill 规定的流程工作
```

一句话总结：

Superpowers 提供的是跨 agent 的工作流内容；Codex plugin 提供的是 Codex 平台上的分发和注册方式；Codex skills 提供的是按任务触发并加载具体工作流的执行机制。
