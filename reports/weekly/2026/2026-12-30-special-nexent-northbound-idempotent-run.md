# 2026-12-30 Special — Nexent北向调用：显式幂等键与持久运行收据

- Repository: lostlight530/china-agentic-observatory
- Special ID: CHINA-S-20261230-nexent-northbound-idempotent-run
- Record type: POST_HOC_SPECIAL_EVENT_RECONCILIATION / NON_CANONICAL_RESEARCH
- Event attribution: 2026-12-30 Asia/Shanghai (精确来源时间见下)
- Actual source recheck: 2026-12-31 Asia/Shanghai
- Original Native Daily credit: 0; original Daily and canonical hypothesis credit unchanged
- Canonical relations: [W53](./2026-W53.md) · [December](../../monthly/2026/2026-12.md)

## 1｜Evidence and chronology / 固定源与改动

[Nexent #4778](https://github.com/ModelEngine-Group/nexent/commit/2eb8c2eb19b5f72be80c15962011089ff57d9ff9) Git提交 2026-12-30T09:46:48Z（北京时间17:46:48），本轮直接读取 `infrastructure/rdb/agent_admission.py`、`backend/runtime/agentos/northbound/preparation.py`、`web/server/conversation_submission.py` 及新测试定义

变更把显式客户端幂等键导入持久化运行准入路径，而未指定键的请求继续走短时reservation；北向作用域由namespace、tenant、user、key组成，与普通conversation admission分域；请求指纹取原始提交的northbound chat，而不是重试期间可能变化的内部模型版本与附件解析结果；旧运行的过期键允许依据状态和索引有界退休，同时保留旧运行历史

测试定义 `test_completed_retry_returns_original_receipt_without_staging_again` 构造pending后admitted的两次准入回执，期望重试HTTP200且headers返回旧conversation_id与X-AgentOS-Run-ID；确认仅一次stage，显式键不使用短时reservation；测试还含pending conflict及distinct key路径；配置fixture中的600秒为测试取值，非对实际生产TTL的断言

## 2｜System mechanism / 为什么短时去重不够

| 请求历史 | 系统可能正确动作 | 不应误判 |
|---|---|---|
| 已接受尚活动 | 返回忙/限速并保持原运行 | 开新任务或返回伪完成 |
| 同键同请求已接受完成 | 回送原有收据 | 重新执行外部写操作 |
| 同键不同有效载荷 | 明确冲突 | 将不同请求映射到同一操作 |
| 键超过保留期 | 依明确状态和退休规则处理 | 声称无限期不重复 |

幂等键保护的是准入范围内的重复调用，非跨所有工具和外部服务的分布式一次执行；接收端超时可能发生在请求到达后、运行建立前后或外部效果已发生但响应未到；只有原run身份、状态和独立效果证据结合，才可决定恢复或查询，而非盲目提交

## 3｜Historical continuity / 对应原观察

[31 Daily](../../daily/2026/12/2026-12-31.md) 收录这份12月30日提交，现有日报截点与W53 OPEN不改；同一提交的文档、数据库源及测试属于一个开发链，不能加为多重独立支持

## 4｜Counterevidence / 后续证据

固定版本并发重试、不同租户相同key、相同key不同载荷、保留期届满、数据库事务失败与外部工具效果是不同测试对象；本轮仅复核代码与测试定义，未调用任何北向服务或执行回放，也未主张某次真实用户请求已由该机制处理

## Disposition / 归属

SOURCE_BOUNDED / NON_CANONICAL；本篇不是日报或本月结算；December 仍 OPEN
