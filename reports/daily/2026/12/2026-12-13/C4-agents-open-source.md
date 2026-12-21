# 2026-12-13 — 智能体、平台、开源与工程架构

Producer: Relay / HUMAN_REQUESTED_MANUAL; source read cutoff 2026-12-13T12:25:27Z / 20:25:27+08:00; pinned pre-collection repository base `b3674cbdfecd25dd2279fd3d38102f6591776c8f`
证据类型：`PROJECT_FACT`

## Observation / 可证实内容

两条 LobsterAI Release 的标记分别为 2026.12.9 与 2026.12.11，但都由 GitHub 于 12 月 11 日发布，相差 32 分 25 秒. 后者说明云同步开关启用时的 Agent 配置同步及会话恢复维护；只支持项目发行与作者行为说明

## Evidence boundary / 不支持的结论

安装程序、哈希元数据、云配置、用户授权、实际同步五者不同；未下载安装，也未复测恢复或同步

## Sources / 来源

- **LOB-09** [来源](https://github.com/netease-youdao/LobsterAI/releases/tag/2026.12.9)：GitHub Release 478320858；标记名是 12 月 9 日，服务端实际发布时间 UTC 12 月 11 日 14:49:43
- **LOB-11** [来源](https://github.com/netease-youdao/LobsterAI/releases/tag/2026.12.11)：GitHub Release 478320927；UTC 12 月 11 日 15:22:08 发布；注解 tag 46adb4a11f470bea19de5cf919e639ffde7d7a81 指向 c5d43472430ae33a8b1a6fc2f60457a4a5ce14cc
- **LOB-ASSET** [来源](https://api.github.com/repos/netease-youdao/LobsterAI/releases/478320927/assets)：同 GitHub Release 所属资产；响应中的三份安装程序与 SHA256SUMS 是上传元数据，未下载或验签

[回到当日集成报告](../2026-12-13.md)
