# TPM、QPM、Prompt、Completion、MaxTokens 与 200k 上下文关系

## 结论

`200k 上下文`、`TPM`、`QPM` 是三类不同限制：

- `200k 上下文`：限制单次请求最多能放多少 token。
- `TPM`：限制团队每分钟最多消耗多少 token。
- `QPM`：限制团队每分钟最多发多少次请求。

在 `TPM = 2,400,000`、`QPM = 500` 的情况下，如果希望打满 `500 QPM`：

```text
Prompt Tokens + MaxTokens <= 2,400,000 / 500 = 4,800
```

所以推荐配置是：

```text
QPM: 500
Prompt Tokens: 3000
Completion Tokens: 1000-1200
MaxTokens: 1800
```

对应计算：

```text
TPM = 500 × (3000 + 1800) = 2,400,000
```

## 四个指标含义

| 指标 | 含义 | 影响 |
|---|---|---|
| QPM | Queries Per Minute，每分钟请求数 | 控制并发吞吐 |
| Prompt Tokens | 输入 token，包括用户问题、系统提示词、上下文、代码片段等 | 占用上下文和 TPM |
| Completion Tokens | 模型实际输出 token | 影响实际成本和响应长度 |
| MaxTokens | 允许模型最多输出多少 token | 影响容量预估和输出上限 |

注意：容量预估通常按 `Prompt + MaxTokens` 算，而不是按 `Prompt + 实际 Completion` 算。

## 代码生成例子

场景：团队成员让模型根据已有 TypeScript 类型定义、数据库 schema 和接口规范生成一个 Express API，包括参数校验、错误处理和单元测试。

假设一次请求：

```text
Prompt Tokens = 3000
MaxTokens = 1800
实际 Completion Tokens = 1100
```

实际模型只输出了 1100 tokens，但限额预估按：

```text
Prompt + MaxTokens = 3000 + 1800 = 4800
```

如果每分钟允许：

```text
QPM = 500
```

则：

```text
TPM = 500 × 4800 = 2,400,000
```

这刚好吃满 TPM。

## 和 200k 上下文的关系

模型上下文限制约束的是单次请求：

```text
Prompt + MaxTokens <= 200,000
```

TPM/QPM 约束的是每分钟总吞吐：

```text
QPM × (Prompt + MaxTokens) <= TPM
```

如果单次请求真的接近 200k：

```text
Prompt + MaxTokens = 200,000
```

那么在 `2,400,000 TPM` 下，每分钟最多只能跑：

```text
2,400,000 / 200,000 = 12 次请求/分钟
```

也就是说，即使 QPM 上限是 500，实际也会被 TPM 卡到大约 12 QPM。

## 实用建议

对于 12 人团队的日常代码助手，不建议按 200k 上下文来设置平均值。更实用的是按 `TPM / QPM = 4800` 规划：

```text
QPM = 500
Prompt Tokens = 3000
Completion Tokens = 1000-1200
MaxTokens = 1800
```

如果团队经常做大仓库代码分析，可以保留一组低 QPM、大上下文配置：

```text
QPM = 12
Prompt Tokens = 180000
MaxTokens = 10000
```

日常高频代码生成和偶发大上下文分析应分开配置。
