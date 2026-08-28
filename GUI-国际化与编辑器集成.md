# GUI 国际化与编辑器集成

本页覆盖 GUI 前端的三个基础设施模块：`i18n/strings.js`（双语字符串翻译）、`lib/monaco-setup.js`（Monaco 编辑器本地化引导与 Worker 装配）、以及 `lib/api.js` + `preload.js` 构成的 Electron 桥访问层。三者分别承担文案翻译、编辑器内核装配、主进程能力暴露，职责独立但共同支撑 GUI 主界面运行。

## 国际化：i18n/strings.js

### 模块职责

- 以纯数据模块保存中英文 UI 字符串，默认中文、可切换英文；文件头部注释明确其为 Pure 模块，可在 `node:test` 中直接测试。
- 导出 `translate(lang, key)`、`makeT(lang)` 与 `LANGUAGES`，供组件与 Hook 获取翻译函数。

### 关键状态

- `STRINGS` 对象：`zh` 字典（L3-L137）与 `en` 字典（L138-L272）。
- `LANGUAGES = ["zh", "en"]`（L284），标识当前支持的语言集合。
- 字符串按命名空间组织：`menu.*`、`rail.*`、`settings.*`、`panel.*`、`agent.*`、`composer.*`、`approval.*`、`sensitive.*`、`changes.*`、`chat.*`、`home.*`、`metrics.*`、`ev.*` 等，覆盖菜单栏、资源管理器、智能体卡片、Composer、审批/敏感提醒、设置全部分组、状态显示、回退检查点、改动列表、主页与事件卡片等 UI 区域。

### 调用链与回退规则

`translate(lang, key)`（L275-L278）依次解析语言字典、中文字典，最后回退到 key 本身；`makeT(lang)`（L280-L282）柯里化生成 `(key) => translate(lang, key)`，便于组件内直接获得 `t` 函数。

```mermaid
flowchart LR
    A["translate(lang, key)"] --> B{"STRINGS[lang] 有效且含 key?"}
    B -- "是" --> C["返回语言字典值"]
    B -- "否" --> D{"STRINGS.zh 含 key?"}
    D -- "是" --> E["返回中文值"]
    D -- "否" --> F["原样返回 key"]
```

关键节点说明：

- `lang` 非法时，`const dict = STRINGS[lang] || STRINGS.zh`（L276）会把字典直接回退为中文。
- 若目标语言字典缺词，自动使用中文字典兜底；若中文也缺词，则原样返回 key，便于开发期发现遗漏词条。
- `en` 字典允许不完整，未翻译的新词条会暂时显示中文。

### 边界条件与扩展点

- 边界：翻译函数为纯函数，无 DOM 依赖，可在单元测试中断言；`LANGUAGES` 与 `STRINGS` 需同步维护。
- 扩展点：新增语言只需在 `STRINGS` 增加新字典并加入 `LANGUAGES`；新增词条只需在 `zh`/`en` 字典中增加同名 key，`en` 缺失时自动回落中文。

## Monaco 编辑器初始化：lib/monaco-setup.js

### 模块职责

- 绑定本地打包的 `monaco-editor`（无 CDN），供 `@monaco-editor/react` 使用。
- 通过 Vite `?worker` 导入编辑器与各语言 worker，在 Electron + Vite 环境中正确装配。
- 文件注释明确：仅在 `main.jsx` 导入一次（副作用导入），须在 `<App>` 渲染前完成。

### 调用链

`main.jsx` 在入口处（L3）先 `import "./lib/monaco-setup.js"`，随后再渲染 React 应用；monaco-setup 内部依次完成 Monaco 实例导入、`self.MonacoEnvironment` 设置、`loader.config` 配置。

```mermaid
flowchart TD
    A["main.jsx"] --> B["import './lib/monaco-setup.js' 副作用导入"]
    B --> C["import monaco-editor 本地包"]
    B --> D["?worker 导入 editor/json/css/html/ts worker"]
    C --> E["设置 self.MonacoEnvironment.getWorker"]
    D --> E
    E --> F["按 label 路由到 json/css/html/ts/editor worker"]
    F --> G["loader.config({ monaco })"]
    G --> H["@monaco-editor/react 渲染使用本地 Monaco"]
```

关键节点说明：

- `self.MonacoEnvironment.getWorker`（L11-L19）根据语言标签返回对应 worker：`json` → jsonWorker，`css/scss/less` → cssWorker，`html/handlebars/razor` → htmlWorker，`typescript/javascript` → tsWorker，其余一律回退 editorWorker。
- `loader.config({ monaco })`（L21）让 `@monaco-editor/react` 使用已捆绑的本地 Monaco 实例，避免从 CDN 加载。
- worker 全部由 Vite `?worker` 语法打包为独立文件，适配 Electron 离线环境。

### 边界条件与扩展点

- 边界：必须一次性副作用导入；未识别的语言 label 回退到 editorWorker，保证基础编辑能力可用。
- 扩展点：新增语言支持时，添加对应 `?worker` 导入并在 `getWorker` 中增加 label 分支；升级 Monaco 版本只改依赖，无需改动本文件。

## API 封装：lib/api.js 与 Electron 桥

### 模块职责

- `lib/api.js` 提供统一入口 `getApi()`，返回 preload 暴露到 `window.deepseek` 的桥对象；无桥时返回 `null`。
- `gui/preload.js` 通过 `contextBridge.exposeInMainWorld("deepseek", ...)` 将主进程 `ipcRenderer.invoke` 通道安全暴露给渲染层，是 api.js 的底层契约。

### 调用链

组件/Hook 调用 `getApi()`；在 Electron 中拿到完整桥对象，在纯浏览器开发/样式预览中拿到 `null` 并降级为离线状态。每个桥方法对应一个 IPC 通道，返回值均为 Promise。

```mermaid
sequenceDiagram
    participant C as React 组件/Hook
    participant A as getApi()
    participant B as window.deepseek
    participant M as Electron 主进程
    C->>A: getApi()
    alt 存在 window.deepseek
        A-->>C: 桥对象（全部方法）
        C->>B: send / getConfig / listTree 等
        B->>M: ipcRenderer.invoke(channel, ...)
        M-->>B: 结果
        B-->>C: Promise resolve
    else 浏览器开发环境
        A-->>C: null
        C-->>C: UI 渲染为离线/无内核桥接状态
    end
```

关键节点说明：

- `getApi()`（api.js L2-L4）先判 `typeof window === "undefined"`，再判 `window.deepseek` 是否存在，避免非浏览器环境报错。
- `onKernelEvent`（preload.js L11-L15）返回取消订阅函数，供 Hook 在卸载时清理。
- `respondSensitive`（preload.js L7-L8）注释明确：这是敏感文件提醒的回答，不是权限审批，不经权限引擎、不进审批缓存。

### 桥方法分组（来自 preload.js）

- 会话与内核事件：`send`、`interrupt`、`getTimeline`、`onKernelEvent`
- 审批与敏感文件：`approve`、`respondSensitive`
- 上下文与用量：`getSnapshot`、`getUsage`
- 配置与偏好：`getPreferences`、`setPreferences`、`getConfig`、`setConfig`、`getSettings`
- 会话/分支/检查点：`listBranches`、`getActiveBranch`、`listCheckpoints`、`rewindPreview`、`rewindApply`、`activateBranch`、`listSessions`
- 文件系统：`listTree`、`readFile`、`writeFile`
- API/模型：`listApiProfiles`、`saveApiProfile`、`deleteApiProfile`、`activateApiProfile`、`listModels`、`testConnection`
- 改动与回滚：`listChanges`、`describeChange`
- 项目：`listProjects`、`addProject`、`removeProject`、`switchProject`、`pickProjectFolder`、`revealProject`
- 窗口控制：`minimize`、`maximizeToggle`、`closeWindow`

### 边界条件与扩展点

- 边界：桥缺失时（纯浏览器开发）所有相关 UI 显示离线/不可用文案，例如字符串中的 `offline`（"离线(无内核桥接)"）与 `settings.noBridge`（"无内核桥接,设置不可用"）。
- 扩展点：新增 IPC 能力只需在 `preload.js` 中增加一行 `method: (...args) => ipcRenderer.invoke("channel", ...args)`；因为 `getApi()` 返回整个 `window.deepseek` 对象，渲染层立即可用，`api.js` 无需改动。

Sources: [gui/src/i18n/strings.js](gui/src/i18n/strings.js#L1-L285), [gui/src/lib/monaco-setup.js](gui/src/lib/monaco-setup.js#L1-L22), [gui/src/main.jsx](gui/src/main.jsx#L1-L13), [gui/src/lib/api.js](gui/src/lib/api.js#L1-L5), [gui/preload.js](gui/preload.js#L1-L52)
