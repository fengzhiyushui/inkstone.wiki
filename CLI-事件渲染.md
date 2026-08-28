# CLI 事件渲染

## 模块职责

CLI 事件渲染模块位于 `src/apps/cli/render-events.js`，职责是把内核产生的会话事件流转换成一行行的终端文本输出。它不直接读取 `event.*` 原始字段，而是通过 `src/apps/event-contract.js` 的 `describeEvent(event)` 获得归一化展示描述符 `{ kind, sourceType, severity, quiet, fields }`，再据此生成人类可读的摘要行。

配套的 `src/apps/cli/kernel-runner.js` 是渲染器的消费者：它创建内核、订阅会话事件、把渲染器挂在 `kernel.session.subscribe(renderEvent)` 上，同时负责审批循环、SIGINT 中断、聊天 REPL 与恢复命令的驱动。

```mermaid
flowchart TD
    A[CLI 命令入口] --> B[runKernelAgentCommand / runKernelChatCommand]
    B --> C[createKernelForRunner]
    C --> D[createKernel 内核工厂]
    B --> E[createEventRenderer]
    E --> F[kernel.session.subscribe renderEvent]
    B --> G[kernel.agent.send]
    G --> H[内核事件流]
    F --> I[summarizeKernelEvent]
    I --> J[describeEvent 事件契约]
    J --> K[orchestrationSummary 编排摘要]
    I --> L[write 输出终端]
    B --> M[resolveApprovals]
    M --> N[renderKernelResult]
```

**关键节点说明**：
- `describeEvent` 是纯函数映射层，把事件类型映射为 `kind/severity/quiet/fields`，表现层只依赖描述符，不直接读取 `event.*` 字段。
- `summarizeKernelEvent` 先查编排摘要，再按事件类型逐一生成单行文本。
- `createEventRenderer` 返回的 `renderEvent` 会先过滤 `QUIET_EVENTS` 中的噪音事件，再交给 `write` 输出。

## 调用链

单轮命令 `runKernelAgentCommand` 的流程：

1. `createKernelForRunner` 构建内核选项（经 `buildKernelOptions`），并在 `kernelOptions.onSensitiveNotice` 未显式传入时，注入 `createSensitiveNoticeHandler(descriptor => askSensitive(descriptor, write))`。
2. `createEventRenderer({ write })` 创建渲染函数，然后 `kernel.session.subscribe(renderEvent)` 建立事件订阅。
3. `kernel.agent.send(message, { autonomy })` 启动一轮执行。
4. 执行期间每个事件（工具调用、权限决策、文件 diff、审批请求、编排进度等）都会同步经过渲染器输出为 `- <摘要>` 行。
5. `resolveApprovals` 处理返回结果：若 `status === "awaiting_approval"`，循环打印审批提示、读取用户输入、调用 `kernel.agent.approve(id, decision)`，直至状态离开等待审批。
6. 无论成功失败，`finally` 中都会 `subscription.unsubscribe()` 清理订阅。

聊天命令 `runKernelChatCommand` 走同样的订阅渲染，但进入 `runChatRepl` REPL 循环，支持 `/mode`、`/clear`、`/history`、`/recovery`、`/exit` 命令；`/recovery` 下还可执行 `resume`、`cancel`、`clear` 子命令。

## 关键状态

`renderKernelResult` 处理内核返回结果的三种状态：

| 状态 | 渲染输出 |
|---|---|
| `awaiting_approval` | `Approval required: <id>` + `Approve? y/N` |
| `error` | `Error: <error/message>` |
| 其他 | 原样输出 `result.content` |

`withTurnInterrupt` 在 SIGINT 时调用 `kernel.agent.interrupt()`，若随后抛出的错误匹配 `INTERRUPTED` / `InterruptedError` / `AbortError`，则吞掉异常并返回 `{ status: "interrupted" }`。

```mermaid
stateDiagram-v2
    [*] --> Running: send
    Running --> AwaitingApproval: awaiting_approval
    AwaitingApproval --> Approving: y / approve
    AwaitingApproval --> Denying: N / deny
    Approving --> AwaitingApproval: 再次等待审批
    Denying --> AwaitingApproval: 再次等待审批
    AwaitingApproval --> Complete: 审批通过后完成
    Running --> Complete: complete
    Running --> Error: error
    Running --> Interrupted: SIGINT
    Interrupted --> [*]
    Error --> [*]
    Complete --> [*]
```

**审批循环的关键**：`resolveApprovals` 的 `while` 条件同时检查 `status === "awaiting_approval"` 和 `approval.id` 存在，避免死循环。

## 主要文件

- `src/apps/cli/render-events.js`：事件渲染核心。`summarizeKernelEvent` 覆盖用户消息、工具调用/结果、权限决策、审批请求、文件 diff/回滚、验证结果、分支/回滚会话事件、恢复报告、事务恢复、回合恢复/取消、接管请求、编排全生命周期（路由、计划、轮次、子任务、评审、完成）、经验召回等事件类型的单行摘要；`formatSensitiveNotice` 专门渲染敏感文件写入提醒。
- `src/apps/cli/kernel-runner.js`：CLI 命令执行器。负责内核创建、事件订阅、审批循环、聊天 REPL、SIGINT 中断、`/recovery` 命令、测试命令执行。
- `src/apps/event-contract.js`：共享事件展示契约。`describeEvent` 将事件归一化为描述符，并标记 `NOISY` 事件（`model:request`、`model:response`、`agent:step`、`agent:turn_started`）为 `quiet: true`；对任意输入不抛错。

## 边界条件

1. **噪音事件过滤**：`QUIET_EVENTS` 与契约的 `NOISY` 集合一致，模型请求/响应、agent 逐步与回合开始事件不打印。
2. **经验召回为零时不输出**：`experience-retrieved` 在 `count === 0` 且契约标记 `quiet` 时跳过；只有 `count > 0` 才打印 `experience: N recalled`。
3. **敏感提醒刻意区别于审批**：`formatSensitiveNotice` 全红加粗、明确写 `this is NOT a permission prompt`，防止用户把敏感文件写入确认误当作普通权限审批一路回车。同时说明记录目录 `recordDir` 会保存完整内容（未脱敏），因为回滚需要精确字节。
4. **未知事件兜底**：`summarizeKernelEvent` 最后返回 `event.type || "event"`，保证任何新事件类型都有可读输出、不会崩溃。
5. **长文本裁剪**：`clip` 将多行空白压缩为单空格，超 120 字符截断加 `...`。
6. **中断误报防护**：只有 `requested` 为 true 且错误匹配中断特征时才吞掉异常；否则原样抛出。
7. **非 TTY 降级**：颜色经 `theme.color`（`NO_COLOR` / 非 TTY 自动降级），`formatSensitiveNotice` 为纯函数、返回行数组，便于测试。

## 扩展点

1. **写入源注入**：`createEventRenderer({ write })` 与 runner 的 `write` 参数默认为 `console.log`，测试可注入收集数组。
2. **内核工厂注入**：`createKernelImpl` 默认为真实 `createKernel`，测试可替换为 fake kernel。
3. **交互注入**：`promptApproval`、`askSensitive`、`question`、`onSigint` 均有默认实现（基于 `node:readline/promises` 和 `process.on("SIGINT")`），可注入自动化测试替身。
4. **敏感策略注入**：`createKernelForRunner` 只在 `kernelOptions.onSensitiveNotice` 未显式传入时才注入 CLI 默认处理器；策略（一律问、不缓存、不按档位放行）在共享契约中，CLI 只提供「怎么问」。
5. **事件契约扩展**：新增事件类型只需在 `event-contract.js` 的 `describeEvent` 中增加映射分支，`summarizeKernelEvent` 按 `kind` 或 `event.type` 补充摘要即可；未知类型自动走 `event.type` 兜底。

Sources: [src/apps/cli/render-events.js](src/apps/cli/render-events.js#L1-L127)  
Sources: [src/apps/cli/kernel-runner.js](src/apps/cli/kernel-runner.js#L1-L384)  
Sources: [src/apps/event-contract.js](src/apps/event-contract.js#L1-L129)
