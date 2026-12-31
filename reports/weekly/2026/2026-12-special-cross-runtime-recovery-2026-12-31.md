# December 2026 China Special — 跨运行器的故障恢复：输入、任务、定时槽和重复准入
## China AI Post-hoc Special Event Reconciliation — 2026-12-31

- Repository: lostlight530/china-agentic-observatory
- Special ID: CHINA-S-20261231-aggregate-cross-runtime-recovery
- Record type: POST_HOC_SPECIAL_EVENT_RECONCILIATION / NON_CANONICAL_RESEARCH
- Primary research month: 2026-12; event window: 2026-12-09..2026-12-30
- Actual source recheck: 2026-12-31 Asia/Shanghai; Dec31 尚未自然日终
- Canonical relations: [W50](./2026-W50.md) · [W51](./2026-W51.md) · [W52](./2026-W52.md) · [W53](./2026-W53.md) · [December](../../monthly/2026/2026-12.md); aggregate research is not a second canonical weekly/monthly record

## 1｜Research question / 研究问题

恢复常被作为一种统一功能；12月几个国内Agent项目固定提交呈现的是四个不同恢复单元：用户输入、工具子任务、调度时隙、北向请求；若误将一个单元的成功充当另一个单元恢复完成，重复执行或意外丢失就不能被发现

## 2｜Source evidence / 版本化差异

| 项目、实际Git时刻 UTC | 原始定位 | 直接读到的目标 |
|---|---|---|
| MS-Agent 12-09 20:36:27、12-15 15:36:58 | [#1100](https://github.com/modelscope/ms-agent/commit/0d581a39ce653c6601e5a163cf9e8d265f8d664d) · [#1101](https://github.com/modelscope/ms-agent/commit/0ca999972ac312c39c863c6d3500ae40e5acd50a) | pending与delivered按输入身份重建，held queue保留、日志读取共用扫描入口 |
| DeerFlow 12-28 13:53:21 | [#9883](https://github.com/bytedance/deer-flow/commit/260786be602b8f7d18c5d65103ef6109feb74391) | `runtime/context_compaction.py`引入按task结算的中断判断，配有`test_compact_interrupted_thread.py`与`test_context_compaction.py`回归定义 |
| DeerFlow 12-30 06:55:50 | [#9852](https://github.com/bytedance/deer-flow/commit/9e30379a5581e3fa4c3b468732de9edc9f1b3ddb) | `scheduled_task_runs/projection.py`修复launch响应晚到时保留已恢复cron slot |
| Nexent 12-30 09:46:48 | [#4778](https://github.com/ModelEngine-Group/nexent/commit/2eb8c2eb19b5f72be80c15962011089ff57d9ff9) | tenant/user/key分域准入、显式幂等键与原run收据复用 |

DeerFlow #9883 源码中的 `_analyze_checkpoint_interrupt_writes` 以task_id区分interrupt、resume、error和非控制输出写；集合计算 `interrupted_task_ids - output_task_ids - resumed_in_newer_checkpoints` 保留未结算兄弟任务，同检查点单个RESUME并不足以证明结算；#9852 则将 `has_later_cron_cursor` 的条件改为明确scheduled trigger与cron schedule type，避免恢复槽已过期后随迟到launch响应覆盖当前游标；两者是不同层面的恢复边界

MS-Agent前两提交相同开发链，DeerFlow两提交不同状态对象但同项目，Nexent为第三项目；不将四行当四次独立系统运行；所有链接定位固定提交及对应变更，未运行上游测试

## 3｜Comparison / 恢复对象

| 单元 | 首要身份 | 必须保留的界线 |
|---|---|---|
| queue | input_id | 已接收不是已交付，held不自动重入 |
| delegated task | task与interrupt关联 | 单项结算不能清扫未处理兄弟task |
| schedule | 恢复时隙、launch投影 | 延迟响应不应替换当前恢复槽 |
| API admission | tenant、user、key与run_id | 旧请求回执不能触发新任务，也不能吞掉不同请求 |

一个端到端Agent可能同时包含这些语义；假设请求进入队列后网络断开，恢复的项目可以找回输入与计划，但定时槽可能仍活跃，或工具已经完成外部写而响应未知；这时重新提交上层任务不是可普遍采用的恢复方案；先按最小身份确定哪一层缺少证据，才能决定查询、等待或有限重放

## 4｜Durable observation / 与原有积累对应

[10 Daily](../../daily/2026/12/2026-12-10.md)、[29 Daily](../../daily/2026/12/2026-12-29.md)、[31 Daily](../../daily/2026/12/2026-12-31.md)；[MS-Agent专项](./2026-12-10-special-ms-agent-input-hold.md)和[Nexent专项](./2026-12-30-special-nexent-northbound-idempotent-run.md)提供详细固定证据；跨项目对照虽有共同研究问题，但三项目并未实现同名通用标准、也无共享测试套支持安全能力等价

## 5｜Falsifier / 可检验命题

队列恢复可在已持久化送达与未持久化写入之间测试；定时槽可注入旧响应晚到；请求重放可在首次执行不确定的情况下核对run id与接收端效果；任一外部副作用是否仍存在都需独立回执，恢复主状态不能撤销真实世界已经发生的操作

## Disposition / 归属

聚合研究所列来源按发行者与对象身份辨别，同一事件参与多个问题不重复增加独立事件数；本篇贡献一个专题产物，原 Native Daily credit = 0；不改本月 OPEN、W53 OPEN 与既有假设
