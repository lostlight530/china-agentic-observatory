# Entity Cards / 对象卡

Create durable cards only for objects that require longitudinal tracking. A daily mention alone does not require an entity card

仅为需要长期跟踪的对象建立卡片，日报中的一次提及不自动产生对象卡

| Entity / 对象 | Identity / 身份 | Tracking question / 长期追踪问题 |
| --- | --- | --- |
| [ModelScope MS-Agent](#modelscope-ms-agent) | Open-source project / 开源项目；GitHub repository ID `674153903` | Can source-level session queue behavior be connected to fixed-build recovery and external-effect evidence? / 源码中的会话队列行为能否与固定构建的恢复及外部效果证据建立联系？ |

Cards own stable identity and links to dated evidence, not daily observations or maturity ratings. Update a card when its identity, sustained scope or evidence boundary changes; when only a source revision changes, append the bounded checkpoint rather than replacing history

对象卡保留稳定身份和有日期的证据链接，不代替日报，也不打通用成熟度分。身份、长期范围或证据边界变化才更新对象卡；仅有源码修订变化时追加有边界的检查点，不覆盖历史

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

下轮固定源码或安装构建，绑定会话、输入与事件顺序，再区分本地交付和独立验证的接收端效果；权限、撤销和安装后运行覆盖分开记录。本卡未执行上游测试、跨进程重放或外部效果验证

See the [bounded relationship map](../maps/README.md#ms-agent-session-queue-and-history) and [W50 H50-3](../reports/weekly/2026/2026-W50.md) / 参见关系地图及仍开放的 W50 H50-3
