# C4｜智能体开源

Producer: HUMAN_REQUESTED_MANUAL
Pinned main: `440820df4c7c5ffbcf22e66233926eea0635f35f` · tree `c511793b9e11378d2759f05ab408d2aa75d1d13a` (non-truncated)
Cutoff: 2026-12-27T17:04:52Z UTC / 2026-12-28 01:04:52 Asia/Shanghai
Status: BOUNDED_DOCUMENTARY_REVIEW / PARTIAL_DAY

Disposition: NEW_FIXED_SOURCE

## Observed evidence / 观察证据

Qwen Code #22662 针对干净 idle-suspended Session 增加手工上下文压缩准入与认领等待截止，保护 expected_compaction_revision 和操作权限，排队/认领/恢复阻断消息不纳入；默认120秒，终态含compressed/noop或failed；DeerFlow #9877 取消时 drain 共享 OAuth 刷新及写回，测试源包括取消不调用工具以及版本、租约状态

## Interpretation, counterevidence and next observation / 判断与边界

分别为 Session 压缩和共享凭据保管，不是同一恢复协议；未执行外部源码测试，状态恢复不等于权限延续或补偿

本轮仅固定源码/一手规范文档审查，不执行、部署或测试外部项目，不宣称相同来源重复读取为独立证据；源发布时间和实际观察时间分别登记，尚未接受的候选不得冒充主干结果

## Primary sources / 一手来源

- [Qwen Code idle-suspended compression](https://github.com/QwenLM/qwen-code/commit/991a616d18d45d300f0ec85654092e12ca940281) — 2026-12-27T16:59:25Z
- [DeerFlow OAuth rotation](https://github.com/bytedance/deer-flow/commit/d6ca62b70695162439704a87f40e581da43cab0f) — 2026-12-27T14:58:40Z
