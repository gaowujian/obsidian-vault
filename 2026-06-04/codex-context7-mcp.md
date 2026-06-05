# Codex MCP 与 Context7 配置记录

日期：2026-06-04

## 已完成配置

- 已添加全局 MCP 服务 `context7`。
- 配置文件位置：`/Users/bytedance/.codex/config.toml`。
- MCP 配置片段位置：`[mcp_servers.context7]`。
- 启动方式：`npx -y @upstash/context7-mcp`。
- 当前状态：`enabled`。

## 已安装 Skill

- Skill 名称：`context7-mcp`。
- Skill 路径：`/Users/bytedance/.codex/skills/context7-mcp/SKILL.md`。
- 作用：当问题涉及库、框架、API reference 或代码示例时，引导 Codex 先通过 Context7 MCP 获取当前文档。

## 常用命令

```bash
codex mcp list
codex mcp get context7
codex mcp remove context7
```

## 使用示例

```text
$context7-mcp 查一下 Next.js 15 middleware 的最新用法，并给示例
```

```text
使用 Context7 MCP 查询 React 19 useActionState 的官方用法
```

## 注意

- 新增 MCP 和 skill 后，需要重启 Codex 或新开会话才能稳定生效。
- `codex mcp list` 中的 PATH warning 不影响 MCP 配置读取。
- 保存记录时未写入 Feishu 等其他 MCP 的敏感参数。
