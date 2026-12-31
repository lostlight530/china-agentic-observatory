# C7-china-global｜状态类型、执行状态与持久尾部的比较

Producer: HUMAN_REQUESTED_MANUAL
Pinned main: `b3ae513afad9994886eff691163b888a6770730a`
Observation cutoff: 2026-12-31T16:23:19Z UTC / 2027-01-01 00:23:19 Asia/Shanghai
Status: BOUNDED_DOCUMENTARY_REVIEW / PARTIAL_DAY

## 0｜Evidence and finding / 证据及发现

中国项目 DeerFlow 压缩投影保存工具 execution status，与 Google ADK 345588e 回绕 state 时递归要求类型一致的修正都涉及恢复所使用的状态身份；但一个是摘要输入，另一个是会话 state delta。OpenAI Agents SDK #7160 使自定义 decoder 失败不移除 SQLAlchemy 尾部，且重试/尾部变化可能重新调用 decoder；这关注持久消息记录，不是同一 API 或统一协议

## 1｜Historical comparison / 证据增量

12/31 以流关闭与外部回收作对照；本轮比较的信息单位是摘要、状态回绕、持久存储的不同层。不能从相近目标推出标准兼容或跨厂商采用

## 2｜Claim boundary and next check / 声明边界

三项目无统一模型、输入、策略、存储和接收端的独立对照，不复现、不计独立共识；下一步需相同任务的可追溯端到端运行

## 3｜Primary sources / 一手来源

- [bytedance/deer-flow @ 4012a66](https://github.com/bytedance/deer-flow/commit/4012a66bc50de02f2d7ee2de138e181044623387) · Git commit time 2026-12-31T08:51:38Z; fixed diff retrieved and read
- [google/adk-python @ 345588e](https://github.com/google/adk-python/commit/345588edfca66298f636d6dcebcde98095ead6e0) · Git commit time 2026-12-30T22:44:55Z; fixed diff retrieved and read
- [openai/openai-agents-python @ 01052a9](https://github.com/openai/openai-agents-python/commit/01052a9cb24562db8c5511ffa83262ccf1a963f1) · Git commit time 2026-12-31T12:10:22Z; fixed diff retrieved and read
