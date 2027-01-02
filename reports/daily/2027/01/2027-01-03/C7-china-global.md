# C7-china-global｜恢复与持久化身份的跨项目对照

Producer: HUMAN_REQUESTED_MANUAL
Pinned main: `fcfb6b194a2e5296d21de8b9181dadff4154df49`
Observation cutoff: 2027-01-02T16:05:18Z UTC / 2027-01-03 00:05:18 Asia/Shanghai
Status: BOUNDED_DOCUMENTARY_REVIEW / PARTIAL_DAY

## 0｜Evidence and finding / 证据及发现

DeerFlow f90e的cache merge保留当前桶的答案与模型；OpenAI 9b9b 将sandbox session owner纳入saved owner映射，按live graph key重映射。一个维护部分答案保管，一个维护run-state执行主体，两者没有同构协议

## 1｜Historical comparison / 证据增量

Jan2 late保管及释放作用域进一步落到不同状态容器

## 2｜Claim boundary and next check / 声明边界

跨仓同一来源不计独立证据；没有相同任务或统一平台实测

## 3｜Primary sources / 一手来源

- [bytedance/deer-flow @ f90e](https://github.com/bytedance/deer-flow/commit/f90e4864d8e52fbe01add4379f3540a0fbe23b51) · Git commit time 2027-01-02T13:54:38Z; 4 changed-file diff records retrieved; source-only
- [openai/openai-agents-python @ 9b9b](https://github.com/openai/openai-agents-python/commit/9b9b8b47dd453c61378c0f7877a6a06fd5744466) · Git commit time 2027-01-02T13:50:28Z; 3 changed-file diff records retrieved; source-only
