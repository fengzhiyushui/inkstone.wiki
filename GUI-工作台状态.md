# GUI 工作台状态

GUI 工作台状态是 React 前端所有可交互区域的“单一事实来源”。它由 `workbench-state.js` 提供纯 reducer 与初始状态，配合若干只读派生模块，把内核事件流转换为组件可消费的视图模型：agent 卡片、文件树、会话分组、面板布局、指标数据和偏好设置。

## 模块职责

### 1. 状态中枢：`workbench-state.js`

核心文件，导出：

- `createInitialState()`：构造完整初始状态。
- `applyWorkbenchAction(state, action)`：纯 reducer，所有工作台状态变更都通过 action 驱动。
- `metricsFromUsage(usage)`：把内核用量转换为界面指标。
- `targetFromCheckpoint`、`shortId`、`formatRewindStatus` 等辅助函数。

状态按 domain 划分为：

| 域 | 关键字段 |
|---|---|
| 视图与布局 | `view`、`railMode`、`railView`、`inspectorMode`、`contextCollapsed`、`railCollapsed` |
| 文件树与编辑器 | `fileTree`、`openFiles`、`activeFile`、`dirty`、`cursor` |
| 会话与项目 | `sessions`、`projects`、`currentProject` |
| 活动流与派生卡片 | `activity`、`approval`、`sensitiveNotice` |
| 指标与运行时 | `usage`、`metrics`、`runtime`、`statusChannel` |
| 设置与偏好 | `config`、`theme`、`language`、`statusDisplay` |
| 分支与回滚 | `branches`、`checkpoints`、`rewindPreview`、`rewindResult` |
| 错误与降级 | `degraded`、`errors`、`loading` |

`applyWorkbenchAction` 对每种 action 做纯函数式更新，不修改原状态；并大量使用 `normalize` 保证非法输入回退到合法默认值。

### 2. Agent 卡片：`agent-cards.js`

`deriveAgentCards(activity)` 把 `activity` 事件流折叠成 agent 面板卡片：

- tool 卡：`tool:call` 创建，`tool:result` 更新状态为 `ok` / `error`。
- diff 卡：`file:diff_applied` / `file:diff_preview` 生成，包含文件数、增删行数。
- plan 卡：汇总 `orchestration:planned`、`round_started`、`subtask_started`、`subtask_reviewed`。
- orchestration 卡：`orchestration:completed` 汇总轮次、成功/失败数。
- approval 卡：`approval:requested` 创建，`approval:resolved` 回填决策。
- test 卡：`verification:result` 生成通过/失败状态。

卡片内部用 `toolIndex`、`subtaskIndex` 跟踪工具调用与子任务状态，事件字段统一走共享的 `describeEvent`，避免每个 UI 组件重复解析字段。

### 3. 文件树：`file-tree.js`

`buildTree(paths)` 接收扁平 posix 相对路径列表，构建嵌套目录树：

- 目录排在文件前，组内按字母序排序。
- 返回的树节点包含 `name`、`path`、`type`，目录额外带 `children`。
- 该模块是纯函数，配合 `tree_loaded` action 写入 `fileTree` 后由组件直接渲染。

### 4. 会话分组：`session-groups.js`

针对会话侧栏与首页最近会话的纯数据整形：

- `dayBucket`：按“今天 / 昨天 / 本周 / 更早”分桶。
- `sessionStamp`：生成相对时间戳，今天/昨天显示时分，本周显示星期序号，更早显示月-日。
- `groupSessionsByDate`：按日期分段，空段不返回。
- `filterProjectTree`：侧栏搜索，命中项目名/路径则整个项目保留，否则只保留命中的会话。
- `recentSessions`：跨项目取最新会话并附带项目名。

### 5. 面板布局与实时性：`layout.js`、`panels.js`

- `layoutForWidth(px)`：定义四栏 shell 的响应式断点：
  - `< 760px`：rail 变为底部 tab。
  - `< 1060px`：隐藏 chat 列。
  - `< 1340px`：隐藏 sidebar。
- `isLivePanel(region, state)`：区分真实状态与占位区域。`filetree`、`editor`、`terminal` 恒为占位；`toolcards` 只有在存在 activity 时才视为 live。

### 6. 指标、设置与状态归一

- `workbench-state.js` 的 `usage_loaded` 通过 `metricsFromUsage` 生成 `metrics`：`tokens`、`cacheRate`、`latency`、`requests`。
- `preferences_loaded` 一次性落盘主题、语言、railMode、状态显示、折叠状态。
- `settings_loaded` 只保存 `config.model` 与 `config.hasApiKey`，规避完整配置对象进入前端状态。
- `themes.js` 提供主题 token 列表，`settings-schema.js` 定义设置面板结构，`status-display.js` 负责状态显示字段归一。

## 调用链

内核事件经过 React Hook 分发，再进入纯 reducer，组件通过派生函数消费状态：

```mermaid
flowchart LR
    K[内核事件流] --> H[useKernel / useWorkbench]
    H -->|dispatch action| R[applyWorkbenchAction]
    R --> S[工作台状态]
    S --> D1[deriveAgentCards]
    S --> D2[buildTree]
    S --> D3[groupSessionsByDate / filterProjectTree]
    S --> D4[metricsFromUsage]
    S --> D5[layoutForWidth / isLivePanel]
    D1 --> C[React 组件]
    D2 --> C
    D3 --> C
    D4 --> C
    D5 --> C
```

关键节点：

- `useKernel` 是内核与 React 的桥梁，订阅会话事件后 dispatch 到工作台 reducer。
- `applyWorkbenchAction` 保持纯函数，保证状态可预测、可测试。
- 派生函数不写状态，只从 `activity`、`sessions`、`projects` 等原始数据生成 UI 需要的形态，方便复用与单测。

## 关键状态与事件处理

### 视图与导航

- `view` 支持七视图：`home`、`chat`、`projects`、`changes`、`mcp`、`plugins`、`settings`。
- `railMode` 支持 `chat`、`context`、`branches`、`timeline`、`settings`。
- `inspectorMode` 支持 `activity`、`approval`、`rewind`、`details`、`checkpoints`、`branch`。
- 切换项目时 `project_switched` 会把 `currentProject` 设置为项目根路径，并把 `view` 强制切到 `chat`。

### 文件打开 / 编辑 / 保存 / 关闭

`file_opened` 维护 `openFiles` 与 `activeFile`。若同一路径已打开，则保留旧 `original` 内容，仅更新新内容。`file_edited` 通过比较 `content` 与 `original` 计算 dirty 状态；`file_saved` 用保存内容同时更新 `content` 与 `original`；`file_closed` 若关闭的是当前活动文件，则回退到最后一个剩余文件或 `null`。

### 活动流与审批

- `event_received` 把事件追加到 `activity` 并截断最近 50 条。
- `approval:requested` 同时设置 `approval` 并切换到 `approval` 检查器。
- `gui:sensitive_notice` 独立写入 `sensitiveNotice`，不进入审批/检查器，保证敏感提醒以红色模态展示，而非普通审批。
- `agent:error` 等错误事件会把检查器切到 `details`。
- `approval_cleared` 只在当前检查器是 `approval` 时回到 `activity`。

### 指标与运行时

`usage_loaded` 填充 `usage` 并派生 `metrics`；`runtime_loaded` 记录 `runtime.current` 与 `runtime.channel`；`status_channel_changed` 单独记录状态通道。`error_reported` 会把 `degraded` 置为 `true`，记录最多 5 条错误，并清除对应 loading 状态。

## 边界条件

- 主题归一支持旧 `night` / `day` 映射到 token 主题 `sumi` / `latte`。
- 非法 `railMode` 回退 `chat`，非法 `view` 回退 `home`，非法 `inspectorMode` 回退 `activity`。
- 活动流只保留最近 50 条，错误只保留最近 5 条，避免无限增长。
- `file_opened` 必须存在 `path`，否则直接返回原状态。
- 关闭文件时若活动文件被关闭，自动回退到最后打开的剩余文件。
- `isLivePanel` 明确禁止让占位区域伪装成真实状态。

## 扩展点

- 新增视图：扩展 `VIEWS` 数组并在 reducer 中处理 `view_changed`。
- 新增 rail 模式：扩展 `RAIL_MODES` 与 `RAIL_VIEWS`。
- 新增检查器页签：扩展 `INSPECTOR_MODES`。
- 新增 token 主题：扩展 `THEMES` 与 `normalizeTheme` 映射。
- 新增内核事件展示：在 `agent-cards.js` 中增加事件分支，复用 `describeEvent` 字段归一。
- 新增派生状态：保持纯函数风格，从 `workbench-state` 中读取原始字段并输出组件视图模型，便于单测与复用。

Sources: [gui/src/state/workbench-state.js](gui/src/state/workbench-state.js#L1-L420)  
Sources: [gui/src/state/agent-cards.js](gui/src/state/agent-cards.js#L1-L84)  
Sources: [gui/src/state/file-tree.js](gui/src/state/file-tree.js#L1-L34)  
Sources: [gui/src/state/session-groups.js](gui/src/state/session-groups.js#L1-L87)  
Sources: [gui/src/state/layout.js](gui/src/state/layout.js#L1-L11)  
Sources: [gui/src/state/panels.js](gui/src/state/panels.js#L1-L13)
