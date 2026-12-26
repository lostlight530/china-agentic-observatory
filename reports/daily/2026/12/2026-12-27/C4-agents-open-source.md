# C4｜智能体与开源

Status: NEW_FIXED_SOURCE
Observed: 2026-12-26T16:15:32Z UTC / Asia/Shanghai 2026-12-27
Source class: PROJECT FACT / ANALYSIS

## Observation / 观测
Qwen #22613 FG11b 将 rev1 停在超时窗口跨 rev2 提交，检查 deferred、re-drive、re-pin、过期请求释放跳过和单次运行；预提交传输故障有限重试、503 零已提交行、同键恢复；DeerFlow #9784 恢复时清除过时 progress hint，#9802 拒绝 str_replace 占位输入时保留 blocked-write 标记；均为源码及测试设计

## Evidence / 证据
- <https://github.com/QwenLM/qwen-code/commit/4f43e33d9d7662b82e40b66ce7c2bf5e3dedd8ab>
- <https://github.com/bytedance/deer-flow/commit/3a38f85015e094ac3a674385208929d5f0a97c30>
- <https://github.com/bytedance/deer-flow/commit/48d4b7eaa8ffa85875fedf03dabb4c23038b2984>

## Boundary / 边界
Source observation only; no external execution, independent replay or deployment acceptance claimed
