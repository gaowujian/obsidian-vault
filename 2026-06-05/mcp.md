# MCP 内存占用排查记录

日期：2026-06-05

## 结论

这次内存不足弹窗的主要原因不是单个业务压测进程，而是多个 Codex/Trae 客户端会话反复拉起 stdio MCP 进程，尤其是飞书 MCP，导致大量 Node 进程常驻并被 macOS 压缩、换出到 swap。

关键判断：

- `lark-mcp/context7/lark-docs` 走 stdio，不监听 TCP 端口，但仍然占用内存、进程数、线程、文件描述符和 stdio 管道资源。
- `ps RSS` 口径会低估这类进程的真实内存压力，因为很多内存已经被压缩或换出。
- 抽样 `lark-mcp` 进程显示：`ps RSS` 只有几 MB，但 `vmmap Physical footprint` 约 720 MB，其中大部分已经进入 swap。
- 当前机器上，Feishu MCP 每开一个 Codex 客户端会话都会启动一套，数量堆积后成为 swap 接近打满的主要来源之一。

## 已确认现象

- 系统 swap 一度接近打满：约 42 GB 总量，已使用约 41 GB。
- `top` 显示大量 `node` 进程每个约 700 MB MEM。
- `lark-mcp`、`context7-mcp`、`mcp-lark-docs` 大多是 stdio MCP 进程，不一定监听端口。
- Trae 也会通过 extensionHost 拉起若干 MCP 或语言服务进程，例如 Lark docs MCP、ESLint、TypeScript、Tailwind、JSON/Markdown language server。

## Feishu MCP 处理策略

后续默认不再启用全局 Feishu MCP，改用 `feishu-cli` 执行飞书相关能力。

`feishu-cli` 可以覆盖大多数常用能力：

- 文档读取：`doc export`、`wiki export`
- 文档创建与更新：`doc create`、`doc import`、`doc content-update`
- 搜索：`search docs`、`search messages`
- 表格：`sheet read/write/append/export`
- 权限：`perm add/update/delete/transfer-owner`
- 消息：`msg send/reply`
- 日历、任务、审批、文件、素材、评论等：使用对应 CLI 模块

CLI 的优势是一次命令一次进程，用完退出，不会像 MCP 一样每个客户端会话常驻一套服务。

## Obsidian MCP 风险

如果 Obsidian MCP 配在全局 `~/.codex/config.toml`，每开一个 Codex 会话也会启动一套 Obsidian MCP。它与 Feishu MCP 的问题模式相同：全局 stdio MCP 会随会话数量线性增长。

建议：

- 不把 Obsidian MCP 放在全局配置中常开。
- 只在需要 Obsidian 的项目里使用项目级 `.codex/config.toml`。
- 或使用单独 profile 按需启用。
- 如果必须保留全局配置，应设置为禁用状态，使用时再开启。

## 推荐原则

默认禁用全局常驻 MCP。飞书相关任务走 `feishu-cli`；Obsidian 相关任务优先走 `save-to-obsidian` helper 或按需启用项目级 MCP。

这样可以避免每个 Codex 会话重复拉起 MCP 服务，降低内存、swap 和进程数量压力。
