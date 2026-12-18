# Changelog

## [Unreleased]

### Added

- 新增 `task_governance` 表，按 Challenge 持久化 Planner 的任务删除与强制完成历史。
- 每次成功治理记录治理类型、具体原因、创建时间，以及任务治理前后的 JSONB 业务快照。
- 已删除任务继续保留审计记录；`task_id` 不依赖仍存在的 task 行。
- 每轮 Planner 在任务快照后、完成事件前收到本题完整治理历史；空历史也有明确区块。
- history_db v2 的每题 JSON 新增 `governance` 数组，保存记录 ID、原因、前后快照和原始 `created_at`。

### Changed

- `task_delete` 与 `force_complete_task` 统一为 `task_id + reason` 参数；reason 去首尾空白后必须为 1～500 字符。
- 删除和强制完成的 task 变更与审计写入在同一事务中提交，审计失败时整体回滚。
- 强制完成的直接、Worker 停止后、快速幂等和轮询完成路径均重新取得执行锁后写入审计；每个成功调用恰好形成一条记录。
- 并发强制完成保留各调用方的原因，实际状态转换只发生一次，其余成功调用记录为幂等前后快照。
- 普通 Worker 完成和编排器异常补完成不写 Planner 治理表；Worker、Manager、Compactor 不接收治理历史区块。
- 自动重试和历史续跑保留原 Challenge 的治理记录；全新运行清空治理记录并复位 identity。

### History and compatibility

- 历史恢复校验全局治理记录 ID、task 高水位、外层与嵌套 Challenge/task 归属、前后快照结构和强制完成状态不变量。
- 恢复保留原治理记录 ID 与时间戳，并正确处理空表及非空表的 identity sequence。
- 旧数据库升级时创建空治理表，不伪造历史；旧 v2 缺少 `governance` 时按空数组恢复，v1 历史同样转换为空治理历史。
- 兼容承诺仅覆盖新版程序读取旧历史；不承诺旧版程序无损恢复包含治理记录的新版历史。

### Tests and documentation

- 更新确定性 mock、Planner 模板与运行时决策文案，覆盖真实删除和强制完成调用。
- selftest 新增前后快照、原因规范化、锁竞争幂等、并发治理、审计失败回滚、本题隔离、历史往返和损坏恢复拒绝等断言。
- E2E 验证后续 Planner 的治理区块顺序、真实治理记录及 Worker 隔离。
- 更新 README、DEVELOPMENT 与任务治理历史方案文档。
- 验证通过：TypeScript 构建、runtime 自测 102 项断言、PostgreSQL selftest 358 项断言、多题 mock E2E 282 项断言/场景检查。
