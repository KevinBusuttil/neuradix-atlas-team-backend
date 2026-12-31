# Atlas Team backend implementation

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
and rebates. Select ordinary optional modules explicitly; country implementations
and unrelated specialist AX paths remain deferred. Do not implement every enum.
Track command/profile/fixture/revision evidence in the existing Team baseline;
static source inspection is not proof of configured AX equivalence.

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
