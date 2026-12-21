# C4 智能体与开源 — 2026-12-07

- Producer: Codex / one integrated China Daily
- Base main: a813d2808ae96c16429070443ec29170259d7820
- State: GLOBAL_IMPLEMENTATION_COMPARATOR
- Observation: actual Dec07 AS_OF, not same-day publication inference

## Finding / 发现
OpenAI 固定源码限制批次快速路径的类型域、同一 Agent 和唯一 ID，重连后 direct call 仍需显式 list_tools；这些海外源码不证明国内产品已实现相同机制

## Evidence custody / 证据身份
[Exact sources and access boundary](../2026-12-07.md)
No external project executed; source publication, observation, transition and effectiveness remain separate

## Continuity and falsifier / 承接与反证
[Prior integrated Daily](../2026-12-06.md)
A stronger conclusion requires exact source/version, matched configuration and independent runtime or effect receipt
Missing stronger evidence is not measured zero or confirmed absence

## Handoff / 交接
Retain applicable W49 questions for W50; no source independence from repeating this facet or translating it

## Evidence recheck 2026-12-07

后续文档复核，不改变原观察截点或执行归属，不计为新日报或独立实验

- 对应证据：[会话批次提交](https://github.com/openai/openai-agents-python/commit/a63c6112882b1c6d9bee9a74b057208d6dd10d92)、[MCP 重连说明](https://github.com/openai/openai-agents-python/commit/b5814b418b6fbd806b68ee9dd1e1c966b949bebf)
- 判断与改判条件：只作海外比较. 国内要改判，需具名 SDK 的批次行为记录及重连后重新发现工具的同版本回执
