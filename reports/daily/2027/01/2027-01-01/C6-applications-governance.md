# C6-applications-governance｜注册补偿与知识源读取授权

Producer: HUMAN_REQUESTED_MANUAL
Pinned main: `b3ae513afad9994886eff691163b888a6770730a`
Observation cutoff: 2026-12-31T16:23:19Z UTC / 2027-01-01 00:23:19 Asia/Shanghai
Status: BOUNDED_DOCUMENTARY_REVIEW / PARTIAL_DAY

## 0｜Evidence and finding / 证据及发现

Nexent #4787 的 OpenAPI 注册流程把已提交服务交给 MCP 刷新，并在注册或持久化失败后补偿指定版本；源码对租户/服务名持有锁，针对预期记录校验以避免覆盖并发修改，并限定刷新重试。#4786 对 browser 的 knowledge_base 对象读取要求唯一已提交来源与当前知识库访问授权，预览、下载和签名链接均受相关检查；partner API 的租户策略独立。#4780 则为连接失败分类保留可安全展示原因并同步接口/前端文档

## 1｜Historical comparison / 证据增量

Dec31 的本地单管理员是 actor 范围问题；这次 registry 版本补偿、动态读取授权和连接故障分类分别对应写入一致性、效果授权及可观察诊断，不合成普遍治理合规

## 2｜Claim boundary and next check / 声明边界

未调用服务或数据库、无真实并发退出、权限撤销或签名链接使用回执，无产品部署或认证主张；测试仅源码定义

## 3｜Primary sources / 一手来源

- [ModelEngine-Group/nexent @ 7b94078](https://github.com/ModelEngine-Group/nexent/commit/7b9407892d540a98df6c620ccfe879c52f435d38) · Git commit time 2026-12-31T06:13:31Z; fixed diff retrieved and read
- [ModelEngine-Group/nexent @ e9b794f](https://github.com/ModelEngine-Group/nexent/commit/e9b794fa5291082689d6040f2910eca3e3ebbeff) · Git commit time 2026-12-31T03:30:20Z; fixed diff retrieved and read
- [ModelEngine-Group/nexent @ c0a88f3](https://github.com/ModelEngine-Group/nexent/commit/c0a88f3bb25e5ab37d2ea0ab26b11cbcd92803a8) · Git commit time 2026-12-31T07:51:08Z; fixed diff retrieved and read
