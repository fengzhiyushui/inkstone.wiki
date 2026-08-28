# TUI 主题、国际化与事件卡片

## 概述

本页面向 TUI 的渲染支撑层：主题色板与 ANSI 颜色构造、终端底部区域的绘制、多语言字符串、以及内核事件到“着色卡片行”的纯函数转换。整体链路中，`event-cards.js` 把内核事件转成带颜色的行，`paint.js` 汇总底部固定区域并唯一写终端，`theme.js` 提供语义颜色，`ansi.js` 处理显示宽度与截断，`tui-i18n.js` 提供当前语言文案。

## 模块职责总览

| 文件 | 职责 |
| --- | --- |
| `src/apps/tui/theme.js` | 定义 `tc` 语义颜色对象，提供主题切换、主题 ID 与主题列表查询 |
| `src/apps/tui/theme-palette.js` | 存放 10 套 xterm-256 主题色板，由 GUI tokens 生成 |
| `src/apps/tui/ansi.js` | VT/ANSI 序列、CJK 显示宽度、截断与填充 |
| `src/apps/tui/paint.js` | 纯函数计算底部区域 + `createPainter` 唯一写终端 |
| `src/apps/tui/tui-i18n.js` | 中英文案字典与 `makeT` 翻译函数 |
| `src/apps/tui/prefs.js` | TUI 本地偏好（语言等）的原子读写 |
| `src/apps/tui/event-cards.js` | 内核事件 → 已着色卡片行的纯转换 |
| `src/apps/tui/tui-state.js` | TUI 状态 reducer 与 `statusLine` 派生；`paint.js` 消费其状态 |

## 主题系统

`theme.js` 使用模块级 `currentId` 保存当前主题 ID，默认来自 `theme-palette.js` 的 `DEFAULT_TUI_THEME`，即 `"sumi"`。颜色是否启用取决于：

```js
const supportsColor = process.stdout.isTTY && process.env.NO_COLOR === undefined;
```

非 TTY 或设置了 `NO_COLOR` 时，`tc.*` 返回原文本，不输出 ANSI 转义序列。

`tc` 对象把语义色映射到当前主题的槽位：

| `tc` 方法 | 主题槽位 |
| --- | --- |
| `tc.cyan` | `accent` |
| `tc.green` | `ok` |
| `tc.red` | `err` |
| `tc.yellow` | `warn` |
| `tc.dim` | `mut` |
| `tc.bold` | 固定 `\x1b[1m` |
| `tc.inverse` | 固定 `\x1b[7m` |

`col(key)` 在每次调用时读取 `TUI_THEMES[currentId][key]`，因此 `setTuiTheme(id)` 切换后，后续所有 `tc.*` 调用会立即使用新主题色。`setTuiTheme` 对未知 ID 静默忽略；`tuiThemeList()` 返回 `{ id, name }` 列表，可供 `/theme` 命令枚举。

`theme-palette.js` 中定义了 10 套主题：宣、曦、瓷、墨、檀、霄、峡、苔、陶、黛。每套包含 `bg`、`panel`、`fg`、`mut`、`faint`、`border`、`accent`、`ok`、`warn`、`err`、`info` 等 xterm-256 色号槽位。该文件由 `scripts/gen-tui-theme.js` 从 `gui/src/styles/tokens.css` 生成，不应手改。

## ANSI 绘制与 Painter

`ansi.js` 提供零依赖纯函数：

- `seq`：光标隐藏/显示、粘贴模式、清屏、光标移动等 VT 序列；
- `displayWidth(text)`：按 CJK 全角近似计算显示宽度；
- `truncateToWidth(text, max)`：按宽度截断，不截断中间字符；
- `padToWidth(text, width)`：按显示宽度补空格。

`paint.js` 的 `computeBottom(state, t, columns)` 是纯函数，返回底部区域行数与光标位置。它会依次处理：

- 覆盖层 `state.overlay`：直接渲染 `overlay.lines` 并叠加状态栏；
- 流式输出 `state.stream`：仅在 `busy` 时显示最近 `STREAM_MAX = 3` 行；
- 提示 `state.hint`：独立一行，避免被状态行截断；
- 命令菜单 `state.menu`：最多显示 `MENU_MAX = 6` 项，当前项反色；
- 输入行：优先显示敏感文件提醒 `state.sensitiveNotice` 或审批 `state.approval`，否则显示 `❯` 和输入文本；输入过长时用尾窗保证光标可见；
- 状态栏 `statusLine(state, t)`：截断到 `width - 1`。

`createPainter({ write })` 返回 `paint` 与 `teardown`。`paint` 将追加行和底部行写出，并通过 ANSI 光标移动定位到输入位置。`paint.js` 的注释明确它是“唯一写终端的地方”，`write` 可注入，便于测试或替换输出目标。

## 国际化与本地偏好

`tui-i18n.js` 中 `STRINGS` 包含 `zh` 与 `en` 两套词典，覆盖输入提示、审批/敏感提醒、斜杠命令描述、状态消息、首页、配置界面和 `ev.*` 事件标签。

`makeT(lang)` 返回翻译函数：

```js
let text = primary[key] ?? STRINGS.en[key] ?? key;
for (const [name, value] of Object.entries(vars)) {
  text = text.split(`{${name}}`).join(String(value));
}
```

查找链为：当前语言词典 → 英文词典 → 原始 key；`{var}` 会被插值替换。`paint.js` 与 `event-cards.js` 都接收 `t` 函数，因此切换语言后整个 TUI 文案即时变化。

`prefs.js` 负责持久化 TUI 本地偏好：

- 文件路径：`<root>/.deepseek-code/tui-prefs.json`；
- 读取失败或 JSON 非法时返回 `{}`；
- 写入时先写临时文件再 `rename`，避免写坏偏好文件。

`/lang` 命令可配合 `prefs.js` 保存语言选项；`makeT` 根据当前 `state.lang` 生成 `t`。

## 事件卡片

`event-cards.js` 是内核事件到终端卡片行的纯转换层，不执行任何 IO。`eventToLines(event, t)` 使用 `describeEvent(event).fields` 统一字段访问，并对所有负载做防御式读取。

`QUIET` 集合定义了不渲染为卡片的事件类型，包括：

- `model:request`、`model:response`；
- `agent:step`、`agent:turn_started`；
- `user:message`、`agent:final`、`agent:error`；
- `context:cache_loaded`、`context:cache_reused`、`context:cache_saved`、`context:snapshot`、`context:warm`、`context:pin`、`context:unpin`。

其中用户消息与终态结果由应用从 `send()` 结果路径直接打印，避免与事件卡片重复。

已渲染的典型事件包括：

| 事件类型 | 渲染效果 |
| --- | --- |
| `tool:call` | `┌ tool ▸ name hint` |
| `tool:result` | `└ ok/status` |
| `approval:requested` | 黄色审批标题与摘要 |
| `approval:resolved` | 灰色审批结果 |
| `file:diff_applied` | 青色 changeId + 文件行（状态/增删行数） |
| `file:rollback_applied` | 黄色 `↺ 已回退 changeId` |
| `verification:result` | 灰色验证状态 |
| `repair:*` | 灰色修复前缀 |
| `orchestration:subtask_started` | 子任务 ID 与工具画像 |
| `orchestration:subtask_reviewed` | 通过/未通过（绿/红） |
| `recovery:report` / `recovery:blocked` | 恢复统计或阻塞原因 |
| 未知/其他 | 灰色 `· type` |

`fileRows` 会为每个文件输出 `│ status path +added −removed`，且仅在数字有限时显示增删计数。

## 调用链与数据流

```mermaid
flowchart LR
    K[内核事件] --> FILTER{QUIET?}
    FILTER -- 是 --> SIL[静默: 由 send 结果路径打印]
    FILTER -- 否 --> EC[event-cards.eventToLines]
    S[TUI state] --> CB[computeBottom]
    EC --> L[着色卡片行]
    L --> PAINT[createPainter.paint]
    CB --> PAINT
    TH[theme.js tc] --> EC
    TH --> CB
    I18N[tui-i18n.js t] --> EC
    I18N --> CB
    PAINT --> OUT[stdout]
```

关键节点说明：

- `QUIET` 过滤在事件卡片层完成，避免高频内部事件刷屏；
- `eventToLines` 与 `computeBottom` 都依赖 `theme.js` 的 `tc` 和 `tui-i18n.js` 的 `t`，因此主题与语言切换会同时影响卡片行和底部区域；
- `createPainter.paint` 是最终唯一写终端的出口，`write` 可注入。

## 关键状态

`paint.js` 与 `event-cards.js` 依赖 `tui-state.js` 中的状态：

- `state.theme`：当前主题 ID，`/theme` 命令切换；
- `state.lang`：当前语言，`/lang` 命令切换；
- `state.busy` / `state.stream`：控制流式输出显示；
- `state.hint`：独立提示行；
- `state.menu`：命令菜单项与当前索引；
- `state.overlay`：覆盖层内容；
- `state.approval`、`state.sensitiveNotice`：审批与敏感文件提醒状态；
- `state.input.text` / `state.input.cursor`：输入文本与光标位置。

## 边界条件

- 主题：非 TTY 或 `NO_COLOR` 时禁用 ANSI；未知主题 ID 被忽略；主题槽位缺失时回退默认主题。
- ANSI：CJK/全角宽度为近似估算，控制字符不应进入渲染文本；`truncateToWidth` 按显示宽度截断。
- 绘制：底部宽度最小为 20；流式行最多 3 行；菜单最多 6 项；输入行在敏感提醒或审批时切换文案与光标位置。
- 国际化：语言缺失时回退中文 → 英文 → key；`prefs.js` 读取失败返回空对象。
- 事件卡片：`QUIET` 事件不渲染；所有字段防御式读取；未知事件类型走灰色默认行。

## 扩展点

- 新增主题：在 `theme-palette.js` 增加一套 `id/name/槽位`，`tc` 与 `/theme` 自动支持；重新生成该文件时需运行 `node scripts/gen-tui-theme.js`。
- 新增语言/文案：在 `STRINGS` 增加语言词典或 key；`makeT` 的 fallback 链已支持。
- 新增事件卡片：在 `eventToLines` 中为新的内核事件类型添加分支；若事件过于嘈杂，可加入 `QUIET`。
- 替换输出：`createPainter` 的 `write` 参数可注入，便于测试或适配不同终端输出层。

Sources: [src/apps/tui/theme.js](src/apps/tui/theme.js#L1-L34), [src/apps/tui/theme-palette.js](src/apps/tui/theme-palette.js#L1-L168), [src/apps/tui/ansi.js](src/apps/tui/ansi.js#L1-L53), [src/apps/tui/paint.js](src/apps/tui/paint.js#L1-L87), [src/apps/tui/tui-i18n.js](src/apps/tui/tui-i18n.js#L1-L171), [src/apps/tui/event-cards.js](src/apps/tui/event-cards.js#L1-L100), [src/apps/tui/prefs.js](src/apps/tui/prefs.js#L1-L23), [src/apps/tui/tui-state.js](src/apps/tui/tui-state.js#L1-L137)
