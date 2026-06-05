# Codex Memories 记忆系统总结

日期：2026-06-05

## 一句话总结

Codex Memories 是一个本地、默认关闭、后台生成的跨线程记忆系统，用来记住对未来工作有长期价值的信息，例如稳定偏好、常用工作流、技术栈、项目约定和已知坑点。

## 核心机制

- 默认关闭，需要在 Codex 设置中开启，或在 `~/.codex/config.toml` 中配置。
- 不是保存所有聊天记录，而是从符合条件的线程中提取有长期价值的上下文。
- 记忆生成是后台行为，不一定在线程结束后立即完成。
- 短会话、仍活跃的会话、低额度场景可能被跳过。
- 主要存储位置是 `~/.codex/memories/`。
- 可以在 Codex App 或 TUI 中使用 `/memories` 控制当前线程是否读取已有记忆，以及是否允许当前线程生成未来记忆。

## 推荐配置

```toml
[features]
memories = true

[memories]
generate_memories = true
use_memories = true
disable_on_external_context = true
min_rate_limit_remaining_percent = 20
```

## 配置含义

- `memories = true`：开启 Codex Memories 功能。
- `generate_memories = true`：允许新线程被用于生成记忆。
- `use_memories = true`：允许未来线程注入已有记忆。
- `disable_on_external_context = true`：线程使用 MCP、web search、tool search 等外部上下文时，不把该线程用于生成长期记忆。
- `min_rate_limit_remaining_percent = 20`：剩余额度低于该阈值时，不启动记忆生成。
- `extract_model` / `consolidation_model`：可覆盖记忆提取和全局整合所用模型。

## 适合记住的内容

- 用户沟通偏好
- 常用命令和工具习惯
- 项目技术栈
- 反复出现的项目坑点
- 重复工作流程
- 对某些项目的稳定背景理解

## 不适合放进 Memories 的内容

- 密钥、token、cookie
- 临时网页内容
- 一次性任务细节
- 必须严格执行的团队规则
- 需要版本化审计的项目规范

## 与其他 Codex 机制的关系

- Memories：记住长期偏好与经验。
- `AGENTS.md`：保存必须遵守的硬规则，例如测试命令、代码风格、review 标准。
- Skills：封装可复用工作流。
- MCP：接入外部知识库和工具，例如 Obsidian、飞书、GitHub、Linear。

## 实践建议

- 把 Memories 当作辅助回忆层，不要当作强约束来源。
- 必须执行的项目规范写入 `AGENTS.md` 或仓库文档。
- 外部资料和团队知识通过 MCP 检索，不要长期塞入内置 Memories。
- 如果启用了 `disable_on_external_context = true`，使用 MCP 或 web search 的线程不会被用于生成长期记忆，这更适合隐私和准确性要求较高的场景。
