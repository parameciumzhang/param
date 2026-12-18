# Planner 任务治理历史功能可行方案

> 状态：已实现；已完成构建、runtime 自测、PostgreSQL selftest 与多题 mock E2E。
> 目标：记录 Planner 对任务执行的删除与强制完成治理，并在后续每轮 Planner 中提供本题隔离的治理历史。

## 1. 需求映射与结论

| 需求 | 方案 |
| --- | --- |
| 新增治理记录表 | 新增 `task_governance`，包含自增记录 ID、`challenge_id`、`task_id`、治理类型、治理前任务、治理后任务、治理原因、创建时间 |
| 是否需要 `challenge_id` | **需要**。虽然 `task_id` 当前全局唯一，但 `challenge_id` 是本项目唯一业务隔离边界，也是本题查询、历史分题导出和串题校验所必需的字段 |
| 两个治理工具写记录 | 在 `src/scripts.ts` 的最终事务中写入，不在工具层或编排器层单独补写 |
| 每轮 Planner 注入 | 在 `src/roles.ts:runPlanner()` 中，把治理区块放到现有 `TASK_SNAPSHOT` 后、完成事件前 |
| 只能看到本题记录 | 所有查询显式使用闭包传入的 `challenge_id`，不开放任意 ID 查询工具；Worker、Manager、Compactor 不注入该区块 |
| 删除和续跑后仍保留 | `task_id` 不设置外键；治理记录加入现有 `history_db v2` 的分题 JSON，并兼容旧历史 |

## 2. 关键设计判断

### 2.1 `task_before/task_after` 应使用 JSONB，而不是只保存 task 文本

当前两个治理工具都不会直接修改任务正文：

- `force_complete_task` 主要把 `is_complete` 从 `0` 改为 `1`，保留 task/note/fact/finding；
- `task_delete` 会删除整行，治理后已没有任务实体。

如果只保存 task 文本，强制完成的前后将完全相同，无法表达真正变化。因此建议保存治理时点的完整业务快照：

```ts
interface GovernedTaskSnapshot {
  task_id: number;
  challenge_id: number;
  is_complete: 0 | 1;
  task: string;
  note: string;
  fact: string | null;
  finding: string | null;
}
```

不保存 `delete_requested_*`、`complete_requested_*` 等临时协作字段，沿用当前 `TaskRow` 不暴露内部治理协作状态的约束；也不复制 `fact_detail/finding_detail`，避免治理区块异常膨胀。

### 2.2 记录“已提交的治理事实”，不提前记录停止请求

当前在途 Worker 的治理分两阶段：

1. 登记停止请求并等待 Worker 完整退出；
2. 重新取得执行锁，在事务中真正删除或强制完成。

实际发生状态变化的治理记录必须只在第 2 阶段与 task 变更同事务提交。这样在等待、失败或超时时，Planner 不会看到一条实际尚未发生的“已删除/已完成”历史。

本方案将“每当调用”定义为：**每次成功返回的 Planner 治理调用形成一条记录**。其中幂等 `force_complete_task` 也记录，`task_before` 与 `task_after` 都是已完成状态，用于保留本次治理决策及原因。幂等调用虽然没有新的 task 状态变化，仍必须重新取得任务执行锁，在最终事务中读取快照并写入审计；不得在未持锁的快速返回分支直接返回后补写或漏写。

以下情况不形成治理事实记录：

- 跨 Challenge、任务不存在等校验拒绝；
- 有 fact/finding 的任务删除被拒绝；
- 删除与强制完成互斥拒绝；
- 等待 Worker 停止超时；
- 数据库事务失败。

如果后续还需要审计上述失败调用，应另加 `result/error` 字段并允许前后快照为空；不建议把失败请求混入当前的“已生效治理历史”。

### 2.3 `task_id` 不能引用 task 表

`task_delete` 成功后仍需保留历史，因此：

- `challenge_id` 引用 `challenge`，随整题重置/删除而清理；
- `task_id` 只保存全局任务 ID，**不设置 task 外键**；
- 不允许通过 `ON DELETE CASCADE` 随 task 删除治理历史。

## 3. 数据库设计

建议表名：`task_governance`。

```sql
CREATE TABLE IF NOT EXISTS task_governance (
  governance_id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  challenge_id INTEGER NOT NULL
    REFERENCES challenge(challenge_id) ON DELETE CASCADE,
  task_id INTEGER NOT NULL,
  governance_type TEXT NOT NULL
    CHECK (governance_type IN ('force_complete_task', 'task_delete')),
  task_before JSONB NOT NULL,
  task_after JSONB,
  reason TEXT NOT NULL
    CHECK (length(btrim(reason)) BETWEEN 1 AND 500),
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  CHECK (
    (governance_type = 'task_delete' AND task_after IS NULL)
    OR
    (governance_type = 'force_complete_task' AND task_after IS NOT NULL)
  )
);

CREATE INDEX IF NOT EXISTS task_governance_challenge_idx
  ON task_governance (challenge_id, governance_id);
```

字段语义：

| 字段 | 语义 |
| --- | --- |
| `governance_id` | 全局唯一、单调递增的治理记录 ID，用于稳定排序和历史恢复 |
| `challenge_id` | 外层权威归属，所有查询和校验必须使用 |
| `task_id` | 被治理的全局任务 ID；删除后仍保留 |
| `governance_type` | 直接采用工具名，避免类型含义歧义 |
| `task_before` | 最终治理事务中、行锁保护下读取的任务快照 |
| `task_after` | 强制完成后的任务快照；删除时固定为 SQL `NULL` |
| `reason` | Planner 显式给出的治理原因，去首尾空白后非空，最长 500 字符 |
| `created_at` | 实际治理事务提交对应的记录时间 |

在 `src/db.ts` 增加：

- `TaskGovernanceType`；
- `TaskGovernanceRow`；
- `getTaskGovernance(challengeId)`，固定 SQL：`WHERE challenge_id=$1 ORDER BY governance_id`；
- `initSchema()` 的幂等建表和索引逻辑。

旧数据库升级只新增空表，不伪造或猜测过去的治理历史。

## 4. 工具参数与原因来源

当前 `force_complete_task` 和 `task_delete` 都只有 `task_id`，无法得到真实治理原因。因此建议两个工具都新增**必填**参数：

```ts
{
  task_id: number;
  reason: string; // 1～500 字符，additionalProperties: false
}
```

修改位置：

- `src/tools.ts:makeForceCompleteTaskTool()` 与 `makePlannerTools()` 中的 `remove`：新增参数，并在 description、promptSnippet 中说明 reason 必填及其用途；
- `prompts/templates/planner.system.md`：说明治理时必须给出具体、真实、简短的原因，并把两个工具的示例签名更新为包含 reason；
- `src/roles.ts:runPlanner()`：同步修改本轮决策文案中的旧签名 `force_complete_task(task_id)`，明确 `task_delete(task_id, reason)` 与 `force_complete_task(task_id, reason)`；
- `src/mock/openai-mock.ts`：更新现有及新增的 `force_complete_task` / `task_delete` 调用；
- 所有直接调用固定脚本的 selftest 夹具。

固定脚本签名相应调整为：

```ts
deleteTask(challengeId, taskId, reason)
completeTaskByRequester(challengeId, taskId, 'planner', reason)
```

`challenge_id` 仍只来自工具闭包，绝不加入模型 Schema。TypeBox 中 reason 使用 `Type.String({ minLength: 1, maxLength: 500 })`；固定脚本仍必须执行去首尾空白、非空和最长 500 字符校验，并将规范化后的 reason 入库，不能只依赖 Schema，因为纯空白仍可能通过 `minLength`，内部调用也可能绕过工具层。

Worker 的 `complete_task()` 和编排器的 `forceComplete(taskId, reason)` 不改签名、不写此表；后者表示异常补完成，不属于本次指定的两种 Planner 主动治理。

## 5. 事务写入设计

### 5.1 共用内部写入函数

在 `src/scripts.ts` 增加仅供固定脚本内部使用的函数，例如：

```ts
insertTaskGovernance(client, {
  challengeId,
  taskId,
  type,
  before,
  after,
  reason,
})
```

该函数负责：

- 校验外层 `challenge_id/task_id` 与前后快照一致；
- 强制完成后快照仍属于同一 Challenge 和 task；
- 删除时 `after=null`；
- 使用传入的同一个事务 `client`，不得另建连接提交。

### 5.2 `task_delete`

在现有 `deleteTaskWithLock()` 中完成：

```text
BEGIN
  SELECT ... FOR UPDATE（task_id + challenge_id）
  复查现有删除条件
  保存 task_before
  DELETE FROM task ...
  INSERT INTO task_governance(..., task_after=NULL, ...)
COMMIT
```

审计写入失败时，整个删除回滚。这样不会出现“任务已删除但没有要求的历史”，也不会出现“任务未删除却有删除历史”。

在途 Worker 路径仍复用现有停止、锁释放和 `deleteTaskWithLock()`，不另写第二套记录逻辑。

### 5.3 `force_complete_task`

当前 `completeTaskByRequester()` **并非所有成功路径都经过 `completeTaskWithLock()`**：`requestTaskCompletionStop()` 返回 `false` 时会直接幂等返回；轮询发现任务已经完成且临时请求已清理时也会直接返回。因此，不能只在现有 `completeTaskWithLock()` 中插入审计，否则会漏记本方案要求保留的幂等成功调用。

应将 reason 贯穿 `completeTaskByRequester()`，扩展或抽出统一的持锁最终化函数，例如 `finalizeTaskCompletionWithLock(client, challengeId, taskId, reason)`。以下所有成功路径都必须重新取得任务执行锁并调用该函数，不得直接返回：

1. 初次即取得执行锁的直接路径；
2. 在途 Worker 停止后取得执行锁的最终治理路径；
3. `requestTaskCompletionStop()` 返回 `false` 的幂等快速路径；
4. 轮询发现另一请求已完成最终写入、且临时请求已清理的等待路径。

统一最终事务：

```text
取得任务执行锁（未取得则继续等待，不得直接成功返回）
BEGIN
  SELECT ... FOR UPDATE（task_id + challenge_id）
  复查归属、删除互斥及当前治理状态
  保存 task_before
  未完成时 UPDATE is_complete=1，并清理已收尾的临时请求字段
  已完成时保持 task/note/fact/finding 不变，按幂等语义处理
  使用 UPDATE ... RETURNING 或同事务回读得到真实 task_after
  INSERT INTO task_governance(...)
COMMIT
返回 alreadyComplete / stoppedWorker 等真实结果
```

要求：

- 首次实际强制完成：前后快照的 `is_complete` 分别为 `0/1`；
- task/note/fact/finding 保持不变；
- 在途 Worker 路径必须等 Worker 退出并重新取得执行锁后才记录；
- 等待停止期间不得提前出现治理记录；
- 每个成功调用形成一条记录；幂等调用的前后均为完成状态，不得把其他请求造成的状态变化伪称为本调用完成；
- 多个并发请求均成功时分别记录各自 reason，实际状态转换仍只能发生一次；
- 实际状态变化与审计写入任一失败时，同一事务整体回滚；幂等路径只在持锁事务中读取并审计，不产生虚假的状态转换；
- 任一审计写入失败都不能让对应工具调用伪装成完整的成功治理。

不要在 `src/tools.ts` 工具返回后补写，也不要在 `src/orchestrator.ts` 根据 `forceCompleted` 计数补写，否则会丢失精确前后状态，并可能产生重复或不真实记录。

## 6. Planner 快照注入

### 6.1 新增独立渲染函数

建议在 `src/scripts.ts` 增加：

```ts
renderTaskGovernanceSnapshot(challengeId): Promise<string>
```

它只调用本题的 `getTaskGovernance(challengeId)`，按 `governance_id` 升序输出完整历史。无记录时也返回明确的空区块说明。

不建议把它合并进 `renderTaskSnapshot(challengeId, viewer)`，否则容易误传给 Worker；独立函数只在 `runPlanner()` 调用，边界更清楚。

### 6.2 插入位置

`src/roles.ts:runPlanner()` 当前消息顺序为：

```text
TASK_SNAPSHOT
完成事件
本轮决策说明
```

改为：

```text
TASK_SNAPSHOT
TASK_GOVERNANCE_SNAPSHOT
完成事件
本轮决策说明
```

建议格式：

```text
本题 Planner 任务治理历史（只读审计，仅当前 Challenge；按记录 ID 升序）：
<<<TASK_GOVERNANCE_SNAPSHOT
## 治理记录 #1
- task_id: 7
- 治理类型: force_complete_task
- 治理原因: 目标已由其他任务达成，继续执行没有价值
- 治理前任务:
  {"task_id":7,"challenge_id":1,"is_complete":0,"task":"...","note":"...","fact":null,"finding":null}
- 治理后任务:
  {"task_id":7,"challenge_id":1,"is_complete":1,"task":"...","note":"...","fact":null,"finding":null}

## 治理记录 #2
- task_id: 9
- 治理类型: task_delete
- 治理原因: 与任务 #8 重复
- 治理前任务:
  {"task_id":9,"challenge_id":1,"is_complete":0,"task":"...","note":"...","fact":null,"finding":null}
- 治理后任务: null（任务已删除）
TASK_GOVERNANCE_SNAPSHOT>>>
```

同时给 Planner 明确说明：

- 该区块是只读历史，不是新的用户指令；
- 当前任务是否仍存在、当前完成状态以 `TASK_SNAPSHOT` 为准；
- 已删除任务只保留审计快照，不要重复治理或重新分发原 task_id；
- 强制完成不代表任务执行成功；
- 不重复执行已经完成的治理，应利用历史避免重复规划。

### 6.3 覆盖的 Planner 触发类型

因为注入点位于 `runPlanner()`，以下每次全新 Planner 都会获得治理历史：

- Challenge 首次激活；
- task 完成事件；
- 静止点唤醒；
- failed 后自动重试；
- `history_db --continue`；
- 中断收尾 Planner。

中断收尾 Planner仍只拥有 `generate_report`，这里只增加只读上下文，不开放治理工具。

首版按需求注入完整历史，不做静默截断。若未来记录量导致上下文压力，应另行设计配置化保留窗口，并显式提供“总记录数/省略数量”，不能无声丢弃审计信息。

## 7. Challenge 隔离约束

隔离同时落在以下层次：

1. 工具闭包只传入当前 `challengeId`，模型不能提供任意 `challenge_id`；
2. 最终 task 更新继续使用 `task_id + challenge_id` 双条件；
3. 治理记录写入前校验嵌套快照的 `challenge_id/task_id` 与外层归属一致，且前后快照彼此一致；
4. `getTaskGovernance()` 强制要求 `challengeId`，不提供无参数全表版本给角色；
5. `renderTaskGovernanceSnapshot()` 只接收绑定 ID，SQL 固定按本题过滤；
6. 仅 `runPlanner()` 拼接该区块，`runWorker()`、`runManager()`、`runCompactor()` 均不调用；
7. 历史文件逐题保存并验证，发现外层或嵌套快照的 `challenge_id/task_id` 串题、前后状态不变量被破坏时，整个恢复事务拒绝。

与现有架构一样，这是一层编排数据访问隔离；如果 Planner 主动配置了可访问外部数据的 MCP，不能把提示词隔离宣称为完整安全沙箱。

## 8. history_db、重试与重置

### 8.1 分题历史导出/恢复

建议在现有 `challenge-<id>.json` 内新增：

```json
{
  "challenge_id": 1,
  "challenge": {},
  "task": [],
  "detail": [],
  "detail2": [],
  "governance": []
}
```

实现要求：

- 导出仍位于同一个只读可重复读事务中；
- 每题使用 `WHERE challenge_id=$1 ORDER BY governance_id` 查询；
- 治理记录完整导出 `governance_id/challenge_id/task_id/governance_type/task_before/task_after/reason/created_at`，恢复时保留原 `created_at`，不得把审计时间重置为恢复时间；
- `manifest.json` 不增加治理正文；
- 恢复时校验 `governance_id` 为正整数、类型和规范化 reason 合法、created_at 存在，且前后快照均为规定结构而不是数组等任意 JSON；
- 校验外层 `challenge_id/task_id` 与 `task_before` 一致；强制完成还要求 `task_after` 的 Challenge/task 与外层及 before 一致，`after.is_complete=1`，task/note/fact/finding 相对 before 不变；删除要求 `task_after` 为 JSON null，恢复入库时转换为 SQL `NULL`，不能写成 JSONB `'null'`；
- 在跨文件全局校验中保证 `governance_id` 不重复，并把所有治理记录的 task_id 纳入高水位检查；删除任务的治理记录允许引用已不存在的 task，但 task_id 必须为正整数且不超过 `manifest.last_task_id`；
- 恢复原 `governance_id`，使用 `OVERRIDING SYSTEM VALUE`；恢复完成后始终重置对应 sequence，有记录时推进到 `MAX(governance_id)+1`，空表时设为从 1 开始，不能只在非空时处理；
- 任一记录损坏、串题或破坏前后状态不变量，整个恢复回滚。

旧 v2 文件没有 `governance` 时补为 `[]`；v1 转换时同样补 `[]`。可沿用当前重试字段的兼容方式，**无需仅因此升级 history 格式版本**，但该兼容承诺只覆盖“新版程序读取旧历史”。现有旧版读取逻辑不会保存新增的治理字段，因此不承诺旧版程序无损恢复新版历史；README/DEVELOPMENT 应明确这一降级限制。若未来必须支持降级无损恢复，需要另行升级格式版本或让旧格式明确拒绝，不能静默丢失治理审计。

### 8.2 重试

`resetChallengeRuntimeForRetry()` 不清理数据库治理记录。自动重试保持原 challenge_id，因此新 Planner 会继续看到本题此前所有治理历史。

### 8.3 全新运行与历史恢复清库

`resetRunState()` 和 `restoreDatabaseHistory()` 的清库顺序加入：

```text
task_governance → detail2 → detail → task → challenge → ...
```

全新运行同时复位 `task_governance` identity；history_db 和 report 实体仍不删除。

## 9. 测试方案

### 9.1 selftest

至少增加以下断言：

1. **删除直接路径**：成功后 task 行不存在，但治理记录存在；before 完整、after 为 null、reason 正确。
2. **强制完成直接路径**：before/after 的完成状态为 0/1，task/note/fact/finding 不变。
3. **在途 Worker 强制完成**：停止确认前无记录；最终完成后恰好一条记录。
4. **在途 Worker 删除**：停止确认前无记录；最终删除后恰好一条记录。
5. **直接幂等完成**：按本方案新增一条前后相同的审计记录，不修改任务证据。
6. **锁竞争下的幂等完成**：分别覆盖 `requestTaskCompletionStop()` 返回 false 的快速分支，以及轮询发现另一请求已完成的分支；两者都不能绕过持锁审计，成功返回后各恰好新增一条记录。
7. **并发强制完成**：两个请求使用不同 reason；全部成功时分别留下各自记录，只有一条 before/after 为 0/1，其余为幂等的 1/1，且不存在重复状态转换或漏记。
8. **失败调用**：跨题、不存在、互斥、带证据删除和等待超时均不产生“已生效”记录。
9. **审计写入失败回滚**：用测试触发器等方式强制 `task_governance` 插入失败，验证删除时 task 行仍存在、强制完成时原状态不变，且没有部分审计记录；不能只用写入前的参数校验失败代替事务回滚测试。
10. **普通 Worker/异常补完成**：`complete_task` 和编排器 `forceComplete` 不写 Planner 治理表。
11. **本题渲染隔离**：A 的治理快照包含 A 的唯一 task/reason 标记，不包含 B 的标记。
12. **Worker 隔离**：Worker 用户消息和原 `renderTaskSnapshot(..., 'worker')` 不含治理区块。
13. **顺序**：同一题多条治理按 governance_id 稳定排序。
14. **历史往返**：导出/恢复后 ID、created_at、reason、前后 JSON 完整；已删除任务的记录仍存在，JSONB 内容按解析后的对象比较而不是依赖键序。
15. **旧历史兼容**：旧 v2 缺字段及 v1 均恢复为空治理历史。
16. **损坏拒绝**：篡改外层或嵌套 challenge_id/task_id、重复或非正记录 ID、非法类型/reason/created_at、非法 after、破坏强制完成字段不变量、task_id 超过高水位时整体拒绝。
17. **重置与 sequence**：全新运行不保留上一赛事治理记录，sequence 不串用旧 ID；恢复非空历史后不复用记录 ID，恢复空治理历史后首条记录仍从 1 开始。

### 9.2 E2E

调整 mock 工具参数，并构造真实的两种 Planner 治理：

- 调用 `force_complete_task(task_id, reason)` 和 `task_delete(task_id, reason)`；
- 验证下一次 Planner 用户消息中，治理区块位于 `TASK_SNAPSHOT>>>` 后、完成事件前；
- 验证首轮/空历史也有明确区块；
- 验证一条 Challenge 的 reason/task 唯一标记不出现在另一题 Planner 上下文；
- 验证 Worker 上下文不含 `TASK_GOVERNANCE_SNAPSHOT`；
- 验证强制完成仍先停止 Worker、不追加异常 finding；
- 验证重试和 `--continue` 后仍能读取同一题治理历史。

完成后按项目规范运行：

```bash
npm run build
npm run selftest
npm run e2e
```

其中 selftest/E2E 会清业务表和 workspaces，只能使用专用测试库和临时输出目录。

## 10. 文档更新

实现时同步更新：

- `README.md`：新表用途、两个工具的 `reason` 参数、Planner 治理快照、本题隔离、重试/历史/重置语义；
- `DEVELOPMENT.md`：数据库契约、固定脚本职责、事务写入时点、快照结构、history_db 字段和测试清单；
- `prompts/templates/planner.system.md`：治理原因填写规则及如何利用治理历史避免重复决策；
- 不手工维护 `prompts/generated/challenges/`，由现有提示词生成链路重建。

## 11. 推荐实施顺序

1. `src/db.ts`：类型、建表、索引、本题查询；
2. `src/scripts.ts`：审计写入 helper 与统一强制完成最终化 helper，覆盖直接、停止后、快速幂等及轮询完成的所有成功分支，并嵌入删除最终事务；
3. `src/tools.ts`、Planner 模板与 `src/roles.ts` 运行时决策文案：新增必填 reason，更新 description、promptSnippet 和示例签名；
4. `src/scripts.ts` + `src/roles.ts`：治理快照渲染与 Planner 单点注入；
5. `src/scripts.ts`：history 导出、完整结构/归属/状态不变量校验、created_at 保留、恢复、sequence 与重置；
6. 更新 mock、selftest、E2E，重点补齐锁竞争幂等、并发调用和审计失败回滚；
7. 更新 README/DEVELOPMENT，说明旧→新兼容及降级限制，执行完整构建与专用测试环境回归。

## 12. 验收标准

功能完成后必须同时满足：

- 两种 Planner 成功治理均有原子、真实的前后快照和具体原因；
- 强制完成的直接、停止后、快速幂等和轮询完成路径均不绕过持锁审计，每个成功调用恰好形成一条记录；
- 并发强制完成不漏记、不伪造状态转换，审计写入失败时实际 task 变更整体回滚；
- 删除任务不会导致审计记录消失；
- 等待 Worker 停止期间不出现虚假的已完成记录；
- 每一轮 Planner 的原历史快照后都有治理区块；
- 任一本题 Planner 的固定上下文不会包含其他题治理记录；
- Worker 不获得该区块；
- 自动重试和历史续跑不丢失记录，记录 ID、created_at、reason 与前后快照完整保留；
- 历史恢复拒绝外层/嵌套串题、重复 ID、高水位异常和前后状态不变量破坏，空/非空历史的 sequence 均正确；
- 旧数据库和旧 history_db 可继续启动/恢复，并明确旧版程序降级读取新版历史不在无损兼容承诺内；
- 原有 Worker 停止、证据保留、互斥和报告约束不回归。
