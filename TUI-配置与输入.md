## TUI 配置与输入

本页覆盖 TUI 的三块基础能力：**原始键盘输入解码**（`input.js`）、**斜杠命令注册与解析**（`slash.js`）、**`/config` 配置引导状态机**（`config-flow.js`），以及它们在组合根 `tui-app.js` 中的接线方式。`tui-app.js` 是唯一的副作用汇聚点，输入解码、slash 执行、配置 IO（读写存储、拉模型、测试、激活）全部经由它驱动。

### 1. 模块职责

| 文件 | 职责 | 纯度 |
|---|---|---|
| `input.js` | 将终端原始 utf-8 字节流解码为按键事件对象；跨 chunk 缓冲不完整的转义序列；支持 bracketed paste | 纯（无 IO，`createKeyDecoder()` 返回 `{ feed, hasPending, flush }`） |
| `slash.js` | 斜杠命令注册表 + 前缀过滤 + 行文本解析；`SLASH_COMMANDS` 声明 11 个命令元数据 | 纯 |
| `config-flow.js` | `/config` 交互式配置引导的纯状态机与渲染器；定义 `CONFIG_ACTIONS`（activate/edit/models/test/delete）与 `CONFIG_FIELDS`（name/baseUrl/apiKey/model） | 纯（reducer + renderer） |
| `tui-app.js` | 组合根：注入依赖（kernel、profiles store、模型拉取、连接测试等）、`modalHandler` 全接管按键、`schedulePaint` 重绘调度、slash 执行器闭包 | 副作用汇聚点 |

关键设计：`config-flow.js` 与 `slash.js` 保持纯函数，IO 全部留在 `tui-app` 的闭包内，因此可用 `node:test` 直接驱动状态机与解析器，无需真实终端。

### 2. 输入解码链路（input.js）

`createKeyDecoder()` 维护三个内部状态：`pending`（不完整转义序列尾巴）、`pasting`（是否处于粘贴模式）、`pasteBuf`（粘贴缓冲）。`feed(chunk)` 逐字节扫描：

- `\x1b` 开头：识别 CSI（`\x1b[`）与 SS3（`\x1bO`）序列；`CSI_FINAL` 映射方向键/Home/End，`CSI_TILDE` 映射 `~` 结尾的 Home/End；未知 CSI/SS3 静默丢弃。
- bracketed paste：`\x1b[200~` 进入粘贴模式，直到 `\x1b[201~` 结束，期间内容合并为单个 `{ type: "paste", text }` 事件。
- 普通字符：`\r`/`\n` → `enter`，`\x7f`/`\x08` → `backspace`，`\t` → `tab`，`\x03` → `ctrl_c`，其余小于空格的字符丢弃；连续可见字符聚合成 `{ type: "char", text }`。

**跨 chunk 边界处理**：若 `\x1b` 后紧跟的字节缺失、CSI 未找到终止字节、SS3 第三字节缺失，或粘贴结束符可能被截断，则保留可疑尾巴到 `pending`，`feed` 提前返回。`hasPending()` 检测悬挂状态，调用方在短暂静默后调用 `flush()` 强制消歧——孤立 ESC 会被当作一次 `esc` 按键。

调用链：`stdin.data → keyDecoder.feed(chunk) → 事件数组 → tui-app 按键路由（modalHandler 或主 dispatch）→ reduce → schedulePaint → painter.paint`。

### 3. 斜杠命令注册与解析（slash.js）

`SLASH_COMMANDS` 注册 11 个命令：`help, config, diff, changes, mode, lang, theme, shell, clear, recovery, quit`，每项含 `name` 与 `descKey`（描述 i18n key）。`filterCommands(prefix)` 按前缀过滤，用于补全提示。`parseSlash(line)` 将输入行解析为 `{ name, arg }`——要求以 `/` 开头且长度 ≥ 2，按首个空格切分命令名与参数，无参数时 `arg` 为空串。

在 `tui-app.js` 中，`SLASH_HANDLERS` 闭包实现了各命令执行器（证据范围内可见 `help` 渲染命令列表、`config` 打开配置覆盖层、`lang`/`theme` 切换并持久化到 prefs、`mode` 循环切换 read-only/gated/auto、`shell` 在 `SHELLS = ["pwsh","powershell","cmd","git-bash"]` 中轮换）。增加新命令只需：往 `SLASH_COMMANDS` 加注册项 + 在 `SLASH_HANDLERS` 加处理器。

### 4. `/config` 配置引导状态机

`config-flow.js` 的 `reduceConfig(cfg, action)` 管理四种视图：`list`（配置列表 + 新建条目）、`actions`（选定 profile 的操作菜单）、`edit`（字段编辑）、`models`（模型选择）。`initialConfigState()` 初始化全部字段：`view, profiles, activeId, index, actionIndex, draft, field, models, modelIndex, notice, error`。

**视图流转**（`configKeys` 在 `tui-app.js` 中实现）：

```mermaid
stateDiagram-v2
    [*] --> list: /config 命令加载 profiles
    list --> actions: Enter(选中已有 profile)
    list --> edit: Enter(选中"+ 新建"条目)
    list --> [*]: Esc 关闭
    actions --> list: Esc
    actions --> edit: 选择 edit 动作(复制 profile 到 draft)
    actions --> models: 选择 models 动作(先拉取模型列表)
    actions --> actions: activate/test/delete 异步执行后停留
    edit --> models: 拉取模型成功(cfg_models)
    edit --> list: Esc / 保存成功(saveDraft)
    edit --> edit: Enter 切换字段/输入/退格
    models --> edit: Enter 选定模型或 Esc 返回
```

关键节点说明：

- **list → actions / edit**：`cfg.index` 指向 profile 列表中某一项；当 `index === profiles.length` 时 Enter 触发 `cfg_draft_new`（新建空 profile，`baseUrl` 默认 `https://api.deepseek.com`），否则进入 `actions` 菜单。
- **edit 字段编辑**：`field` 索引在 `CONFIG_FIELDS` 上移动；`cfg_field_input` 将字符追加到当前字段并剔除 `\r\n`；`cfg_field_backspace` 按 Unicode 码点弹出末尾字符；`cfg_field_next` 推进到下一个字段，最后一个字段 Enter 触发 `saveDraft`。
- **models 视图**：`runConfigAction("models")` 先 `cfg_draft_edit` 进入 edit，再异步 `fetchModelIdsImpl({ baseUrl, apiKey })`；成功后 `cfg_models` 切换视图并存入模型列表；`cfg_model_pick` 将选中模型写回 `draft.model` 并返回 edit。
- **IO 接线**（tui-app）：`activateProfile` 调用 `profilesStore.activate` → `configureProjectImpl(root, { apiKey, baseUrl, model })` → 卸载旧订阅、dispose 旧 kernel、用新配置重建 kernel 并重新订阅会话事件。`test` 走 `testConnectionImpl`；`delete` 走 `profilesStore.remove` 后刷新列表。
- **渲染**：`renderConfigLines` 按视图生成 ANSI 行；`list` 行显示 `name · baseUrl · model · 掩码后的 apiKey`（`maskKeyFn`）及激活标记；`edit` 中 apiKey 以 `•` 掩码，光标行列基于 ANSI 剥离后的显示宽度计算；`notice`/`error` 分别以绿色/红色追加在末尾。

### 5. 关键状态汇总

- **cfgState**（`tui-app` 闭包持有）：全部由 `reduceConfig` 派生，IO 动作通过 `cfgDispatch` 派发后调用 `syncConfigOverlay()` 重绘。
- **keyDecoder 内部状态**：`pending`（跨 chunk 尾巴）、`pasting`/`pasteBuf`（粘贴缓冲）。`flush()` 仅在静默后调用，模拟孤立 ESC。
- **tui-app 顶层状态**：`state`（`initialTuiState`，含 `mode/shell/lang/theme/overlay/approval/sensitive_notice` 等）、`modalHandler`（T13 全接管按键处理器，当前仅 `/config` 注册）、`finishResolve`/`approvalResolve`/`sensitiveResolve`（退出/审批/敏感提醒的 Promise 解析器）、`paintQueued`/`spinTimer`（重绘与动画节流）。
- **持久化**：`loadTuiPrefs`/`saveTuiPrefs` 保存 `lang`、`theme` 到本地 prefs；配置文件 profile 由共享的 `createApiProfiles`（`.deepseek-code` 目录）存储。

### 6. 边界条件

- **转义序列截断**：chunk 边界处 `\x1b` 可能只是序列开头，`feed` 缓冲整个尾巴等下一次数据，避免误判按键。
- **悬挂 ESC**：孤立 `\x1b` 与截断序列无法在 `feed` 内区分；`flush()` 在短暂静默后将其降级为 `esc` 事件，保证真实 Esc 键可响应。
- **粘贴跨 chunk**：`PASTE_END` 可能被拆开，保留 `length-1` 字节的尾巴到 `pending`。
- **空配置列表**：无 profile 时仍渲染 `+ 新建条目`，Enter 直接进入新建。
- **模型拉取失败**：`cfg_modelsEmpty`/`cfg_modelsFail` 写入 `error`，视图停在 edit，不破坏已编辑草稿。
- **激活重建**：切换 profile 后 kernel 被 dispose 并由新配置重建，会话订阅先退订再重新订阅；失败时 `kernel = null`，首页显示 offline 横幅。
- **主题/语言持久化失败**：`try/catch` 捕获保存异常，切换不阻塞。
- **Ctrl+C 窗口**：`CTRLC_WINDOW_MS = 3000` 内连续触发退出。
- **历史裁剪**：`HISTORY_CAP = 20`，与 kernel-runner 语义一致。

### 7. 扩展点

- **新斜杠命令**：`slash.js` 注册表 + `tui-app` 的 `SLASH_HANDLERS` 映射，两处各加一项即可。
- **新配置操作/字段**：`CONFIG_ACTIONS` / `CONFIG_FIELDS` 数组驱动菜单与编辑循环，`renderConfigLines` 需相应补充视图渲染。
- **新按键类型**：`input.js` 的 `CSI_FINAL`、`CSI_TILDE` 映射表可扩展（当前未知 CSI/SS3 静默丢弃，属有意设计）。
- **全接管视图**：`modalHandler` 模式允许任意覆盖层（如 `/config`）拦截全部按键，Esc 退出并交还主循环。
- **依赖注入**：`createTuiApp` 接受 `kernel`、`loadConfig`、`fetchModelIds`、`testConnection`、`configureProject`、`showDiff` 等可注入实现，便于测试与替换。

Sources:
- [src/apps/tui/input.js](src/apps/tui/input.js#L1-L114)
- [src/apps/tui/slash.js](src/apps/tui/slash.js#L1-L29)
- [src/apps/tui/config-flow.js](src/apps/tui/config-flow.js#L1-L109)
- [src/apps/tui/tui-app.js](src/apps/tui/tui-app.js#L1-L221)
- [src/apps/tui/tui-app.js](src/apps/tui/tui-app.js#L221-L560)
- [src/apps/tui/tui-app.js](src/apps/tui/tui-app.js#L560-L588)
