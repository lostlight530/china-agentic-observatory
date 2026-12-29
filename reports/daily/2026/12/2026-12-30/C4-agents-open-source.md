# C4-agents-open-source｜异常取消

Observation 2026-12-29T16:04:41.207Z UTC · PARTIAL_DAY

## Evidence and interpretation

DeerFlow 区分非预期 child cancel 的 run error 与 interrupt，流式可见文本留 journal failed partial 不进 checkpoint；Qwen idle channel sessions 的容量驱逐属于另一控制机制

## Primary sources and limits

- [QwenLM/qwen-code @ 59c4a6e](https://github.com/QwenLM/qwen-code/commit/59c4a6ea777998666437029ea9700e533bbce51d) — 2026-12-29T16:02:28Z
- [bytedance/deer-flow @ 9491fe3](https://github.com/bytedance/deer-flow/commit/9491fe331dc5b0c73e8af4a7e6181a68bab6e4ad) — 2026-12-29T15:35:54Z

本轮固定源差分或有界 API 观察；未执行外部实验、部署、独立运行，不主张效果或采用
