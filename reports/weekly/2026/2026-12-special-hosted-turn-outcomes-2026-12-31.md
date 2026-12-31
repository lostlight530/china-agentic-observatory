# December 2026 China Special — 托管Agent的成功语义：空操作、遥测、恢复与交付
## China AI Post-hoc Special Event Reconciliation — 2026-12-31

- Repository: lostlight530/china-agentic-observatory
- Special ID: CHINA-S-20261231-aggregate-hosted-turn-outcomes
- Record type: POST_HOC_SPECIAL_EVENT_RECONCILIATION / NON_CANONICAL_RESEARCH
- Primary research month: 2026-12; event window: 2026-12-18..2026-12-19 UTC
- Actual source recheck: 2026-12-31 Asia/Shanghai; Dec31 尚未自然日终
- Canonical relations: [W51](./2026-W51.md) · [December](../../monthly/2026/2026-12.md); aggregate research is not a second canonical weekly/monthly record

## 1｜Research question / 研究问题

托管任务可否在不误报错误或重复收费的情况下确认“无须改变状态”？同一个服务同时有任务状态、上下文版本、性能遥测、交付产物，四者并非一个成功标记

## 2｜Evidence / 一条项目演化链

- [#20691](https://github.com/QwenLM/qwen-code/pull/20691) 于12月18日合入增量，已核查第1页中的账本结算、恢复拒绝和交付件范围，见 [独立专项](./2026-12-18-special-qwen-managed-workspace-delivery.md)
- [#21505](https://github.com/QwenLM/qwen-code/pull/21505) 2026-12-19T17:29:25Z；PR描述当一次人工上下文压缩产生有效但增长的摘要时，作为完成的no-op返回，保持压缩revision、原始历史；记录模型调用统计且相同幂等键重放不再调用模型；API错误、空/截断摘要、其他窗口溢出、hook与持久化失败仍维持各自失败或恢复阻塞语义
- [#21508](https://github.com/QwenLM/qwen-code/pull/21508) 2026-12-19T17:47:09Z；PR作者描述将纯诊断的Turn phase timing从锁定读取后更新改为条件UPDATE，冲突时重读合并最多重试三次；作者提供MySQL 8.4.2、10 sessions/30 turns的局部探针：时序写的JDBC操作从5减至1，测试针对并发写合并；既有吞吐受损95.84→92.17 turns/s为作者报告的一对实验，不是此次独立验证，且不能直接解释全系统性能
- 本轮另直接读取 #21505 的 `hosted-context-compression.ts` 和 `hosted-context-compression.inflated-noop.test.ts`：源码保留Core增长门禁，将限定的 inflated token count 情形映射为noop，测试定义检查 `status: completed`、`outcome: noop`、revision 0、单次压缩请求统计及幂等回执重放；#21508 的 `AgentTurnPhaseTimings.java` 新增按tenant/session/turn和旧JSON值比较的条件UPDATE，`PhaseTimingsMySqlIT.java` 注入并发写入。上述PR均来自Qwen Code同一开发链；具体试验数字仍是作者陈述，本轮未执行这些源码测试

## 3｜Outcome matrix / 结果语义对照

| 操作 | 何种证据才支持成功 | 是否应该改变主状态 |
|---|---|---|
| 非有益压缩 | 有效摘要、增长保护触发、revision保持及同key收据 | 否 |
| 有益压缩 | 摘要成功、持久历史投影更新、revision推进 | 是 |
| 遥测记录 | 已取得字段；并发合并有界 | 否 |
| 恢复丢失的Worker | 每个执行记录已settled或abandoned；未知状态不放行 | 取决于控制状态，非业务效果必然成功 |
| 交付件读取 | origin turn、文件身份、权限和读取结果 | 与turn状态分开 |

例如“done”可表示某操作完成而没有产生状态改变；若只收集最后一次“done”无法知道摘要被丢弃、运行被放弃还是文件已送达；应当分别观察请求/调用成本、状态版本与业务效果；诊断写入的最优策略可以是有界重试而非阻塞所有业务状态更新，因为遥测损失与核心任务数据损失影响不同

## 4｜Cross-day relations / 原有观察关系

[19 Daily](../../daily/2026/12/2026-12-19.md) 关注工作区恢复/交付，[20 Daily](../../daily/2026/12/2026-12-20.md) 关注no-op和并发诊断；原周报W51保留，这里聚合并重新定位不同结果判定对象，不把每一PR再计独立研究验证

## 5｜Verification boundary / 证据边界

可进一步核对真实托管环境同幂等键重放时模型调用计数不增长、revision保持、内容投影未损坏，以及遥测争用不破坏主执行状态；未在本仓执行云端API、数据库探针或模型任务；发布方试验值不可移入本仓自测统计

## Disposition / 归属

聚合研究所列来源按发行者与对象身份辨别，同一事件参与多个问题不重复增加独立事件数；本篇贡献一个专题产物，原 Native Daily credit = 0；不改本月 OPEN、W53 OPEN 与既有假设
