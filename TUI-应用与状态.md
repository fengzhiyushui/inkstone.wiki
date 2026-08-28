# TUI 应用与状态

TUI 采用“薄入口 + 组合根 + 纯状态”的分层：`src/tui.js` 只做 TTY 检查和入口委托；`src/apps/tui/tui-app.js` 汇聚所有副作用（kernel 接线、按键路由、重绘调度、终端状态）；`src/apps/tui/tui-state.js` 是纯 reducer，提供不可变状态更新和状态栏派生。这样可以让应用逻辑不依赖真实终端，便于用 `node:test` 直接驱动。

```mermaid
flowchart LR
    subgraph 入口
        A[src/tui.js runTui] -->|stdin/stdout TTY 检查| B[createTuiApp]
    end

    B --> C[tui-app 组合根]
    C --> D[createKeyDecoder feed]
    D -->|按键事件| E[事件处理器: 普通键 / Slash / Config]
    E -->|dispatch action| F[tui-state.reduce]
    F -->|schedulePaint| G[painter.paint]

    C --> H[kernel.session 订阅]
    H -->|事件| I[refreshStatus + eventToLines]
    I -->|pushLines / dispatch| F

    F -->|approval / sensitiveNotice| J[Promise 回调]
    J -->|允许 / 拒绝| E
```

关键节点说明：

- `runTui` 在非交互式终端下直接抛出错误，早于语言偏好加载。
- `createTuiApp` 是唯一的副作用汇聚点，所有外部依赖均可通过参数注入。
- `dispatch` 先走纯 reducer，若状态无变化则不触发重绘，避免空转刷新。
- kernel 事件通过 `subscribeKernel` 进入 TUI：先 `refreshStatus`，再决定是否把事件渲染成滚动区行。

## 模块职责

### src/tui.js — 薄入口

```js
export async function runTui(root, kernel = null) {
  if (!stdin.isTTY || !stdout.isTTY) {
    throw new Error("TUI 需要在交互式终端中运行。");
  }
  const app = createTuiApp({ root, kernel, input: stdin, output: stdout });
  await app.run();
}
```

它不包含业务逻辑，只负责交互式终端校验，并委托给 `src/apps/tui/tui-app.js`。

### src/apps/tui/tui-app.js — 组合根

`createTuiApp` 接收 `root`、`input`、`output`、`kernel` 以及大量可替换实现：

```js
export function createTuiApp({
  root,
  input = process.stdin,
  output = process.stdout,
  kernel = null,
  createKernelImpl = createKernel,
  buildKernelOptionsImpl = buildKernelOptions,
  loadConfigImpl = loadConfig,
  showDiffImpl = showDiff,
  listChangesImpl = listChanges,
  formatChangeImpl = formatChange,
  apiProfilesImpl = null,
  fetchModelIdsImpl = fetchModelIds,
  testConnectionImpl = testDeepSeekConnection,
  configureProjectImpl = configureProject,
  now = Date.now,
  spinnerMs = 120
} = {})
```

组合根内部维护：

- TUI 状态 `state`，通过 `initialTuiState` 初始化，后续只经 `reduce` 更新；
- 多语言函数 `t` / `T`；
- 会话历史 `history`；
- kernel 生命周期标记 `ownKernel`；
- kernel 事件订阅 `subscription`；
- spinner 定时器 `spinTimer`；
- 重绘调度 `paintQueued`；
- 审批、敏感提醒、退出的 Promise resolve 句柄；
- 配置模态框的独立按键处理器 `modalHandler`。

#### 重绘调度

```js
function dispatch(action) {
  const prev = state;
  apply(action);
  if (state === prev) return;
  if (state.exit && finishResolve) { ... }
  schedulePaint();
}

function schedulePaint() {
  if (paintQueued) return;
  paintQueued = setImmediate(() => {
    paintQueued = null;
    const append = state.pending;
    if (append.length) apply({ type: "flush", count: append.length });
    const bottom = computeBottom(state, T, columns());
    painter.paint({ append, ...bottom, bottom: bottom.lines });
  });
}
```

重绘是异步合并的，`pending` 行缓冲会在绘制前一次性 `flush`。

#### kernel 事件接线

```js
function subscribeKernel() {
  if (!kernel?.session?.subscribe) return;
  subscription = kernel.session.subscribe((event) => {
    refreshStatus();
    if (!event?.type || QUIET.has(event.type)) return;
    pushLines(eventToLines(event, T));
  });
}
```

`refreshStatus` 从 `kernel.runtime.getState()` 和 `kernel.metrics.getUsage()` 读取当前运行状态、token 数和缓存命中率，写入 `status`。

#### 审批与敏感提醒

`waitApproval` 将审批请求存入 `state.approval`，并返回一个 Promise，等待外部决策回调：

```js
approvalResolve = (decision) => {
  approvalResolve = null;
  dispatch({ type: "approval", approval: null });
  resolve(decision);
};
```

`waitSensitiveNotice` 与之类似，但故意**不复用** `approval` 状态，因为敏感文件提醒不是权限审批，混用会让渲染层无法区分，也容易被错误接进审批缓存。它会先把红色提醒卡片推入滚动区，再设置 `state.sensitiveNotice`。

### src/apps/tui/tui-state.js — 纯 reducer

该文件明确不包含 IO，只负责不可变状态更新与状态栏派生。

初始化状态：

```js
{
  lang, mode, theme, shell,
  screen: "home",
  busy: false,
  spin: 0,
  exit: false,
  input: { text: "", cursor: 0, history: [], hi: -1, saved: "" },
  stream: "",
  approval: null,
  sensitiveNotice: null,
  menu: null,
  overlay: null,
  pending: [],
  hint: "",
  status: { state: "idle", model: "", tokens: 0, cacheRate: 0 },
  ctrlcAt: 0
}
```

`reduce` 是标准 reducer，支持的主要 action：

| Action | 作用 |
| --- | --- |
| `input_insert` / `input_backspace` | 基于光标位置编辑输入文本 |
| `input_left` / `input_right` / `input_home` / `input_end` | 移动光标 |
| `input_hist_prev` / `input_hist_next` | 浏览本地输入历史 |
| `submit_local` | 提交当前输入并追加到 `pending` |
| `push` / `flush` | 追加 / 消费滚动区行缓冲 |
| `stream_delta` / `stream_clear` | 流式输出增量 / 清空 |
| `busy` / `spin` | 忙碌标志与 spinner 旋转 |
| `approval` | 设置或清除审批请求 |
| `sensitive_notice` | 设置或清除敏感提醒 |
| `menu` / `menu_move` / `overlay` | 菜单与覆盖层 |
| `mode` / `lang` / `theme_set` / `shell_set` / `screen_set` | 配置与界面状态 |
| `status` | 局部合并状态栏字段，无变化则不触发重绘 |
| `ctrlc_mark` / `exit` | 记录 Ctrl+C 时间 / 退出 |

`statusLine` 将状态派生为一行状态栏：

```text
mode · model · runState · tokens N · cache N% · sh:shell · theme:theme · lang
```

`formatTokens` 负责 token 数的人类可读格式化：小于 1000 原样输出，小于 1,000,000 输出 `x.xk`，否则输出 `x.xm`。

### src/apps/tui/input.js — 按键解码

这是主循环的输入侧：把原始 utf8 chunk 解码为按键事件。

- 支持跨 chunk 缓冲不完整的转义序列；
- 支持 bracketed paste，`\x1b[200~` 到 `\x1b[201~` 之间累积为一次 `paste` 事件；
- CSI 方向键 / Home / End 映射为 `up` / `down` / `left` / `right` / `home` / `end`；
- 无法识别的 CSI/SS3 静默丢弃；
- 孤立 ESC 短暂静默后由 `flush()` 强制消歧为 `esc` 事件。

## 主循环与调用链

整体事件流：

```text
stdin chunk
  -> createKeyDecoder().feed(chunk)
  -> 按键事件（char / enter / ctrl_c / paste / up / down / esc ...）
  -> tui-app 事件处理器
    -> dispatch(action)
      -> tui-state.reduce
      -> schedulePaint()
        -> painter.paint()
```

kernel 侧事件流：

```text
kernel.session 事件
  -> subscribeKernel
  -> refreshStatus()
  -> eventToLines(event)
  -> pushLines(lines)
  -> dispatch({ type: "push", lines })
  -> schedulePaint()
```

在 `/config` 等模态场景中，`modalHandler` 会临时接管按键处理，直到用户按 Esc 退出。

## 命令面板

TUI 通过斜杠命令提供命令面板能力。`SLASH_HANDLERS` 中已出现的命令包括：

- `/help` — 列出可用命令；
- `/config` — 打开配置模态框，进入 profile 列表 / actions / edit / models 子视图；
- `/lang` — 切换中英文；
- `/mode` — 在 `read-only` / `gated` / `auto` 间切换；
- `/theme` — 切换主题；
- `/shell` — 在 `pwsh` / `powershell` / `cmd` / `git-bash` 间切换；
- `/clear` — 清空会话历史；
- `/diff` — 显示当前工作区 diff；
- `/changes` — 显示最近的变更记录。

`/config` 的配置流是一个独立子状态机，视图包括 `list`、`actions`、`edit`、`models`，支持 profile 激活、编辑、拉取模型列表、测试连接、删除和保存草稿。配置面板的按键由 `configKeys` 全接管，退出后恢复普通输入模式。

## 边界条件

- 非 TTY 环境在入口直接抛错，不进入 UI 生命周期。
- 输入解码必须处理 chunk 边界：不完整的转义序列先缓存，完整后再解析。
- reducer 中 `status` patch 若所有字段相同，返回原状态；`dispatch` 检测到无变化时不重绘。
- 敏感提醒与审批状态分离，避免语义污染和误入审批缓存。
- 本地输入历史上限 100 条，会话历史上限 20 条。
- 首页最近会话依赖 `session-index`，读取失败不阻塞启动。
- 主题、语言、shell 偏好持久化失败不阻塞切换。
- profile 激活会重建内部 kernel，并重新订阅事件；`ownKernel` 负责释放旧 kernel。

## 扩展点

- `createTuiApp` 的所有外部依赖均可注入，便于替换内核工厂、配置加载、git 操作、API profile、模型目录、连接测试等实现。
- `SLASH_HANDLERS` 是命令面板的扩展入口，新增斜杠命令只需添加 handler。
- 纯 reducer 可以独立扩展新 action，不涉及 IO 和渲染。
- `modalHandler` 机制允许未来加入更多全接管视图，例如配置流之外的其他模态交互。
- 通过传入外部 `kernel`，TUI 可以挂接到已有内核实例；否则 `ownKernel` 路径会自建并管理内核生命周期。

Sources: [src/tui.js](src/tui.js#L1-L13), [src/apps/tui/tui-app.js](src/apps/tui/tui-app.js#L1-L240), [src/apps/tui/tui-app.js](src/apps/tui/tui-app.js#L240-L520), [src/apps/tui/tui-app.js](src/apps/tui/tui-app.js#L520-L588), [src/apps/tui/tui-state.js](src/apps/tui/tui-state.js#L1-L137), [src/apps/tui/input.js](src/apps/tui/input.js#L1-L114)
