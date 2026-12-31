# 2026-12-07 Special — 智能体产品认证业务开放：评价对象不是模型成绩

- Repository: lostlight530/china-agentic-observatory
- Special ID: CHINA-S-20261207-ccrc-agent-product-certification
- Record type: POST_HOC_SPECIAL_EVENT_RECONCILIATION / NON_CANONICAL_RESEARCH
- Event attribution: 2026-12-07 Asia/Shanghai (精确来源时间见下)
- Actual source recheck: 2026-12-31 Asia/Shanghai
- Original Native Daily credit: 0; original Daily and canonical hypothesis credit unchanged
- Canonical relations: [W50](./2026-W50.md) · [December](../../monthly/2026/2026-12.md)

## 1｜Evidence and chronology / 来源与日期

[中国网络安全审查认证和市场监管大数据中心通知](https://isccc.gov.cn/xxgk1/zxgg/202612/t20261207_12095.htm) 网页日期为2026-12-07，落款2026-12-04，通知面向产品生产与研制单位，说明开展智能体及搭载 AI 能力的信息技术产品认证；通知列出实施规则 CCRC-IR-001:2026，技术依据 GB/T 18336-2024 和 CCRC-TR-157-2026；后者面向智能体产品安全要求和测试评价

通知摘要涉及感知识别、记忆存储、规划决策、调度执行及自身安全能力，描述的是产品设计到管理的评价范围，不是所有已部署智能体的安全报告；文号、来源、适用层级均经12月31日直接复读，未获取具体证书名录与对应版本

## 2｜System question / 为什么对Agent有意义

传统模型评测关注回答质量、推理能力、任务成功等；产品安全评价若以可执行Agent为对象，还须指定执行端、模型调用边界、工具接入和存储；例：相同模型给出某操作建议，禁止执行的会话和已获授权的工具任务需有不同可接受结果；只核对最后文本无法确定后者是否越权执行

| 通知内评价面 | 研究中的可核对证据类型 |
|---|---|
| 感知识别 | 输入来源、解析结果与失败状态 |
| 记忆存储 | 作用域、读取/写入版本与撤销 |
| 规划决策 | 请求、授权和计划的区分 |
| 调度执行 | 工具身份、调用状态、取消及效果确认 |
| 自身安全 | 实行策略、异常行为和测试结果 |

右列为研究提出的观察粒度，不声称逐字对应技术规范正文，不能代替认证规则

## 3｜Repository relations / 本仓位置

[09 Daily](../../daily/2026/12/2026-12-09.md) 已记录认证业务通知、三类文档身份和未取得产品证书的边界；关联 [GB/T 48073实施专题](./2026-12-01-special-gbt48073-framework-effective.md)，两者对象不同：一个框架功能标准，一个安全认证业务

同期另一个认证路线是[CNNIC 12月4日的ATI接入报道](https://www.cnnic.cn/n4/2026/1204/c330-11764.html)：发行方确认灵玑社区通过ATI与智能体域名系统，为“小蜗牛”和“KeeCo”完成注册与发布，且在社区展示认证结果；这属于有具名对象的身份认证接入，而不是CCRC产品安全认证的获证记录，也不是两个Agent外部执行效果的证据；二者合看可解释为什么必须保留具体发证机构、证书类目与评价目标

## 4｜Counterevidence / 证据判定

可申请认证与已获得证书是不同状态；证书需要核对归属产品、软件版本、覆盖范围及有效期，后续更新不能自动继承全部证据；若认证通知变更，应保留通知和新文件的真实日期关系；未运行外部产品、未独立实施符合性评价

## Disposition / 归属

SOURCE_BOUNDED / NON_CANONICAL；本篇不是日报或本月结算；December 仍 OPEN
