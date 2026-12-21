# C7｜国内外对照

[本日合成](../2026-12-21.md) · [分面索引](README.md)

Status: COMPARATOR_ONLY
Cutoff: 2026-12-21T03:21:05Z / 11:21:05 Asia/Shanghai

## 本次可确认

对照国际 SDK 中的单次运行初始化、错误后计量与 MCP 重试：本地保管和恢复、协议消息、外部效果各有独立对象

## 证据边界与下一步

不因共享‘恢复’术语认定产品等价、共同负载或独立复现

## 精确证据

- [Qwen Code 工具输出与恢复源码](https://github.com/QwenLM/qwen-code/commit/6e6705d477f7d8dea9dd66be72556173fb4bf0d1)，合入 2026-12-21 02:55:02 UTC
- [Agents SDK 单次初始化源码](https://github.com/openai/openai-agents-python/commit/b07ee0930a2a070d1cc4935478d049fd556e3b44)，合入 2026-12-21 02:04:38 UTC
- [Agents SDK 流错误计量源码](https://github.com/openai/openai-agents-python/commit/8e4f9c5542e32eef17f4cf7a2ac9e19eff3fd44c)，合入 2026-12-20 19:15:10 UTC
- [Agents SDK MCP 重试源码](https://github.com/openai/openai-agents-python/commit/dc5035536fd64e1c4ee17f7faa31cf1ec02ea506)，合入 2026-12-20 21:25:53 UTC
