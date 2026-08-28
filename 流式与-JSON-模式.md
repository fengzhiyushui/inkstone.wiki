# 流式与 JSON 模式

本页对应说明“处理流式响应解析和 JSON 输出模式”。核心代码位于 `src/deepseek/streaming.js` 与 `src/deepseek/json-mode.js`，二者在模型网关 `model-gateway.js` 的请求构建与响应消费路径中协作：流式解析负责把 SSE 分块累积为完整输出，JSON 模式负责在请求侧强制 `json_object` 输出并解析返回内容。

## 模块职责

| 文件 | 职责 |
|---|---|
| `src/deepseek/streaming.js` | 纯函数 `parseSseBuffer` 按行解析 SSE 块；`readDeepSeekStream` 持续读取 body，累积 content / reasoning_content / usage / finish_reason / tool_calls，并支持中止；`mergeToolCallDeltas` 按 `index` 增量拼接工具调用片段 |
| `src/deepseek/json-mode.js` | `promptMentionsJson` 检查 system/user 消息是否含 `json` 关键词；`applyJsonMode` 设置或删除 `response_format`；`parseJsonContent` 解析 JSON 内容并包装错误码 |
| `src/deepseek/model-gateway.js` | `buildChatRequest` 统一构造请求（路由参数 + JSON 模式 + 流式开关）；`stream` 走 SSE 读取；`invoke` 走非流式 JSON 读取；两者共享 `normalizeToolCalls` 与 `usageTracker.recordUsage` |
| `src/deepseek/model-router.js` | 通过通道 profile 给出默认 `stream` 值（reply/act 为 true，plan/review/repair 为 false），并决定模型与通道 |
| `src/deepseek/usage-tracker.js` | 按请求、通道、模型聚合 token 用量 |
| `src/deepseek/tool-call-repair.js` | 把流式合并出的原始 arguments 字符串 `JSON.parse`，解析失败时保留原始串与错误标记 |

## 调用链

### 流式请求路径

```mermaid
sequenceDiagram
    participant U as 调用方
    participant G as model-gateway.stream
    participant F as fetchImpl
    participant R as readDeepSeekStream
    participant D as onDelta 回调

    U->>G: stream(messages, { onDelta, signal, timeoutMs })
    G->>G: buildChatRequest(stream: true)
    Note over G: routeModel 选通道，applyJsonMode 处理 response_format<br/>body.stream 为真时附加 stream_options.include_usage
    G->>F: POST /chat/completions（携带 withTimeout.signal）
    F-->>G: Response（仅头部到达）
    G->>R: readDeepSeekStream(response.body, { onDelta, signal })
    loop 每个网络 chunk
        R->>R: TextDecoder(stream:true) 解码并追加到 buffer
        R->>R: parseSseBuffer(buffer) → 完整事件 + remainder
        R->>D: delta.content 增量文本（reasoning_content 不回调）
        R->>R: mergeToolCallDeltas(toolCalls, delta.tool_calls)
    end
    R-->>G: { content, reasoning_content, usage, finish_reason, tool_calls }
    G->>G: normalizeToolCalls 解析 arguments + recordUsage
    G-->>U: 结果（含 model/channel/latency_ms）
```

关键节点说明：

- `buildChatRequest` 中 `stream` 取自 `options.stream ?? route.stream`，网关的 `stream()` 强制为 true，`invoke()` 强制为 false，二者共用同一请求构造逻辑。
- `stream_options.include_usage` 使服务端在流末尾发送 `usage` 事件；`readDeepSeekStream` 中 `if (event.usage) usage = event.usage` 让最后一个 usage 覆盖前面的值。
- 超时与外部中止共用 `withTimeout` 合成的 `AbortSignal`；注释明确说明 “fetch 在头部到达即 resolve，body 仍在读取”，因此超时定时器在 body 消费期间保持 armed，中止时 `readDeepSeekStream` 会 `reader.cancel()` 并抛出 `AbortError`，网关按 `didTimeout()` 映射为 `MODEL_TIMEOUT`。
- 返回前 `normalizeToolCalls` 把流式拼接的原始 arguments 字符串解析为对象，解析失败时置 `arguments_parse_error`，为后续修复循环保留依据。

### 非流式路径

`model-gateway.invoke` 走 `stream: false`：fetch 后整体 `response.json()`，经 `processChatPayload` 提取 `choice.message` 的 content、reasoning_content、tool_calls、finish_reason 与 usage。执行器主循环 `executor-loop.js` 调用的是 `modelGateway.invoke`，因此 agent 的工具迭代采用非流式整包响应；`gateway.stream` 供需要逐 token 渲染的交互路径使用。`gateway.reply` 是另一种“增量形态”：内部仍走 `invoke`（非流式），拿到完整 content 后一次性调用 `onDelta`。

### JSON 模式在请求构建中的位置

```mermaid
flowchart TD
    start[buildChatRequest 构造 body] --> jm{jsonMode 为真？}
    jm -- 否 --> del[删除 response_format 字段] --> done[请求体]
    jm -- 是 --> pm{promptMentionsJson<br/>检查 system/user 消息}
    pm -- 不含 json 关键词 --> err[抛错: JSON mode requires ... json]
    pm -- 含 json 关键词 --> set[response_format = { type: 'json_object' }] --> done
```

关键节点说明：

- `applyJsonMode` 在 `buildChatRequest` 中即执行，因此 `invoke` 与 `stream` 两条路径都会在发起网络请求前完成 JSON 模式校验与 `response_format` 注入。
- `promptMentionsJson` 只检查 system 与 user 消息的字符串 content，用 `/\bjson\b/i` 匹配；这意味着 JSON 模式必须由提示词显式请求，与 `prompt-assembler.js` 系统提示中 “Do not output JSON unless explicitly requested” 的约束一致。
- `jsonMode` 关闭时直接删除 `response_format`，避免历史遗留字段污染请求。

## 关键状态

| 状态 | 位置 | 说明 |
|---|---|---|
| `buffer` / `remainder` | `parseSseBuffer` | 按 `\r?\n` 切分，最后一段不完整行弹出作为 remainder 留到下一 chunk |
| `done` | `parseSseBuffer` | 遇到 `data: [DONE]` 置真，停止后续事件处理 |
| `content` / `reasoningContent` / `usage` / `finishReason` | `readDeepSeekStream` | 跨 chunk 累积的最终模型输出；usage 与 finish_reason 取最后一个非空事件 |
| `toolCalls[index]` | `mergeToolCallDeltas` | 按 `delta.index ?? target.length` 定位槽位，id/type 只写在首片段，name 与 arguments 字符串片段持续拼接 |
| `timedOut` | `withTimeout` | 超时定时器触发标志，决定 AbortError 映射为 `MODEL_TIMEOUT` 还是透传调用方中止 |
| `store` 聚合字段 | `usage-tracker` | 记录请求数、prompt/completion/reasoning/cache tokens、延迟，并按 channel/model 分桶 |

## 边界条件

- **SSE 行碎片**：一个网络 chunk 可能只包含半行，`parseSseBuffer` 将最后一段不完整行留在 `remainder`，等待与后续 chunk 拼接后才解析。
- **多字节字符跨 chunk**：`TextDecoder(..., { stream: true })` 正确处理 UTF-8 字符被拆到两个 chunk 的情况。
- **`[DONE]` 与空 data**：`[DONE]` 直接跳过 JSON.parse；`data:` 后为空的行被忽略；非 `data:` 前缀行（如 `event:`、注释）被跳过。
- **中止与超时**：`readDeepSeekStream` 每轮循环检查 `signal.aborted`，中止时 `reader.cancel()` 并抛 `AbortError`；网关捕获后若超时定时器已触发则改为 `MODEL_TIMEOUT`，否则原样透传调用方中止。
- **工具调用增量**：`delta.tool_calls` 无 `index` 时追加到末尾；有 `index` 时合并进既有槽位；arguments 结束时若为非法 JSON，`normalizeToolCalls` 不抛错，而是置 `arguments_parse_error`，交由上层修复循环决定是否重发。
- **JSON 模式前置校验**：`jsonMode` 为真但 system/user 消息不含 `json` 时，`applyJsonMode` 在请求发出前直接抛错，避免服务端返回不可控错误。
- **JSON 解析错误包装**：`parseJsonContent` 捕获 `JSON.parse` 异常，包装为 `code = "DEEPSEEK_INVALID_JSON"`，保留原始错误为 `cause`，便于调用方按错误码分类处理。

## 扩展点

- **`onDelta` 回调**：流式路径逐内容片段回调，可用于 CLI/GUI 实时渲染；非流式的 `reply` 则在完整结果后一次性回调，语义一致但粒度不同。
- **`signal` / `timeoutMs`**：每个请求可独立传入外部中止信号与超时时间；超时在整个 body 消费期间持续生效。
- **`jsonMode` 按请求开关**：`buildChatRequest` 接收 `options.jsonMode`，可对单次请求启用或关闭 JSON 输出，并复用 `parseJsonContent` 解析结果。
- **`models` 覆盖**：`buildChatRequest` 支持每请求覆盖模型映射，路由默认流式标志（reply/act 流式、think 通道非流式）也可被 `options.stream` 显式覆盖。
- **工具调用归一化与修复**：`normalizeToolCalls` 保留 `raw_arguments` 与 `arguments_parse_error`，为执行器中的工具调用修复循环提供输入。
- **用量统计**：`usageTracker` 由网关在 `invoke`/`stream`/`fimComplete` 后统一记录，可按通道（act/think/fim）与模型查询聚合统计，供成本预算与监控使用。

Sources: [src/deepseek/streaming.js](src/deepseek/streaming.js#L1-L56), [src/deepseek/json-mode.js](src/deepseek/json-mode.js#L1-L26), [src/deepseek/model-gateway.js](src/deepseek/model-gateway.js#L1-L149), [src/deepseek/model-router.js](src/deepseek/model-router.js#L1-L32), [src/deepseek/usage-tracker.js](src/deepseek/usage-tracker.js#L1-L40), [src/deepseek/tool-call-repair.js](src/deepseek/tool-call-repair.js#L1-L14), [src/core/execution/executor-loop.js](src/core/execution/executor-loop.js#L1-L221), [src/deepseek/prompt-assembler.js](src/deepseek/prompt-assembler.js#L1-L16)
