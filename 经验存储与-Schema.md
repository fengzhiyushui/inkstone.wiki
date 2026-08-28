# 经验存储与 Schema

## 模块职责

经验存储与 Schema 模块负责把“经验”定义为可校验、可持久化的结构化记录，并提供项目级存储与读写接口。`experience-schema.js` 定义经验记录（`entry`）和待审批记录（`pending`）的字段约束、文件版本号；`experience-store.js` 实现基于 JSON 文件的原子持久化、串行写队列、逐出日志与门控审批。上游的 `experience-consolidator.js` 在任务边界把模型蒸馏出的经验写入该存储，`experience-retrieval.js` 从该存储读取经验用于提示词构造与风险提示。

## 数据模型与字段约束

经验记录 `entry` 是核心持久化对象，`validateEntry` 强制校验以下字段：

- `id`：非空字符串，全局唯一。
- `kind`：必须是 `"procedural"` 或 `"risk"`。`risk` 经验会触发审批门控。
- `lesson`：非空字符串，描述一条可复用判断。
- `cues`：非空字符串数组，每个元素非空，用于检索匹配。
- `provenance`：对象，记录 `taskId`、`sessionId`、`round`、`subtaskIds` 等来源信息。
- `confidence`：数字，范围 `[0, 1]`。
- `validations`、`misleads`：非负整数，分别表示验证通过与被误导的次数。
- `tier`：只能是 `1|2|3`，数字越小等级越高，检索时权重越大。

`pending` 记录在 `validatePending` 中额外要求 `pendingId` 非空，并复用 `validateEntry` 校验其 `entry`。这保证进入待审批队列的数据同样满足正式库约束。

Schema 注释还定义了运行期状态流 `retrieved → presented → adopted`：经验先被检索到，再被放入提示词，最终只有被规划器声明“采用”且确实呈现过的才参与强化/弱化。该状态不落在持久化字段中。

## 存储结构

`createExperienceStore({ dir, now })` 在指定目录下维护三个文件：

- `experience.json`：正式经验库，结构为 `{ schemaVersion, entries }`。
- `pending.json`：待审批经验，结构为 `{ schemaVersion, pending }`。
- `experience-evictions.jsonl`：追加式逐出日志，每行 `{ id, reason, time }`，用于审计 `below_tier3`、`over_cap`、`merged`、`gated_denied`、`gated_expired` 等原因。

加载时若主文件不存在、JSON 解析失败或 `schemaVersion` 不等于 `FILE_SCHEMA_VERSION`，则返回空数组，避免旧版数据结构污染新逻辑。所有写操作通过异步写队列串行化，每个持久化使用 `atomicWriteJson`（临时文件 + rename），确保崩溃时不会出现半写状态。

```mermaid
flowchart LR
    subgraph Store[experience-store]
        Q[异步写队列] --> M[(内存快照 entries/pending)]
        Q --> A[原子写 experience.json]
        Q --> P[原子写 pending.json]
        Q --> E[追加逐出日志 jsonl]
    end
    C[consolidator] -->|put / upsert / replaceAll| Q
    R[retrieval] -->|all / get| M
    D[approve/deny/prune] -->|resolvePending / prunePending| Q
```

图释：写入侧一律进入队列，按序执行内存修改与文件持久化；查询侧直接读内存快照，不经过队列，读写路径清晰且无中间状态暴露。

## 关键状态与操作

- `entries`：正式经验数组，`all()` 返回副本，`get(id)` 查询单个。
- `pending`：待审批数组，`listPending()` 返回副本。
- `queue`：Promise 链，所有变更操作都通过它排队，保证串行执行。

`put(entry)` 先校验，再按 `id` upsert；`remove(id, reason)` 删除并记录逐出；`replaceAll(next)` 整体替换 `entries`，供批量重算管线使用；`recordEvictions(records)` 批量追加逐出日志。`resolvePending(pendingId, decision)` 在 `approve` 时将 `entry` 写入正式库，否则记录 `gated_denied`；`prunePending(ttlMs)` 对超期 pending 自动执行 deny 并记录 `gated_expired`，保守策略不会自动 approve。`flush()` 返回队列，调用方可等待所有待写操作完成。

## 写入管线（Upsert）

`experience-upsert.js` 的 `upsert` 是完整写入策略：候选经验先与现有库一起聚类去重，再计算分数与 tier，丢弃低于 T3 的条目，超过 `cap` 的按 keep-priority 淘汰，最后通过 `replaceAll` 整体替换并记录逐出原因。keep-priority 依次为 `score` 降序 → `lastReinforced` 新 → `created` 新 → `id` 升序，保证确定性。

`score` 来自 `experience-scoring.js`：`confidence + 0.1 * ln(1 + validations) - decayPerDay * ageDays - 0.2 * misleads`，最终被夹取到 `[0,1]`。聚类使用 `experience-cluster.js` 的 token-set Jaccard，按 `kind` 分桶，默认阈值 `0.6`；有效 cues 少于 2 的低信号条目不参与合并，避免噪声。

```mermaid
flowchart TD
    Cand[候选 entry] --> Cluster[cluster: 按 kind 分桶 + Jaccard >= 0.6 合并]
    Cluster --> Score[score + tierOf]
    Score --> Drop[低于 T3 丢弃]
    Drop --> Cap[超过 cap 按 keep-priority 淘汰]
    Cap --> Replace[store.replaceAll]
    Replace --> Log[recordEvictions]
```

## 检索路径

`experience-retrieval.js` 的 `query` 是只读路径：从 `store.all()` 读取全部 entry，过滤低信号条目，计算 cue 重叠度 × tier 权重（默认 `{1: 3, 2: 2, 3: 1}`），排序后返回 procedural 经验及对应 `presentedIds`，同时单独收集 `riskCues` 供权限风控使用。检索不修改存储，与写入队列解耦。

## 边界条件

- 非法 entry/pending：`put` / `putPending` 会直接 reject。
- 文件损坏或版本不匹配：加载结果为空，进程不崩溃。
- 并发写：队列串行化 + 原子写，避免丢失更新与文件损坏。
- 模型蒸馏失败：consolidator 捕获异常，返回空数组，不写入任何经验。
- 门控过期：只自动 deny，不自动 approve，保持保守。
- 去重导致旧 id 消失：记录 `merged` 逐出，便于审计。
- cap 与 tier 阈值可通过 `upsert` 参数覆盖，默认来自 consolidator 配置（`T1=0.7, T2=0.4, T3=0.2, cap=200`）。

## 主要文件

- `src/core/memory/experience-schema.js` — 字段约束与文件版本。
- `src/core/memory/experience-store.js` — 存储实现、队列、原子持久化。
- `src/core/memory/experience-upsert.js` — 写入管线与逐出策略。
- `src/core/memory/experience-cluster.js` — 去重聚类。
- `src/core/memory/experience-scoring.js` — 分数计算、tier 划分、强化/弱化。
- `src/core/memory/experience-retrieval.js` — 只读查询。
- `src/core/memory/experience-consolidator.js` — 任务结束时触发经验蒸馏与写入。

## 扩展点

- 新增 `kind`：需同步修改 `KIND` 集合、检索逻辑与门控策略。
- 调整衰减/阈值/容量：`upsert` 接受 `thresholds`、`decayPerDay`、`cap`、`dedupThreshold` 参数。
- Gate 策略：可通过 `mode="gated"` 和 `onPending` 扩展为人工审批流或非 risk 类型的门控。
- 持久化升级：若提升 `FILE_SCHEMA_VERSION`，旧文件会被忽略，需提供显式迁移路径。
- 算法替换：consolidator 支持注入自定义 `upsert`，聚类/评分逻辑可独立替换。

Sources: [src/core/memory/experience-schema.js](src/core/memory/experience-schema.js#L1-L37), [src/core/memory/experience-store.js](src/core/memory/experience-store.js#L1-L123), [src/core/memory/experience-upsert.js](src/core/memory/experience-upsert.js#L1-L51), [src/core/memory/experience-retrieval.js](src/core/memory/experience-retrieval.js#L1-L35), [src/core/memory/experience-scoring.js](src/core/memory/experience-scoring.js#L1-L38), [src/core/memory/experience-cluster.js](src/core/memory/experience-cluster.js#L1-L107)
