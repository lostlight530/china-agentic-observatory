# December 2026 China Special — 权限、取消与资源清理：停止请求不等于外部副作用终止
## China AI Post-hoc Special Event Reconciliation — 2026-12-31

- Repository: lostlight530/china-agentic-observatory
- Special ID: CHINA-S-20261231-aggregate-authorization-and-cancellation
- Record type: POST_HOC_SPECIAL_EVENT_RECONCILIATION / NON_CANONICAL_RESEARCH
- Primary research month: 2026-12; event window: 2026-12-26..2026-12-30
- Actual source recheck: 2026-12-31 Asia/Shanghai; Dec31 尚未自然日终
- Canonical relations: [W52](./2026-W52.md) · [W53](./2026-W53.md) · [December](../../monthly/2026/2026-12.md); aggregate research is not a second canonical weekly/monthly record

## 1｜Research question / 研究问题

当一个Agent向另一个服务或执行器发出操作后，用户取消如何跨越凭据、运行器、资源租约、委派流边界？12月多个代码改动提供具体研究锚点，而非单一“安全性增强”概述

## 2｜Primary evidence / 本轮固定源

- [Nexent #4738](https://github.com/ModelEngine-Group/nexent/commit/bcf6a9715de3f066c61986c18d851ccf1d8a37f1) 2026-12-26T07:55:58Z，资源授权修复涉及 `GrantGroupTable.tsx`、`ResourceGrantTable.tsx` 与模型、知识、MCP、Skill界面以及组件测试；源对象涵盖授权UI，不能据前端修复证明后端完整权限覆盖
- [DeerFlow #9877](https://github.com/bytedance/deer-flow/commit/d6ca62b70695162439704a87f40e581da43cab0f) 2026-12-27T14:58:40Z，变更 `mcp/oauth.py`、`persistence/mcp_oauth_tokens/sql.py` 及token store测试，目标是在run被取消时仍完成共享令牌轮换；取消执行与凭据写入结算分别确认
- [AgentScope #5004](https://github.com/agentscope-ai/agentscope/commit/caceab8f5e9e2d4c93ca998dcddba80a87942760) 2026-12-29T10:49:04Z，`TeamPipeline`使用 `aclosing` 包住执行流，关闭时drain interruption且不在aclose期间继续yield，成员task cancellation后不再开启下一项assignment；相关测试定义扩充；此处直接读取源码diff，并非实际多Agent部署
- [DeerFlow #9992](https://github.com/bytedance/deer-flow/commit/9a5c4d554b48a1fa800bbd31d8bc8f34b6464edb) 2026-12-30T14:23:18Z，sandbox lease rollback移出默认executor；在仍持有scope lock的阶段使用专用cleanup池，并统计未退出异步acquire，关闭时停止新准入但保留cleanup直至最后一项退出

## 3｜Boundary matrix / 各层应确认的终点

| 层 | 请求或状态 | 何时才可声明终止 |
|---|---|---|
| 资源授权 | 可见权限选择与保存 | 后端对正确主体/资源/version实际实施策略 |
| 凭据轮换 | 请求取消与token存储 | 轮换写入或冲突结算明确，新旧凭据不能由文字状态猜测 |
| 委派流 | 父层astream取消、成员暂停 | 内层生成器已关闭，成员任务及后续assignment有明确状态 |
| 资源租约 | acquire未绑定、取消或管理器close | 回滚路径可运行，资源归属和释放收据明确 |

作为系统机制，停止新任务的gate与清理已开始操作的通道必须分开；若两者都立即关闭，外层状态可能已经结束而剩余资源无法归还；反过来，等待清理也不赋予重新执行取消任务或继续调用新的外部工具的权限；对凭据、任务和租约不宜使用一个共享bool覆盖状态历史

## 4｜Repository continuity / 与原观察的对应

[28 Daily](../../daily/2026/12/2026-12-28.md)——凭据轮换与授权；[30 Daily](../../daily/2026/12/2026-12-30.md)、[31 Daily](../../daily/2026/12/2026-12-31.md)——运行结算及接收端效果；各自保留原始时间，后一日读取不改成提交当日观测；不同项目的取消处理不是相同协议符合性；同一DeerFlow项目两份commit也不作为两个独立安全认证

## 5｜Evidence limits / 反证

未来若实测取消与异常并发，须记录停止请求、上游取消传播、实际外部结果、清理收据及资源剩余状态；任何残留权限、错误的凭据写入或未释放lease都足以推翻对应路径上的“已安全终止”；本轮无外部运行、认证或性能主张

## Disposition / 归属

聚合研究所列来源按发行者与对象身份辨别，同一事件参与多个问题不重复增加独立事件数；本篇贡献一个专题产物，原 Native Daily credit = 0；不改本月 OPEN、W53 OPEN 与既有假设
