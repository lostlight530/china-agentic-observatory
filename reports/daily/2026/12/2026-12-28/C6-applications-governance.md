# C6｜应用治理

Producer: HUMAN_REQUESTED_MANUAL
Pinned main: `440820df4c7c5ffbcf22e66233926eea0635f35f` · tree `c511793b9e11378d2759f05ab408d2aa75d1d13a` (non-truncated)
Cutoff: 2026-12-27T17:04:52Z UTC / 2026-12-28 01:04:52 Asia/Shanghai
Status: BOUNDED_DOCUMENTARY_REVIEW / PARTIAL_DAY

Disposition: NEW_FIXED_SOURCE

## Observed evidence / 观察证据

Nexent #4738 授权草稿新增 pendingGroupSelection，未完成的指定用户组选择不能误提交为主动私有化；测试源涉及编辑读取失败、批量授权；DeerFlow #9889 中断通知发送时只释放未启动、有claim token的记录，已开始的提供方发送可能已经发生，保留既有恢复

## Interpretation, counterevidence and next observation / 判断与边界

UI草稿不代替后端授权；释放未开始认领不匹配已开始外部效果，不能证明回滚；没有实际服务端接受、部署与用户影响验证

本轮仅固定源码/一手规范文档审查，不执行、部署或测试外部项目，不宣称相同来源重复读取为独立证据；源发布时间和实际观察时间分别登记，尚未接受的候选不得冒充主干结果

## Primary sources / 一手来源

- [Nexent resource grant](https://github.com/ModelEngine-Group/nexent/commit/bcf6a9715de3f066c61986c18d851ccf1d8a37f1) — 2026-12-26T07:55:58Z，迟阅
- [DeerFlow unstarted notification claim release](https://github.com/bytedance/deer-flow/commit/674a9cc37f81eda19c590d381b5e46f8760e72aa) — 2026-12-27T14:57:53Z
