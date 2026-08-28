## CLI 命令入口

### 模块职责

CLI 命令入口是命令行进程的门面，由三层组成：

- `bin/inkstone.js`：真正的进程入口。它把 `process.argv.slice(2)` 交给 `runCli`，并在任何未捕获异常时输出 `inkstone: <message>` 并设置 `process.exitCode = 1`。
- `src/cli.js`：负责解析参数、分发命令，并实现不经过内核的辅助命令（如 `scan`、`search`、`config`、`changes`、`rollback`、`resume`）。
- `src/apps/cli/kernel-runner.js`：封装所有需要内核的命令（`ask`、`chat`、`edit`、`test`），统一处理内核创建、事件渲染、审批确认、SIGINT 中断和聊天 REPL。

```mermaid
flowchart TD
    A[bin/inkstone.js] -->|process.argv.slice(2)| B[runCli]
    B --> C[parseArgs]
    C --> D{command}
    D -->|ask| E[runAsk]
    D -->|edit| F[runEdit]
    D -->|chat| G[runChat]
    D -->|test| H[runTest]
    D -->|tui| TUI[runTui]
    E --> I[runKernelAgentCommand]
    F --> I
    G --> J[runKernelChatCommand]
    H --> K[runKernelTestCommand]
    I --> L[createKernelForRunner]
    J --> L
    L --> M[buildKernelOptions]
    M --> N[createKernel]
    I --> O[kernel.agent.send]
    J --> O
    O --> P{awaiting_approval?}
    P -->|yes| Q[kernel.agent.approve]
    P -->|no| R[renderKernelResult]
    K --> S[kernel.tools.execute]
```

关键节点：

- `parseArgs` 把第一个非 `--` 参数当作命令，其余参数分成 `args` 和 `flags`；`flags` 支持 `--key=value`、`--key value` 和裸 `--key`，重复 flag 会累积成数组。
- `createKernelForRunner` 先通过 `buildKernelOptions` 加载配置并构造内核选项，再调用 `createKernel` 创建内核；如果调用方没有显式提供 `onSensitiveNotice`，会注入 CLI 默认的敏感文件询问处理。
- `runKernelAgentCommand` 和 `runKernelChatCommand` 都会订阅 `kernel.session` 事件并交给 `createEventRenderer` 渲染到终端。
- `runKernelTestCommand` 不经过 agent 回合，而是直接构造 `test` 工具调用并交给 `kernel.tools.execute` 执行。

### 命令分派与参数解析

`parseArgs` 的逻辑：

- 第一个参数是命令名，余下依次扫描。
- 不以 `--` 开头的值放入 `args`。
- `--key=value` 直接拆成 `key` 和 `value`。
- `--key value` 形式会消费下一个非 `--` 参数作为值。
- 裸 `--key` 的值为 `true`。
- 同一个 key 出现多次时，`appendFlag` 会把值累积成数组。

公共选项由 `commonOptions` 生成：

- `stream`：默认 `true`，`--no-stream` 关闭。
- `maxFiles`：默认 `400`。
- `maxBytes`：默认 `60000`。

语义上下文选项由 `semanticOverrideFromFlags` 生成：

- `--include-method-hints`：启用语义上下文并包含方法调用提示。
- `--semantic-context`：仅启用符号级语义上下文。
- 该选项通过 `createKernelOptions.context.semantic` 传入内核构造。

### 单轮命令：ask / edit

- `ask` 把 `args` 拼接成 prompt，默认 `autonomy: "gated"`，然后调用 `runKernelAgentCommand`。
- `edit` 会用 `buildEditPrompt` 构造编辑请求；`--dry-run` 会在 prompt 后附加“只预览 diff、不应用修改”的约束；`--file` 可以多次传入以提供相关文件提示。
- `edit` 的自治度是：
  - `--yes` 时使用 `"gated"`；
  - 默认使用 `"supervised"`，即需要人工确认。

`runKernelAgentCommand` 在发送前订阅内核会话事件，发送后进入 `resolveApprovals` 审批循环。最终即使发生中断，也会保证退订事件。

### 聊天命令：chat

`runKernelChatCommand` 的行为分两种：

- 如果带初始 prompt，则先以 `autonomy: "read-only"`、空 `history` 发送一轮，并进入审批循环。
- 如果无 prompt，则进入 `runChatRepl` 交互式 REPL。

REPL 的内部状态：

- `mode`：`read-only`、`gated`、`auto` 三档，可由 `/mode` 切换，也可通过 `/mode <值>` 直接指定。
- `history`：保存用户和助手消息，最多保留最近 20 条。
- `/clear` 清空历史，`/history` 显示回合数和事件数，`/exit` 退出。
- `/recovery` 支持无参数查看恢复报告和待恢复项，也支持 `cancel`、`clear` 等操作（usage 中声明支持 `resume`）。

每轮普通输入都会以当前 `mode` 作为 `autonomy` 发送，并通过 `resolveApprovals` 处理审批；只有状态为 `complete` 时才会把对话写入历史。

### 审批流程

`resolveApprovals` 是 CLI 侧审批状态机驱动：

1. 渲染当前结果。
2. 只要 `result.status === "awaiting_approval"` 且存在 `approval.id`：
   - 调用 `promptApproval` 询问用户。
   - `isApprovalYes` 接受 `y`、`yes`、`approve`、`allow`。
   - 调用 `kernel.agent.approve(id, decision)` 继续执行。
3. 再次渲染返回结果，循环直到不再是等待审批状态。

默认的 `promptApproval` 使用 `node:readline/promises` 输出 `Approve <id>? y/N`，并读取终端输入。

### 中断处理

`withTurnInterrupt` 统一包裹内核调用：

- 首次 SIGINT 只设置 `requested = true`，调用 `kernel.agent.interrupt?.()`，并提示当前回合已请求中断。
- 如果内核调用抛出 `INTERRUPTED`、`InterruptedError` 或 `AbortError`，且确实请求过中断，则返回 `{ status: "interrupted", content: "Turn interrupted" }`。
- 若没有请求过中断，则异常继续向上抛出。

### 测试命令

`runKernelTestCommand` 构建一个 `test` 工具调用：

- `name: "test"`
- `source: "cli"`
- `requestedByStepId: "cli:test"`
- `autonomy: "auto"`
- `turnId: "cli:test"`

执行后输出结果文本；如果结果为 `error` 或 `denied`，退出码设为 1；如果 `metadata.exit_code` 非空且非 0，则透传该退出码。

### 边界条件

- 未知命令直接抛出 `未知命令 "<command>"`。
- `ask` 和 `edit` 缺少 prompt 时抛错；`search` 缺少关键词时抛错。
- `numberFlag` 只接受非负有限数字，否则抛 `--<key> 必须是非负数字`。
- `config show` 会对 `apiKey` 做脱敏，只显示前 6 位。
- `resume` 读取 `.deepseek-code/sessions.jsonl` 的最后 10 行；文件不存在时打印“还没有会话日志”。
- `test` 命令的错误状态会转换为进程退出码。
- 聊天 REPL 中，非 `complete` 的结果不会写入历史。

### 扩展点

- `runKernelAgentCommand`、`runKernelChatCommand`、`runKernelTestCommand` 都支持注入 `createKernelImpl`、`createKernelOptions`、`loadConfigImpl`，便于测试或复用。
- `write`、`promptApproval`、`askSensitive`、`onSigint` 都是可注入依赖，默认实现分别使用 `console.log` 和 readline。
- `createKernelForRunner` 尊重调用方已传入的 `onSensitiveNotice`；只有未传入时才注入 CLI 默认的敏感文件询问逻辑。
- `semanticOverrideFromFlags` 是独立的纯函数，方便后续扩展新的语义上下文开关。

Sources: [bin/inkstone.js](bin/inkstone.js#L1-L10), [src/cli.js](src/cli.js#L13-L63), [src/cli.js](src/cli.js#L65-L108), [src/cli.js](src/cli.js#L110-L160), [src/cli.js](src/cli.js#L162-L227), [src/cli.js](src/cli.js#L230-L272), [src/cli.js](src/cli.js#L274-L361), [src/apps/cli/kernel-runner.js](src/apps/cli/kernel-runner.js#L9-L39), [src/apps/cli/kernel-runner.js](src/apps/cli/kernel-runner.js#L41-L101), [src/apps/cli/kernel-runner.js](src/apps/cli/kernel-runner.js#L103-L174), [src/apps/cli/kernel-runner.js](src/apps/cli/kernel-runner.js#L176-L253), [src/apps/cli/kernel-runner.js](src/apps/cli/kernel-runner.js#L255-L307), [src/apps/cli/kernel-runner.js](src/apps/cli/kernel-runner.js#L310-L347), [src/apps/cli/kernel-runner.js](src/apps/cli/kernel-runner.js#L349-L383), [src/apps/kernel-options.js](src/apps/kernel-options.js#L1-L32)
