# Codex 记忆系统配置记录

日期：2026-06-05

## 已完成

- 已在 `~/.codex/config.toml` 中启用 Codex Memories。
- 保留了以下配置：

```toml
[features]
memories = true

[memories]
generate_memories = true
use_memories = true
disable_on_external_context = true
```

## 配置含义

- `memories = true`：开启 Codex 内置 Memories 功能。
- `generate_memories = true`：允许 Codex 从符合条件的线程生成新记忆。
- `use_memories = true`：允许 Codex 在后续线程读取已有记忆。
- `disable_on_external_context = true`：当线程使用 MCP、web search、tool search 等外部上下文时，不把该线程用于生成长期记忆，降低误存外部资料或敏感上下文的风险。

## 重要决策

- 暂时不做环境变量脱敏迁移。
- `gproxy` 相关 header 和 Feishu MCP 参数目前继续保留在 `~/.codex/config.toml` 中。
- 曾尝试迁移到环境变量方案，但已根据要求停止，并从迁移前备份恢复配置文件。
- 当前 `config.toml` 中仍保留 Memories 配置。

## 后续建议

- 若未来需要分享 `~/.codex/config.toml`，先手动脱敏其中的 token、secret、app id、header 等敏感字段。
- 若未来继续做脱敏迁移，可优先使用 `env_http_headers` 处理模型供应商 header；Feishu stdio MCP 可通过 wrapper 脚本或环境变量注入处理。
- 必须长期遵守的规则建议写入 `AGENTS.md`；Memories 只作为辅助回忆层。
