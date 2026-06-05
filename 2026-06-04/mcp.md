# MCP 是什么以及如何开发

## MCP 是什么

MCP，全称 Model Context Protocol，是一个让 AI 客户端连接外部工具和数据源的开放协议。它规定了 AI 助手如何以标准方式调用外部能力，例如读取文档、查询数据库、操作 GitHub、访问飞书、调用内部平台 API 等。

通常我们说“开发 MCP”，实际是开发一个 MCP Server。这个 Server 暴露一组能力，供 Codex、Claude Desktop、Cursor 等 MCP Client 调用。

## MCP 的核心能力

MCP Server 通常暴露三类能力：

- Tools：可执行函数，例如 search_docs、create_ticket、query_db。
- Resources：可读取上下文，例如文件内容、数据库 schema、API 响应、文档内容。
- Prompts：预置提示词模板，例如代码审查模板、日报生成模板。

## 基本架构

```text
AI App / Host
  ↓
MCP Client
  ↓ stdio 或 Streamable HTTP
MCP Server
  ↓
你的系统：数据库 / 内部 API / GitHub / 飞书 / 文件系统
```

本地工具常用 stdio，也就是客户端启动一个本地子进程。远程服务或多人共用场景更适合 Streamable HTTP。SSE 主要用于兼容旧实现。

## 如何开发一个 MCP Server

1. 确定能力边界：先决定它要做什么，比如查文档、操作数据库、发飞书消息、读 GitHub PR，或调用内部平台。
2. 拆分为 tools、resources、prompts：有副作用或需要参数的能力做成 tool，只读上下文做成 resource，固定工作流做成 prompt。
3. 选择 SDK：常见选择是 TypeScript 或 Python。TypeScript 官方 SDK 包名是 @modelcontextprotocol/sdk。
4. 定义输入 schema：每个 tool 都要声明清楚参数结构。TypeScript 通常用 zod，Python 通常用类型注解或 Pydantic 风格。
5. 实现工具逻辑：在 handler 里调用你的 API、数据库、CLI 或文件系统，然后返回文本、JSON 或结构化内容。
6. 接入客户端测试：本地先用 stdio 跑通，再考虑鉴权、HTTP 部署和多人使用。

## TypeScript 最小示例

```ts
import { McpServer } from "@modelcontextprotocol/sdk/server/mcp.js";
import { StdioServerTransport } from "@modelcontextprotocol/sdk/server/stdio.js";
import { z } from "zod";

const server = new McpServer({
  name: "demo-mcp",
  version: "0.1.0",
});

server.tool(
  "add",
  {
    a: z.number(),
    b: z.number(),
  },
  async ({ a, b }) => {
    return {
      content: [
        {
          type: "text",
          text: String(a + b),
        },
      ],
    };
  }
);

const transport = new StdioServerTransport();
await server.connect(transport);
```

安装依赖：

```bash
npm init -y
npm install @modelcontextprotocol/sdk zod
npm install -D typescript tsx
```

运行：

```bash
npx tsx src/index.ts
```

客户端配置示例：

```json
{
  "mcpServers": {
    "demo": {
      "command": "npx",
      "args": ["tsx", "/absolute/path/src/index.ts"]
    }
  }
}
```

## 开发注意事项

- stdio 模式下不要往 stdout 打日志，否则会污染 JSON-RPC 通信；日志应写 stderr。
- tool 不要设计成万能执行器，每个工具职责要窄，参数要明确。
- 涉及写操作、删除、发消息、改权限时，要做权限校验和确认。
- secret 放环境变量，不要写进 MCP 配置或代码。
- 返回结果要短而结构化，不要一次塞入超大文档。

## 建议起步方式

如果要开发内部 MCP，建议先从一个很小的 tool 开始，例如 search_docs 或 query_project_status。先用 stdio 跑通本地调用，再逐步加入鉴权、HTTP 部署、日志和权限控制。
