# 2026-12-18 Special — Qwen Code Managed Agent合入：工作区、恢复账本与交付件

- Repository: lostlight530/china-agentic-observatory
- Special ID: CHINA-S-20261218-qwen-managed-workspace-delivery
- Record type: POST_HOC_SPECIAL_EVENT_RECONCILIATION / NON_CANONICAL_RESEARCH
- Event attribution: 2026-12-18 Asia/Shanghai (精确来源时间见下)
- Actual source recheck: 2026-12-31 Asia/Shanghai
- Original Native Daily credit: 0; original Daily and canonical hypothesis credit unchanged
- Canonical relations: [W51](./2026-W51.md) · [December](../../monthly/2026/2026-12.md)

## 1｜Evidence and chronology / 固定PR与代码

[Qwen Code #20691](https://github.com/QwenLM/qwen-code/pull/20691)，合入主干2026-12-18T06:44:36Z，merge `6e5c838a1fbd72fb6ed8780196d6383447f50587`；PR API报告551个变更文件；本轮读取作者说明与第1页文件中三处明确源码片段，不将首批100个文件当全量代码审计

- `packages/cli/src/serve/hosted-workspace-broker.ts` 定义 `isExecutionOutcomeAccounted`，把 settled 与 abandoned 判为已交代状态；prepared、executing、cancel_requested、unknown不属于此集合
- `packages/cli/src/serve/hosted-runtime-recovery.ts` 读取既有执行记录，不能由已失联系的worker直接认定完成；如未读得记录或未达到上述判定条件，则拒绝该恢复路径
- `packages/cli/src/serve/hosted-deliverable-publisher.ts` 加入工件字段与路径规范化/传输边界，代码常量包含默认内容上限32 MiB、最多20个artifacts；这类限制不是云产品全局配额，不能据常量推断上线限额

[固定 broker 文件](https://github.com/QwenLM/qwen-code/blob/6e5c838a1fbd72fb6ed8780196d6383447f50587/packages/cli/src/serve/hosted-workspace-broker.ts) · [固定 recovery](https://github.com/QwenLM/qwen-code/blob/6e5c838a1fbd72fb6ed8780196d6383447f50587/packages/cli/src/serve/hosted-runtime-recovery.ts) · [固定 publisher](https://github.com/QwenLM/qwen-code/blob/6e5c838a1fbd72fb6ed8780196d6383447f50587/packages/cli/src/serve/hosted-deliverable-publisher.ts)

PR中的作者验收计划涉及工作区所有者与无授权第二主体、重连恢复、在原始turn中打开交付件并切换会话；同时明确本次integration没有本地构建/测试结果，UI与E2E证据待补，三OS均Not run；研究报告保留这一限制，不把合入状态视为应用体验验证

## 2｜Technical interpretation / 三类身份

| 分离项 | 核对问题 |
|---|---|
| 工作区与runtime binding | 权限主体是否允许启动；重连是否仍指向正确的工作区和代次 |
| executionCallId及账本 | 旧worker丢失时，已结算、放弃与仍未知的调用是否区分 |
| deliverable及origin turn | 文件是否从其生成轮次授权读取、重新打开、切换会话后旧预览是否清除 |

“任务完成”若只由助手文字判断，既不保证文件发布，也不证明每个外部工具的结果已被系统接受；abandoned表示调用结算责任被明确处理，不等价于业务成功；恢复账本和交付件身份使上述判断可分别审查，而不是以一项成功掩盖另一项未知

## 3｜Evidence links / 日报承接

[19 Daily](../../daily/2026/12/2026-12-19.md) 对同一提交作为12月18日合入对象的次日观察；[v0.30.6](https://github.com/QwenLM/qwen-code/releases/tag/v0.30.6) 另属发行对象，日期和commit不因PR合入自动变更

## 4｜Counterevidence / 核验条件

需要同一固定版本上跨session/tenant隔离、重连时已失worker的真实记录、交付内容读取证据与迁移测试；未运行外部源码；不将551文件、合并状态或作者测试计划作为成功率

## Disposition / 归属

SOURCE_BOUNDED / NON_CANONICAL；本篇不是日报或本月结算；December 仍 OPEN
