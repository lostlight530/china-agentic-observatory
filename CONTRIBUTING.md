# Contributing / 贡献指南

## GitHub template directory boundary

[Pull request template](.github/pull_request_template.md), [bug report](.github/ISSUE_TEMPLATE/bug_report.md), [feature request](.github/ISSUE_TEMPLATE/feature_request.md) and [governance issue](.github/ISSUE_TEMPLATE/governance.md) are platform-consumed contribution configuration rather than standalone research artifacts. These machine-facing directories intentionally omit local README files, especially ISSUE_TEMPLATE, where additional Markdown may be interpreted as a selectable issue template. Change templates only when the actual contribution contract changes; this documentation is not approval to run tasks or modify historical records

China Agentic Observatory welcomes contributions that improve factual accuracy, source quality, temporal/status calibration, taxonomy, methodology, durable research assets, repository documentation, or public metadata.

## 中文

### 开放科研入口

科研方法或仓库定位变更先看 [`OPEN_RESEARCH.md`](./OPEN_RESEARCH.md)；需要使用统一 research question / counterexample / research increment 结构的新研究单元使用 [`RESEARCH_TEMPLATE.md`](./RESEARCH_TEMPLATE.md)；现有 `METHODOLOGY.md` 与 Daily / Weekly / Monthly SOP 继续拥有原生研究语义与 cadence；

### 贡献对象

优先修改真正拥有该问题的长期表面：

- `METHODOLOGY.md` — 中国语境下的信源、状态、时间与证据纪律；
- `SCOPE.md` — 研究范围与排除项；
- `TAXONOMY.md` — policy / standards / infrastructure / industry / agentic systems 的比较词汇；
- `SOURCE_REGISTRY.md` — 规范信源身份；
- `watchlist/`、`workstreams/` — 当前研究压力与 C1–C8 分析结构；
- 根 README、引用/发布元数据、`.github/`、安全与贡献文档 — 仓库公共基础设施；
- 时间序列 research outputs — 仅在明确纠错任务确实拥有对应记录时修改；

### 来源、状态与时间

贡献应当：

- 优先使用政府、标准组织、官方项目/企业资料与原始研究；
- 区分 `event_date`、`publication_date`、`effective_date`、`observed_at` 与已知 `state_transition_date`；
- 区分 `OFFICIAL_FACT`、`PROJECT_FACT`、`EXTERNAL_CLAIM`、`OBSERVATORY_ANALYSIS`、`UNCERTAIN`；
- 明确标准/政策状态和项目状态，不用相似措辞替代正式生命周期；
- 不把政策目标、标准计划、起草、审查、批准展示、企业宣传、单一案例自动提升为已实施能力或全国成熟度；
- 不把同一上游文件的重复转载计为独立证据；

本仓自己的 DOI、README、历史报告或软件归档不能替代中国外部世界的 C0–C6 信源；

```text
repository DOI != official/project evidence
self-citation != independent corroboration
observation date != transition date
approval display != exact approval time
case implementation != nationwide adoption
```

### 历史与纠错

历史 Daily / Weekly / Monthly 和其他 point-in-time 记录保留原始观察边界；后续发现错误时更新当前解释并明确 correction，不把后来获得的来源或精确日期倒写进更早记录；

周期 SOP 定义研究生产方式；普通贡献不需要围绕调度器、维护 Agent 或外部审计控制逻辑组织；

### Pull Request

使用仓库 PR 模板，并说明具体问题、有限改动、受影响长期表面、来源与日期/版本/状态依据、实际完成的核验、仍不确定事项、历史影响、安全/隐私影响与回滚方式；

### 长期数据与归档身份 / Longitudinal evidence and archive identities

对每次涉及日报、周报或月报的贡献，注明 canonical 路径、观察截止时间、source commit、缺失与未验证状态；软件 concept DOI 只代表版本家族，不能代替具体版本 DOI、实验重现和数据验证；审查前后变化采用明确修正，不回写已经发布的历史判断

For changes touching Daily, Weekly or Monthly, cite the canonical path, observation cutoff, source commit, missing and unverified states. A software-family concept DOI cannot replace a version DOI or replay evidence. Use explicit forward corrections rather than overwriting published historical judgments

## English

### Open-research entry

For research-method or repository-positioning changes, start with [`OPEN_RESEARCH.md`](./OPEN_RESEARCH.md). Use [`RESEARCH_TEMPLATE.md`](./RESEARCH_TEMPLATE.md) for prospective research units that need the shared question/counterexample/research-increment structure. Existing Methodology and Daily/Weekly/Monthly SOPs remain authoritative for native research semantics and cadence.

### Choose the owning surface

Prefer the durable surface that actually owns the issue:

- `METHODOLOGY.md` for China-specific source/status/date discipline;
- `SCOPE.md` for coverage and exclusions;
- `TAXONOMY.md` for policy/standards/infrastructure/industry/agentic comparison vocabulary;
- `SOURCE_REGISTRY.md` for canonical source identities;
- `watchlist/` and `workstreams/` for active research pressure and C1–C8 analytical organization;
- root documentation, citation/release metadata, `.github/`, security, and contribution files for repository infrastructure;
- time-ordered research outputs only when a specific correction genuinely owns that record.

### Source, status, and date discipline

Contributions should prefer official/primary/original sources, preserve formal lifecycle status, separate event/publication/effective/observation/transition dates, and keep official/project facts distinct from external claims, observatory analysis, and uncertainty.

Do not promote policy targets, standards plans, drafting/review/approval displays, marketing claims, or isolated cases into implemented capability or nationwide maturity without evidence.

The repository's own DOI, README, prior reports, or archive are not C0–C6 external evidence.

### Historical correction

Preserve point-in-time research boundaries. Correct current interpretation forward and never make a later source or transition timestamp appear available to an earlier observation.

Cadence SOPs define research production; ordinary contributions do not need to reproduce scheduler, maintenance-agent, or external-audit control logic.

### Pull requests

Use the repository pull-request template and include the bounded change, affected durable surfaces, source/date/status evidence, verification actually performed, unresolved items, historical impact, security/privacy impact, and rollback.

For on-demand work on a map or entity, name the owning surface and pinned public evidence. A document correction alone does not replace a Daily, Weekly or Monthly delivery

For review, pin the revision actually examined. Use public role labels and put only traceable, permitted evidence in the PR; same-producer checks and independent review are distinct

按需更新说明归属文件及固定版本的公开证据，不代替既有周期交付。评审标明实际核对的版本，使用可公开的角色称谓；同一产出者的自查不等于独立核验

## Security, privacy, license, and attribution

Do not submit credentials, private information, full paywalled text, or non-public evidence. Follow `SECURITY.md` for sensitive reports.

Contributions to repository-owned work are submitted under the current license. External sources retain their original authorship and licensing, and Git/PR history remains the source of contribution attribution.
