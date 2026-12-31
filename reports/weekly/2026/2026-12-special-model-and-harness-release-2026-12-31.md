# December 2026 China Special — 开放模型、端侧执行与Harness候选发布：可用性并非同一个版本
## China AI Post-hoc Special Event Reconciliation — 2026-12-31

- Repository: lostlight530/china-agentic-observatory
- Special ID: CHINA-S-20261231-aggregate-model-and-harness-release
- Record type: POST_HOC_SPECIAL_EVENT_RECONCILIATION / NON_CANONICAL_RESEARCH
- Primary research month: 2026-12; event window: 2026-12-04..2026-12-20
- Actual source recheck: 2026-12-31 Asia/Shanghai; Dec31 尚未自然日终
- Canonical relations: [W49](./2026-W49.md) · [W51](./2026-W51.md) · [December](../../monthly/2026/2026-12.md); aggregate research is not a second canonical weekly/monthly record

## 1｜Research question / 研究问题

模型权重可取得后，Agent客户端实际可以持续运行、取消和恢复吗？12月模型发布、预览版本和运行器修复具有不同升级链，不能用一个模型名或一次RC发行标签概括

## 2｜Evidence table / 原始版本

| 对象 | 重新查阅的发行方原件 | 可见变化 |
|---|---|---|
| Qwen4-35B-A3B | [12月4日固定README diff](https://github.com/QwenLM/Qwen4/commit/a2d8b7b6ebc9500b13725877f2cefacae5e72e25)；commit 12-04T03:40:15Z | 更新模型家族说明，发行方将权重发布指向HF与ModelScope；关于长上下文、混合注意力/效率为发行方声明 |
| DeepSeek Harness rc.2 | [正式Release](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.3.0-rc.2)，2026-12-14T08:36:36Z | Computer Use可在内置插件设置开启、npm助手签名、旧profile兼容恢复 |
| DeepSeek Harness rc.3 | [正式Release](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.3.0-rc.3)，2026-12-16T08:22:41Z | CUA插件改为默认启用，发行说明报告修复意外额外工具、取消/失败时释放Windows按键和按钮 |
| Qwen Code AOT helper | [#21495](https://github.com/QwenLM/qwen-code/pull/21495)，2026-12-19T23:44:40Z | 作者说明区分应用自重启入口和包内JS解释器，缺少解释器时报错；Mac/Linux测试为作者报告，Windows未测 |
| Qwen Code发布测试 | [#21523](https://github.com/QwenLM/qwen-code/pull/21523)，2026-12-19T22:15:49Z | 只改流去重测试的收尾等待，作者注明此前release运行失败而未发布v0.30.8；不把CI中间产物当安装包 |

上述代码与发行说明已本轮直接取得；模型README是固定commit，但未下载权重哈希，不将权重可见性等同于各设备支持或真实计算效率

## 3｜Engineering analysis / 分离版本与恢复承诺

模型的上下文上限不能自动给出Agent的长任务持续性；客户端还需正确解析插件配置、定位本地解释器和系统权限，事件循环仍可能在取消时残留输入按键或后台worker；运行器的候选版本默认启用插件只是产品配置策略变化，不表示用户每个真实环境均已授权或该能力通过了安全审计

| 读取端 | 最小证据 |
|---|---|
| 模型工件消费者 | 权重ID、模型卡版本、许可、量化和文件清单 |
| 运行器安装者 | 发行标签、平台二进制、依赖解释器、真实启动回执 |
| Agent任务观察者 | 已授权工具集、调用结果、取消/恢复与外部效果证据 |

rc.2→rc.3体现的是同一Harness发行链的明确配置变化，而非两次独立性能实验；Qwen Code #21523说明源码修复与安装包发行是不同关卡；作者提及失败的v0.30.8流程，不用今日可能存在的后续版本改写历史发行状态

## 4｜Relations / 研究承接

[16 Daily](../../daily/2026/12/2026-12-16.md)、[17 Daily](../../daily/2026/12/2026-12-17.md)、[20 Daily](../../daily/2026/12/2026-12-20.md)、[23 Daily](../../daily/2026/12/2026-12-23.md)；早期 [DeepSeek与USTC接入专项](./2026-09-11-special-deepseek-flash-ustc-deployment.md) 提出从模型发行到可用服务的问题，本月将客户端插件、解释器和发布门槛独立引入

## 5｜Next verification / 可证伪条件

取得明确平台的正式发行对象后，固定其二进制和依赖，分别核对安装、工具配置、操作取消、恢复和实际交付；此处是源码及发行说明观察，没有执行模型或运行外部软件，也不作模型性能排名

## Disposition / 归属

聚合研究所列来源按发行者与对象身份辨别，同一事件参与多个问题不重复增加独立事件数；本篇贡献一个专题产物，原 Native Daily credit = 0；不改本月 OPEN、W53 OPEN 与既有假设
