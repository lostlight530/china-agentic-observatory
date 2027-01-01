# C4-agents-open-source｜可见进展、同实例委派与工作流控制

Producer: HUMAN_REQUESTED_MANUAL
Pinned main: `057f2201d033cd7e317c367a60fa98b313530732`
Observation cutoff: 2027-01-01T16:02:09Z UTC / 2027-01-02 00:02:09 Asia/Shanghai
Status: BOUNDED_DOCUMENTARY_REVIEW / PARTIAL_DAY

## 0｜Evidence and finding / 证据及发现

DeerFlow f253710 在 goal runtime/worker 中过滤AI隐藏思考但保留Markdown字面标记，进展签名使用最后可见回复；测试定义区分仅思考和真实文本，连续计数构造预期 [0,1,2]；Qwen Code 85dbb1d 的 DW1 文档明确 Slice1 implemented、Slices2–3 proposed，普通Daemon可向同实例Managed工作区委派，设计区分本地workspace及受管控制面；46ca751 设计/实现中预算与参数分离、宿主限制交集；静态预检不执行脚本，恢复区分 resume、retry、rerun，匹配历史前缀才复用，写入可重放；在途代理仍可超支；

## 1｜Historical comparison / 证据增量

不同于Jan1执行指纹、fork ID与压缩状态；f253与46ca为晚于昨日截止的工程观察；85dbb1d Git时间为今天00:00:09上海；

## 2｜Claim boundary and next check / 声明边界

只读源码与测试定义，无具名安装、实际运行、费用测量、外部效果或用户验收；需受控执行记录；

## 3｜Primary sources / 一手来源

- [bytedance/deer-flow @ f253710](https://github.com/bytedance/deer-flow/commit/f25371045639d46b9399c4221a0489c5494b4671) · Git commit time 2027-01-01T14:21:25Z; fixed diff retrieved and read
- [QwenLM/qwen-code @ 85dbb1d](https://github.com/QwenLM/qwen-code/commit/85dbb1df376dd64dd1958f92bd7ec422e477079c) · Git commit time 2027-01-01T16:00:09Z; fixed diff retrieved and read
- [QwenLM/qwen-code @ 46ca751](https://github.com/QwenLM/qwen-code/commit/46ca751ece83185631c3aedbe7416873f89350b2) · Git commit time 2027-01-01T15:41:05Z; fixed diff retrieved and read
