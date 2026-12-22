# C4｜智能体与开源

[本日合成](../2026-12-22.md) · [分面索引](README.md)

Status: NEW_FIXED_SOURCE
Cutoff: 2026-12-22T03:35:12Z / 11:35:12 Asia/Shanghai

## 本轮直接观察

Qwen Fast path 的动态导入目标从 commands/serve.js 移到 serve/web-shell-browser.js，CLI 与 daemon 边界拆开，测试继续核对参数. 同日 Nexent KnowledgeSources 定义 expected_revision 为 64 位十六进制，sources 上限 1000、source_key 唯一

## 继承与限制

仅固定源码，Nexent 所读样本有限，不宣称生产成功

## 一手来源

- [Qwen Code #21778](https://github.com/QwenLM/qwen-code/commit/8c94d8497b487a209e3356d84bc6f9d99747fe14) · 03:32:10 UTC Dec22
- [Nexent #4505](https://github.com/modelengine-group/nexent/commit/e04a8c61a8c863e51a65e86cc56dbc1ffb324017) · 02:39:30 UTC Dec22，连接器只返回 300 文件，取合同片段
