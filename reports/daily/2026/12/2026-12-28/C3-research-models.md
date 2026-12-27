# C3｜模型科研

Producer: HUMAN_REQUESTED_MANUAL
Pinned main: `440820df4c7c5ffbcf22e66233926eea0635f35f` · tree `c511793b9e11378d2759f05ab408d2aa75d1d13a` (non-truncated)
Cutoff: 2026-12-27T17:04:52Z UTC / 2026-12-28 01:04:52 Asia/Shanghai
Status: BOUNDED_DOCUMENTARY_REVIEW / PARTIAL_DAY

Disposition: FIXED_MODEL_CARD / BOUNDED_RECHECK

## Observed evidence / 观察证据

Spark-X2.6-4B 12月15日固定模型卡建议现有发布用 Transformers 4.57.1，卡中投稿者 CPU 候选补丁在每种版本两提示乘KV cache开/关得到4个输出预期；卡片记录旧候选重复单token负面结果，新候选描述为审查中

## Interpretation, counterevidence and next observation / 判断与边界

仅读取前12000 bytes包含相关章节，发布建议、候选补丁、所报实验和独立复现必须分开；本轮不运行模型、不验证CI原始输出、不宣称最新审查状态或普遍精度

本轮仅固定源码/一手规范文档审查，不执行、部署或测试外部项目，不宣称相同来源重复读取为独立证据；源发布时间和实际观察时间分别登记，尚未接受的候选不得冒充主干结果

## Primary sources / 一手来源

- [Spark-X2.6-4B 固定模型卡](https://huggingface.co/XHToken/Spark-X2.6-4B/blob/12ccdad6047e5a42fc84915b73ec854b50b6cba5/README.md) — 2026-12-15T03:41:52Z，固定修订读取前12000 bytes
