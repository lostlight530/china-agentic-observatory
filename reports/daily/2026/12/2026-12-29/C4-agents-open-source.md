# C4｜智能体开源

Producer: HUMAN_REQUESTED_MANUAL
Pinned main: `a12ad916410cdd79e0c73b94e5c85dffd39e39b2` · tree `2e6a3fee5e12c97df1ed4ab4353d41e6f045fc75` (non-truncated)
Cutoff: 2026-12-28T16:18:41.775Z UTC / 2026-12-29 00:18:41 Asia/Shanghai
Status: BOUNDED_DOCUMENTARY_REVIEW / PARTIAL_DAY

Disposition: NEW_FIXED_SOURCE

## Observed evidence / 观察证据

DeerFlow #9883 的 compaction guard 按任务检查中断、控制写和输出，单独 resume 不证明兄弟或同一任务后续 interrupt 已解决；匹配任务输出或较新 checkpoint 才有对应结算语义；Qwen Code #22943 区分只读公开 view 的 inspectRecovery 与有界动作重查 confirmRecovery，慢 Harness 可导致 view unavailable 而后续重查仍取得 cleanup 判断

## Interpretation, counterevidence and next observation / 判断与边界

控制路径与任务终态不同，读取慢不证明实际未启动，多个系统不构成同一恢复合同或执行证明；源码测试未由本轮执行

本轮仅固定来源、差分、公开规范及可见查询审查，未运行或部署外部项目，未独立执行上游测试；候选和实际已接受状态不同，来源发布时间与本次观察时间分列

## Primary sources / 一手来源

- [DeerFlow task interrupt settlement](https://github.com/bytedance/deer-flow/commit/260786be602b8f7d18c5d65103ef6109feb74391) — 2026-12-28T13:53:21Z
- [Qwen Code slow Harness recheck](https://github.com/QwenLM/qwen-code/commit/2c09eee9ffdd3773ba01051a50383145f993aad8) — 2026-12-28T16:07:13Z
