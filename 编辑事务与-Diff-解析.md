# 编辑事务与 Diff 解析

> 原子应用补丁并解析 unified diff。本页覆盖三条职责线：**diff 解析**（文本 → 结构化 patch）、**文本补丁应用**（patch → 文件变更）、**事务保证**（快照 → 应用 → 失败回滚），并说明它们如何被上层编辑服务编排。

## 模块职责

- **diff-parser.js** — 解析入口。从模型/调用方文本中提取 unified diff（兼容 fenced code block），调用底层解析器得到结构化补丁数组，生成 create/delete/modify 摘要，并在应用前校验所有路径都安全落在工作区内。
- **patch.js** — 底层补丁引擎。提供 `extractUnifiedDiff`（提取 diff 文本）、`parseUnifiedDiff`（逐行解析 patch 与 hunk）、`applyPatchToText`（将 hunk 应用到字符串）、`applyUnifiedDiff`（落盘到文件系统）四大能力。
- **edit-transaction.js** — 事务层。以"先快照、后应用、失败恢复"的语义原子执行一次 diff 应用；同时提供变更记录哈希增强、回滚冲突检测、回滚记录应用、事务 ID 与错误归一化等辅助函数。
- **edit-service.js**（编排参照） — 调用上述两层的实际入口。`apply()` 将解析、路径校验、恢复日志、所有权断言、故障注入与事件发布串联成完整事务流程。

## 主要文件

| 文件 | 职责 |
| --- | --- |
| [src/edits/diff-parser.js](src/edits/diff-parser.js#L1-L49) | 规范化、解析、路径安全校验、摘要格式化 |
| [src/patch.js](src/patch.js#L1-L221) | unified diff 提取、解析、文本与文件级应用 |
| [src/edits/edit-transaction.js](src/edits/edit-transaction.js#L1-L239) | 原子事务、快照/恢复、回滚辅助 |
| [src/edits/edit-service.js](src/edits/edit-service.js#L1-L289) | 编辑服务编排（preview/apply/rollback） |

## 调用链

```
编辑服务 apply()
 ├─ parseDiff(diff)                 → { diff, patches, summary, files }
 ├─ assertDiffPathsSafe(patches)    → 路径逃逸预检
 ├─ store.capture / journal.open    → 记录变更计划与恢复日志
 ├─ applyDiffTransaction            → 事务核心
 │   ├─ snapshotTouchedFiles        → 记录每个文件 before 状态
 │   ├─ applyUnifiedDiff            → parseUnifiedDiff → applyPatchToText → 写盘
 │   └─ （失败）restoreSnapshots    → 回滚全部已写文件
 ├─ store.finalize                  → 写入变更记录
 └─ journal.commit                  → 提交恢复日志
```

## 解析管线

```mermaid
flowchart LR
    A[模型/调用方文本] --> B[extractUnifiedDiff<br/>提取围栏或 diff 起始行]
    B --> C[normalizeUnifiedDiff<br/>trim 并校验必备头]
    C --> D[parseUnifiedDiff<br/>逐行解析 patch 与 hunk]
    D --> E[summarizeDiff<br/>得到 create/delete/modify]
    E --> F[assertDiffPathsSafe<br/>工作区路径校验]
    F --> G[applyUnifiedDiff<br/>逐 patch 读写文件]
```

关键节点：

1. **提取**：`extractUnifiedDiff` 优先匹配 ` ```diff ` / ` ```patch ` 围栏块；无围栏时从整段文本中找 `diff --git ` 或 `--- ` 起始行，避免模型解释性文字进入补丁。
2. **规范化**：`normalizeUnifiedDiff` 对提取结果 `trimEnd()`，并要求文本必须包含 `--- ` 或 `diff --git `，否则抛 `unified diff is required`。
3. **解析**：`parseUnifiedDiff` 逐行识别 `diff --git`（新 patch）、`---`/`+++`（old/new 路径）、`@@`（hunk 头）以及 ` `、`+`、`-` 行；路径经 `normalizeDiffPath` 去掉 `a/`、`b/` 前缀，`\ No newline` 行被跳过。
4. **校验**：`validatePatch` 强制 `oldPath`/`newPath` 成对；`parseHunkHeader` 解析 `@@ -oldStart[,oldCount] +newStart[,newCount] @@`，非法头立即抛错。
5. **应用**：`applyPatchToText` 逐 hunk 推进游标，context 行与 `-` 行必须和原文一致（`assertLine`），否则抛"上下文不匹配"；hunk 序号倒退则抛"重叠的 hunk"。

## 事务流水线

```mermaid
sequenceDiagram
    participant ES as 编辑服务 apply()
    participant J as 恢复日志
    participant D as 解析器 diff-parser
    participant T as 事务层 edit-transaction
    participant P as 补丁引擎 patch.js
    participant FS as 文件系统
    participant St as 变更存储

    ES->>D: parseDiff(diff)
    D-->>ES: diff, patches, summary, files
    ES->>D: assertDiffPathsSafe(patches)
    ES->>J: journal.open(kind=edit, tx_id, paths)
    ES->>T: applyDiffTransaction(parsed, tx_id)
    T->>T: snapshotTouchedFiles(patches)
    T->>P: applyUnifiedDiff(diff, projectRoot)
    P->>FS: 读原文件 / 写新文件 / unlink
    P-->>T: changedFiles
    T-->>ES: 事务结果(含 snapshots)
    alt 应用失败
        T->>T: restoreSnapshots(snapshots)
        T-->>ES: 抛错(restored=true, restored_files)
        ES->>J: journal.abort(tx_id)
        ES-->>ES: 发布 file:transaction_failed
    else 应用成功
        ES->>St: store.finalize(plan, transaction)
        St-->>ES: change record
        ES->>J: journal.commit(tx_id, files)
        ES-->>ES: 发布 transaction_committed / diff_applied
    end
```

关键节点：

1. **预检与快照**：写盘前 `snapshotTouchedFiles` 对每个 patch 记录 before 内容、sha256 哈希、字节数与 mtime；新建 patch 若目标已存在则直接抛错，杜绝覆盖。
2. **应用与回滚**：`applyDiffTransaction` 先快照再调用 `applyUnifiedDiff`；任何写盘失败都会在 catch 中调用 `restoreSnapshots`，将已写文件恢复原样、删除新建文件并清理空目录，然后在 error 对象上挂载 `transaction_id`、`restored`、`restored_files`、`failed_files` 后重新抛出。
3. **元数据持久化**：应用成功后，`store.finalize` 写入变更记录；若 finalize 失败，编辑服务会用同一事务的 snapshots 再次 `restoreSnapshots` 并 `journal.abort`（见 edit-service.js L104-L121），保证磁盘与元数据一致。
4. **恢复日志契约**：`journal.open` 在改动前写入 `paths`，`journal.commit` 在 finalize 成功后提交，`journal.abort` 在任意失败路径撤回——崩溃后恢复服务可据此判断事务是否完成。

## 关键状态与数据结构

| 状态对象 | 字段 | 说明 |
| --- | --- | --- |
| 解析结果 | `diff` / `patches` / `summary` / `files` | `files` 为摘要去重后的路径列表，用于事件与日志 |
| patch | `oldPath` / `newPath` / `hunks` | `oldPath === "/dev/null"` 表示新建，`newPath === "/dev/null"` 表示删除 |
| hunk | `oldStart` / `oldCount` / `newStart` / `newCount` / `lines` | `lines` 元素为 `{ type, text }`，type 为 `" "`、`"+"` 或 `"-"` |
| snapshot | `path` / `status` / `existed_before` / `before` / `before_hash` / `before_bytes` / `before_mtime_ms` | 事务前现场，用于回滚与冲突检测 |
| transaction | `transaction_id` / `snapshots` / `applied` / `restored_on_failure` | `applied` 为 `{ changedFiles }` |
| 错误增强 | `transaction_id` / `restored` / `restored_files` / `failed_files` | 失败时挂载到 error 对象，供上层发布事件 |

事务 ID 通过 `makeTransactionId()` 生成：`tx_<base36 时间戳>_<随机 hex>`，贯穿恢复日志、变更记录与事件总线。

## 边界条件

- **空 diff / 无 patch**：`normalizeUnifiedDiff` 拒绝缺少必备头的文本；`parseDiff` 在 `patches` 为空时抛错；`applyUnifiedDiff` 也拒绝空 diff。
- **创建/删除语义**：新建时目标文件已存在 → 抛 `create patch target already exists`；删除时读取原文成功后才 `fs.unlink`，目标未读成功则不会误删。
- **上下文不匹配**：context 行或 `-` 行与原文不一致时中止补丁，`safeTransactionError` 将此类错误归一化为 `patch_failed`。
- **重叠 hunk**：`applyPatchToText` 检测到 `oldStart < cursor` 时抛错，防止同一区域被多次修改。
- **路径安全**：解析层 `assertDiffPathsSafe` 用 `resolveWorkspacePath` 预检；应用层 `applyUnifiedDiff` 用 `resolveInsideRoot` 二次保证所有读写都在项目根内。
- **BOM 与行尾**：读文件时 `stripBom` 剥离 UTF-8 BOM；`joinLines` 保证结果以换行结尾（原文件有结尾换行或结果非空），避免哈希与回滚比对失真。
- **回滚截断守卫**：`applyRollbackRecord` 拒绝任何 `truncated` 文件，绝不把 `before ?? ""` 写入磁盘清空用户文件，错误码 `ROLLBACK_TRUNCATED`。
- **脏文件冲突**：`detectRollbackConflicts` 用 `after_hash` 与当前文件哈希比对，不一致则标记 `dirty`，阻止非强制的回滚。
- **读取异常归一**：`readCurrentFile` 对 `ENOENT`/`EISDIR`/`ENOTDIR` 返回 `{ hash: null, bytes: 0 }`，使删除/目录场景可参与冲突检测。

## 扩展点

- **注入补丁应用器**：`applyDiffTransaction` 通过 `applyDiff` 参数接受自定义实现（默认 `applyUnifiedDiff`），便于测试注入失败或支持自定义补丁格式。
- **恢复日志**：`recoveryJournal.open/abort/commit` 将事务纳入恢复流程；`pathsFromParsedDiff` 提取涉及路径供日志记录，崩溃后由恢复服务重放或清理。
- **故障注入**：编辑服务在 `after-journal-write`、`after-tx-opened-marker`、`after-first-file-write`、`after-manifest-committed`、`after-tx-committed-marker` 等阶段调用 `faults.maybe(...)`，可定向验证回滚与恢复路径。
- **事件总线**：`file:diff_preview`、`file:transaction_started/failed/committed`、`file:diff_applied`、`file:rollback_conflict` 等事件供 CLI/TUI/GUI 渲染进度与结果。
- **错误契约**：`safeTransactionError` 将底层异常归一化为 `patch_failed`、`transaction_finalize_failed`、`transaction_failed_restored` 等稳定错误码，上层 UI 据此渲染稳定文案。

Sources: [src/edits/diff-parser.js](src/edits/diff-parser.js#L1-L49), [src/patch.js](src/patch.js#L1-L221), [src/edits/edit-transaction.js](src/edits/edit-transaction.js#L1-L239), [src/edits/edit-service.js](src/edits/edit-service.js#L1-L289)
