## Shell 与命令执行策略

### 运行机制

当模型请求执行 shell 命令时，工具执行层会把请求参数交给 `normalizeShellParams` 做严格结构化校验：命令必须是 `argv` 数组，不能是字符串，否则直接抛错。这一步从入口上杜绝了 shell 拼接注入，因为后续真正启动子进程时 `shell: false`，不会经过 `/bin/sh -c` 或 `cmd /C` 解释字符串。

通过校验后，`runProcess` 会先调用 `classifyCommand(argv)` 做命令级分类。分类结果有三档：

- `forbidden`：直接拒绝，不启动进程，返回 `spawn error` 结果。
- `dangerous`：**不会在 `runProcess` 中拦截**，而是放行给上层审批流程处理。这是刻意设计——注释明确了“dangerous 属审批层职责”，如果在这里拦截，会打断 test 工具对 shell 的包装嵌套回路。
- `safe`：正常执行。

因此，`runProcess` 的“兜底拦截”只覆盖 `forbidden` 命令。完整的安全决策链是：**工具执行层 → 权限引擎/审批层（可消费 `classifyCommand` 结果）→ `runProcess`（最后防线）**。

进程启动后，`runProcess` 收集 `stdout`/`stderr`，在超时（默认 30s，上限 120s）后强制 `child.kill()`，最终输出经过 `limitOutput` 截断为最多 32000 字符，并附加 `stdout_truncated`/`stderr_truncated` 标记以及 `exit_code`、`signal` 等元数据，统一包装成工具结果结构。

```mermaid
flowchart TD
    A[工具调用参数 raw] --> B[normalizeShellParams]
    B -- 非法/字符串 cmd --> B1[抛错]
    B -- 合法 argv --> C[runProcess]
    C --> D[classifyCommand]
    D -- forbidden --> E[直接返回 spawn error]
    D -- dangerous --> F[放行到 spawn]
    D -- safe --> F
    F --> G[spawn argv[0], shell:false]
    G --> H[收集 stdout/stderr]
    H --> I{超时?}
    I -- 是 --> J[child.kill]
    I -- 否 --> K[child close]
    J --> L[limitOutput 截断]
    K --> L
    L --> M[统一结果结构]
```

图的关键节点说明：

- `normalizeShellParams` 不是安全过滤器，而是结构校验器；它强制 `argv` 数组，是后续安全策略能够生效的前提。
- `classifyCommand` 是纯函数，不产生副作用，既可以被 `runProcess` 调用，也可以被权限引擎、审批层独立复用。
- 只有 `forbidden` 在 `runProcess` 内被硬拦截；`dangerous` 需要上层审批决定，这是模块边界，修改时不要随意移动这条线。

### 文件职责与协作

#### `src/security/command-policy.js` — 命令分类器

纯函数模块，零依赖，不抛异常。核心导出 `classifyCommand(argv)`，返回 `"safe" | "dangerous" | "forbidden"`。

分类规则硬编码在模块内，刻意不开放用户配置，防止配置绕过：

- `FORBIDDEN_COMMANDS`：`format`、`diskpart`、`bcdedit`、`dd`，以及任何 `mkfs*` 前缀命令。
- `DANGEROUS_COMMANDS`：包括删除类（`rm`、`del`）、系统管理类（`shutdown`、`reg`、`sc`）、下载类（`curl`、`wget`）、各类 shell（`bash`、`cmd`、`powershell` 等）。
- 解释器执行参数：`node -e`、`python -c`、`ruby -e`、`perl -e` 等识别为 dangerous。
- `npm publish`、`git push` 带危险 flags（`--force`、`--delete`、短选项打包 `-f`/`-d`）识别为 dangerous。

命令名归一化处理了 Win32 路径尾部点/空白、扩展名剥离，避免 `cmd.`、`cmd.exe` 绕过规则。

#### `src/security/shell-policy.js` — 参数规范化与进程执行包装

提供四个导出：

- `normalizeShellParams(raw)`：校验并规范 `argv`、`cwd`、`timeout_ms`，强制 `shell: false`。
- `limitOutput(text, maxChars)`：截断输出到指定字符数，并返回截断标记和原始长度。
- `buildChildEnv(baseEnv, { allowExtra })`：用白名单过滤环境变量，默认只保留 PATH、HOME、TEMP 等系统基础变量，额外变量必须显式传入 `allowExtra`。
- `runProcess(argv, options)`：实际启动子进程，负责超时、输出收集和结果包装。

#### 协作关系

`shell-policy.js` 是执行层，`command-policy.js` 是策略判定层。`runProcess` 调用 `classifyCommand` 作为执行前的最后一道闸门；而其他模块（如权限引擎、审批缓存）也可以依赖 `classifyCommand` 做前置决策。二者通过 `argv` 数组解耦：`command-policy` 不关心参数从哪来，`shell-policy` 不关心策略如何生成。

### 关键状态

- `classifyCommand` 的三个返回值构成命令分类状态机：`safe` 直接放行，`dangerous` 走审批，`forbidden` 拒绝。审批层可以进一步把 `dangerous` 转成“允许本次执行”或“拒绝”，但本模块不保存该状态。
- `runProcess` 内部 `settled` 标志保证结果只 resolve 一次，避免超时 kill 和 close 事件重复触发。
- `limitOutput` 的 `truncated` 标记会写入结果 metadata，调用方可以感知输出是否被截断。

### 边界条件

- `normalizeShellParams` 明确拒绝字符串格式的 `cmd`，这是安全底线，不能为了兼容旧调用而放开。
- `timeout_ms` 被限制在 `[30000, 120000]`，传 0 或负数都会回落到默认 30000，超过 120000 会被钳制到 120000。
- `classifyCommand` 对非法输入（非数组、空数组、含非字符串）防御性返回 `"dangerous"`，宁可误判也不放行。
- `matchesFlag` 处理了 `--flag=value` 形式，防止 `node --eval=...` 绕过。
- `normalizeCommandName` 对 Windows 的可执行文件扩展名（`.exe`、`.cmd`、`.bat`、`.com`）统一剥离，且会剥掉命令名尾部的点与空白，避免 `cmd.` 这种 Win32 启动别名绕过。
- 环境变量白名单按大小写不敏感匹配（如 `Path` vs `PATH`），但保留原变量名输出，避免 Windows/Linux 差异导致环境丢失。

### 扩展点

- 新增危险命令：在 `DANGEROUS_COMMANDS` 或 `FORBIDDEN_COMMANDS` 集合中添加即可，但要注意 `normalizeCommandName` 的归一化规则，否则扩展可能被绕过。
- 新增解释器 eval 参数：在 `INTERPRETER_EVAL_FLAGS` 中为对应命令添加 flag 列表。
- 允许子进程使用额外环境变量：调用 `runProcess` 时通过 `buildChildEnv` 的 `allowExtra` 显式传入，不要修改默认白名单。
- 调整输出上限或超时：`limitOutput` 的 `maxChars`、`runProcess` 的 `timeoutMs` 都是参数，但 `timeout_ms` 在 `normalizeShellParams` 中已钳制，直接调用 `runProcess` 时仍可自定义。
- 如果未来需要把 `dangerous` 也变成硬拦截，可以修改 `runProcess` 中的分类分支；但这会改变审批语义，应同步调整上层审批流程。

### 限制说明

现有代码片段只覆盖命令级策略和进程执行包装，未包含审批层如何消费 `dangerous` 结果、权限引擎如何调用 `classifyCommand` 的具体逻辑。如果修改审批相关行为，需要结合权限引擎、工具执行器的代码进一步确认调用链。本页面仅基于 `command-policy.js` 和 `shell-policy.js` 解释现有实现。

Sources: [src/security/command-policy.js](src/security/command-policy.js#L1-L55), [src/security/shell-policy.js](src/security/shell-policy.js#L1-L134)
