# 2026-12-10 Special — MS-Agent：队列暂停状态如何跨输入与历史恢复

- Repository: lostlight530/china-agentic-observatory
- Special ID: CHINA-S-20261210-ms-agent-input-hold
- Record type: POST_HOC_SPECIAL_EVENT_RECONCILIATION / NON_CANONICAL_RESEARCH
- Event attribution: 2026-12-10 Asia/Shanghai (精确来源时间见下)
- Actual source recheck: 2026-12-31 Asia/Shanghai
- Original Native Daily credit: 0; original Daily and canonical hypothesis credit unchanged
- Canonical relations: [W50](./2026-W50.md) · [December](../../monthly/2026/2026-12.md)

## 1｜Evidence and chronology / 固定对象

[ModelScope MS-Agent #1100](https://github.com/modelscope/ms-agent/commit/0d581a39ce653c6601e5a163cf9e8d265f8d664d)，Git提交 2026-12-09T20:36:27Z，即北京时间12月10日04:36:27；本轮直接读取固定diff中的 `ms_agent/session/input_controller.py`、`ms_agent/project/fork.py` 与 `tests/session/test_input_controller.py`

前一版本在控制器接收输入时依据正在停止或hold generation变化设置 held；此次提交增加队列状态继承：已有pending项处于held，新queue输入同样继承该原因；日志扫描方法按input_id整理已持久化 input_event，并在出现带对应input_id的user消息时剔除已交付项；返回仍为pending的对象；这里区分用户输入接收与实际送入会话，避免恢复时把已经交付的消息当成待执行输入

源测试定义覆盖停止前、中、后的队列项全部held，显式恢复后逐项交付；也参数化 stopped、error、restart、unavailable 与queue/steer，检验保留原因和无隐式dispatch；被提升的任务可接受定向steering，同时不释放其余held queue；未执行这些上游测试

## 2｜System analysis / 队列状态与交付语义

```text
accepted input -> pending/held -> explicit release -> delivery -> turn settlement
journal recovery -> reconstruct pending, separate delivered inputs
```

这不是抽象的“会话有记忆”；冻结旧输入后引入新输入存在策略选择：新输入直接开始、和旧队列一样等待、或显式提升；该提交选取后两者可区分的控制路径，把stop和resume作为明确动作，并不意味着所有任务可做到外部效果 exactly-once

源代码的持久扫描仅在日志包含相关input_id时判断对应user消息已交付；文件附件、断电时数据完整性、第三方工具实际写入都需另一证据层；成功恢复历史消息也不证明任务抵达接受方

## 3｜Follow-up continuity / 后继对象

后继 [#1101](https://github.com/modelscope/ms-agent/commit/0ca999972ac312c39c863c6d3500ae40e5acd50a) 将控制器初始化与 `persisted_pending` 统一通过 `_scan_journal`；[12月23日 #1135](https://github.com/modelscope/ms-agent/commit/e25a7864623a7186406982bd6d788854401d5054) 修改恢复聊天草稿和缺失文件处理；上述三个提交是同代码演进链，非三个独立实验，聚合专题另行比较其证据状态

对应 [10 Daily](../../daily/2026/12/2026-12-10.md) 与 [来源注册表](../../../SOURCE_REGISTRY.md) 的12月27后继身份；不改原日期

## 4｜Counterevidence / 边界

后续若出现日志交付标识缺失、待处理项与持久消息重号或旧任务恢复后重复写外部工具，需要以实际固定版本和故障执行回执复核；源测试的断言只能说明设计覆盖范围，不在此换算生产成功率或所有环境的安全性

## Disposition / 归属

SOURCE_BOUNDED / NON_CANONICAL；本篇不是日报或本月结算；December 仍 OPEN
