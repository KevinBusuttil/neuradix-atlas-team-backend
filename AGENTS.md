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
