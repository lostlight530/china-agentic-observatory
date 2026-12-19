# 2026-12-19｜工信部 Token 试点表述与 Qwen 托管 Agent 检查记录复核

- 复查时间：2026-12-19T03:43:17Z（UTC）；观察日：Asia/Shanghai 2026-12-19；复查基线：5dadc49240e4e2d359a400a6a70d3e63a43f4622
- 状态：DOCUMENTARY_CORRECTION / UPSTREAM_CI_COUNTEREVIDENCE；不新增观测日或改写原日报、原独立审计

## 工信部解读的当前正文

- [原引用页面](https://www.miit.gov.cn/jgsj/xgj/gzdt/art/2026/art_6d361085b8c9420c9d21dd6985b75eec.html) 署 2026-12-04 16:22，第五问第三项明确表述：2026 年 8 月在北京、浙江、安徽、贵州四地开展大模型 Token 计费试点
- [政策解读入口](https://www.miit.gov.cn/zwgk/zcjd/art/2026/art_32f0a2a30d0f4be7a9569b63148ea91a.html) 与[司局入口](https://www.miit.gov.cn/jgsj/xgj/sbgl/art/2026/art_a43d27a8873244689ededa4145ee0e1f.html) 同样出现该段，属于同一机关同一文件的镜像，不是独立佐证
- 这与 [12 月 16 日日报的来源纠正](https://github.com/lostlight530/china-agentic-observatory/blob/5dadc49240e4e2d359a400a6a70d3e63a43f4622/reports/daily/2026/12/2026-12-16.md#L73-L75)、[C5 原分面](https://github.com/lostlight530/china-agentic-observatory/blob/5dadc49240e4e2d359a400a6a70d3e63a43f4622/reports/daily/2026/12/2026-12-16/C5-infrastructure-industry.md#L5-L19) 及 [W51 旧继承表述](https://github.com/lostlight530/china-agentic-observatory/blob/5dadc49240e4e2d359a400a6a70d3e63a43f4622/reports/weekly/2026/2026-W51.md#L61-L64) 中「该文件未提及或不支持」的判断不一致；用于当前阅读时，以本次所见的正文为准
- [12 月 17 日的延续判断](https://github.com/lostlight530/china-agentic-observatory/blob/5dadc49240e4e2d359a400a6a70d3e63a43f4622/reports/daily/2026/12/2026-12-17.md#L29-L36)、[12 月 18 日 C1](https://github.com/lostlight530/china-agentic-observatory/blob/5dadc49240e4e2d359a400a6a70d3e63a43f4622/reports/daily/2026/12/2026-12-18/C1-history-policy.md#L7-L11) 与 [12 月 19 日 A2 的既往来源摘要](https://github.com/lostlight530/china-agentic-observatory/blob/5dadc49240e4e2d359a400a6a70d3e63a43f4622/historical-audits/2026-12/2026-12-19-a2-month-content-review.md) 保留各自历史截点；相关来源归因现在由本条补充
- 这证明工信部当前文件报告了四地试点及月份，不是试点启动原始回执、完成、覆盖率、全国上线、跨模型单位等价或独立吞吐验证. 没有保管原观察时页面 bytes，不能判断该段何时首次可见、是否改版或原观察时的确切网页状态

## Qwen 托管 Agent：部分通过与完整验证并不相同

- [Qwen Code #20691](https://github.com/QwenLM/qwen-code/pull/20691) 于 2026-12-18T06:44:36Z 合入 main，head cae7212cc6a50e222a31012c49c87e4652a74840，merge 6e5c838a1fbd72fb6ed8780196d6383447f50587
- [12 月 19 日日报](https://github.com/lostlight530/china-agentic-observatory/blob/5dadc49240e4e2d359a400a6a70d3e63a43f4622/reports/daily/2026/12/2026-12-19.md#L50-L54) 和 [C4 分面](https://github.com/lostlight530/china-agentic-observatory/blob/5dadc49240e4e2d359a400a6a70d3e63a43f4622/reports/daily/2026/12/2026-12-19/C4-agents-open-source.md#L8-L14) 记录的是 PR 作者称 UI/E2E 证据待补、此次集成未运行本地完整构建或套件，并非声称上游没有 CI
- 同一 upstream PR 另显示合并附近 173/178 项检查通过；维护者报告所需检查已绿，而具名 head 上的 Managed Agent gate 有失败记录（[50232707310](https://github.com/QwenLM/qwen-code/actions/runs/50232707310)、[50238962409](https://github.com/QwenLM/qwen-code/actions/runs/50238962409)，见 PR 时间线）. 所需检查与完整 gate 不是同一分母；不把测试失败扩大为生产故障，也不把合并提升为托管恢复或交付件回读的独立证明
- [SubSessions #20816](https://github.com/QwenLM/qwen-code/pull/20816) 与 [v0.30.6](https://github.com/QwenLM/qwen-code/releases/tag/v0.30.6) 是分开的源对象；面板确认、任务状态与接收端证据仍保持分账

W51 6/7、四项假设 OPEN；12 月 19/31、OPEN. 原 PR、日报正文、旧截点和历史 A2 不改写
