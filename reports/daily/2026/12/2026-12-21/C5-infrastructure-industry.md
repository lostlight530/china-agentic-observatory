# C5｜基础设施与产业

[本日合成](../2026-12-21.md) · [分面索引](README.md)

Status: SOURCE_DESIGN
Cutoff: 2026-12-21T03:21:05Z / 11:21:05 Asia/Shanghai

## 本次可确认

托管 Agent broker 的定时触发和阻塞协调分离，长寿命进程读流仍留在有界的平台线程池；快探针与慢创建走不同池

## 证据边界与下一步

只判定源码分工. 没有相同负载、物理仪器或独立容量实测，不使用上游性能数字

## 精确证据

- [Qwen Code broker 协调源码](https://github.com/QwenLM/qwen-code/commit/a4ec243455c6dbbdcb85d50976a49e087f624100)，合入 2026-12-21 01:52:22 UTC
