## FIM 与用量统计

本页描述模型网关中的两条辅助能力：**填充式补全（FIM）客户端**与 **token 用量统计器**。FIM 客户端用于中间填充场景（例如代码补全），用量统计器则统一记录所有通道（chat 与 fim）的 token 消耗与延迟，并按通道和模型聚合。二者均由 `model-gateway` 组装，最终通过 `kernel.metrics.getUsage()` 暴露给上层。

### 模块职责

- **FIM 客户端（`fim-client.js`）**  
  构建并发送填充式补全请求。`buildFimRequest` 负责组装请求体，只保留模型、`prompt`（前缀）、`suffix`（后缀）与 `max_tokens` 字段；`createFimClient` 返回 `complete` 方法，POST 到 `${baseUrl}/beta/completions` 端点，并将响应规范化为 `{ content, usage, model, channel: "fim", latency_ms }`。FIM 请求体不携带 `thinking`、`response_format` 等聊天专用字段（由单元测试锁定）。

- **用量统计器（`usage-tracker.js`）**  
  维护一个内存中的聚合状态 `store`，通过 `recordUsage` 累加每次调用的 token 与延迟数据，并通过 `getUsageStats` 返回深拷贝快照。支持按通道（`by_channel`）和按模型（`by_model`）分组，每组记录请求数、prompt/completion/total token 数。

- **模型网关集成（`model-gateway.js`）**  
  网关在构造时创建 `usageTracker` 与 `fimClient`。`fimComplete` 负责超时控制、调用 FIM 客户端并记录用量；`invoke` 与 `stream` 两条聊天补全路径也在成功后记录用量。网关对外暴露 `getUsageStats`，并在 `createKernel` 中注入为 `kernel.metrics.getUsage()`。

### 调用链

以一次 FIM 补全为例，调用关系如下：

```mermaid
sequenceDiagram
    participant Caller as 调用方(执行器/CLI)
    participant GW as model-gateway.fimComplete
    participant FIM as fim-client.complete
    participant API as DeepSeek /beta/completions
    participant UT as usage-tracker.recordUsage

    Caller->>GW: fimComplete(prefix, suffix, options)
    GW->>GW: withTimeout(signal, timeoutMs)
    GW->>FIM: complete({ prefix, suffix, model, maxTokens, signal })
    FIM->>FIM: buildFimRequest(...)
    FIM->>API: POST /beta/completions
    API-->>FIM: { choices[0].text, usage }
    FIM-->>GW: { content, usage, model, latency_ms }
    GW->>UT: recordUsage({ usage, channel: "fim", model, latency_ms })
    GW-->>Caller: content
```

关键节点：

1. `fimComplete` 首先通过 `withTimeout` 将调用方 `signal` 与 `timeoutMs` 合并为一个 `AbortController` 信号，使超时同时约束 HTTP 请求与响应体解析，与 `invoke`/`stream` 语义一致。
2. 请求失败（非 2xx）时，`fim-client` 抛出 `createDeepSeekApiError`；若超时触发，`fimComplete` 将其转换为 `MODEL_TIMEOUT` 错误。
3. `recordUsage` 接收 `usage`、通道名 `"fim"`、模型名与延迟，累加到全局计数和 `by_channel`/`by_model` 分组。

聊天补全（`invoke`/`stream`）走另一条路径：`buildChatRequest` 经 `routeModel` 得到通道（`act`/`think`），响应经 `processChatPayload` 或 `readDeepSeekStream` 处理后，同样调用 `recordUsage` 记录。流式模式下，`streaming.js` 在 SSE 事件中捕获 `usage` 字段并随结果返回。

### 关键状态

用量统计器的 `store` 包含以下聚合字段：

- 全局：`requests`、`total_prompt_tokens`、`total_completion_tokens`、`total_reasoning_tokens`、`total_tokens`、`cache_hit_tokens`、`cache_miss_tokens`、`total_latency_ms`。
- 分组：`by_channel` 与 `by_model`，每个分组条目为 `{ requests, prompt_tokens, completion_tokens, total_tokens }`。
- `getUsageStats` 返回深拷贝，并额外计算 `cache_hit_rate`（命中 token 占比）与 `avg_latency_ms`（平均延迟）。

当 `recordUsage` 收到的 `usage` 为 `null` 时直接返回，不产生任何记录；因此没有用量信息的响应不会污染统计。

### 主要文件

- `src/deepseek/fim-client.js` — FIM 请求构建与客户端实现。
- `src/deepseek/usage-tracker.js` — 用量聚合与快照。
- `src/deepseek/model-gateway.js` — 组装 FIM 客户端与用量统计，`fimComplete`/`invoke`/`stream` 均在此记录用量。
- `src/deepseek/model-router.js` — 定义 FIM 通道默认模型（`deepseek-v4-pro`）与 `max_tokens`（512）。
- `src/deepseek/streaming.js` — 流式响应中提取 `usage` 事件。
- `src/index.js` — 将外部注入的 `modelGateway` 暴露为 `kernel.metrics`。
- 测试：`tests/unit/deepseek/fim-client.test.js`、`tests/integration/v2-usage-metrics.test.js`。

### 边界条件

- `buildFimRequest` 要求 `prefix` 为非空字符串，否则抛出错误；`suffix` 缺省为空字符串。
- FIM 端点返回的 `usage` 可能缺失，`fim-client` 会将其规范为 `null`，随后 `recordUsage` 跳过记录。
- 用量字段兼容两种缓存计数来源：`prompt_cache_hit_tokens` 或 `prompt_tokens_details.cached_tokens`；`total_tokens` 缺失时回退为 `prompt + completion`。
- 请求超时：未传 `timeoutMs` 时不启用超时；超时后统一抛 `MODEL_TIMEOUT` 错误并清理 `AbortController` 监听。
- 集成测试覆盖了网关无统计数据的情况：`kernel.metrics.getUsage()` 返回零值（`requests: 0`、`cache_hit_rate: 0`）。

### 扩展点

- **自定义 FIM 模型**：`fimComplete` 的 `options.model` 优先于 `models.fim` 配置，`models` 可在网关构造或调用时注入。
- **可替换传输层**：`createFimClient` 接受 `fetchImpl` 参数，便于测试或接入代理。
- **自定义端点**：`baseUrl` 可配置，默认 `https://api.deepseek.com`。
- **用量统计复用**：`createUsageTracker` 是独立工厂，可脱离网关单独使用；`getUsageStats` 返回深拷贝，防止外部篡改内部状态。
- **上层暴露**：`kernel.metrics.getUsage()` 将统计透传给 CLI/TUI/GUI，集成测试验证了真实网关与桩网关两条路径。

Sources: [src/deepseek/fim-client.js](src/deepseek/fim-client.js#L1-L22)  
Sources: [src/deepseek/usage-tracker.js](src/deepseek/usage-tracker.js#L1-L40)  
Sources: [src/deepseek/model-gateway.js](src/deepseek/model-gateway.js#L1-L149)  
Sources: [src/deepseek/model-router.js](src/deepseek/model-router.js#L1-L32)  
Sources: [src/deepseek/streaming.js](src/deepseek/streaming.js#L1-L56)  
Sources: [src/index.js](src/index.js#L117-L120)  
Sources: [tests/unit/deepseek/fim-client.test.js](tests/unit/deepseek/fim-client.test.js#L1-L38)  
Sources: [tests/integration/v2-usage-metrics.test.js](tests/integration/v2-usage-metrics.test.js#L1-L54)
