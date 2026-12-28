# C3｜模型科研

Producer: HUMAN_REQUESTED_MANUAL
Pinned main: `a12ad916410cdd79e0c73b94e5c85dffd39e39b2` · tree `2e6a3fee5e12c97df1ed4ab4353d41e6f045fc75` (non-truncated)
Cutoff: 2026-12-28T16:18:41.775Z UTC / 2026-12-29 00:18:41 Asia/Shanghai
Status: BOUNDED_DOCUMENTARY_REVIEW / PARTIAL_DAY

Disposition: BOUNDED_NO_NEW_GITHUB_COMMIT

## Observed evidence / 观察证据

在 since=2026-12-27T17:05:00Z 的 GitHub 默认提交端点分别检查 Qwen4、GLM-5、DeepInfer，均返回空列表；这是当前查询所得而非模型家族全域不变

## Interpretation, counterevidence and next observation / 判断与边界

不读取权重/模型现场，不推断 HF 发布或所有分支无变化，空查询不是不存在新版本；下次按官方 model card/固定版本与实测配对继续

本轮仅固定来源、差分、公开规范及可见查询审查，未运行或部署外部项目，未独立执行上游测试；候选和实际已接受状态不同，来源发布时间与本次观察时间分列

## Primary sources / 一手来源

- [QwenLM/Qwen4 bounded commit listing](https://api.github.com/repos/QwenLM/Qwen4/commits?since=2026-12-27T17:05:00Z&per_page=6) — actual connector returned empty array within this query; no complete-world coverage
- [zai-org/GLM-5 bounded commit listing](https://api.github.com/repos/zai-org/GLM-5/commits?since=2026-12-27T17:05:00Z&per_page=6) — actual connector returned empty array within this query; no complete-world coverage
- [deepseek-ai/DeepInfer bounded commit listing](https://api.github.com/repos/deepseek-ai/DeepInfer/commits?since=2026-12-27T17:05:00Z&per_page=6) — actual connector returned empty array within this query; no complete-world coverage
