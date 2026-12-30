# C4-agents-open-source｜调度恢复与提交幂等

Producer: HUMAN_REQUESTED_MANUAL
Pinned main: `3a6c086560865ccd1f8ff25ac7afeac249872d0f` · tree `e015d4e06087ae70b9b7222f2391884c89378dfc`
Observation cutoff: 2026-12-30T16:22:42Z UTC / 2026-12-31 Asia/Shanghai
Status: BOUNDED_DOCUMENTARY_REVIEW / PARTIAL_DAY

## 0｜Evidence and finding / 证据及发现

DeerFlow #9852 由较晚恢复 cron cursor 挡住迟到启动响应覆盖，测试构造 lease 到期与延迟应答并保留已恢复时隙；Nexent #4778 将北向幂等键按租户、用户、namespace区分，相关请求指纹与 retention 约束，运行中重试文档列429，保留期一致请求200回执，不同输入409。

## 1｜Historical comparison / 证据增量

昨天分派身份不等于授权；今次调度时隙、运行 admission 以及接收端真实结果各自取证

## 2｜Claim boundary and next check / 声明边界

未启调度任务、未调用北向 API；admitted 或相同 run ID 不证明最终结果或跨所有环境的 exactly-once

## 3｜Primary sources / 一手来源

- [bytedance/deer-flow @ 9e30379](https://github.com/bytedance/deer-flow/commit/9e30379a5581e3fa4c3b468732de9edc9f1b3ddb) · Git commit time 2026-12-30T06:55:50Z; exact diff read via connector
- [ModelEngine-Group/nexent @ 2eb8c2e](https://github.com/ModelEngine-Group/nexent/commit/2eb8c2eb19b5f72be80c15962011089ff57d9ff9) · Git commit time 2026-12-30T09:46:48Z; exact diff read via connector
