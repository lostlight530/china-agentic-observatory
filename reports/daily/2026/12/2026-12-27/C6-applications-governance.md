# C6｜应用与治理

Status: NEW_RECOVERY_BOUNDARY
Observed: 2026-12-26T16:15:32Z UTC / Asia/Shanghai 2026-12-27
Source class: PROJECT FACT / ANALYSIS

## Observation / 观测
Nexent #4740 只读发现 Unavailable/DeadlineExceeded 时指数退避（上限30秒）保留 cursor，不重放 worker action；删除源仍可见则 pending 与 reconciliation receipt，不能称已删除

## Evidence / 证据
- <https://github.com/ModelEngine-Group/nexent/commit/380b11c082b128a1fab408067fa0a9792a563f3f>

## Boundary / 边界
Source observation only; no external execution, independent replay or deployment acceptance claimed
