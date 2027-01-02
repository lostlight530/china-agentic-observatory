# C5-infrastructure-industry｜分片退役后的有界运维证据

Producer: HUMAN_REQUESTED_MANUAL
Pinned main: `fcfb6b194a2e5296d21de8b9181dadff4154df49`
Observation cutoff: 2027-01-02T16:05:18Z UTC / 2027-01-03 00:05:18 Asia/Shanghai
Status: BOUNDED_DOCUMENTARY_REVIEW / PARTIAL_DAY

## 0｜Evidence and finding / 证据及发现

Qwen Code 192c的T4.1仅更新两份设计文档：V30以前写入者缺省shard_id=0可能造成已有规则与occurrence分片错配；不同副本分别持两个分片时半连接可能漏掉唯一可恢复记录。文档列MySQL 8.4测量及无迁移优化，但本轮没有运行这些SQL或验证测量

## 1｜Historical comparison / 证据增量

Jan2 late观察释放授权，今天进一步区分分片归属、租约、恢复及文档中自报测量

## 2｜Claim boundary and next check / 声明边界

不能因文档称T4已合入推断全部部署完成；需独立实际数据库和恢复记录

## 3｜Primary sources / 一手来源

- [QwenLM/qwen-code @ 192c](https://github.com/QwenLM/qwen-code/commit/192cf56db3f2c0b0576e2f8036c028060568c853) · Git commit time 2027-01-02T15:47:19Z; 2 changed-file diff records retrieved; source-only
