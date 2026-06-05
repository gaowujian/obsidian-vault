# Obsidian MCP 配置记录

日期：2026-06-05

## 目标

为 Codex 添加本地 Obsidian MCP 服务，用于把 Obsidian vault 作为外部记忆检索来源。

## 已确认

- 当前 Obsidian vault：`/Users/bytedance/Documents/Obsidian Vault`
- Obsidian 插件已安装并启用：`Local REST API with MCP`
- 插件版本：`4.1.3`
- 插件配置中已有 API key
- 插件 HTTPS 端口配置为：`27124`
- 插件 HTTP 端口配置为：`27123`
- `enableInsecureServer = false`，所以当前应使用 HTTPS 地址

## Codex 配置

已在 `~/.codex/config.toml` 添加：

```toml
[mcp_servers.obsidian]
command = "npx"
args = ["-y", "obsidian-mcp-server@3.2.4"]
startup_timeout_sec = 45
tool_timeout_sec = 120

[mcp_servers.obsidian.env]
MCP_TRANSPORT_TYPE = "stdio"
MCP_LOG_LEVEL = "warn"
OBSIDIAN_BASE_URL = "https://127.0.0.1:27124"
OBSIDIAN_VERIFY_SSL = "false"
OBSIDIAN_READ_ONLY = "true"
```

`OBSIDIAN_API_KEY` 已写入配置，但本记录不保存原始 key。

## 校验结果

- `~/.codex/config.toml` TOML 语法校验通过。
- Codex 配置中已存在 `mcp_servers.obsidian`。
- `OBSIDIAN_API_KEY` 状态为已设置。
- `OBSIDIAN_READ_ONLY = true`，当前用于只读检索，避免误写 vault。

## 当前阻塞

`https://127.0.0.1:27124` 当前未监听，`curl` 返回连接失败。这说明 Obsidian 插件配置存在，但本地 REST/MCP 服务尚未实际启动。

## 下一步

1. 打开 Obsidian。
2. 进入 `Settings → Community plugins → Local REST API with MCP`。
3. 确认 HTTPS server 开启，端口为 `27124`。
4. Disable/Enable 插件一次，或重启 Obsidian。
5. 重新检查：

```bash
curl -k -i https://127.0.0.1:27124/
curl -k -i https://127.0.0.1:27124/mcp/
```

6. 重启 Codex 或开新线程。
7. 输入 `/mcp`，确认 `obsidian` 已加载。
8. 测试：

```text
用 Obsidian MCP 搜索 codex-memory-config-summary
```

## 备份

添加 Obsidian MCP 前已创建备份：

```text
/Users/bytedance/.codex/config.toml.bak-obsidian-mcp-20260605163307
```
