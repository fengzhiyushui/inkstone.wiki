# 隔离 Worker 执行

## 概述

多任务编排的 C3 批处理并行路径中，每个子任务都在独立的 ISO 工作区中运行 Worker，避免直接污染主工作区。核心由 `createIsoWorkerRunner` 构建的 `runIsolatedWorker` 负责：创建隔离目录、复制工作区、注入工具平面与运行时、执行 Worker、评审并计算实际变更；`runBatched` 在合并前做写范围与重叠校验，并在 `finally` 中删除临时目录；若进程崩溃，`sweepOrphans` 兜底清扫孤儿目录。

## 模块职责

- `iso-worker-runner.js`：`createIsoWorkerRunner` 工厂接收 `root`、`buildToolPlane`、`createRuntime`、`makeContextSnapshot`、`makeReviewer` 等依赖，返回 `runIsolatedWorker({ subtask, runId })`。该函数完成隔离目录创建、工作区复制、基线哈希、运行时覆盖、Worker 发送、评审和差异计算；任何异常都返回 `{ st, error, isoRoot }`，把清理责任交给调用方。
- `iso-workspace.js`：`createIso` 创建 `root/.deepseek-code/v2/orchestration/iso/<runId>/<subtaskId>`，并在 run 根目录写入 `.owner`（`{ pid, ts }`）供孤儿判定；`removeIso` 带 3 次重试与退避删除目录；`sweepOrphans` 扫描所有 run 目录，删除 stale 或属于当前进程的旧 run。
- `workspace-snapshot.js`：`fsCopyWorkspace` 将主工作区复制到 iso 目录，跳过 `.git`、`node_modules`、`.deepseek-code`，并受 `maxCopyFiles` 限制；`hashTree` 生成相对路径到 sha256 的清单；`changedPaths` 对比基线与当前清单，输出 `added/deleted/modified`。
- `worker-factory.js`：按 `subtask.tool_profile` 过滤工具 schema；隔离 Worker 同样通过 `filterToolSchemas(plane.toolRegistry.toDeepSeekTools(), subtask.tool_profile)` 限定可用工具。
- `dispatch-loop.js`（batched 路径）：当 `maxParallelWorkers > 1` 且注入了 `toBatches` 与 `runIsolatedWorker` 时，对大小 >1 的批次并发调用隔离 Worker；随后 `settleWorker` 校验实际写入范围与跨 Worker 重叠，通过后调用 `mergeSubtask`；每个副本在 `finally` 中执行 `removeIso`，批次结束再 `cleanupRun(runDir)`。

## 调用链

1. 编排器调用 `runDispatchLoop`，满足并行条件后进入 `runBatched`。
2. `runBatched` 生成 `runId`（`run_<subtask ids>` 截断 80 字符），并通过 `toBatches` 分批。
3. 对长度大于 1 的批次，使用 `Promise.all` 并发执行 `runIsolatedWorker`。
4. `runIsolatedWorker` 内部顺序：
   `createIso` → `fsCopyWorkspace` → `hashTree`（基线）→ `buildToolPlane` → `createRuntime`（覆盖 `projectRoot`、`executeTool`、`toolSchemas`）→ `worker.send(isoWorkerPrompt, { autonomy: "auto" })` → 仅当 `wres.status === "complete"` 时执行 `makeReviewer(isoRoot).review(subtask, wres)` → `changedPaths(hashTree(isoRoot), baseManifest)`。
5. `runBatched` 按 `st.id` 对结果排序，然后 `settleWorker` 检查错误、状态、评审结果、实际写范围与跨 Worker 重叠；通过后 `mergeSubtask`。
6. 每个结果最终在 `finally` 中 `removeIso(r.isoRoot)`；批次结束或预算超限时 `cleanupRun(runDir)`。
7. 若进程崩溃，下次启动/恢复时 `sweepOrphans` 清理陈旧孤儿目录。

## 关键状态与数据结构

| 状态/对象 | 产生位置 | 说明 |
| --- | --- | --- |
| `isoRoot` | `createIso` | 每个子任务独享的临时目录，也是 Worker 输出发生的根目录 |
| `runDir` | 由 `isoRoot` 推导 | 某个 run 的所有 isoRoot 的父目录，存放 `.owner` |
| `.owner` | `createIso` | `{ pid, ts }`，由首个子任务以 `wx` 标志写入，后续并发创建忽略 |
| `baseManifest` | `hashTree(isoRoot)` | 复制完成后的基线文件哈希，用于差异计算 |
| `wres` | `worker.send` | Worker 返回结果，`status` 可为 `complete` 或其它 |
| `verdict` | `makeReviewer.review` | 评审结果，默认 `{ pass: false, ... }`；只有 complete 后才会更新 |
| `actual` | `changedPaths` | `{ added, deleted, modified }` 三个排序数组 |
| 返回协议 | `runIsolatedWorker` | 无论成败都返回包含 `isoRoot` 的对象，保证调用方能统一清理 |

## 边界条件

- 复制截断：`fsCopyWorkspace` 达到 `maxCopyFiles` 会设置 `truncated`，`runIsolatedWorker` 抛出 `COPY_TOO_BIG` 并被捕获，返回 `{ st, error, isoRoot }`，调用方仍会清理 iso 目录（测试覆盖此路径）。
- 非 complete 的 Worker 结果不进入评审，默认 verdict 不通过，`settleWorker` 直接标记失败。
- 评审不通过时，即使 Worker 已写入文件，也不会合并，最终仍删除临时目录。
- 实际写范围失控：`settleWorker` 用 `withinScope(actualPaths(r.actual), r.st.context_scope?.files || [])` 检测声明范围之外写入并拒绝。
- 跨 Worker 实际重叠：即使声明的 scope 不重叠，也会用 `overlaps` 检查实际路径重叠，形成双重防御。
- 清理失败：`removeIso` 重试 3 次（50/150/450ms 退避）后仍失败返回 false，调用方 catch 忽略并记录警告；`.owner` 可让 `sweepOrphans` 后续兜底。
- 孤儿清扫安全：`sweepOrphans` 只移除 stale（超过 `ttlMs` 默认 1 小时）或 `owner.pid === process.pid` 的 run，不触碰其他存活进程的新鲜 run；`.owner` 缺失或损坏视为 stale。
- batch length 1 时不创建隔离副本，直接在主工作区执行，避免不必要的复制与清理负担。

## 孤儿进程与临时目录清理

- 正常路径：每个隔离副本运行完成后，`runBatched` 在 `finally` 中调用 `removeIso(isoRoot)`；整个 run 的批次结束后 `cleanupRun(runDir)` 删除 run 目录和 `.owner`，实现“零残留”。
- 崩溃路径：若进程在任意阶段退出，残留目录可通过 `.owner` 中的 `pid` 和 `ts` 识别；`sweepOrphans({ root, ttlMs, pid })` 会在未来启动/恢复时扫描并删除过期目录或本进程旧目录。

## 扩展点

- 依赖注入：`createIsoWorkerRunner` 可注入自定义 `buildToolPlane`、`createRuntime`、`makeContextSnapshot`、`makeReviewer`，用于替换工具平面、运行时和评审策略。
- 复制限制：`maxCopyFiles` 可调，控制复制规模与哈希规模。
- 工具画像：`TOOL_PROFILES` 可扩展，`filterToolSchemas` 对未知 profile 回退 `readonly`，隔离 Worker 的工具能力随画像收敛。
- 清理参数：`removeIso` 的 `retries/backoffMs`、`sweepOrphans` 的 `ttlMs/pid` 都可参数化。
- 并行开关：隔离并行路径仅在 `maxParallelWorkers > 1 && toBatches && runIsolatedWorker` 同时满足时启用，调用方可以退回顺序路径。
- 合并策略：`mergeSubtask` 通过参数注入，隔离 Worker 只负责产生副本结果，不关心合并细节。

## 时序图

```mermaid
sequenceDiagram
    participant DL as dispatch-loop (runBatched)
    participant RW as runIsolatedWorker
    participant IW as iso-workspace
    participant WS as workspace-snapshot
    participant TP as tool plane
    participant RT as runtime worker
    participant RV as reviewer

    DL->>RW: runIsolatedWorker({ subtask, runId })
    RW->>IW: createIso(root, runId, subtask.id)
    IW-->>RW: isoRoot
    RW->>WS: fsCopyWorkspace(root, isoRoot, { maxCopyFiles })
    WS-->>RW: { copied, truncated }
    Note over RW: 若 truncated 则抛 COPY_TOO_BIG，直接返回 { st, error, isoRoot }
    RW->>WS: hashTree(isoRoot)
    WS-->>RW: baseManifest
    RW->>TP: buildToolPlane(isoRoot, planeDeps)
    TP-->>RW: plane (execute, toolRegistry)
    RW->>RT: createRuntime(overrides)
    RT-->>RW: worker
    RW->>RT: worker.send(isoWorkerPrompt, { autonomy: "auto" })
    RT-->>RW: wres
    alt wres.status === "complete"
        RW->>RV: makeReviewer(isoRoot).review(subtask, wres)
        RV-->>RW: verdict
    end
    RW->>WS: changedPaths(hashTree(isoRoot), baseManifest)
    WS-->>RW: actual
    RW-->>DL: { st, wres, verdict, actual, isoRoot, baseManifest }
    DL->>DL: settleWorker (范围/重叠校验 + mergeSubtask)
    DL->>IW: removeIso(isoRoot)
    Note over IW: 每个 isoRoot 在 finally 中清理；批次结束 cleanupRun(runDir)
```

图后关键节点：

- `createIso` 写入 `.owner`，为孤儿清扫留下依据。
- `fsCopyWorkspace` 若 `truncated` 会立即返回错误，但 `isoRoot` 仍在返回对象中，保证清理责任不丢。
- `createRuntime(overrides)` 将 `projectRoot` 指向 `isoRoot`、`executeTool` 指向隔离工具平面、`toolSchemas` 按 `tool_profile` 过滤，这是“隔离”的核心。
- 评审只对 `complete` 结果执行；未完成时 verdict 保持默认不通过，但 `changedPaths` 仍会计算实际变更，供 `settleWorker` 在合并前拒绝。
- `settleWorker` 在 `mergeSubtask` 前做写范围与重叠校验，最后 `removeIso` 在 finally 中执行，保证即使合并失败也会清理。

Sources: [src/core/orchestration/iso-worker-runner.js](src/core/orchestration/iso-worker-runner.js#L1-L41)  
Sources: [src/core/orchestration/iso-workspace.js](src/core/orchestration/iso-workspace.js#L1-L49)  
Sources: [src/core/orchestration/workspace-snapshot.js](src/core/orchestration/workspace-snapshot.js#L1-L56)  
Sources: [src/core/orchestration/worker-factory.js](src/core/orchestration/worker-factory.js#L1-L17)  
Sources: [src/core/orchestration/dispatch-loop.js](src/core/orchestration/dispatch-loop.js#L1-L158)  
Sources: [tests/core/orchestration/iso-worker-runner.test.js](tests/core/orchestration/iso-worker-runner.test.js#L1-L44)
