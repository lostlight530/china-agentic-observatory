# Maps / 关系与生态地图

Maps are updated only when source-backed evidence changes a durable relationship or maturity judgment

只有当新证据改变长期关系或成熟度判断时才更新地图

| Map / 地图 | Scope / 范围 | Evidence level / 证据层级 |
| --- | --- | --- |
| [MS-Agent session queue and history](#ms-agent-session-queue-and-history) / 会话队列与历史 | Versioned relationship between local queue state and session history / 本地队列状态与会话历史的版本化关系 | Source-level only; no maturity change / 仅源码层，不调整成熟度 |

Keep the relation type, endpoint identities, source version, observation date and unsupported stronger claims separate. A project card is not itself evidence for a new edge; a foreign comparator is not a domestic ecosystem edge

分别保留关系类型、端点身份、源码版本、观察日期和不受支持的扩大解释；对象卡本身不证明出现新边，国外对照也不等于中国生态关系

## MS-Agent session queue and history

### Identity and question / 身份与问题

- Record: `CN-C4-MAP-MS-AGENT-QUEUE-20261210` · non-scheduled, initial versioned map / 非定时、首个版本化关系截面
- Observation and review date / 观察及审阅日：`2026-12-10` Asia/Shanghai
- Subject / 对象：[ModelScope MS-Agent](../entities/README.md#modelscope-ms-agent); base / 本仓基线：`a96f4e9a36a9fff637416312c51365318ba8ec49`
- Control revisions / 对照版本：[parent `255f316`](https://github.com/modelscope/ms-agent/commit/255f3162f888affac6898ff325aadef85059ef0d) → [commit `0d581a3`](https://github.com/modelscope/ms-agent/commit/0d581a39ce653c6601e5a163cf9e8d265f8d664d); upstream merge and source clocks in entity card / 上游提交和合并时钟见对象卡
- Question / 问题：At this revision, what new dependencies link a queued input to a pre-existing hold and a pending view to persisted history? / 这个修订中，新排队输入与既有持有状态、待处理投影与持久化历史之间出现了哪些有证据的依赖？

### Admitted relationships / 收录关系

| From → To / 起点 → 终点 | Predicate at pinned revision / 固定版本谓词 | Evidence / 证据 |
| --- | --- | --- |
| Pending held item → new queue-mode input / 已持有待处理项 → 新排队输入 | If no stop or hold-generation change already set the value, a new queue-mode input takes a hold reason from an existing held pending item. This is a queue state dependency, not an authority transfer / 未因停止或持有代次变化先行设值时，新排队输入可继承既有待处理项的持有原因；这是队列状态依赖，不是授权转移 | [InputController at commit](https://github.com/modelscope/ms-agent/blob/0d581a39ce653c6601e5a163cf9e8d265f8d664d/ms_agent/session/input_controller.py) |
| Persisted input events and matching user rows → pending view / 持久化输入事件及匹配用户记录 → 待处理投影 | The projection retains the last input-event row per input ID, removes an ID when a corresponding user row is encountered, and returns pending entries; local log projection is not a receiver effect receipt / 投影按输入 ID 保留最后见到的输入事件，遇到匹配用户记录时移除该 ID，最终只返回待处理项；本地日志投影不是接收端效果收据 | [InputController at commit](https://github.com/modelscope/ms-agent/blob/0d581a39ce653c6601e5a163cf9e8d265f8d664d/ms_agent/session/input_controller.py) |

### Evidence procedure and counterexample / 核对程序与反例

Compared the pinned patch with its parent and inspected the new [upstream test definitions](https://github.com/modelscope/ms-agent/blob/0d581a39ce653c6601e5a163cf9e8d265f8d664d/tests/session/test_input_controller.py). The prior patch lacked the two added relationships shown above. The fixtures distinguish queue inheritance from an actively steered input, and check that withdrawing the last held input changes the next enqueue. A different delivery path or no held pending item invalidates an unconditional claim that every next input is held

对照父提交与固定补丁，检查了上游测试定义；上面的两条源码关系是该补丁的新增部分；测试将继承持有状态与活跃任务的转向输入分开，也覆盖撤回最后一个持有项后再次入队；不同交付路径或没有持有项足以否定“下一项总会被暂停”的扩大说法

### Disposition / 判定

- `PROJECT_FACT / SOURCE_INSPECTED`: this records a versioned relationship among components of one domestic project, not a cross-project ecosystem edge / 只收录一家国内开源项目内的版本化组件关系，不建立跨项目生态边
- `NOT_EXECUTED`: upstream tests, installation, restart and external-effect checks were not run. Maturity unchanged; interoperability, deployment and production adoption remain unsupported by this record / 未运行上游测试、安装、重启实验及外部效果检查；不调整成熟度，不据此判断互操作、部署或采用
- The [C7 comparison](../reports/daily/2026/12/2026-12-10/C7-china-global.md) is a comparison of different layers. The same source cited in C4, C7 and W50 does not become independent replication / C7 是不同层级的对照；C4、C7 和 W50 引用同一来源不构成独立复验

Advance only with a fixed-build replay linking input, logged state, authorization/revocation and a receiver receipt; otherwise retain this source-only baseline / 只有固定构建重放能关联输入、日志状态、授权或撤销与接收方收据时，才推进超出源码的判断

### MS-Agent session queue and history successor

**2026-12-27 / Asia/Shanghai** — documentary observation of three subsequent Git commits, not a new temporal-series report; identities and original source checkpoints are in the [entity card](../entities/README.md#ms-agent-session-queue-and-history-successor). Original December 10 edges remain the earlier revision-specific observations, not an assertion that their implementation remains byte-identical in current main

| From / 起点 | Edge & target / 关系与终点 | Scope / 可支持边界 |
| --- | --- | --- |
| Journal input events and matching user row | Shared `_scan_journal` → delivered identity with `turn_id` and `message_id` → pending-filtered view | In [`0ca9999`](https://github.com/modelscope/ms-agent/commit/0ca999972ac312c39c863c6d3500ae40e5acd50a), matched rows now update delivery state rather than being removed from the temporary pending mapping; only constructor passes the ordering callback. Shared scan implementation is not identical state-view semantics or an independently committed receiver effect |
| Reconstructed journal and open task | Seal interrupted task → `recover_pending_context()` call | [`1a792e4`](https://github.com/modelscope/ms-agent/commit/1a792e4f6891949927a330943370902b8f6f3228) adds the call after task sealing; ordering of calls is a source fact, not verified recovery success or durable external effect |
| Input attachment declaration | Controller validation → workspace attachment validator | [`e25a786`](https://github.com/modelscope/ms-agent/commit/e25a7864623a7186406982bd6d788854401d5054) differentiates explicit references from uploads; a missing explicit reference may still proceed, while an absent required upload or unsafe reference can fail. Source guard behavior does not establish authorization of external effects |

**Counterexamples / 反例判据**

- A local user row may establish delivered-input identity but cannot substitute for an authenticated receiving service's effect receipt; a shared scanner does not imply constructor ordering or task sealing is applied to every pending view
- The recovery call can be reached without evidence of completed recovery; a named current context is insufficient to assert restart replay or exactly-once execution
- The [fixed upstream tests](https://github.com/modelscope/ms-agent/blob/3e75043770012ea291af50a330b35d48d279802f/tests/session/test_input_controller.py) define missing-attachment hold, renamed reference delivery, and invalid-reference boundary separately. These definitions were inspected but not executed. Missing uploads must not be treated like explicit references, and a local delivery does not prove an independently confirmed effect

**Disposition:** `PROJECT_FACT / SOURCE_INSPECTED` and `OBSERVATORY_ANALYSIS` for the non-inheritance rules above; `NOT_EXECUTED` for installed-build tests, restart/effect verification and interoperability. No maturity or cross-project ecosystem relation is added

**中文：** 新的源码边描述共享扫描、交付身份保留、任务封存与恢复调用顺序以及附件验证职责变化；既有12月10日边仍属于原始提交，当前判断限定在[固定源码](https://github.com/modelscope/ms-agent/blob/3e75043770012ea291af50a330b35d48d279802f/ms_agent/session/input_controller.py)；未执行相应运行、测试定义不等于测试通过；只有固定构建与接收端独立效果回执等真实证据才允许提升现有判断
