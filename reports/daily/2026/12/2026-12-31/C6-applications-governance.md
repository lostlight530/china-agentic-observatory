# C6-applications-governance｜本地管理员身份与范围

Producer: HUMAN_REQUESTED_MANUAL
Pinned main: `3a6c086560865ccd1f8ff25ac7afeac249872d0f` · tree `e015d4e06087ae70b9b7222f2391884c89378dfc`
Observation cutoff: 2026-12-30T16:22:42Z UTC / 2026-12-31 Asia/Shanghai
Status: BOUNDED_DOCUMENTARY_REVIEW / PARTIAL_DAY

## 0｜Evidence and finding / 证据及发现

Qwen Code #23282 文档和源码差分描述 S1 本地 team preview 的固定初始 admin actor，不是多人登录；loopback 限制，后续用户管理、角色授权、workspace grants 和执行隔离在 S1 之外。

## 1｜Historical comparison / 证据增量

保持用户身份和权限范围区别；不把本地单主体预览推论为普遍多租户治理

## 2｜Claim boundary and next check / 声明边界

未运行本地服务，本次不记录实际令牌、权限配置、私有环境；无生产用户或安全认证

## 3｜Primary sources / 一手来源

- [QwenLM/qwen-code @ cae6f8f](https://github.com/QwenLM/qwen-code/commit/cae6f8f72d999f8d56fb15575d87cb11d9bad348) · Git commit time 2026-12-30T16:18:00Z; exact diff read via connector
