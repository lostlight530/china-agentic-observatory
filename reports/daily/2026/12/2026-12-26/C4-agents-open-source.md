# C4｜智能体与开源

Status: NEW_FIXED_SOURCE
Observed: 2026-12-26T02:26:28.828Z UTC / Asia/Shanghai 2026-12-26
Source class: PROJECT FACT / ANALYSIS

## Observation / 观测
Qwen Code #21898 合并2026-12-26T01:06:06Z，新增 per-task webhook delivery log 与 capability registry；#22494 合并2026-12-25T23:46:05Z，workspace-restore.ts 引入 blockedManifests，只有 tool.receipt 且 resultRef=null 的资源才能容许 incomplete capture；无受阻回执仍拒绝. 真实恢复运行未执行

## Evidence / 证据
- [Source anchor](https://github.com/QwenLM/qwen-code/commit/4679c1b1359c7a0f54c80ee2267383d35d59709d)
- [Source anchor](https://github.com/QwenLM/qwen-code/commit/28a0eb4f4a48abb3b2570e0960841f142535b4f9)

## Boundary / 边界
Source observation only; no external execution, independent replay or deployment acceptance claimed
