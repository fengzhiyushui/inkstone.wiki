# 前端内核装载 Hook

## 模块职责

`useKernel(dispatch)` 是 React 渲染进程与 Electron 主进程内核之间的唯一桥接 Hook，位于 `gui/src/hooks/useKernel.js`。它并不负责创建内核——内核实例由主进程的 `kernel-host` 创建（见 `gui/main.js`）——而是负责**在前端装载内核的通信与状态通道**，承担三项职责：

1. **订阅内核事件**：通过 preload 暴露的 `onKernelEvent` 订阅 `kernel:event` IPC 通道，将每个内核事件经 `eventToAction` 映射为 `event_received` action 后 dispatch 给工作台 reducer。
2. **首次装载（first-paint loads）**：挂载时串行执行 `buildInitialLoads()` 定义的 7 个单次 API 调用（偏好、检查点、用量、运行时状态、文件树、设置、项目列表），将结果映射为对应 action；再并行拉取分支列表与活动分支，合并为 `branches_loaded`。
3. **暴露操作包装器**：在 `useMemo` 中构造约 30 个异步方法（发送、审批、中断、设置、文件、变更、分支、回滚、项目/会话等），供 App 和各视图调用；每个方法内部统一处理错误并 dispatch `error_reported`。

纯映射逻辑被抽到 `kernel-loads.js`（`buildInitialLoads`、`branchesAction`、`eventToAction`、`errorToAction`），不依赖 React，可用 node:test 单独覆盖。

## 调用链

```mermaid
sequenceDiagram
    participant App as App.jsx
    participant HK as useKernel(dispatch)
    participant API as window.deepseek (preload)
    participant IPC as Electron 主进程
    participant RD as workbench reducer

    App->>HK: useKernel(dispatch)
    HK->>API: getApi()
    alt api == null（浏览器裸跑）
        HK->>RD: errorToAction("connection", ...)
    else
        HK->>API: onKernelEvent(cb)
        API-->>HK: 退订函数
        HK->>API: 串行执行 buildInitialLoads() 各方法
        loop 每个 load
            API-->>HK: 结果 / 异常
            HK->>RD: load.toAction(res) / errorToAction(call, err)
        end
        HK->>API: listBranches() + getActiveBranch()（并行）
        API-->>HK: 分支列表 + 活动分支
        HK->>RD: branchesAction(list, activeId)
        Note over IPC,HK: 运行期持续事件流
        IPC->>API: kernel:event
        API-->>HK: callback(event)
        HK->>RD: eventToAction(event)
    end
```

关键节点说明：

- `cancelled` 标志在清理函数中置位，防止组件卸载后异步结果仍 dispatch。
- 首次装载是**串行**的（按数组顺序逐个 `await`），保证偏好、设置等基础数据先于后续视图就绪；分支装载是**并行**的（`Promise.all`）。
- 单项 API 不存在（如浏览器降级场景）时 `continue` 跳过，不影响整体装载。
- App 侧还有两个派生效果：`kernel.refreshChanges()` 随 `changesTick` 变化刷新变更列表；`kernel.loadSessions()` 随 `currentProject` 变化加载会话（App.jsx L25-L26）。
- 用户发送消息时，App 先 dispatch `message_added` 做乐观 UI 更新，再调用 `kernel.send(text)` 进入内核执行（App.jsx L63）。

## 关键状态

`useKernel` 本身不持有 UI 状态，全部状态落在 `useWorkbench()` 的 reducer 中。Hook 通过 dispatch 驱动以下 action：

| Action 类型 | 来源 | 装载的字段 |
|---|---|---|
| `preferences_loaded` | `getPreferences` | 主题、语言、侧栏折叠、状态栏形态等偏好 |
| `checkpoints_loaded` | `listCheckpoints` | 检查点列表 |
| `usage_loaded` | `getUsage` | token / 延迟用量 |
| `runtime_loaded` | `getState` | 编排器运行状态（默认 `{ current: "idle", channel: null }`） |
| `tree_loaded` | `listTree` | 工作区文件树 |
| `settings_loaded` | `getSettings` | 配置对象（取 `s.config`） |
| `projects_loaded` | `listProjects` | 项目列表 |
| `branches_loaded` | `listBranches` + `getActiveBranch` | 分支列表 + `activeBranchId`（默认 `"br_main"`） |
| `event_received` | 内核事件流 | 单个内核事件 |
| `error_reported` | 各调用失败 | `{ area, message }`，`area` 标记来源域名 |

分支活动 ID 兼容三种返回形态：`active.branch_id || active.id || active`，且仅当结果是字符串时才写入 `activeBranchId`。

## 主要文件

| 文件 | 职责 |
|---|---|
| `gui/src/hooks/useKernel.js` | Hook 主体：事件订阅、首次装载、操作包装器 |
| `gui/src/hooks/kernel-loads.js` | 纯映射：事件/错误/装载结果 → reducer action |
| `gui/src/hooks/useWorkbench.js` | `useReducer(applyWorkbenchAction, undefined, createInitialState)` |
| `gui/src/lib/api.js` | `getApi()` 返回 `window.deepseek` 或 null |
| `gui/preload.js` | contextBridge 暴露 `window.deepseek`，每个方法映射到 `ipcRenderer.invoke` |
| `gui/main.js` | IPC 通道白名单（`IPC_CHANNELS`），未登记通道启动即抛错 |
| `gui/src/App.jsx` | 消费 `kernel` 对象，组织视图与全局快捷键 |

## 边界条件

1. **无 bridge**：浏览器裸跑时 `getApi()` 返回 null，Hook 立即 dispatch `errorToAction("connection", new Error("GUI bridge unavailable (running without Electron)"))`，UI 显示断连但不崩溃。
2. **API 缺失**：`typeof api[load.call] !== "function"` 时跳过该项装载；包装器同样用可选链 `api?.method` 保护。
3. **卸载竞态**：`cancelled` 标志在清理函数中置位；`onKernelEvent` 返回的退订函数同时被调用，双向防泄漏。
4. **分支 ID 格式不定**：兼容 `branch_id` / `id` / 裸字符串三种返回；非字符串则回落 `null`，reducer 兜底 `"br_main"`。
5. **敏感文件提醒走独立通道**：`respondSensitive` 调用 `sensitive:respond` IPC，注释明确“非审批”——不经权限引擎、不进审批缓存，与 `approve` 通道隔离。
6. **项目操作失败静默**：`switchProject` 在 `.catch` 中保持视图不变（错误已进 `errors`），由调用方决定是否继续。
7. **保存文件前置条件**：`saveFile` 要求在 `state.openFiles` 中找到对应文件，否则直接返回；无 bridge 时 dispatch `writeFile` 错误。
8. **目录选择取消**：`pickProjectFolder` 返回 `{ canceled: true }` 时返回 null，调用方（如 `onOpenFolder`）静默处理。
9. **项目增删后刷新**：`addProject` / `removeProject` 成功后重新调用 `listProjects` 并 dispatch `projects_loaded`，保证列表与主进程一致。

## 扩展点

1. **新增首屏装载**：在 `buildInitialLoads()` 数组中追加 `{ call: "apiMethod", toAction: (res) => ({ type: "xxx_loaded", ... }) }` 即可，Hook 自动串行执行，无需改动 Hook 本体。
2. **新增操作包装器**：在 `useKernel` 的 `useMemo` 返回值中增加方法，沿用“调用 API → 错误转 `errorToAction` → 成功 dispatch action”的统一模式。
3. **新增内核事件类型**：内核事件统一走 `eventToAction` → `event_received`，reducer 内按 `event.type` 分发即可，Hook 无需改动。
4. **新增 IPC 通道**：必须同时在 `gui/main.js` 的 `IPC_CHANNELS` 白名单登记、`gui/preload.js` 暴露方法，否则启动即抛错，从机制上防止漏登记。

Sources: [gui/src/hooks/useKernel.js](gui/src/hooks/useKernel.js#L1-L230) · [gui/src/hooks/kernel-loads.js](gui/src/hooks/kernel-loads.js#L1-L35) · [gui/src/hooks/useWorkbench.js](gui/src/hooks/useWorkbench.js#L1-L7) · [gui/src/lib/api.js](gui/src/lib/api.js#L1-L5) · [gui/preload.js](gui/preload.js#L1-L52) · [gui/src/App.jsx](gui/src/App.jsx#L17-L66) · [gui/main.js](gui/main.js#L14-L30)
