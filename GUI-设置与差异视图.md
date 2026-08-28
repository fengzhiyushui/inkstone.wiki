# GUI 设置与差异视图

设置面板、模型访问、差异查看、敏感提醒弹窗与 Composer 构成了 GUI 中“配置、审阅与输入”的关键路径。它们都运行在 React 工作台内，通过 `kernel` 桥接对象与内核/后端能力交互，通过全局 `state`/`dispatch` 与工作台状态同步。

## 1. 设置面板

设置面板由 `Settings/Settings.jsx` 作为容器。它接收 `{ t, state, kernel, dispatch, version, onClose }`，内部维护五个关键状态：

| 状态 | 作用 |
|---|---|
| `active` | 当前选中的设置分组 id |
| `settings` | 内核桥返回的完整设置（含 `config`、`apiProfiles`、`activeProfileId`） |
| `draft` | 配置类分组的草稿对象 |
| `saving` | 防止保存按钮重复提交 |
| `error` | 加载、保存或桥接不可用时的错误信息 |

挂载后通过 `kernel.getSettings()` 拉取完整设置，并把 `settings.config` 作为草稿基础。侧边导航来自 `SETTINGS_GROUPS`（定义于 `state/settings-schema.js`），每个分组带 `kind` 字段，决定渲染内置面板还是通用配置表单：

- `prefs` → `General`：语言、主题
- `appearance` → `Appearance`：主题网格
- `statusDisplay` → `StatusDisplayPanel`：状态显示偏好
- `model` → `ModelAccess`：API endpoint 管理
- `config` → `ConfigGroup`：通用配置字段
- `about` → `About`：版本与运行信息

通用配置表单的编辑链路是“草稿 → 校验 → 保存 → 重新加载”：`Field` 依据 `field.type` 渲染 `bool/enum/text/number` 控件；`applyFieldEdit` 更新草稿；`dirty` 通过 `JSON.stringify(draft) !== JSON.stringify(settings.config)` 判断；保存时调用 `kernel.setConfig(sanitizeConfigPatch(draft))`，成功后重新 `reload()`。

偏好类设置（语言、主题、状态显示）不走草稿，而是即时生效：先 `dispatch` 到 GUI 工作台状态，再调用 `kernel.setPreferences({...})` 持久化。

```mermaid
flowchart LR
    A[Settings 挂载] --> B{kernel.getSettings 可用?}
    B -- 否 --> C[显示 noBridge 错误]
    B -- 是 --> D[settings = kernel.getSettings]
    D --> E[draft = settings.config]
    E --> F[用户切换分组 group.kind]
    F --> G{kind?}
    G -- config --> H[ConfigGroup 编辑草稿]
    H --> I[sanitizeConfigPatch + kernel.setConfig]
    I --> D
    G -- prefs/appearance/status --> J[dispatch 更新 GUI 状态]
    J --> K[kernel.setPreferences]
    G -- model --> L[ModelAccess 直接调用 API 方法]
    L --> M[onChanged 重新加载设置]
```

图的关键节点：配置类设置必须经过“草稿 → 校验 → 保存 → 重新加载”，保证失败时不会半更新；偏好类设置即时生效，适合 UI 主题、语言、状态显示这类高频试调项；模型访问类设置走独立桥方法，完成后通过 `onChanged` 刷新父级数据。

## 2. 模型访问

`Settings/ModelAccess.jsx` 管理 API endpoint 的生命周期，内部状态包括：

- `form`：`null` 表示不在新增/编辑态；非空时保存待提交的 profile 表单
- `models`：`profileId -> string[] | { error }`，缓存每个 endpoint 拉取到的模型列表
- `busy`：当前异步操作标签，用于禁用对应按钮，防止并发重复提交
- `test`：`profileId -> { ok, message }`，保存连通性测试结果

调用链：

- 添加/编辑：`startAdd/startEdit` 填充表单，保存时 `kernel.saveApiProfile(payload)`；编辑时若 API key 为空则省略该字段，表示保留原 key
- 删除/激活：`kernel.deleteApiProfile(id)` / `kernel.activateApiProfile(id)`
- 拉取模型：`kernel.listModels(id)`，成功数组写入 `models[id]`，失败写入 `{ error }`
- 选择模型：`kernel.saveApiProfile({ id, name, baseUrl, model })`
- 测试连接：`kernel.testConnection(id)`，根据返回值生成 `test` 结果

所有写操作成功后都会调用 `onChanged()`，让父级重新加载设置。

边界条件：

- API key 以 `type="password"` 输入，UI 只显示 `keyMask`/`hasKey`，不回显明文
- `name` 或 `baseUrl` 为空时直接放弃提交
- 拉取模型失败不设默认值，而是显示错误，符合“没有默认 — 出错即报错”的注释

扩展点：`kernel` 桥提供的 `saveApiProfile/deleteApiProfile/activateApiProfile/listModels/testConnection` 是完整契约，GUI 不假设后端协议细节；新增 API 提供商不需要改 UI。

## 3. 差异查看

`DiffView.jsx`（1,543 字节）与 `ChangeDiffView.jsx`（1,647 字节）是差异查看的轻量展示组件。本次证据片段未展开这两份源码，从体积和目录上下文判断，它们只负责把编辑事务与 Diff 解析产生的补丁渲染为行级增删视图，不维护跨会话状态。

数据链路为：

- 编辑服务对工作区文件应用编辑并广播变更事件
- 编辑事务与 Diff 解析生成 unified diff
- 变更存储保存历史并触发 GUI 更新
- `ChangeDiffView` 在变更记录中展示对应补丁，`DiffView` 提供通用渲染

边界条件：差异数据全部来自后端，GUI 不自行生成补丁；若补丁格式异常，应由上游解析层负责降级或报错。

## 4. 敏感提醒弹窗

`v4/SensitiveNoticeModal.jsx` 是全屏红色模态。它刻意不复用审批卡片，因为它不是权限审批，而是告知用户“这次改动会把该文件的完整原文抄进变更记录”。策略“一律问、不缓存、不按档位放行”定义在 `src/apps/sensitive-notice-contract.js`，本组件只负责呈现与收集答复。

组件完全受控，没有内部状态。它接收 `notice`、`t`、`onRespond`，渲染：

- `descriptor.paths`：路径列表，每项含 `path` 与 `reasonKey`
- `descriptor.recordDir`：变更记录目录
- 拒绝按钮在前且 `autoFocus`，允许按钮在后

```mermaid
sequenceDiagram
    participant Store as 变更存储/敏感提醒策略
    participant Modal as SensitiveNoticeModal
    participant User as 用户
    Store->>Modal: 传入 notice(descriptor.paths, recordDir)
    Modal->>User: 渲染红色全屏卡片，拒绝为默认焦点
    User->>Modal: 点击“拒绝”或“允许”
    Modal->>Store: onRespond(true|false)
    Store->>Store: 按策略决定是否继续写入变更记录
```

关键节点：该 Modal 完全受控，不缓存用户答复；`autoFocus` 放在拒绝按钮，符合“危险操作不该是顺手可点的那个”的设计注释。它只做 UI 呈现，业务决策全部留在上游策略层。

边界条件：

- `notice` 或 `descriptor` 缺失时返回 `null`
- 每条路径的 `reasonKey` 翻译缺失时回退到 `sensitive.reason.other`
- 没有“记住我的选择”类控件

扩展点：修改敏感策略只需替换 `sensitive-notice-contract.js`，弹窗 UI 无需改动。

## 5. Composer

`Composer.jsx`（2,300 字节）是 v4 聊天视图中的输入区，与 `ChatView.jsx` 配合。本次证据片段未展开源码；从体积与组件命名看，它只维护本地输入状态，在用户提交时把消息内容通过回调交给 `ChatView` 或上层工作台状态，由前端内核装载 Hook 负责实际发送到内核执行流。

- 它不持有会话历史，会话消息由 `ChatView` 管理
- 它不直接接触设置、差异或敏感提醒，是“配置与审阅”之外的独立输入入口
- 扩展点在于输入增强（slash 命令、多行输入、历史导航等），不影响其它视图

## 关键边界与扩展点汇总

- 设置面板依赖内核桥可用性；`kernel.available` 为假时显示 `noBridge` 错误
- 配置字段保存前经过 `sanitizeConfigPatch`，避免非法字段进入内核
- ModelAccess 的 API key 永不回显；编辑时留空代表保留原 key
- 敏感提醒不缓存、不按档位放行，且拒绝为默认操作
- 设置分组由 `SETTINGS_GROUPS` 声明式驱动，新增字段/分组不需要改容器组件
- 状态显示面板的常量（`STATUS_FORMS/STATUS_POSITIONS/STATUS_TOGGLES`）可扩展，且与 `MetricsLine` 共用同一份 `statusDisplay` 偏好

Sources: [gui/src/components/Settings/Settings.jsx](gui/src/components/Settings/Settings.jsx#L1-L178), [gui/src/components/Settings/ModelAccess.jsx](gui/src/components/Settings/ModelAccess.jsx#L1-L149), [gui/src/components/Settings/Appearance.jsx](gui/src/components/Settings/Appearance.jsx#L1-L34), [gui/src/components/Settings/StatusDisplayPanel.jsx](gui/src/components/Settings/StatusDisplayPanel.jsx#L1-L100), [gui/src/components/v4/SensitiveNoticeModal.jsx](gui/src/components/v4/SensitiveNoticeModal.jsx#L1-L51)
