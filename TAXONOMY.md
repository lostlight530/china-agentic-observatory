> [!NOTE]
> **Current architecture interpretation — 2026-09-18**
> - **Subject class:** `DEFINITION / NORMALIZATION`
> - **Role:** Durable normalization vocabulary for China-specific institutional level, object class, evidence class, policy/standard lifecycle, project maturity, date, scale/geography and China-global relation
> - **Authority:** Current China-specific taxonomy authority
> - **Current meaning:** Use this taxonomy to prevent policy, standards, technical documents, projects, deployments and national-scale claims from collapsing into one maturity model
> - **Evidence boundary:** Institutional level is not quality ranking; publication is not implementation; approval display is not exact transition time; one project/locality/company is not a national system; same vocabulary is not direct equivalence
> - **Cross-document relation:** Methodology controls evidence/status calibration; C1–C8 consume the vocabulary; historical reports keep their own original time boundary
> - **Update trigger:** Update only when a recurring China-specific distinction cannot be represented without ambiguity
> - **Preservation rule:** The existing subject remains the owning repository document. Historical policy/standard/project observations retain their original date and status boundary; later evidence changes current interpretation without backdating transitions

# Taxonomy / 分类体系

This taxonomy is the China Observatory's durable normalization layer for historical stage, institutional level, object type, formal lifecycle, project maturity, evidence class, date, and China–global comparison.

A taxonomy label organizes evidence. It does not make the underlying proposition true.

## Historical stages / 历史阶段

1. `FOUNDATIONS_PRE_1978` — computation, automation, control, pattern recognition, early machine intelligence
2. `RESEARCH_SYSTEM_1978_2009` — institutional rebuilding, national programs, universities, laboratories, industrial automation
3. `DEEP_LEARNING_INDUSTRIALIZATION_2010_2016` — internet platforms, vision, speech, data, accelerators
4. `NATIONAL_STRATEGY_2017_2022` — New Generation AI Development Plan, platformization, industrial policy
5. `GENERATIVE_AI_GOVERNANCE_2023_2024` — public generative services, model registration, content governance
6. `AI_PLUS_2025` — broad integration into economic and social systems
7. `AGENTIC_STANDARDS_2026` — agent policy, interconnection standards, identity, security, industry deployment

These are analytical navigation periods, not claims that all institutions or technologies transitioned on one date.

## Current domains / 当前领域

- `POLICY_STRATEGY`
- `LAW_GOVERNANCE`
- `STANDARDS_PROTOCOLS`
- `MODELS_ALGORITHMS`
- `AGENTS_PLATFORMS`
- `OPEN_SOURCE`
- `CHIPS_COMPUTE`
- `DATA_CLOUD_EDGE`
- `ROBOTICS_EMBODIED`
- `SCIENTIFIC_AI`
- `INDUSTRY_APPLICATIONS`
- `SAFETY_SECURITY`
- `ECONOMY_LABOR`
- `EDUCATION_CULTURE`
- `GLOBAL_RELATIONS`

Multi-domain classification is allowed; evidence from one domain does not automatically establish maturity in another.

## Institutional level / 机构层级

When authority or scale matters, distinguish:

- `NATIONAL_LEGISLATIVE_OR_STATE`
- `STATE_COUNCIL`
- `MINISTRY_OR_NATIONAL_REGULATOR`
- `NATIONAL_STANDARDIZATION_BODY`
- `PROVINCIAL_OR_LOCAL_GOVERNMENT`
- `INDUSTRY_OR_ASSOCIATION_BODY`
- `UNIVERSITY_OR_RESEARCH_INSTITUTE`
- `COMPANY_OR_PROJECT`
- `OPEN_SOURCE_COMMUNITY`
- `OTHER_PUBLIC_INSTITUTION`

Institutional level is not a quality ranking. It identifies what scope the source/object can authoritatively describe.

## Object classes / 对象类型

- `POLICY_OR_STRATEGY`
- `LAW_RULE_OR_MEASURE`
- `STANDARD_OR_TECHNICAL_DOCUMENT`
- `RESEARCH_PAPER_OR_PROJECT`
- `MODEL_OR_MODEL_FAMILY`
- `AGENT_FRAMEWORK_OR_RUNTIME`
- `PROTOCOL_OR_INTERCONNECTION_MECHANISM`
- `OPEN_SOURCE_PROJECT`
- `HARDWARE_OR_INFRASTRUCTURE`
- `PLATFORM_PRODUCT_OR_SERVICE`
- `PILOT_OR_DEPLOYMENT`
- `EVALUATION_OR_BENCHMARK`
- `INCIDENT_OR_SECURITY_GUIDANCE`

Similar names across classes must not be assumed to identify the same object.

## Evidence classification / 证据分类

Material statements remain distinguishable as:

- `OFFICIAL_FACT` — directly supported by a competent official/public-authority source within its scope;
- `PROJECT_FACT` — directly supported by the owning project/repository/company/research institution for its own object/state;
- `EXTERNAL_CLAIM` — attributed claim whose underlying proposition is not independently established by the cited surface;
- `OBSERVATORY_ANALYSIS` — repository interpretation based on cited evidence;
- `UNCERTAIN` — evidence is insufficient, conflicting, ambiguous, or the relevant transition/status cannot be established.

Official status is proposition-specific. An official policy source is not automatically evidence for a separate technical-performance proposition.

## Formal policy/standard lifecycle / 正式生命周期

Use these states only when supported by the relevant object and source:

`PLANNED`, `PUBLIC_NOTICE`, `PROJECT_INITIATED`, `DRAFTING`, `CONSULTATION`, `REVIEW`, `APPROVED`, `PUBLISHED`, `IN_FORCE`, `SUPERSEDED`, `WITHDRAWN`, `UNCLEAR`

`PUBLIC_NOTICE` establishes publication of a notice; `PROJECT_INITIATED` requires evidence of actual project initiation or registration. A notice alone does not establish initiation or approval. Not every object follows every state. Approval and publication may be distinct; publication and effectiveness may be distinct.

## Project/implementation maturity / 项目与实现成熟度

For software/model/platform/project objects:

`ANNOUNCED`, `PREVIEW`, `OPEN_SOURCED`, `RELEASED`, `MAINTAINED`, `DEPLOYED`, `RESTRUCTURED`, `DEPRECATED`, `ARCHIVED`, `UNCLEAR`

`DEPLOYED` requires named implementation and scope evidence, not an inference of national adoption. These states are object-scoped and can coexist across related layers. A standard can be `PUBLISHED` while an implementation remains `PREVIEW` or `UNCLEAR`.

## Date vocabulary / 日期词汇

Keep distinct:

- `EVENT_DATE`
- `ANNOUNCEMENT_DATE`
- `PUBLICATION_OR_UPDATE_DATE`
- `APPROVAL_DATE`
- `EFFECTIVE_DATE`
- `RELEASE_DATE`
- `OBSERVATION_DATE`
- `KNOWN_TRANSITION_DATE`

If a current page shows `APPROVED` but no approval date is recovered, record current observed state and leave exact transition time unknown.

## Scale and geography / 规模与地理范围

Use the narrowest supported scope:

- named organization/project;
- named city/province/region;
- named sector/industry;
- multi-region/multi-sector sample;
- national state only when national-scale evidence supports it.

```text
one project != national system
one locality != nationwide deployment
one firm != industry consensus
```

## China–global relationship vocabulary

Useful relationship states include:

- `SAME_LAYER_ANALOGUE`
- `COMPLEMENTARY`
- `PARTIALLY_COMPATIBLE`
- `DOCUMENTED_COMPATIBILITY`
- `TESTED_INTEROPERABILITY`
- `COMPETING_APPROACH`
- `DIFFERENT_LAYER`
- `NO_DIRECT_EQUIVALENT`
- `RELATION_UNCLEAR`

Do not claim direct equivalence merely because two systems share words such as agent, identity, protocol, platform, trust, or interconnection.

### 阶段标签与对象状态不得互相继承 / Stage and object states do not inherit

阶段性 `OPEN`、`CLOSED` 或 `CLOSED_WITH_GAPS` 描述报告周期，不是政策法律效力、协议版本成熟度、项目代码质量或部署规模；信源可追溯、仓库发布和 Zenodo 归档也不使外部对象自动升级；更正后的当前分类必须保留原始历史状态和观察时点

Period labels such as `OPEN`, `CLOSED` or `CLOSED_WITH_GAPS` describe research coverage, not legal effectiveness, protocol maturity, code quality or deployment scale. Traceable sources, repository publication and Zenodo archiving never upgrade an observed external object automatically. Corrected classifications preserve original observation cutoffs

## Non-inheritance rules / 不继承规则

```text
policy published != implementation mature
standard published != adoption
approval display != exact transition time
open source != production deployment
case study != national maturity
quality result != rights/access/governance state
same family != inherited maturity
```

## Taxonomy governance

Add vocabulary only for recurring distinctions that existing categories cannot represent cleanly. New labels do not retroactively rewrite historical reports; earlier observations retain their original time boundary and may be mapped forward through explicit current interpretation.

## Orthogonal China-specific classifications / 正交分类

Maintain a separate field for each of the following dimensions:

1. **Authority/issuer:** actual institution and level; official portal is a publication medium and may not itself author the technical requirement
2. **Object type:** policy/plan, regulation, national standard, guiding national technical document, industry standard, association/group standard, research paper, software implementation, deployment or measured outcome
3. **Formal lifecycle:** proposal/project, consultation/draft, approved/published, effective, amended/superseded, unknown — only statuses appropriate to that object type
4. **Technical maturity:** claimed, source-located, implemented, locally tested, interoperability-tested, production-observed, population-adopted, unknown
5. **Evidence scope:** named jurisdiction, geography, industry, organization, population, version, time and independently inspected source surface

These fields do not form one overall number. `GB/Z` guiding technical-document identity is not interchangeable with `GB/T` recommended national-standard identity; `YD/T` industry-standard status is not proof of national-standard status. A policy goal can be formally valid while a corresponding runtime is unimplemented. Likewise a production implementation can exist without representing an official national standard.

**Classification counterexample:** an official catalog lists a published agent-related technical object and a company claims to support it. Preserve two distinct objects (catalog metadata and product claim); do not create a `CONFORMANCE_VERIFIED` state absent a named versioned conformance test and acceptance criterion. Source registry IDs and previous dated reports keep their own historical identity.
