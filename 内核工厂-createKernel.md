# 内核工厂 createKernel

`createKernel(root, options)` 是 v2 内核的唯一组装入口，位于 `src/index.js`。它不实现具体业务，而是把事件总线、会话、模型网关、工具平面、上下文、权限、恢复与编排等子系统按固定顺序装配成一个可对外使用的 `kernel` 对象。`src/apps/kernel-options.js` 提供 `buildKernelOptions`，负责从配置文件中加载 `apiKey`、`baseUrl`、模型列表、limits、orchestration 等选项，再传入 `createKernel`。

## 模块职责与组装顺序

```mermaid
flowchart TD
    A[createKernel root options] --> B[createEventBus]
    A --> C[会话组件: sessionLog / branchStore / sessionManager]
    A --> D[resolveModelGateway]
    A --> E[buildToolPlane: editService / toolRegistry / toolExecutor]
    A --> F[createContextEngine + scan]
    B --> G[createAgentRuntime runtimeConfig]
    C --> G
    D --> G
    E --> G
    F --> G
    G --> H[agent runtime + createRuntime 工厂]
    A --> I[createOrchestrator + taskRouter + experience]
    I --> J[orchestrator]
    H --> J
    H --> K[routedSend 统一入口]
    J --> K
    A --> L[recovery 组件: 仅 recoveryEnabled 时创建]
    L --> M[recovery facade]
    K --> N[kernel 对象]
    M --> N
    H --> N
    C --> N
    F --> N
```

组装的核心链条：

1. **事件总线与身份**：`eventBus` 默认通过 `createEventBus()` 创建，sessionId/projectId/sessionRoot 由参数或默认规则生成，确保整个内核共享同一事件通道。
2. **会话与持久化**：`createSessionEventLog` 创建事件日志，`createBranchStore` 维护分支，`createSessionManager` 订阅事件并管理会话、分支、时间线。若外部注入 `sessionManager` 或 `sessionLog`，工厂会跳过默认创建。
3. **模型网关**：`resolveModelGateway(options)` 统一封装 DeepSeek API 访问，后续 runtime 与编排器都通过 `modelGateway.invoke` 调用模型。
4. **工具平面**：`buildToolPlane` 在同一文件内定义，内部创建 `editService`、`toolRegistry`（使用 `createBuiltinTools`）、`toolExecutor`，并把 `permissionEngine` 接入执行器。`mainPlane` 还会把 `transactionJournal` 作为恢复日志、把 `projectLock.assertOwner` 作为写前校验注入编辑服务。
5. **上下文引擎**：`createContextEngine` 负责收集上下文、生成快照；若未注入，则先 `scan()` 扫描工作区。
6. **Agent 运行时**：上述所有依赖被组装为 `runtimeConfig`，传给 `createAgentRuntime`；同时保留 `createRuntime = (overrides) => createAgentRuntime({ ...runtimeConfig, ...overrides })`，为 worker/reviewer 子代理提供同一套运行时工厂。
7. **编排器**：`normalizeOrchestration(options.orchestration)` 解析配置后创建 `taskRouter`、`planner`、`workerFactory`、`reviewer`、`synthesizer`、cost budget、ISO worker runner、经验存储与合并器等，最终形成 `orchestrator`。
8. **恢复设施**：仅当 `options.recovery?.enabled === true` 时启用，创建 project lock、paused turn persistence、共享 paused-turn store、orchestration persistence、recovery inbox、transaction journal。恢复关闭时相关对象为 `null` 或使用禁用 facade。
9. **对外对象**：最后返回包含 `agent`、`session`、`context`、`config`、`tools`、`recovery`、`experience`、`metrics`、`dispose` 的 kernel 对象。

## 调用链

- **发送消息**：`kernel.agent.send` 实际是 `routedSend`。它先调用 `taskRouter.route` 决定走单代理还是编排；若 lane 为 `single`，转 `runtime.send`；否则发布 `orchestration:routed` 事件并调用 `orchestrator.run`。
- **审批**：`kernel.agent.approve` 优先检查 `orchestrator.hasPaused(id)`，若存在则恢复编排；否则若启用了恢复且存在 durable paused 记录，走 `orchestrator.resumeDurable`；最后回退到 `runtime.approve`。
- **恢复**：`createRecoveryServiceFacade` 把 `runtime.restorePaused`、`runtime.listPaused`、`runtime.approve`、事务日志和编排持久化注入 `createRecoveryService`，实现启动后的恢复流程。
- **工具执行**：`runtimeConfig.executeTool` 直接使用 `mainPlane.toolExecutor.execute`，并携带 `createPolicyContext` 构建的策略上下文。

## 关键状态

- `recoveryEnabled`：决定整个恢复体系是否装配，默认 `false`，符合“机制由内核提供、策略由配置层决定”的守卫模式。
- `kernelDisposed`：幂等销毁标记，防止 `dispose()` 重复执行。
- `activeBranchId`：当前活动分支，由 `branchStore` 初始化，并在 `branches.activate` 时更新。
- `sharedPausedTurnStore`：恢复启用时多个 runtime 共享一个 paused-turn store，保证恢复后的记录对重建后的 worker 可见。
- `projectLock`：恢复启用且未禁用锁时获取；若锁冲突且 `lockFailureMode === "warn"`，则降级为无主空实现。
- `modelGateway` / `contextEngine` / `experienceStore`：这些状态如果被外部注入则复用，否则由内核创建；`experienceStore` 在 `crossTaskLearning === "off"` 时保持 `null`。

## 边界条件

- 恢复默认关闭；只有显式传入 `{ recovery: { enabled: true } }` 才会创建锁、日志、inbox 等恢复组件。
- 如果没有 `branchStore`，`branches` 退化为默认 `br_main` 空实现，`rewind` 与 `checkpoints` 不可用并抛出错误。
- 如果传入 `sessionManager`，则不会创建 `sessionLog`，因为外部管理器自带日志。
- `sweepOrphans` 在创建编排器前清理上次崩溃遗留的隔离目录，失败时静默忽略。
- 敏感文件提醒只接入主区工具平面；ISO worker 写的是临时拷贝，改动最终通过 `mergeSubtask` 走主区的 `editService.apply`，避免无人值守 worker 卡在提问上。
- `dispose()` 为幂等操作，按 best-effort 顺序刷新 experience、释放 sessionManager 和 project lock。

## 扩展点

`createKernel` 几乎所有核心组件都支持通过 `options` 注入替换：

- `eventBus`、`sessionManager`、`branchStore`、`modelGateway`、`contextEngine`；
- `editService`、`toolRegistry`、`toolExecutor`、`permissionEngine`、`approvalCache`；
- `webFetch`、`onSensitiveNotice`、`trustStore`、`projectRules`、`memoryRoot`；
- `limits`（toolTimeoutMs、maxTurnTokens、maxModelCalls、modelTimeoutMs、maxToolCallRepairs）；
- `orchestration` 配置控制路由、并行、预算、经验学习等；
- `recovery` 配置控制锁、surface、faults、startup recovery 等。

此外，`buildToolPlane` 被导出，既可复用主区工具平面，也可为 ISO worker 构建隔离的工具平面，是内核扩展工具集和隔离执行的关键扩展点。

Sources: [src/index.js](src/index.js#L44-L120) [src/index.js](src/index.js#L120-L206) [src/index.js](src/index.js#L208-L304) [src/index.js](src/index.js#L306-L475) [src/index.js](src/index.js#L478-L530) [src/apps/kernel-options.js](src/apps/kernel-options.js#L1-L32)
