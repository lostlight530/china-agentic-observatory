# C5｜基础设施与产业

[本日合成](../2026-12-22.md) · [分面索引](README.md)

Status: SOURCE_DESIGN
Cutoff: 2026-12-22T03:35:12Z / 11:35:12 Asia/Shanghai

## 本轮直接观察

KnowledgeUploadFile 预分配 file_id，tenant_id、knowledge_id 与 UPLOADING/UPLOAD 初态明确；删除意图独立保留 files、collection_submitting、metadata_pending、deleted 阶段

## 继承与限制

缺少迁移接收回执、存储使用和吞吐数据

## 一手来源

- [Nexent #4505](https://github.com/modelengine-group/nexent/commit/e04a8c61a8c863e51a65e86cc56dbc1ffb324017) · 02:39:30 UTC Dec22，连接器只返回 300 文件，取合同片段
