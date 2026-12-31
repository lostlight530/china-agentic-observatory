# C4-agents-open-source｜重复读取守卫、分叉身份与压缩输入

Producer: HUMAN_REQUESTED_MANUAL
Pinned main: `b3ae513afad9994886eff691163b888a6770730a`
Observation cutoff: 2026-12-31T16:23:19Z UTC / 2027-01-01 00:23:19 Asia/Shanghai
Status: BOUNDED_DOCUMENTARY_REVIEW / PARTIAL_DAY

## 0｜Evidence and finding / 证据及发现

Qwen Code #23478 对实际执行后的单个前景 shell 调用按执行命令、工作目录、超时与完整输出形成读操作指纹；仅分类为 read-only 且成功退出才适用，写入、未知命令、截断、变化输出、混合批次及至少 10 秒的间隔打断序列，强制压缩耗时不计间隔。其文档描述同输出达到特定阈值后依次警告、压缩和无工具回答。#23529 则在 fork 初始化返回有效 CLI session UUID 时替代 provisional ID。DeerFlow #10110/#10114 将 ToolMessage 以 request-local 视图投影到摘要输入，保留工具执行状态；测试定义构造相同诊断文本但不同成功/失败状态，并检查原消息未改

## 1｜Historical comparison / 证据增量

Dec31 重点为调度槽与运行动作 admission；今次细化读工具的实际分类/结果、fork 后持久身份以及压缩视图中的工具状态三种独立证据。复读不是重复计同一行为，源级变化不等于部署运行

## 2｜Claim boundary and next check / 声明边界

未运行 Qwen Code/DeerFlow，未取得实际轮次、数据库分叉或恢复后状态，测试定义不能计通过。继续观察匹配工作目录及真实调用回执、持久 session 对账，以及摘要输入/持久历史的分离

## 3｜Primary sources / 一手来源

- [QwenLM/qwen-code @ 8fb8e73](https://github.com/QwenLM/qwen-code/commit/8fb8e7395f91c3a187479df55476922d35862c02) · Git commit time 2026-12-31T16:21:49Z; fixed diff retrieved and read
- [QwenLM/qwen-code @ b29e2ee](https://github.com/QwenLM/qwen-code/commit/b29e2ee7c220875e8bf6e88c9dc289c1cf8a15fa) · Git commit time 2026-12-31T16:14:36Z; fixed diff retrieved and read
- [bytedance/deer-flow @ 4012a66](https://github.com/bytedance/deer-flow/commit/4012a66bc50de02f2d7ee2de138e181044623387) · Git commit time 2026-12-31T08:51:38Z; fixed diff retrieved and read
