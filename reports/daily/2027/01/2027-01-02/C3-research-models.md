# C3-research-models｜未变模型工程顶项的源码边界

Producer: HUMAN_REQUESTED_MANUAL
Pinned main: `057f2201d033cd7e317c367a60fa98b313530732`
Observation cutoff: 2027-01-01T16:02:09Z UTC / 2027-01-02 00:02:09 Asia/Shanghai
Status: BOUNDED_DOCUMENTARY_REVIEW / PARTIAL_DAY

## 0｜Evidence and finding / 证据及发现

Qwen4、GLM-5、DeepInfer 的默认近期列表顶项与昨日相同；本次复读固定差分：前两者是项目模型说明及精度表，DeepInfer cdd32f0 由 tokenizer 获取 EOS 并传入配置、目标采样器，以 fully-masked logits 的回退及最终化路径约束输出；MS-Agent 72f87e1 Decision mode 仍标 experimental，聊天模型负责执行工具；

## 1｜Historical comparison / 证据增量

既有顶项重读不等于新模型发布；DeepInfer 上次仅元数据，此次补读源但非新提交；模型卡声明不是实验；

## 2｜Claim boundary and next check / 声明边界

未读全部权重、分支或推理实测，不推断监督效果、准确率、硬件吞吐、采样质量及成本；

## 3｜Primary sources / 一手来源

- [QwenLM/Qwen4 @ a2d8b7b](https://github.com/QwenLM/Qwen4/commit/a2d8b7b6ebc9500b13725877f2cefacae5e72e25) · Git commit time 2026-12-04T03:40:15Z; fixed diff retrieved and read
- [zai-org/GLM-5 @ a53c22b](https://github.com/zai-org/GLM-5/commit/a53c22b66ea6eec7d76c8039b2db7c49236821ed) · Git commit time 2026-12-24T03:59:28Z; fixed diff retrieved and read
- [deepseek-ai/DeepInfer @ cdd32f0](https://github.com/deepseek-ai/DeepInfer/commit/cdd32f0ce5827ccdb817745d961d27c5353ec61e) · Git commit time 2026-12-16T04:16:08Z; fixed diff retrieved and read
- [modelscope/ms-agent @ 72f87e1](https://github.com/modelscope/ms-agent/commit/72f87e1bad39fd77b756833319cc3b252e9cd8ae) · Git commit time 2026-12-29T21:15:34Z; fixed diff retrieved and read
