# C4-agents-open-source｜缓存增量与交互草稿分离

Producer: HUMAN_REQUESTED_MANUAL
Pinned main: `fcfb6b194a2e5296d21de8b9181dadff4154df49`
Observation cutoff: 2027-01-02T16:05:18Z UTC / 2027-01-03 00:05:18 Asia/Shanghai
Status: BOUNDED_DOCUMENTARY_REVIEW / PARTIAL_DAY

## 0｜Evidence and finding / 证据及发现

DeerFlow f90e AnswerCache加锁并在非空成功merge时刷新桶TTL；读取及空响应不延长TTL，过期旧答案不复活，调用方读取当前桶并保持答案模型来源。75fd 将已激活fallback的重复trim日志降到DEBUG，首次路径仍WARNING。Qwen Code f2b1 绑定匹配workspace及活动terminal的编辑草稿，显式填入才写入安全单行，不发送回车或重试

## 1｜Historical comparison / 证据增量

Jan2后续是压缩检查表和持久停止；本轮分别新增cache证据与草稿交互触发，不等于运行状态或执行结果

## 2｜Claim boundary and next check / 声明边界

未复现并发、TTL边界或PTY；草案提交与命令执行不同

## 3｜Primary sources / 一手来源

- [bytedance/deer-flow @ f90e](https://github.com/bytedance/deer-flow/commit/f90e4864d8e52fbe01add4379f3540a0fbe23b51) · Git commit time 2027-01-02T13:54:38Z; 4 changed-file diff records retrieved; source-only
- [bytedance/deer-flow @ 75fd](https://github.com/bytedance/deer-flow/commit/75fd543e9f624e5696e3203ee961fd6cb1ec78f6) · Git commit time 2027-01-02T13:59:32Z; 3 changed-file diff records retrieved; source-only
- [QwenLM/qwen-code @ f2b1](https://github.com/QwenLM/qwen-code/commit/f2b1b2eb7b38ab478a49cfcd6cdab8d3c97bb2c7) · Git commit time 2027-01-02T16:02:15Z; 21 changed-file diff records retrieved; source-only
