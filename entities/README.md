# Entity Cards / 对象卡

Create durable cards only for objects that require longitudinal tracking. A daily mention alone does not require an entity card

仅为需要长期跟踪的对象建立卡片，日报中的一次提及不自动产生对象卡

| Entity / 对象 | Identity / 身份 | Tracking question / 长期追踪问题 |
| --- | --- | --- |
| [ModelScope MS-Agent](#modelscope-ms-agent) | Open-source project / 开源项目；GitHub repository ID `674153903` | Can source-level session queue behavior be connected to fixed-build recovery and external-effect evidence? / 源码中的会话队列行为能否与固定构建的恢复及外部效果证据建立联系？ |

Cards own stable identity and links to dated evidence, not daily observations or maturity ratings. Update a card when its identity, sustained scope or evidence boundary changes; when only a source revision changes, append the bounded checkpoint rather than replacing history

对象卡保留稳定身份和有日期的证据链接，不代替日报，也不打通用成熟度分；身份、长期范围或证据边界变化才更新对象卡；仅有源码修订变化时追加有边界的检查点，不覆盖历史

## ModelScope MS-Agent

- Card: `CN-C4-PROJECT-MODELSCOPE-MS-AGENT` · open-source project / 开源项目
- Canonical upstream / 上游：[modelscope/ms-agent](https://github.com/modelscope/ms-agent) · repository ID `674153903`, node ID `R_kgDOKC7Frw`（[GitHub repository metadata / 仓库元数据](https://api.github.com/repos/modelscope/ms-agent)）
- Owning workstream / 归属：[C4 Agents, Platforms, Open Source and Engineering](../workstreams/04-agents-open-source.md)
- Card opened / 建卡：`2026-12-10` Asia/Shanghai · non-scheduled source maintenance / 非定时源码维护
- Observatory input / 观测仓基线：`a96f4e9a36a9fff637416312c51365318ba8ec49`

### Longitudinal question / 长期追踪问题

Can a versioned MS-Agent session queue checkpoint be used to distinguish accepted input, held state, conversation delivery and external effects as the project evolves? This is worth tracking across revisions because the same user-facing status can be rebuilt from different state sources, not just because the project appeared in one Daily

随着项目版本演进，能否用版本化的会话队列检查点区分输入接收、持有、会话交付与外部效果？建卡依据是相同的界面状态可能由不同状态来源重建，值得跨版本跟踪，而不是某一天进了日报

### Source checkpoint / 源码检查点

| Observation / 观测 | Primary anchor / 一手锚点 | Supported fact and limit / 支持事实与边界 |
| --- | --- | --- |
| 2026-12-10 | [Commit `0d581a3`](https://github.com/modelscope/ms-agent/commit/0d581a39ce653c6601e5a163cf9e8d265f8d664d) · [upstream PR #1100](https://github.com/modelscope/ms-agent/pull/1100) | `PROJECT_FACT / SOURCE_INSPECTED`: queue-mode input may inherit a pending item's held reason, and saved pending inputs can be projected from session events. Source and test definitions only / 队列输入可继承已有待处理项的持有原因，会话事件可以投影已保存的待处理项；仅核对源码与测试定义 |

Commit timestamp: `2026-12-09T20:36:27Z` / `2026-12-10 04:36:27+08:00`. GitHub PR merge: `2026-12-09T20:36:28Z` / `2026-12-10 04:36:28+08:00`. Original [C4 observation](../reports/daily/2026/12/2026-12-10/C4-agents-open-source.md) and subsequent card review both fall on 12.10 Shanghai; these are distinct from the upstream event clocks. The SHA identifies source, not a release tag, installed build or verified deployment

提交、PR 合并、原始 C4 观察及建卡审阅分别记账；SHA 指定源码，不指定发行包、安装构建或部署状态

### Next comparable checkpoint / 下次可比检查点

Continue at a named source revision or installed build; bind session identifier, input identifier and ordered event history, then distinguish local delivery from an independently verified receiver effect. Record permission, revocation and installed-runtime coverage separately. No upstream test, cross-process replay or external-effect verification was performed for this card

下轮固定源码或安装构建，绑定会话、输入与事件顺序，再区分本地交付和独立验证的接收端效果；权限、撤销和安装后运行覆盖分开记录；本卡未执行上游测试、跨进程重放或外部效果验证

See the [bounded relationship map](../maps/README.md#ms-agent-session-queue-and-history) and [W50 H50-3](../reports/weekly/2026/2026-W50.md) / 参见关系地图及仍开放的 W50 H50-3

### MS-Agent session queue and history successor

**2026-12-27 scoped review / 按需后继核查** — Asia/Shanghai; retain the December 10 source checkpoint above unchanged in meaning. Project identity remains repository ID `674153903`; current main inspected at [`3e75043770012ea291af50a330b35d48d279802f`](https://github.com/modelscope/ms-agent/tree/3e75043770012ea291af50a330b35d48d279802f), not an installed build. Project commits below are versioned documentary evidence, not observation timestamps or independent runs

| Git event (UTC) / 提交时间 | Fixed source and parent / 固定版本 | New source-level observation / 后继源码观察 |
| --- | --- | --- |
| 2026-12-15 15:36:58 | [#1101 / `0ca9999`](https://github.com/modelscope/ms-agent/commit/0ca999972ac312c39c863c6d3500ae40e5acd50a), parent `482b825143fb041cb9baa6ffb797ce7e96d02b50` | Constructor and persisted pending projection now share `_scan_journal`; a matched user row marks input delivered and retains `turn_id` and `message_id`, whereas the original pending-only projection removed it from its temporary mapping. Only the constructor supplies `apply_order`. Both project pending items but are not identical store views / 构造器与待处理投影共用日志扫描；匹配用户行标记已交付并保留消息与轮次身份，不再只从临时映射中删除；仅构造器传入排序回调 |
| 2026-12-16 22:24:54 (12-17 Shanghai) | [#1112 / `1a792e4`](https://github.com/modelscope/ms-agent/commit/1a792e4f6891949927a330943370902b8f6f3228), parent `4c0f3bae559cf6b7794bd074d989f6e29d6fd2a5` | Constructor now calls `log.recover_pending_context()` after sealing the interrupted task / 初始化封存重启前任务之后新增待处理上下文恢复调用，调用路径本身不证明恢复完成 |
| 2026-12-23 11:17:56 | [#1135 / `e25a786`](https://github.com/modelscope/ms-agent/commit/e25a7864623a7186406982bd6d788854401d5054), parent `4566e214fc36a8e5b97446ff5ad23e39a73e70fe` | `validate_files` delegates to workspace `validate_attachments`; explicit references can tolerate a missing path after admission, but uploads must still exist and satisfy kind/path constraints / 附件验证移交 Workspace，显式路径引用与必须存在的上传附件有区别；越界和非法引用不因缺失容忍而放行 |

Checked current [controller source](https://github.com/modelscope/ms-agent/blob/3e75043770012ea291af50a330b35d48d279802f/ms_agent/session/input_controller.py) blob `b982131b66be84d84d40bf7844f1e075ad9c4e10` and [test definitions](https://github.com/modelscope/ms-agent/blob/3e75043770012ea291af50a330b35d48d279802f/tests/session/test_input_controller.py) blob `46fa71b520fb2e8d7637aec5992c50c0ad0116d2`; the three implementation changes remain present at that fixed main. The missing-upload and renamed-reference fixtures are different cases, not observed production behavior. All source and test definitions belong to the same publisher lineage

本轮保留源码差分及测试定义的事实，不宣称运行测试、安装构建复制、真实重启或外部效果核验已经执行；后继更新不重开一个新的对象卡，也不改变历史判断、日报分母或项目成熟度；当前源码关系见[后继关系图](../maps/README.md#ms-agent-session-queue-and-history-successor)
