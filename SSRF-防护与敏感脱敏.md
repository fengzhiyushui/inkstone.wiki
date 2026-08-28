# SSRF 防护与敏感脱敏

## 模块职责

- `src/security/ssrf.js`：为 `web_fetch` 等需要访问公网 URL 的工具提供前置校验。通过协议白名单、主机名/IP 黑名单、DNS 解析后逐地址校验，并在返回值中固定已通过校验的 IP 地址，避免 DNS rebinding / TOCTOU。
- `src/security/redactor.js`：提供通用敏感信息脱敏函数。基于正则模式匹配常见密钥、token、私钥和密码字段，保留结构（如 JSON 引号、PRIVATE KEY 标签）的同时将敏感值替换为 `[REDACTED]`。
- `src/tools/builtin/web-fetch.js`：内置网络工具。在每次请求（包括重定向）前调用 `resolveFetchTarget`，并通过自定义 `lookup` 将 TCP 连接固定到已验证 IP，确保实际请求不会再次解析域名。
- `src/tools/executor.js`：工具执行器。在工具成功返回后将 `raw.content` 经过 `redactToolContent` 脱敏，再发布 `tool:result` 事件，确保上层（AI/UI/日志）只接触到脱敏后的内容。

## 调用链

### SSRF 防护链

```mermaid
sequenceDiagram
    participant Model
    participant Executor
    participant WebFetch as web_fetch execute
    participant SSRF as resolveFetchTarget
    participant DNS as DNS lookup
    participant HTTP as pinnedFetch
    Model->>Executor: tool_call(web_fetch, url)
    Executor->>WebFetch: def.execute(params)
    WebFetch->>SSRF: resolveFetchTarget(url, {lookup})
    SSRF->>SSRF: protocol / hostname / IPv6 check
    SSRF->>DNS: lookup(hostname, {family: 4, all: true})
    DNS->>SSRF: IPv4 addresses
    SSRF->>SSRF: validateResolvedAddress(each)
    SSRF-->>WebFetch: {url, address}
    WebFetch->>HTTP: pinnedFetch(url, address, {lookup override})
    HTTP-->>WebFetch: response (status + capped body)
    WebFetch-->>Executor: content (max 32KB)
    Executor->>Executor: redactToolContent(content)
    Executor-->>EventBus: tool:result(redacted)
```

关键节点：

1. `resolveFetchTarget` 先拒绝非 `http:`/`https:` 与 IPv6，再校验主机名本身（如 `localhost`）。
2. 若不是裸 IPv4，则用注入的 `lookup` 做 `family: 4, all: true` DNS 解析，得到全部 IPv4 地址。
3. 对每个地址执行 `validateResolvedAddress`，拒绝私网/保留地址；全部通过后返回首个地址。
4. `pinnedFetch` 的自定义 `lookup` 回调直接返回该地址，同时保留原始 hostname 用于 Host 与 TLS SNI，防止连接阶段二次解析造成 SSRF 绕过。
5. 重定向时以新 URL 重新进入 `resolveFetchTarget`，最多 5 跳。

### 敏感脱敏链

```mermaid
flowchart LR
    ToolResult[工具执行结果 raw.content] --> RedactToolContent[redactToolContent]
    RedactToolContent --> RedactSecrets[redactSecrets]
    RedactSecrets --> Match[SECRET_PATTERNS 正则匹配]
    Match --> Replace[替换为 [REDACTED]]
    RedactToolContent --> RedactedContent[脱敏后的 content]
    RedactedContent --> ResultEvent[tool:result 事件]
```

关键节点：

- `raw.content` 是工具返回的 content part 数组。
- `redactToolContent` 遍历每个 part，仅对 `part.text` 调用 `redactSecrets`，其他字段原样保留。
- `redactSecrets` 对字符串/对象执行 `SECRET_PATTERNS` 正则替换，输出脱敏后的文本。
- 脱敏后的 content 被写入 `tool:result` 事件，进入事件总线。

## 关键状态

- SSRF 校验逻辑本身无状态；每次调用 `resolveFetchTarget` 都从 URL 重建校验上下文。
- `web-fetch` 工具的常量状态：`WEB_FETCH_MAX_BODY_BYTES = 32000`、超时 10s、最大重定向 5、UA `inkstone/1.1`。
- `resolveFetchTarget` 的返回 `{url, address}` 是请求层唯一需要的状态，网络层据此固定连接。
- `redactor.js` 的 `SECRET_PATTERNS` 是只读常量；函数无副作用。

## 主要文件

- `src/security/ssrf.js`：URL 解析、主机名/IP 校验、DNS 解析结果归一化、地址固定。
- `src/security/redactor.js`：密钥/密码/token/私钥模式定义与脱敏函数。
- `src/tools/builtin/web-fetch.js`：SSRF 防护的消费方，使用已验证 IP 直连并限制响应体大小。
- `src/tools/executor.js`：在工具结果发布前统一挂载脱敏。

## 边界条件

- SSRF 只支持 `http:` 和 `https:`，其余协议直接抛错。
- IPv6 整体被禁止；IPv4-mapped IPv6（`::ffff:x.x.x.x`）会先被转换为 IPv4 再检查。
- 私网/保留 IPv4 范围覆盖：`10/8`、`172.16/12`、`192.168/16`、`127/8`、`169.254/16`、`0/8`、`100.64/10`、`192.0.0/24`、`192.0.2/24`、`198.18/15`、`198.51.100/24`、`203.0.113/24`、`224/4` 及以上、广播地址。
- 裸 IPv4 地址直接校验，不进行 DNS 解析；域名则解析后逐 IP 校验。
- DNS 返回空/非 IPv4 时抛错；`lookup` 可注入，默认使用 `node:dns/promises`。
- 响应体最大 32KB，超出部分丢弃但继续 drain 以正确结束响应；非 2xx 响应只读状态和 header，不保存 body。
- 重定向超过 5 次抛 `too many redirects`。
- 脱敏只匹配确定性 token 前缀（AWS、GitHub、sk-）和常见键名，不做高熵猜测，避免误伤哈希/base64/源码常量。
- 私钥块保留 `-----BEGIN ... PRIVATE KEY-----` 标签，只隐藏正文。
- executor 仅在成功执行的 `raw.content` 上调用 `redactToolContent`；错误、拒绝等路径的文本由工具自身保证不泄露敏感信息。

## 扩展点

- `resolveFetchTarget` / `validateFetchUrl` 可被任意网络型工具复用；`lookup` 参数支持注入自定义 DNS 解析（测试、内网解析策略等）。
- `createWebFetchTool` 支持 `fetchImpl` 和 `lookup` 注入，可用于单元测试或替换网络栈；`validatedAddress` 会传给注入的 fetch 实现，保证自定义实现也能固定连接。
- `redactSecrets` 是纯函数，可独立用于任意文本/对象（如 CLI 日志、审批摘要）；`redactor.js` 内的 `SECRET_PATTERNS` 可按需扩展新的密钥形态。
- 通过按 category/风险等级配置权限，`web_fetch` 的 `risk_level: "medium"`、`side_effect: "network"` 可与权限引擎联动，在 SSRF 保护之外增加一层人工/策略审批。

Sources: [src/security/ssrf.js](src/security/ssrf.js#L1-L96), [src/security/redactor.js](src/security/redactor.js#L1-L45), [src/tools/builtin/web-fetch.js](src/tools/builtin/web-fetch.js#L1-L143), [src/tools/executor.js](src/tools/executor.js#L75-L84)
