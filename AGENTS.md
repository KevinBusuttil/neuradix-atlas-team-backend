# Atlas Team backend implementation

**Team M3 · Specification 1.22 · 2 January 2027.** [Customer support, field service and maintenance](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/blob/main/docs/specification/CORE_SERVICE.md) are mandatory. Require [native Flutter](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/blob/main/docs/specification/USER_FUNCTIONAL_SPECIFICATION.md#service-workflows), [Rust and PostgreSQL controls](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/blob/main/docs/specification/CORE_SERVICE.md#authority), [SV01–57 and SE01–24](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/blob/main/docs/specification/service/README.md) on the paired candidate, including the desk with dispatch disabled. M4 verifies live operation, pilot close and release under SV58–60. Preserve migration first, five streams and minimal manual CI. Acceptance is pending. See [backend responsibilities](docs/evolution/SPECIFICATION_IMPLEMENTATION.md#service-host).

**Team M3 · Specification 1.21.** Require [complete CRM](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/blob/main/docs/specification/CORE_CRM.md#gates) with [Rust and PostgreSQL enforcement](docs/evolution/SPECIFICATION_IMPLEMENTATION.md#crm-host) and native Flutter. Keep [the existing Team issues](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/blob/main/docs/evolution/phase-0/TEAM_ACCEPTANCE_BASELINE.md#crm-evidence), five workstreams and manual CI. CR01–57 and CE01–20 precede M3 acceptance. CR58–60 prove live operation in M4. Application evidence remains pending.

**Independent development · 2 January 2027.** Apply [the engineering policy](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/blob/main/docs/specification/INDEPENDENT_ENGINEERING.md) to staff and coding assistants. Begin from agreed outcomes, original designs and synthetic tests. Keep source exports, legacy SQL and role catalogues, schema maps, private routines and real records out of development prompts, worktrees used for generation, build inputs, tests and releases. Keep authorised readers and migrations in a separate restricted project. Record origin, decision, reviewer and independent expected results in the owning issue. Stop reuse of questionable material and send it for review. Continue unaffected work. Use [Inventory Profiles](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/blob/main/docs/specification/INVENTORY_PROFILES.md) and [the neutral import contract](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/blob/main/docs/specification/HISTORICAL_IMPORT.md) for all new stock and adoption work.

Team is the active edition. Use two delivery milestones: M3 Team RC and M4
Team 1.0. The baseline and small fixes are internal work, not new milestones.
Start M3 with current app/backend evidence, then continue eligible implementation.
Read the Team delivery plan linked in README.md and `docs/CI_POLICY.md`.

CI is temporarily manual-only. Run format/lint and relevant tests locally while
working, including PostgreSQL, authority, accounting, protocol and recovery
checks when affected. Plan one coordinated hosted round at each candidate, with
extra runs for changed candidates, failures or required evidence unavailable
locally. Do not add push/PR/scheduled triggers or rerun unchanged jobs routinely.
Record exact revisions and the Team client's matching backend pin; passing a
different revision is not release pairing. Keep required acceptance checks.

Preserve official server posting authority, tenant/role checks, transactional
integrity, retries, financial history, compatibility and recovery. No production
deployment follows automatically from a development milestone. Keep Solo's
standalone/offline contract and port existing common Flutter contract fixes to
its companion repository without starting Solo's deferred release programme.

Read `docs/evolution/SPECIFICATION_IMPLEMENTATION.md` and its linked canonical
specification before selecting implementation scope. Common trading/stock/finance
comes first, then reusable delivery reconciliation/collections, returns/deposits
and rebates. Select ordinary optional modules explicitly. F27/G19 require HR,
native Malta payroll and EU coverage controls in M3. Other country implementations
and unrelated specialist paths remain deferred. Do not implement every enum.
Track command/profile/fixture/revision evidence in the existing Team baseline;
static source inspection is not proof of independent accounting acceptance.

Use generic business names in code, schemas, API routes, flags, tests and labels.
Keep reference-customer identities, account mappings, dates and source symbols in
private deployment/adapter configuration. The first live customer uses the same
commercial Team build; qualify two distinct synthetic profiles and a fresh book.
Product release and customer data/cutover acceptance remain separate.

Use the M3-Txx/M4-Txx execution issues in the Team repository and its canonical
`docs/evolution/phase-0/TEAM_ACCEPTANCE_BASELINE.md`. Backend work is assigned an
owner area there; do not duplicate the task list here. After an increment update
the issue and baseline together, distinguishing completed/partial/outstanding
implementation from exact-revision executed tests, historical evidence and
unverified paths. Close only tasks whose bounded exit conditions passed.
