# GUI 主界面与视图

## 概述

GUI 主界面是一个 React 单页应用壳。`main.jsx` 负责创建根节点并挂载 `App`；`App` 是全部视图的编排中心，通过 `useWorkbench` 获取全局状态与 `dispatch`，通过 `useKernel` 获取内核实例。界面采用“标题栏 + 侧边栏 + 主内容区”的经典 IDE 布局，主内容区由 `state.view` 决定渲染哪个视图。`SensitiveNoticeModal` 作为全窗模态覆盖在所有视图之上，用于处理敏感文件触碰提醒。

```mermaid
flowchart TD
    Main[main.jsx<br/>createRoot] --> App[App.jsx<br/>useWorkbench + useKernel]
    App --> TitleBar[TitleBar<br/>标题 / 主题 / 语言 / 菜单]
    App --> Rail[Rail<br/>侧边栏导航与项目会话]
    App --> Pane[main.pane<br/>按 state.view 切换]
    Pane --> Home[HomeView<br/>欢迎首页]
    Pane --> Chat[ChatView<br/>消息流与会话]
    Pane --> Sec[ProjectsView / ChangesView<br/>McpView / PluginsView]
    Pane --> Settings[Settings<br/>设置页]
    Home --> Composer[Composer<br/>输入胶囊]
    Chat --> Composer
    Chat --> Cards[Plan / Tool / Diff / Approval<br/>Orchestration / Test 事件卡]
    App --> Sensitive[SensitiveNoticeModal<br/>全窗敏感提醒]
```

关键节点：

- `App` 是唯一持有 `kernel` 与全局 `state` 的容器，所有跨视图操作都通过它下发。
- `Rail` 与 `main.pane` 并列；设置页打开时 `Rail` 隐藏，`shell` 增加 `shell-settings` 类，实现全窗设置。
- `HomeView` 与 `ChatView` 共用 `Composer` 和 `statusLine`，保证输入与状态展示一致。

## 模块职责

### 应用壳 `App.jsx`

- 初始化 `state`、`dispatch`、`kernel`，并基于 `state.language` 创建翻译函数 `t`。
- 设置全局副作用：根据 `state.theme` 更新 `document.documentElement` 的 `theme` 属性；根据 `state.language` 更新 `lang`；在 `changesTick` 变化时刷新变更；在项目切换时加载会话。
- 定义视图切换 `setView`：进入 `settings` 前记住来源视图，关闭后返回原视图。
- 定义项目切换、打开文件夹、新建会话等回调，统一调用 `kernel` 对应方法，再通过 `dispatch` 更新状态。
- 定义 `actions`：`send`、`approve`、`interrupt`，分别封装发送消息、审批决定、中断执行。
- 定义主题、语言、侧边栏的切换逻辑，并通过 `kernel.setPreferences` 持久化用户偏好。
- 注册全局快捷键：`Ctrl/⌘+N` 新建会话，`Ctrl/⌘+B` 收放侧栏。
- 构造 `statusLine`，把状态展示、用量、模型、主题、语言、回合耗时、变更数以及相关操作统一提供给首页与会话视图。
- 按 `state.view` 渲染 `HomeView`、`ChatView`、`ProjectsView`、`ChangesView`、`McpView`、`PluginsView`、`Settings` 之一。
- 渲染 `SensitiveNoticeModal`，用户响应后调用 `kernel.respondSensitive` 并清除通知。

### 标题栏 `TitleBar`

从使用点看，`App` 向 `TitleBar` 传入 `t`、`language`、`theme`、`title="Inkstone"`、`railView`、`onToggleTheme`、`onToggleLang` 和 `menuActions`。它的职责是展示应用标题、当前视图状态，并提供主题切换、语言切换与菜单操作入口。`menuActions` 包含首页、设置、主题、语言、关于等跳转动作。

### 侧边栏 `Rail`

- 顶部为品牌区、新会话入口、搜索框和固定功能导航区。
- 功能导航项包含 `home`、`projects`、`changes`、`mcp`、`plugins`，其中 `projects` 和 `changes` 会显示数量徽标。
- 中部按项目分区展示会话，使用 `filterProjectTree` 过滤树，并按“今天 / 昨天 / 本周 / 更早”分组。
- 底部提供“独立对话”列表和用户/设置入口。
- 支持折叠为 52px 图标轨，折叠状态由 `state.railCollapsed` 控制并持久化。
- 搜索框同时过滤项目与会话；项目分区、独立对话分区和单个项目分区都支持本地折叠。

### 主页 `HomeView`

- 根据当前小时展示不同问候语。
- 展示主输入胶囊 `Composer`。
- 四张快捷卡：`bug`、`feature`、`read`、`changes`。前三个点击后只把任务模板写入草稿，不直接发送；`changes` 直接跳转到变更视图。
- 展示最近会话列表，使用 `recentSessions` 取最多 3 个，点击后切换项目并进入聊天，若项目不存在则直接进入聊天空态。

### 会话视图 `ChatView`

- 顶部标题栏显示会话标题、当前项目名、自治模式、模型名、变更入口和设置入口。
- 消息流渲染用户消息与 agent 消息，同时通过 `deriveAgentCards(state.activity)` 派生出事件卡列表。
- 事件卡类型：
  - `plan`：计划卡，展示子任务进度。
  - `tool`：工具卡，展示工具名与运行/成功/错误状态。
  - `diff`：变更卡，展示文件增删统计，可打开差异视图。
  - `approval`：审批卡，展示待审批命令，提供 approve/deny 按钮。
  - `orchestration`：编排卡，展示多任务编排轮次与子步骤进度。
  - `test`：验证卡，展示验证通过或失败状态。
- 没有消息且没有卡片时显示空状态提示。

### 输入胶囊 `Composer`

- 由 `HomeView` 和 `ChatView` 共用。
- 接收 `draft`、`setDraft`、`onSend`、`onInterrupt`、`busy`、`model`、`autonomy`、`statusLine` 等 props。
- 在首页使用 `flat` 样式，在聊天视图使用常规样式。
- 负责把用户文本交给上层 `send`，并提供中断按钮。

### 敏感提醒模态 `SensitiveNoticeModal`

- 全窗模态，渲染在 `div.ide` 最末尾，压在普通视图之上。
- 收到 `state.sensitiveNotice` 后展示提醒，用户选择放行或拒绝时回调 `kernel.respondSensitive(requestId, allowed)`，并清除本地通知状态。

## 调用链

```mermaid
sequenceDiagram
    participant U as 用户
    participant C as Composer
    participant A as App actions
    participant K as kernel
    participant W as useWorkbench/useKernel
    U->>C: 输入文本并发送
    C->>A: onSend(text)
    A->>A: dispatch message_added
    A->>K: kernel.send(text)
    K-->>W: 事件流
    W-->>A: 更新 workbench state
    A-->>U: 重新渲染 Home/Chat
```

关键节点：

- `App.actions.send` 先同步插入用户消息到状态，再调用 `kernel.send`，保证界面立即回显。
- 内核产生的事件通过 `useKernel` 的订阅机制最终进入 workbench state，驱动消息流和事件卡更新。
- 审批与中断同样通过 `actions.approve` / `actions.interrupt` 直接调用内核方法，不经过消息发送路径。

## 关键状态

全局状态由 `useWorkbench` 管理，当前页面主要依赖：

- `state.view`：当前视图，可选 `home`、`chat`、`projects`、`changes`、`mcp`、`plugins`、`settings`。
- `state.railCollapsed`：侧边栏是否折叠。
- `state.theme`、`state.language`：主题与语言，影响 `App` 根节点属性和翻译。
- `state.currentProject`：当前项目根路径。
- `state.projects`、`state.sessions`：项目列表与会话分组，供侧边栏和首页最近会话使用。
- `state.messages`：当前会话的消息数组。
- `state.activity`：活动事件流，经 `deriveAgentCards` 派生事件卡。
- `state.runtime`：运行时状态，用于判定 `busy` 和展示自治模式。
- `state.changes`、`state.changesTick`：变更列表与刷新节拍。
- `state.statusDisplay`、`state.usage`：状态展示配置与 token 用量。
- `state.sensitiveNotice`：敏感文件审批通知。
- `state.activeBranchId`、`state.checkpoints`：分支与检查点信息，用于状态行。
- `state.config.model`：当前模型。

视图本地状态：

- `HomeView`：`draft` 草稿。
- `ChatView`：`draft` 草稿。
- `Rail`：`query` 搜索词、`newMenu` 新建菜单开合、`collapsedSections` 分区折叠、`closedProject` 项目分区折叠。

## 主要文件

- `gui/src/main.jsx`：React 根挂载，导入 Monaco 初始化和全局样式。
- `gui/src/App.jsx`：应用壳、视图路由、全局动作与偏好持久化。
- `gui/src/components/TitleBar.jsx`：标题栏。
- `gui/src/components/v4/Rail.jsx`：侧边栏。
- `gui/src/components/v4/HomeView.jsx`：欢迎首页。
- `gui/src/components/v4/ChatView.jsx`：聊天视图与事件卡。
- `gui/src/components/v4/Composer.jsx`：首页/聊天共用输入胶囊。
- `gui/src/components/v4/SensitiveNoticeModal.jsx`：敏感提醒模态。
- `gui/src/components/v4/SecondaryViews.jsx`：项目、变更、MCP、插件等次要视图容器。
- `gui/src/components/Settings/Settings.jsx`：设置页。

## 边界条件

- 设置页打开时，`Rail` 隐藏；关闭设置时通过 `returnRef` 回到来源视图，若来源也是设置则回退到 `home`。
- 切换项目时 `kernel.switchProject` 失败会静默捕获，错误已进入全局 `errors`，视图保持不跳转。
- “打开文件夹”取消选择时不做任何操作。
- 新建会话时，如果指定了不同的项目根，会先切换项目；如果未指定，则沿用当前项目并进入聊天。
- 首页最近会话的项目如果已从项目列表消失，点击后只进入聊天，不切换项目。
- 聊天视图在 `state.messages` 和事件卡均为空时显示空状态，避免空白界面。
- `busy` 判定只包含 `acting`、`thinking`、`verifying`、`repairing` 四个运行时阶段。
- 全局快捷键只在 `Ctrl` 或 `Meta` 按下时生效，并会 `preventDefault` 避免浏览器默认行为。
- 敏感提醒是应用级模态，不是审批卡，不进入检查器的审批分区。

## 扩展点

- 新增顶层视图：在 `App.jsx` 的 `main.pane` 条件渲染中加入新分支，并在 `Rail` 的 `fn` 数组中增加导航项。
- 新增事件卡类型：在 `ChatView` 的 `renderCard` 中增加 `case`，并实现对应卡片组件；卡片数据由 `deriveAgentCards` 生成，需同步扩展派生逻辑。
- 新增首页快捷卡：在 `HomeView` 的 `QUICK` 数组中增加配置，可携带跳转目标 `go`，或填充草稿模板。
- 新增侧边栏功能分区：在 `Rail` 中增加类似现有分区的渲染逻辑，并复用搜索与折叠机制。
- 新增标题栏菜单动作：在 `App` 的 `menuActions` 中增加键值即可，`TitleBar` 按约定渲染菜单项。
- `Composer` 与 `statusLine` 被首页和聊天共用，新增输入能力或状态展示项时可在这两处集中扩展。

Sources: [gui/src/main.jsx](gui/src/main.jsx#L1-L13), [gui/src/App.jsx](gui/src/App.jsx#L1-L192), [gui/src/components/v4/HomeView.jsx](gui/src/components/v4/HomeView.jsx#L1-L85), [gui/src/components/v4/ChatView.jsx](gui/src/components/v4/ChatView.jsx#L1-L238), [gui/src/components/v4/Rail.jsx](gui/src/components/v4/Rail.jsx#L1-L198), [gui/src/components/TitleBar.jsx](gui/src/components/TitleBar.jsx#L1-L80), [gui/src/components/v4/Composer.jsx](gui/src/components/v4/Composer.jsx#L1-L80), [gui/src/components/v4/SensitiveNoticeModal.jsx](gui/src/components/v4/SensitiveNoticeModal.jsx#L1-L80)
