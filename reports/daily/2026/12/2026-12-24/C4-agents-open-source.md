# C4｜智能体和开源

Status: NEW_FIXED_SOURCE
Observed: 2026-12-24T04:28:50.724Z UTC / Asia/Shanghai 2026-12-24
Source class: PROJECT_FACT / C3

## Observation / 观测
Qwen Code 精确提交 3cd79634d29eedfb78fbd2a489df3ac429000a68（2026-12-24T04:23:17Z）修改 JdbcHarnessPlacementStore.reserveClaim：在同一 Session 行锁下读取 harness_claim_requested_at IS NOT NULL，非 lifecycle 请求且 demand 已撤销时拒绝；候选读出后 Turn 已结束的竞态与生命周期 claim 分开；提交中测试源变更可见；未运行上游测试，不以提交说明中的云端容量统计为本仓测量；另 2381e8b42ff6ab569f74a36f99f8f3a802bc927d 文档新增 daemon-child ACP 包设计，明确 proposal、not implemented yet，主体私有协议不等于公开标准

## Evidence / 证据
- [Primary source](https://github.com/QwenLM/qwen-code/commit/3cd79634d29eedfb78fbd2a489df3ac429000a68)
- [ACP design proposal](https://github.com/QwenLM/qwen-code/commit/2381e8b42ff6ab569f74a36f99f8f3a802bc927d)

## Boundary / 边界
Repository/source document observation only, not independent runtime execution; no causal claim or unobserved transition
