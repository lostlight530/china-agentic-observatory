# C6-applications-governance｜严格布尔授权、显式确认与压缩草稿

Producer: HUMAN_REQUESTED_MANUAL
Pinned main: `057f2201d033cd7e317c367a60fa98b313530732`
Observation cutoff: 2027-01-01T16:02:09Z UTC / 2027-01-02 00:02:09 Asia/Shanghai
Status: BOUNDED_DOCUMENTARY_REVIEW / PARTIAL_DAY

## 0｜Evidence and finding / 证据及发现

DeerFlow 812f1e8 guardrail/authz 返回对象要求实际 bool allow，拒绝非布尔 verdict，异常仍进入策略路径；707c687 memory confirm 刷新 lastConfirmedAt 和 confirmationCount、保留内容类别置信；Qwen Code 086d55c 的 Managed `/compress` 受 capability、原会话和草稿约束，只有明确压缩或noop结果才可提交，不能静默回退为普通模型轮次；

## 1｜Historical comparison / 证据增量

对昨天注册补偿/知识授权新增返回类型、用户显式确认和提交状态区别；非同一次安全评估；

## 2｜Claim boundary and next check / 声明边界

无独立策略快照、撤权配对、真实记忆事实核验或server授权验收，不能推出普遍安全；

## 3｜Primary sources / 一手来源

- [bytedance/deer-flow @ 812f1e8](https://github.com/bytedance/deer-flow/commit/812f1e8a371273430302b7dd4fd5e8c72b0927df) · Git commit time 2027-01-01T12:46:00Z; fixed diff retrieved and read
- [bytedance/deer-flow @ 707c687](https://github.com/bytedance/deer-flow/commit/707c687173caf6ae72a869fbd6098b49c76361b9) · Git commit time 2027-01-01T13:06:28Z; fixed diff retrieved and read
- [QwenLM/qwen-code @ 086d55c](https://github.com/QwenLM/qwen-code/commit/086d55c1886b4621e6cc16266ab094e52f4ea215) · Git commit time 2027-01-01T15:45:25Z; fixed diff retrieved and read
