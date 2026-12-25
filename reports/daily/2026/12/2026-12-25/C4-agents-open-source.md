# C4｜智能体与开源

Status: NEW_RELEASE_AND_FIXED_REVIEW
Observed: 2026-12-25T02:44:44Z UTC / Asia/Shanghai 2026-12-25
Source class: PROJECT_FACT / C2

## Observation / 观测
Qwen Code 正式 Release 495826059，v0.31.1，发布 2026-12-24T08:30:07Z，tag 指向 commit e8b2ced961d3bcc49f4fcbc6960ad2d49ecabad7；#21873 合并于22日06:05:17Z，07b1685575d26534a16696dea1b0bf4bcd52e0f8固定 PR 差分新增 Receipt record 和只读查询合同；设计把持久化消息修订、消费 Turn 与 commit sequence 区分，已撤回或已消费不再出现在活跃队列中，读回可降低重复提交风险；不返回正文，撤回后迟到匹配提交可变更消费状态；#22110 的发布说明指出 Goal Stages 默认关闭，session 作用域持久化阶段与待人类确认提示，非默认运行保证；与昨日认领行锁及 ACP 草案不等同；观察源代码变更及发行元数据，未执行上游测试或实际恢复

## Evidence / 证据
- [Primary source](https://github.com/QwenLM/qwen-code/releases/tag/v0.31.1)
- [Primary source](https://github.com/QwenLM/qwen-code/pull/21873)
- [Primary source](https://github.com/QwenLM/qwen-code/pull/22110)

## Boundary / 边界
只读公开文档与项目源观察，既有对象复核、首次取得与来源发布时点分别记录；外部运行、独立复现实验 NOT_EXECUTED，无未证实的因果、部署或状态变化结论
