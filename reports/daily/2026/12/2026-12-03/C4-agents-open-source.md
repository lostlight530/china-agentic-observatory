# C4｜Agents / Open Source — 2026-12-03

- logical_date: 2026-12-03 Asia/Shanghai
- observed_at: source collection during December3 session, bounded as-of
- preflight_main: 502852f083d9af6421c58e9d4f1e704ba8e217ff
- producer: Codex / GPT_NATIVE / HUMAN_REQUESTED / NOT_JULES_REPLAY
- task_id: china-native-daily-20261203
- status: PARTIAL_SOURCE_COVERAGE / NO_EXTERNAL_EXECUTION
- delivery: candidate at authoring; final PR/merge readback separate

## Finding
Classification: PROJECT_FACT / MATERIAL_CHANGE
Nexent #4514 requires model_blocked before adding MODEL_DELETED. Selected tests retain TOOL_UNAVAILABLE when a required tool model is deleted.

## Evidence and counterevidence
Source identities: S5, listed in [integrated Daily](../2026-12-03.md).
Author ten-test and deployed-instance reports remain attributed; not executed here.
Source existence/merged code != execution != semantic validation.
Upstream tests and author reports retain upstream attribution.
Same-source pages and this facet do not add independent corroboration.

## Continuity and next trigger
December1..2 original cuts and failures remain intact.
Seek object/version-matched primary evidence before promoting the unknown dimension.
[W49](../../../../weekly/2026/2026-W49.md) remains OPEN; no duplicated weekly producer.
No runtime, formal data, Actions, frontend, source registry or historical-body changes.

## Evidence recheck 2026-12-07

后续文档复核，不改变原观察截点或执行归属，不计为新日报或独立实验

- 对应证据：[Nexent 配置](https://github.com/ModelEngine-Group/nexent/pull/4514)
- 判断与改判条件：分开部分模型删除、全部不可用及工具依赖被删三种情形；原作者测试叙述不是本仓复验
