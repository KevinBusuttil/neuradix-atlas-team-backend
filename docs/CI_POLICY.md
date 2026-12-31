# Backend validation — manual milestone mode

31 December 2026. Team RC (M3) and Team 1.0 (M4) are the two active delivery
milestones. Their baseline and individual fixes are internal implementation tasks.
Use the [Team delivery plan](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/blob/main/docs/team/TEAM_FIRST_DELIVERY_PLAN.md)
and [shared validation policy](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/blob/main/docs/CI_POLICY.md).

`.github/workflows/ci.yml` is manual-only (`workflow_dispatch`). It preserves
format/lint, MemStore tests, PostgreSQL tests and the encrypted backup/isolated
restore drill. Run relevant local tests during development; complete the
applicable financial, authority, storage, protocol and recovery checks locally
before a candidate. Use a targeted hosted check if essential evidence cannot be
obtained locally. Do not remove a required check to meet a run count.

Plan one coordinated CI round per milestone candidate with the Team client; this
can involve several workflows/jobs. Record exact SHAs and ensure the client's
backend pin matches the qualified backend. Additional runs are for changed
candidates, failures or missing evidence, not every push/PR/merge. Rerun the
failed/affected job where possible; reuse valid unchanged-revision evidence.
No push, PR or scheduled trigger is enabled by this policy. Branch protection,
production monitoring and the monthly production-backup restore drill are not
waived or changed. Revisit manual-only mode explicitly when development cadence
requires regular automated validation again.

Concurrency cancels superseded runs on one ref, jobs are time-bounded and drill
reports retain for 7 days. Copy accepted evidence to the release record before
expiry. Existing artifacts are not deleted. Documentation changes need local
link/diff checks, and workflow changes need YAML/structure checks. No workflow
needs to be dispatched merely to publish this policy.
