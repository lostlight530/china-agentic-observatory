# C7｜国内外路线

Producer: HUMAN_REQUESTED_MANUAL
Pinned main: `440820df4c7c5ffbcf22e66233926eea0635f35f` · tree `c511793b9e11378d2759f05ab408d2aa75d1d13a` (non-truncated)
Cutoff: 2026-12-27T17:04:52Z UTC / 2026-12-28 01:04:52 Asia/Shanghai
Status: BOUNDED_DOCUMENTARY_REVIEW / PARTIAL_DAY

Disposition: BOUNDED_CROSS_SYSTEM_COMPARISON

## Observed evidence / 观察证据

ADK 在响应未轮换时保留旧刷新令牌；DeerFlow 在可能轮换后取消时完成共享持久写回，面向不同 OAuth 生命周期故障；RFC6749 §6 是共同文字边界

## Interpretation, counterevidence and next observation / 判断与边界

共享对照不构成互通、统一授权或性能比较，亦不重复计独立证据；下一轮需授权身份、版本、配对接收端

本轮仅固定源码/一手规范文档审查，不执行、部署或测试外部项目，不宣称相同来源重复读取为独立证据；源发布时间和实际观察时间分别登记，尚未接受的候选不得冒充主干结果

## Primary sources / 一手来源

- [RFC 6749 §6](https://www.rfc-editor.org/rfc/rfc6749.html#section-6) — 2012-10，规范重读
- [ADK OAuth refresh](https://github.com/google/adk-python/commit/580c24ee4a96436b039dbabd41f403f1719c791d) — 2026-12-27T10:24:30Z
- [DeerFlow OAuth rotation](https://github.com/bytedance/deer-flow/commit/d6ca62b70695162439704a87f40e581da43cab0f) — 2026-12-27T14:58:40Z
