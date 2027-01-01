# Semimonthly External Audit / 半月外部维护深审

This directory stores the deeper independent governance review for the repository. It is broader than the weekly audit and remains separate from `reports/monthly/` research synthesis.

## Cadence

Adopted from **2026-09-01**.

Normal logical windows:

```text
1–15
16–natural month end
```

The record filename uses the checkpoint date:

```text
YYYY-MM-DD.md
```

Every record states the exact observed window and actual `checked_at`. Future dates are not marked missing before they occur. A missed historical checkpoint is not recreated as if it had run at the time.

## Deep-audit scope

The semimonthly audit independently refreshes GitHub truth and checks the weekly scope plus the durable repository surface.

### Repository governance and navigation

- root `README.md`;
- `SCOPE.md`;
- `history/ORIGIN.md`;
- `METHODOLOGY.md`;
- `TAXONOMY.md`;
- `governance/TEN_REPOSITORY_CONTEXT.md`;
- `CONTRIBUTING.md` and `SECURITY.md`;
- Daily/Weekly/Monthly SOP surfaces for consistency with actual canonical paths and state.

### Research-memory integrity

- Daily coverage, packs, and monthly Daily index;
- canonical Weekly history and current open week;
- Monthly state, checkpoint semantics, and natural-month closure boundary;
- explicit corrections/reconciliations and protection against silent historical rewrite.

### Current-state and durable assets

- `SOURCE_REGISTRY.md`;
- `watchlist/ACTIVE.md`;
- `history/`;
- `ledger/`;
- `workstreams/`;
- conditional `entities/` and `maps/` assets;
- any current-state projection or index that can drift away from canonical research truth.

### China exact-object / lifecycle boundaries

Check that current repository wording preserves, where applicable:

```text
Policy Target != Completed Capability
Drafting != Consultation != Review != Approval != Publication != Implementation
Technical Document != GB/T National Standard
Case Implementation != Nationwide Architecture
Same Family != Inherited Maturity
Observation Date != State-Transition Date
International Standard State != Domestic Adoption
Quality Result != Rights / Access / Governance State
```

### External revalidation

Independently reopen authoritative sources for a bounded sample of current, high-impact, maturity-sensitive claims. For volatile government/standards portals, record `observed_at` separately from any unverified lifecycle transition date.

The goal is not to redo every C1–C8 Daily task; it is to detect current-state drift, portal-state conflict, incorrect maturity promotion, stale Registry/Watchlist projection, or cross-system semantic collapse.

## What the semimonthly audit must not do

- do not manufacture research novelty;
- do not rewrite sealed Daily/Weekly/Monthly history;
- do not turn portal volatility into an invented forward/backward transition history;
- do not treat old file timestamps as defects by themselves;
- do not force `entities/` or `maps/` growth when their admission trigger was not met;
- do not infer ledger completeness without an explicit ledger-admission contract;
- do not convert an unresolved ambiguity into a deterministic rule after one observation;
- do not infer domestic adoption from international standards maturity;
- do not copy private prompts, private memory, hidden reasoning, or private control-plane text into the repository.

## Deep-audit decision test

For every proposed change, answer:

1. What current defect or drift is actually observed?
2. What current evidence proves it?
3. Is it a current problem or a historical observation?
4. Is it isolated or repeated?
5. Which current file/contract owns the state?
6. Can correction/reconciliation solve it without architecture change?
7. What evidence proves the repair?
8. Which historical/negative/unknown states must remain untouched?
9. If no current defect exists, should the result be `NO_CHANGE_REQUIRED`?

A new deterministic contract is justified only after repeated real-run evidence demonstrates a stable need.

```text
Real Run
→ Real Failure / Friction
→ Correction
→ Procedural Memory
→ Repeated Pattern
→ Deterministic Contract
```

## Result and output

Exactly one primary result:

```text
HEALTHY
REPAIR
COORDINATE
BLOCKED
```

The record must include the minimum audit contract defined in the parent `README.md`, plus explicit sections for:

```text
DURABLE_DOCUMENT_REVIEW
PROJECTION_AND_INDEX_REVIEW
HISTORY_AND_RECONCILIATION_REVIEW
LEDGER_AND_STRUCTURED_ASSET_REVIEW
EXTERNAL_SOURCE_SPOT_CHECKS
CONTRACT_AMBIGUITIES
CORRECTION_CANDIDATES
NO_CHANGE_AREAS
```

A contract ambiguity can remain `UNRESOLVED` without forcing a repair if current repository truth does not depend on a stronger interpretation.

A current authoritative source-state mismatch that changes a current-state Registry/Weekly/Watchlist statement **does** justify a bounded reconciliation while preserving the original Daily observation.

## Relationship to Weekly

Semimonthly is a deeper checkpoint, not a summary of weekly audit files.

```text
Weekly audit evidence
!= semimonthly verification
```

The semimonthly run may reuse links and identifiers, but it must independently refresh current GitHub and material official-source state.

## Correction of a merged semimonthly record

Use a dated successor:

```text
YYYY-MM-DD-reconciliation-YYYY-MM-DD.md
```

Preserve the original checkpoint as point-in-time evidence.

## Dated reconciliation / 迟后对账

- [Dec01–15 reconciliation — actual Dec24](2026-12-15-reconciliation-2026-12-24.md): current deep documentary review, original Dec15 run UNKNOWN, not backfilled
