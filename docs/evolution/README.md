# Atlas evolution — Team backend responsibilities

The canonical documents live in Atlas Hub:

- [Architecture revision 0.4](https://github.com/KevinBusuttil/mercantis.hub.flutter/blob/main/docs/evolution/BTL_Rust_ERP_Architecture_v0_1.md)
- [P0–P7 implementation plan](https://github.com/KevinBusuttil/mercantis.hub.flutter/blob/main/docs/evolution/Neuradix_Atlas_Evolution_Implementation_Plan.md)
- [Claude Code Phase 0 prompt](https://github.com/KevinBusuttil/mercantis.hub.flutter/blob/main/docs/evolution/CLAUDE_CODE_PHASE_0.md)

Maintain those documents in Hub; do not introduce independent copies here. Evolution P0–P7 are distinct from the older Phase 2 coordination/Phase 3 posting labels in the backend README. Existing commercial release gates still apply.

## Phase 0 in this repository

Inventory official commands, role/company checks, PostgreSQL migrations, posting/numbering/idempotency boundaries, GL/stock/party/tax/settlement records, current valuation and rounding, sync protocols, external-adapter boundaries, backup/restore and existing automated evidence. Record exact API/schema/protocol versions and the backend revision pinned by Hub.

Include the plan's ACC-01–ACC-09 cases: physical/financial allocation and partial interim clearing, later cost settlement, distinct count/cost/write-down commands, CFO reconciliation and constrained historical imports preserving original postings. Record supported baseline results and future gaps separately; do not implement these new rules or an import engine during P0. Core Solo calculation/reporting capability must remain independent of this server.

Use disposable local databases and existing fixtures to establish the baseline where tools permit. Record which results come from MemStore, PostgreSQL, static inspection, historical CI or current execution. Contribute exact references to Hub's `docs/evolution/phase-0/` catalogue. Do not treat successful code compilation as pilot acceptance.

Capture physical/financial cost bases, individual dated adjustments, partial-quantity attribution and original/as-of/latest results. Detail visibility must not change stored facts or server permissions; the equivalent Solo history and reports must work locally without this service.

## Requirements throughout the evolution

- Preserve current Team posting authority, transaction atomicity, retries, period controls and the defined offline POS confirmation exception.
- Preserve supported valuation methods, currencies, units and document lifecycle behaviour. Mark existing unrouted/unfinished flows accurately.
- Keep Solo independent of this service. A future reusable Rust domain library must be embeddable locally; it must not bring mandatory HTTP or PostgreSQL dependencies into Solo.
- Strengthen typed amounts and source-line/cost relationships in later phases with explicit migrations. P0 only captures current behaviour and constraints.
- Preserve posted history and report bases; do not convert live data or recompute historic postings during baseline work.
- Keep one recognised posting authority per book during future edition transitions, while acknowledging that disconnected old Solo copies require lineage checks and explicit reconciliation on later import.
- Use targeted existing checks and unchanged dependency pins. No infrastructure deployment, provider calls, workflow dispatch or CI redesign is part of P0.
