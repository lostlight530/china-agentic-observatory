# C4｜智能体与开源

[本日合成](../2026-12-23.md) · [分面索引](README.md)

Status: NEW_FIXED_SOURCE
Cutoff: 2026-12-23T04:20:10Z / 12:20:10 Asia/Shanghai

## 本轮直接观察

Qwen Code #21877 增加 readProxyEnv、proxyForProtocol、isExcludedByNoProxy 和 resolveProxyUrlForTarget；测试源分别覆盖小写优先、空值、端口、IPv6、域名后缀与 SOCKS 不支持；另见 managed-local gateway image proxy 生命周期测试

## 继承与限制

源代码证明设计分支与断言存在；没有运行上游测试，不据此声明跨代理环境稳定或真实请求成功；代理 URL 解析不是请求授权

## 一手来源

- [Qwen Code #21877](https://github.com/QwenLM/qwen-code/commit/6b15ca1ba80882be3eff8d94df786cd9901bc1a4) · Git commit 2026-12-23T04:03:10Z
