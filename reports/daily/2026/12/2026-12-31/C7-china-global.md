# C7-china-global｜流关闭与外部回收对照

Producer: HUMAN_REQUESTED_MANUAL
Pinned main: `3a6c086560865ccd1f8ff25ac7afeac249872d0f` · tree `e015d4e06087ae70b9b7222f2391884c89378dfc`
Observation cutoff: 2026-12-30T16:22:42Z UTC / 2026-12-31 Asia/Shanghai
Status: BOUNDED_DOCUMENTARY_REVIEW / PARTIAL_DAY

## 0｜Evidence and finding / 证据及发现

AgentScope #5004 通过 aclosing 包装 team delegated stream，取消中排空中断不在 aclose 发事件；OpenAI #7137 分离取消 waiter 与 snapshot cleanup task。两者目标分别是协同流和沙箱 snapshot/删除。

## 1｜Historical comparison / 证据增量

共享设计问题不构成同一运行时或互操作，固定源码来自两个不同对象

## 2｜Claim boundary and next check / 声明边界

未取得同一输入/具名运行/真实工具效果和独立复现，不建立兼容性结论

## 3｜Primary sources / 一手来源

- [agentscope-ai/agentscope @ caceab8](https://github.com/agentscope-ai/agentscope/commit/caceab8f5e9e2d4c93ca998dcddba80a87942760) · Git commit time 2026-12-29T10:49:04Z; exact diff read via connector
- [openai/openai-agents-python @ d3839c5](https://github.com/openai/openai-agents-python/commit/d3839c56bd38743dd704208509ad7b89472a211d) · Git commit time 2026-12-30T12:11:35Z; exact diff read via connector
