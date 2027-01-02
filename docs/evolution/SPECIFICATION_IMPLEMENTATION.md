# Atlas Team backend — specification implementation

## Migration priority across M3 and M4

Follow the [Team handoffs](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/blob/main/docs/team/TEAM_FIRST_DELIVERY_PLAN.md#migration-priority) and [acceptance record](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/blob/main/docs/evolution/phase-0/TEAM_ACCEPTANCE_BASELINE.md#migration-evidence). E starts M3-T32 with the other four streams. Agree the Rust staging, validation, authorised commit, retry and reconciliation commands for a linked synthetic sale by 15 January 2027. Retain the current pin and server authority. Keep private readers, mappings and data outside the product.

Prove opening-only and full-history operation, cross-company isolation, interrupted replay and safe continuation. Supply measured results or explicit gaps by 25 February for the 26 February assessment. Keep the 28 February technical review, March candidate checks, April pilot and conditional 17 May target. Use the existing local-first CI policy and shared candidate rounds.

<a id="service-host"></a>

## Specification 1.22 · Service authority is mandatory in M3

Follow [F22, J19 and G21](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/blob/main/docs/specification/FUNCTIONAL_AND_TECHNICAL_SPECIFICATION.md#service-authority), [records](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/blob/main/docs/specification/CORE_SERVICE.md#records), [commands and HTTP example](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/blob/main/docs/specification/CORE_SERVICE.md#authority) and [SE01–24](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/blob/main/docs/specification/service/SERVICE_EFFECTS.csv). Track work in [#33](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/issues/33) with [#32](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/issues/32) and [#34](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/issues/34). No second backlog. Keep the current native Flutter pairing, PostgreSQL, five workstreams, migration first and manual CI. The following are requirements. Implementation and application checks remain open.

| Boundary | Required behaviour and evidence |
| --- | --- |
| Scope and replay | Resolve company, grant, technician, assignment and permitted fields from authenticated scope. Recheck on retries, replays, downloads, exports and every portal or integration operation. Scope operation keys to actor, company and command, bind the canonical payload digest and enforce business uniqueness across different keys. Return the original permitted result on exact retry. Conflicting reuse fails. |
| Case and clocks | Deduplicate inbound event and recipient. Preserve service policy revision, calendar, zone and UTC instants per target. Union permitted pause intervals with caps. Claim escalation once per episode, target and threshold. Queue a permitted message only after committing its intent. Hold unknown outcomes until provider evidence is available. Keep S02 available if dispatch is disabled. |
| Conversion and booking | Lock the active authorised case intent, estimator revision, coverage and existing link. Create the job, backlink, audit and response atomically. Hold the resources in deterministic order for each visit and enforce non-overlap over the occupied interval including travel. Revalidate qualification and leave. Commit replacement and notification intent together or retain the existing visit. |
| Evidence and offline work | Store explicit status, original observations, effective time, assigned revision, evidence digest and protected receipt. Revalidate grants and evidence on reconnect. Reject cancellation races, unsupported completion and silent overwrite. Keep assigned work private even in caches and diagnostics. |
| Quantity, labour and cost | Use typed decimal quantities and explicit units, zero-price authority and immutable allocations. Lock original actuals across project, visit and job paths. Deduct posted and held shares from entitlement once. Release only the relevant draft hold. Use stock, asset, payroll and finance services for official moves, adjustments and signed reversals. Keep operational completion separate. |
| Maintenance and plant | Evaluate eligible calendar, meter and condition triggers under a leased worker with a fencing token. Commit the occurrence, contributing reasons, planned job and cursor together. A stale worker cannot advance it. Preserve replacement epochs, authorised zero, missed cycles, inspection holds, independent release and union downtime. |
| API and recovery | Advertise only supported commands. Reuse typed handlers from REST, Flutter, portal, worker and extensions. MCP only reads the permitted projection. Fence writers on import or restore, reconcile open rights, clocks, files, job cursors and external outcomes before resuming. Never replay historical effects. |

Require actual PostgreSQL rollback and races, independent grants, disabled profiles, operation enquiries, device revocation and both migration routes. Retain the January and February handoffs. [#37](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/issues/37) requires SV01–56, SE01–24 and all 28 findings on 24 March. [#38](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/issues/38) requires SV57 on 26 March on the identical paired build with two actual users and two physical devices. Follow [SV58–60](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/blob/main/docs/specification/service/SERVICE_ACCEPTANCE.csv) through live operation, April close and both signed rehearsals. Record the configured pin separately from the service revision actually exercised. Source inspection or the independent SQLite example cannot establish these outcomes.

<a id="crm-host"></a>

## Specification 1.21 · Complete CRM authority in M3

Implement [F04, BP01 and J02](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/blob/main/docs/specification/FUNCTIONAL_AND_TECHNICAL_SPECIFICATION.md#crm-authority) through the existing Rust service and PostgreSQL. Follow the [record model](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/blob/main/docs/specification/CORE_CRM.md#records), [transaction invariants](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/blob/main/docs/specification/crm/CRM_COMMANDS.md) and [same Team evidence](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/blob/main/docs/evolution/phase-0/TEAM_ACCEPTANCE_BASELINE.md#crm-evidence). Require actual command handlers, migrations, tests and filtered read models. This document records required work. Current execution remains pending.

| Owner | Required service behaviour and proof |
| --- | --- |
| A with E · #7–9, #33 | Resolve tenant, legal company, book, role, owner and contact-purpose grants at every read, decision and replay. Keep scoped timelines out of the company-wide pull and raw portal payload. Prove a marker cannot reach forbidden rows, fields, counts, attachments, search, logs, exports, restored stores or disconnected drafts. |
| C with E · #11, #33 | Guard scoped external IDs and initial handover slots in addition to the request digest. Distinguish aliases from legal roles. Roll back after each internal write. A retry or competing key yields one authorised customer link, draft and timeline. Store audit and outbox with the result. |
| C with B · #11, #19, #32 | Replace status-only portal selection with recipient-specific issued projections. Verify current revision, validity, grant and acceptance on every path including document reads. Race two opposite decisions. Offer ten, accept six and confirm four once. Protect the last two across sales, retail and project awards. |
| C with D · #11, #31, #39 | Serialise stage, owner, response clocks, appointment capacity and campaign steps. An objection before send suppresses release. A copy leaves a reminder due. Hold unknown provider outcomes. Distinguish human responses, delivery and receipt. Require a working controlled transport in M3 and production operation in M4. |
| A with C · #15, #26, #29 | Rebuild REP33–35 using effective and known-at cutoffs, rates, stable allocations and lawful visibility. Confirm zero speculative stock and financial effects. Trace every sales, correction and remuneration boundary to one source under [CE01–20](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/blob/main/docs/specification/crm/CRM_EFFECTS.csv). |
| D with E · #30, #33–36 | Authorise typed commands across Flutter, REST and extensions. Keep MCP read-only. Support both opening and full history with zero past sends. Prove restore, grant invalidation, projections and latency at agreed volume. |

**Verification.** Use [CR01–56](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/blob/main/docs/specification/crm/CRM_ACCEPTANCE.csv) and CE01–20 under #37. Require live database contention and restart tests plus CR57 on two physical devices under #38 with the exact client pin and candidate. Maintain the [five leads and migration-first handoffs](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/blob/main/docs/team/TEAM_FIRST_DELIVERY_PLAN.md#crm-delivery). Operate CR58–60 under #39–49, retaining existing gates and one planned manual hosted round per milestone. Never use an independent model check as release evidence.

<a id="hr-host"></a>

## Specification 1.20 · Mandatory HR and payroll service

Implement the [canonical command, state and precision contract](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/blob/main/docs/specification/CORE_HR_AND_PAYROLL.md#4-operations-and-transaction-boundaries) under [Team #33](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/issues/33), integrated by [#32](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/issues/32). Keep the [single evidence register](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/blob/main/docs/evolution/phase-0/TEAM_ACCEPTANCE_BASELINE.md#hr-evidence). The prior inspection of Rust `979cf64` found generic posting and supplier-oriented settlement. It provided no native payroll acceptance. Block ambiguous employee routes immediately.

| Rust and PostgreSQL boundary | Required evidence |
| --- | --- |
| Tenant, employer and permissions | Protect employment, compensation, cases, medical and banking records outside ordinary pull, snapshots, general projections and diagnostic paths. Explicit per-read entitlement, purpose, expiry, revoked-device refusal and safe GL aggregates. Test HP03–04, HP09 and HP52 across REST, read-only MCP, Studio and extensions. |
| Effective data and approved hours | Model dates and revisions for contracts, eligibility, benefits, leave, evidence and work intervals. Prevent overlapping exclusive terms, repeated source rights and concurrent double use of leave. Verify dated EU decisions and hold unsupported coverage. |
| Calculation and review | Version the Malta provider and native scopes, statutory sources, approved FS4 and weekly rights. Use exact quantities, fixed decimals, line traces and a checked ledger round trip. Authorise immutable revisions independently. Keep confidential results server-side. Compare HP17–35 to independent expectations. |
| Publication and retry | Persist one request outcome and exclusive economic source claims separately. Recheck expected versions and dates under locks. Commit balances, obligations, allocable shares, journals, contribution weeks and gated output requests atomically. Inject conflicts and crashes before and after commit. |
| Payments and close | Typed employee subledger and reservations, no supplier inference by direction. Prove the [collision, advance and March cases](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/blob/main/docs/specification/WORKED_ACCEPTANCE_CASES.md#hr-run). Verify returned items, unknown responses, filing revisions, corrections and original cost ownership through HV01–32. |
| Migration and recovery | #34 owns H06 provider, opening and full-history controls. Require exclusive handover, duplicate and overlap rejection, unpublished staging and comparison without effects. #35 verifies restore, suspended delivery and inquiry by original reference. #36 measures real volumes and p95. |

M3 requires HP01–56 plus every posting decision at #37 and HP57 on two physical devices at #38. Keep the exact client pin and tested server revision with the evidence. M4 verifies HP58–60, including protected output services, two complete parallel cycles, month-end, separate historical year-end and both timed rehearsals. Keep all earlier gates, five streams and [manual CI](../CI_POLICY.md). No runtime result or change to a live employer is implied.

<a id="rest-mcp-host"></a>

## Specification 1.19 · Mandatory REST API and MCP server

Implement [F24](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/blob/main/docs/specification/REST_AND_MCP.md) in M3 under [Team #33](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/issues/33) with the [existing assignments](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/blob/main/docs/specification/integrations/REST_MCP_WORKSTREAMS.csv). Both interfaces must pass with the pinned Flutter application. Team [evidence](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/blob/main/docs/evolution/phase-0/TEAM_ACCEPTANCE_BASELINE.md#rest-mcp-evidence) remains authoritative. No independent backend backlog or release date.

**Inspection baseline · 5dfc9537 · implementation pending.** Existing Axum sync and business actions, membership checks and projections are useful starting points. Their existence does not qualify generic resource discovery, an OpenAPI contract or a working MCP client. Recheck the following paths on the implementation revision.

| Area | Required Rust work and verification |
| --- | --- |
| Router and versions | In `src/api.rs` integrate [REST v1](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/blob/main/docs/specification/REST_AND_MCP.md#rest-resource-contract) and separately enabled `/mcp`. Package the local stdio server with the same query policy. Preserve `src/protocol.rs` and `contract/team_protocol.json` compatibility. Version these adapters independently of native `X-Atlas-Protocol` 3. |
| Identity and grants | Extend the trusted boundary around `src/auth.rs`. Require explicit service enrolment or delegated identity. Intersect channel, scope, role, company, book, record, field, expiry and action. No borrowed device ID or token forwarding. Recheck on every request and replay. |
| Registry and queries | Resolve the approved type, extension revision and permitted fields before dispatch. Build safe projections from `src/projection.rs` and authoritative domain views. Add bounded keyset reads to `src/store/mod.rs` and both implementations, including `src/store/pg.rs`. Never expose raw payloads or page an unbounded `company_documents` result in memory. |
| Commands | Validate draft writes and allowlisted actions in the normal Rust host and posting engine under the same locks and approval rules as Flutter. Commit operation identity, exact result, audit, financial effects and outbox atomically. Reject conflicting intent, duplicate economic events, stale revision, inactive extension and generic posted writes. |
| Tool boundary | Implement [MCP](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/blob/main/docs/specification/REST_AND_MCP.md#mcp-server-contract) using read-only interfaces for `atlas_describe`, `atlas_list` and `atlas_get`. No command dispatcher, arbitrary URL or database handle in a tool. Match the REST read model and limit output. Require real clients on both transports and independent access tests. |
| Continuity | Expose committed historical checkpoints only. Keep the importer and client-specific extraction separate. Match [HI03 and the retry case](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/blob/main/docs/specification/WORKED_ACCEPTANCE_CASES.md#rest-mcp-run). Test overload during ingestion, restart, permission changes and restoration in isolation. |

Use [RM01–24](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/blob/main/docs/specification/integrations/REST_MCP_ACCEPTANCE.csv). Run focused local protocol, contract drift, store parity, PostgreSQL races, permissions, restore and compatibility checks. For #37 require RM01–20 by 24 March. #38 requires RM21 on 26 March for the conditional 31 March RC. After M3 acceptance, verify RM22–24 through the existing pilot, upgrade, support and signed release review. Preserve the 17 May 2027 target, five workstreams and [minimal manual CI](../CI_POLICY.md).

<a id="retail-host"></a>

## Specification 1.18 · Mandatory POS and retail authority

Use the [Team contract](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/blob/main/docs/specification/CORE_POS_AND_RETAIL.md#gates), [records, commands and transaction rules](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/blob/main/docs/specification/retail/RETAIL_COMMANDS.md), [posting decisions](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/blob/main/docs/specification/retail/RETAIL_POSTING.csv) and [Team task register](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/blob/main/docs/evolution/phase-0/TEAM_ACCEPTANCE_BASELINE.md#retail-evidence). These are required outcomes. Implementation and application evidence are pending.

| Rust and PostgreSQL boundary | Required decision and failure case |
| --- | --- |
| Assignment and price | Verify legal issuer, book, store, till, active operator, series, device, session and effective policy. Deny stale or cross-company reuse. Make accepted tax, discounts and unit amounts agree through issue and return. |
| Issue and payment | Lock stock and residual rights. Commit the economic facts, receipt decision and durable outward intent atomically. Reuse the result on identical replay. Refuse altered content. Query an uncertain terminal by original reference. Preserve gross tender, change, cash retained and clearing separately. |
| Offline confirmation | Admit only the governed till exception. Protect local issued evidence, series and pending operations. Recover lost replies, shortages, revoked devices and late work explicitly. No general client posting fallback. |
| Returns and settlement | Allocate partial claims by original line, tender and cost. Prevent double redemption across tills and channels. Separate exchange, stock disposition, liabilities, commissions, fees, chargebacks and bank settlement. |
| Shift and custody | Reconcile numbers, pending work, count, custody and approvals. Publish one immutable server-confirmed Z. Link corrections and retain open clearing. Never recreate revenue from a statement or close. |
| Continuity and reporting | Compare fresh, opening and historical stores. Replay after failure or upgrade without duplicated effects. Link REP26 to original receipt, settlement, voucher, stock cost and balances with scoped permissions. |

Prove [RT01–57](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/blob/main/docs/specification/retail/RETAIL_ACCEPTANCE.csv) and RV01–32 in M3 on the pinned pair. Include real PostgreSQL concurrency, injected failures and the [worked shift](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/blob/main/docs/specification/WORKED_ACCEPTANCE_CASES.md#retail-run). M4 requires RT58–60 with actual retail month-end and signed recovery evidence. Retain all prior gates, migration priority, native Flutter, the Rust/PostgreSQL Team service, two milestones and five workstreams. Use local checks first and one planned coordinated manual CI round per milestone. Reforecast any missed dependency.

<a id="project-host"></a>
## Specification 1.17 · Mandatory project management and costing

Apply the Team [project requirements](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/blob/main/docs/specification/CORE_PROJECT_MANAGEMENT_AND_COSTING.md#gates), [data, transaction and query contract](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/blob/main/docs/specification/projects/PROJECT_COMMANDS.md), [posting decisions](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/blob/main/docs/specification/projects/PROJECT_POSTING.csv) and [Team acceptance register](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/blob/main/docs/evolution/phase-0/TEAM_ACCEPTANCE_BASELINE.md#project-evidence). Retain the current backend pin and existing protection against local posting. The following responsibilities are pending implementation and proof.

| Host responsibility | Transaction and failure behaviour |
| --- | --- |
| Agreement, task and resource | Validate company, book, authority, expected version and effective policy for each change. Keep quote and award shares, plan revisions, calendars and dependencies. Reject cycles and conflicting bookings across factory and projects. Protect approved work on hold or closure. |
| Commitment and cost | Use decimal amounts and ordered locks on funding, revision, budget and original source shares. Control changes and concurrent spend. Recognise an accepted receipt once, transfer the accrual at matching and assign only the variance as incremental cost. Trace exact stock, service, time, overhead and capital distributions and their corrections. |
| Billing | Recompute approval, eligibility, date, charge rate, cap, funding and remaining units at reservation and again at posting. Lock current rights and reservations. Release unused shares on cancellation or expiry. Commit the official invoice, source applications, tax and party entries, balanced journal, audit, receipt and durable dispatch together. A draft cannot consume a billing right. |
| Retry and recovery | Scope command keys by tenant and company. After checking current rights, return the original result for the same intent. Reject changed content, stale state and competing overclaim, including a different key. Roll back incomplete transactions. Resume external delivery through durable status. Quarantine ambiguous legacy links on upgrade. |
| Recognition and close | Evaluate performance evidence and approved cost policy independently of billing. Reconcile contract positions, receivables, retention, cash, obligations, WIP and disposals at each cutoff. Keep internal work free of customer revenue. Transfer eligible construction once. Require authorised reopening and linked corrections. |
| Queries and migration | Apply row and field authority to reports, sums, exports and drill-through. Prove REP23 and REP24 on original and restated cutoffs. In both import modes preserve consumed, held and available work, continuing costs, journal IDs and pending actions. Reconcile the next invoice after interruption and restore. |

Use the same identified native Flutter, Rust and PostgreSQL candidate as other M3 decisions. Prove PJ01–56, PV01–32 and PJ57. Verify PJ58–60 on release configurations and the signed pair in M4. Keep evidence in Team. Use focused local checks and the existing manual CI policy.

<a id="asset-host"></a>
## Specification 1.16 · Mandatory fixed asset authority

Apply the Team [fixed asset contract](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/blob/main/docs/specification/CORE_FIXED_ASSETS.md), [record and command definitions](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/blob/main/docs/specification/assets/ASSET_COMMANDS.md), [posting decisions](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/blob/main/docs/specification/assets/ASSET_POSTING.csv) and [Team acceptance register](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/blob/main/docs/evolution/phase-0/TEAM_ACCEPTANCE_BASELINE.md#asset-evidence). These describe required work. The current backend pin and existing local-posting protection remain in force.

| Host responsibility | Transaction and failure behaviour |
| --- | --- |
| Activation and data | Version company, book, policy and effective intervals. Preserve asset, component, tag, source, prior journal and custody identities. Keep dates of economic effect separate from recording time. Validate permitted policy changes and block retirement with unresolved obligations. |
| Acquire and commission | Lock ordered, received, invoiced, credited, owned stock and construction shares as applicable. Preserve source, position, layer, serial and financial distributions. Consume a share once. Reject stale or duplicate claims and prevent any second tax, AP or inventory entry. |
| Decide charges | The host computes due intervals and distribution in decimal amounts. Check approval snapshot, rights, expected revisions, owner, open period and charge entitlement. Enforce uniqueness across batch IDs and schedule revisions. Preserve old effects on re-estimate. Distinguish correction from a second charge. |
| Commit and resume | Make each economic unit atomic with its authoritative state, allocations, voucher when due, receipt, audit and durable outgoing work. Reuse the receipt on a matching retry after access checks. Reject changed content. Resume unresolved units from durable status. Race charge against disposal. No local submit fallback. |
| Physical and financial changes | Authorise observation and acceptance independently. Keep custody changes separate from derecognition. Post valuation, split, retirement, disposal and reversals against original shares. Trace the single factory allocation. Coordinate linked company events with separately balanced legs and explicit recovery. |
| Query and continuity | Serve paged register and REP22 by authorised company, book and cutoff. Apply the same restrictions to totals, drill-through and exports. Prove book-to-GL and group bridges, next due rights after both import modes, old register quarantine, upgrade, backup and restore. |

M3 requires FA01–56 and FA57 on the same recorded Flutter, Rust and PostgreSQL candidate as existing approvals. M4 requires FA58–60 on deployed and signed pairs. Keep all status and evidence in the existing Team issues. Run focused local checks under the existing manual CI policy. No runtime support is asserted by this specification.

<a id="production-host"></a>
## Specification 1.15 · Required manufacturing and production planning authority

**2 January 2027 · Team M3.** Use the [canonical behaviour](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/blob/main/docs/specification/CORE_MANUFACTURING_AND_PLANNING.md), [records and command rules](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/blob/main/docs/specification/production/PRODUCTION_COMMANDS.md), [worked order](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/blob/main/docs/specification/WORKED_ACCEPTANCE_CASES.md#production-run) and [Team tracker](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/blob/main/docs/evolution/phase-0/TEAM_ACCEPTANCE_BASELINE.md#production-evidence). These describe required behaviour. No new endpoint or backend revision is claimed.

| Owner and boundary | Required Rust and PostgreSQL behaviour |
| --- | --- |
| #6–10 and #32 · configuration | Scope every key and authorisation to tenant, company and relevant site and book. Freeze effective method, routing, units, yield, lot, inspection and policy versions. Deny invalid cycles, conflicting revisions and unauthorised release. Preserve inactive history. |
| #11–13 and #32 · plan | Snapshot dated eligible supply, demand and forecast consumption. Use exact quantities, lot rounding, time fences and pegged demand shares. Respect shift calendars, downtime, setup and alternatives. Distinguish an infeasible result from an executable promise. Persist input version and repeatable output. Simulation cannot post. |
| #8, #18–21 and #32 · commitment | Revalidate at approval. Lock proposal share, live demand, order claim and resource interval in stable order. Reject stale or overlapping work. A unique firming request consumes its quantity once. Preserve protected shares when no physical movement occurs. |
| #19, #32–33 · execution | Receive a stable operation, assignment and declaration identity plus expected revision and payload. Validate rights, period, quantity and inspection. Atomically persist progress, actual consumption, lot links, stock, cost, balanced financial effects, receipt, audit and outbox. Return the committed outcome on identical retry. Reject changed content. Never complete an order on a draft or failed posting. |
| #10, #15–17, #22–26 · economics | Use stored allocations to net measured use from cumulative consumption. Carry loss, joint output, supplier custody and service charges explicitly. Reconcile actual, standard and correction paths by book, order, original layer and period. Preserve original values and exact reversal links. |
| #30–36 · clients and recovery | Apply the same rules to native Flutter, Studio, extensions, controlled imports and approved execution clients. Protect cost visibility. Distinguish queue from receipt after failure, restart, revocation, restore or upgrade. Reconcile openings and portable full history without replay. |

**M3-T35/T36.** Prove MP01–57 on the pinned pair. Include two competing devices, lost reply, duplicate across channels, failure between writes, dated settlement and reversal. **M4.** Verify MP58–60 on release infrastructure, real factory pilot and signed release. Keep all five streams, existing gates and one planned manual CI round per milestone. [Procedures and assignments](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/blob/main/docs/specification/production/README.md).

<a id="independent-host"></a>
## Specification 1.14 · 2 January 2027 · Mandatory server controls

[Independent engineering](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/blob/main/docs/specification/INDEPENDENT_ENGINEERING.md) · [Inventory Profiles](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/blob/main/docs/specification/INVENTORY_PROFILES.md) · [Historical import](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/blob/main/docs/specification/HISTORICAL_IMPORT.md)

| Existing Team tasks | Rust and PostgreSQL handoff |
| --- | --- |
| T04–T08 | Store profile version and resolution on each authorised effect. Validate tenant, company, book, actor, date, exact signs, currency and source allocation under lock. Reject ambiguity before number allocation. Native behaviour must survive removal of every private reader. |
| T09–T27 | Resolve distinct position components under a scoped unique constraint. Separate missing and inapplicable values. Enforce serial uniqueness, handling-unit custody, eligible claims, paired legs, distinct valuation pools, original age, adjustment attribution and ordered reversals. Rebuild quantity and amount projections independently. Run IP01–IP12 with economic event fixtures. |
| T28–T31 | Keep extensions on typed commands with the same rights, posting boundaries and revalidation. Inspection mode cannot issue work. Scope grouped queries and totals before aggregation. |
| T32–T34 | Expose versioned preview, commit, progress, resume, reconcile and incremental change operations. Bind approval to the package and target versions. Commit the effect, provenance and checkpoint atomically. Suppress normal outbound side effects on historical writes. Respect a single writer at activation. Run HI01–HI07 on populated PostgreSQL and on a fresh book. |
| T35–T36 and M4 | Record precise server pin, native build, policies, control totals, timing, reviewer and unresolved defects. Require IE01–IE03 at RC and IE04 plus HI08 for field approval. Test restart and restoration twice in isolation. Record private deployment approval separately. |

Existing financial, warehouse, trading, Studio, extension, pilot and release checks stay in force. Reuse the [Team decisions](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/blob/main/docs/evolution/phase-0/TEAM_ACCEPTANCE_BASELINE.md#independent-evidence) and shared manual CI round. These requirements carry no implementation or approval claim.

**Current M3/M4 execution status:** the [canonical task register and evidence ledger](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/blob/main/docs/evolution/phase-0/TEAM_ACCEPTANCE_BASELINE.md) contains all 47 app/backend work packages. Use [M3 coordination](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/issues/1) and [M4 coordination](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/issues/2); backend-owned tasks live in the Team repository to avoid duplicate backlogs. M3: 3 completed, 28 partial, 5 outstanding. M4: 0 completed, 7 partial, 4 outstanding. Neither milestone is complete. Update evidence with exact server/client/pin revisions; historical container checks are not current pilot acceptance. CI remains manual-only.

**Five parallel workstreams.** Use the [Team calendar](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/blob/main/docs/team/TEAM_FIRST_DELIVERY_PLAN.md#parallel-workstreams) and existing issue leads for A finance and multi-company, B inventory and costing, C trading and rebates, D Flutter and distribution, and E migration and reconciliation. Agree shared server and schema changes before integration. Target M3 RC by 31 March, a four-week pilot through April month-end and M4 Team 1.0 readiness on **17 May 2027**. Retain the matching Flutter pin, mandatory M3 sales, purchasing, finance, stock, Studio and extension decisions, independent M4 approval and one coordinated manual validation round per candidate under [CI policy](../CI_POLICY.md). Deployment approval stays separate.

1 January 2027 · Target mapping. No new runtime implementation or acceptance claimed.

The canonical [functional/technical specification v1.20](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/blob/main/docs/specification/FUNCTIONAL_AND_TECHNICAL_SPECIFICATION.md)
and [register index](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/blob/main/docs/specification/README.md)
are maintained in Team and mirrored in Solo. Use the same requirements; do not
create a second backend feature specification. [The Team delivery plan](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/blob/main/docs/team/TEAM_FIRST_DELIVERY_PLAN.md#specification-and-implementation-order)
owns sequencing and the single candidate scope/evidence record.

The [user functional specification and screens](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/blob/main/docs/specification/USER_FUNCTIONAL_SPECIFICATION.md)
defines 90 proposed screen families, including 80 Team families, without changing
posting ownership or the financial/stock contracts. For each enabled Team screen,
map required data, permissions, source allocations, command/recovery outcomes and
report drill-down to actual backend endpoints and exact candidate evidence.
The [structured screen catalogue](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/blob/main/docs/specification/screens/SCREEN_CATALOG.json)
is the shared interaction contract. Draft/offline UI state cannot claim server
posting success. Optional modules remain selected and qualified; dedicated Solo
interface work remains later. No screen milestone or automatic CI is added.

The [required visual design direction](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/blob/main/docs/specification/VISUAL_DESIGN_SYSTEM.md)
is a modern Revolut Business-inspired Atlas interface with light/dark themes.
Theme and layout are presentation concerns: retain exact amounts, date basis,
source relationships, role permissions and authoritative operation outcomes in
both themes. Frontend visual acceptance is recorded within the existing M3/M4
candidate; no backend posting or CI change follows from this design revision.

## Specification 1.4 acceptance boundaries

Use the [worked cases](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/blob/main/docs/specification/WORKED_ACCEPTANCE_CASES.md) and [command definitions](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/blob/main/docs/specification/FUNCTIONAL_AND_TECHNICAL_SPECIFICATION.md#111-command-and-response-contract). The following observations on the reviewed server revision d169089 identify open implementation work. The client pin remains 3cf978c. Verify behaviour against the exact future pair.

| Owning Team work | Server evidence required |
| --- | --- |
| M3-T07/T23/T28 | The current role table admits Admin for submit/cancel. Separate administration, lock, reopen and posting grants. Protect direct effects, related documents, attachments, operation lookup and exports on every access. Exercise Q02/Q10 including a denied user and a consolidated voucher. |
| M3-T06/T08/T14 | The optional key and document-only replay comparison need versioned intent binding. Test €80 → €81 conflict, concurrent keys, unknown outcome and recovery. Reject malformed numeric values before coercion. Replace floating-point authority with exact decimal input, calculation, storage and output. Prove Q07–Q09 including correction side, signs and residuals. |
| M3-T10–T13/T17/T20–T22 | The reviewed return lookup can choose the first item/warehouse match. Bind to the original line and movement. Clear original allocated accrual separately from bill value. Require Q03–Q06 with interrupted close and undo. |
| M3-T19/T24–T27 | Require conversion without production, matched source-to-report views, independent route child operations, container custody and correction of accrued entitlement. Exercise Q12–Q15 and replay after recovery. |
| M3-T31–T36 and M4 | Prove Q16–Q18 for each supported take-on and integration route, timed loss/restore, offline till in the declared environment, real month-end and changed-candidate retests. Keep jobs local until coordinated manual rounds. |

Do not change protocol numbers, backend pins, stored data or posting behaviour as a consequence of this documentation revision. Preserve older readers where supported and gate new commands by negotiated capability.

## Specification 1.5 · Desktop data services

Use the [Flutter desktop contract](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/blob/main/docs/specification/FUNCTIONAL_AND_TECHNICAL_SPECIFICATION.md#desktop-technical) and [DT01–DT14](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/blob/main/docs/specification/DESKTOP_WORKFLOWS.md). These are pending requirements under existing Team tasks. The native Flutter client continues to use the Rust posting authority. No browser client, new service, migration, API version change or extra CI job follows from these documents.

| Existing task | Server acceptance |
| --- | --- |
| M3-T07/T23/T24 | Derive the effective tenant, business, ledger book, record, field and export scope from authenticated access. Protect sync and cached results as well as direct and related effects. Reauthorise every page, aggregate, saved filter, source view and full output. Compare a restricted operator with finance after revocation. |
| M3-T09/T16/T29 | Verify the linked order and availability inquiry under DT09. Distinguish warehouse and allowed multi-site scope, existing allocations, permitted cached values, incoming supply and fresh server checks. Revalidate on official commands. A draft or selected line cannot reserve goods. |
| M3-T17/T22/T23 | Key every allocation by immutable source document, line, movement and voucher identity. Q03 distinguishes direct from related entries. Q06 returns both zero-quantity rows together with the committed before, change and after amounts. |
| M3-T24/T28/T29 | Filter, sort, group and aggregate at database level. Use indexed stable cursor paging with an immutable tie-breaker, an authorised scope-bound checkpoint and expiry handling. Preserve exact decimal strings, currency, dates, selection versus full totals and output equivalence. No first-page filtering. |
| M3-T06/T28 | Recheck draft inputs and beneficiary, approval and operation scope at the authority boundary. Concurrent windows must not duplicate a command or silently overwrite a changed version. A preview, selection, print or paste cannot post. Verify lost replies and replay with changed intent. |
| M3-T34/T35/T36 | Measure a 100,000-entry ledger, a late match beyond the first 200, repeated keys across pages, simultaneous inserts and a 500-line edit against agreed budgets. Prove bounded rows, p95, memory, no skipped/duplicated results and identical full filtered totals on the pinned pair. |
| M4-T06/T07/T08/T09/T11 | Repeat affected permissions, recovery, upgrade, export and month-end reconciliation on the signed release. Keep real user and device evidence in the shared register. |

The server already has internal voucher lookups. A company-wide mutation feed or client-only field hiding cannot satisfy these read requirements. Preserve history checkpoints, restore and disconnected till reconciliation when narrowing what a device may retain.

<a id="finance-authority"></a>

## Specification 1.9 · Financial completeness is mandatory for M3

Use the canonical [finance contract](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/blob/main/docs/specification/CORE_FINANCE.md), [transaction boundaries](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/blob/main/docs/specification/FUNCTIONAL_AND_TECHNICAL_SPECIFICATION.md#finance-authority), [case register](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/blob/main/docs/specification/finance/FINANCE_ACCEPTANCE.csv) and [M3 decision](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/blob/main/docs/specification/CORE_FINANCE.md#gates). These are target obligations for the Rust/PostgreSQL authority. The linked [source review](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/blob/main/docs/specification/CORE_FINANCE.md#review) is evidence of paths and risks only. Preserve the native Flutter application, its matching backend pin, server confirmation and the provisional offline till boundary. Do not fork the task register here.

| Team tasks | Backend obligations | Required checks |
| --- | --- | --- |
| M3-T04–T08 | Replace binary monetary storage and permissive number conversion on authoritative paths. Negotiate checked decimal representations with explicit scale, bounds and rounding. Preserve signed debit and credit distributions, source IDs, rates, audit and policy. Stage legacy conversion in isolation and stop for unexplained changes. | FC01–FC06. Test unsupported versions, malformed values, reordered residuals, stale permissions and repeat or changed intent. Never issue numbers for rejected plans. |
| M3-T10–T15, T31 | Expose eligible party items and action permissions. Keep original obligation, dated credit, cash, settlement, undo, fee, tax release, FX, stock and bank clearance separately traceable. Protect control accounts and original shares through approved sources. Apply typed authority to generated and imported entries. | FC07–FC26. Include independent invoice and goods events, unpaid expense and opening items, credits, refunds, discounts, deposits, bank imports and provider clearing with controlled inputs. |
| M3-T06, T13 | Preserve serialised posting. Acquire the appropriate company and book locks, reload live source versions, signed unapplied shares, prior matches, fiscal state and grants before validating the final plan. Commit numbering, effects, match and operation outcome atomically. | On real PostgreSQL, pause two requests for 70 on a shared 100 before commit. Exactly one consumes 70. Keep 30 open. Reject the losing combined payment in full. Retain existing unmatched cash in a match-only race. Test cancellation, AP, retries and different keys. |
| M3-T14–T24 | Preserve accounting, transaction and reporting currencies, control totals, tax dates, stock valuation, FX relief and group-only effects. Compute historical results using effective date and commit checkpoint. Persist each issued snapshot and mappings. | FC24–FC31. Match each source and GL side. Lock at expected revision, reject stale writes, transfer once and preserve both issued versions after corrections. Reconcile local statements before eliminating reciprocal entries. |
| M3-T25–T34 | Preserve custody and primary Customer Rebate ownership, authorised statement recipients and scheduled occurrences. Isolate shadow rebuilds, backup comparisons and uncertain sends. Resolve aliases and supported party offsets without rewriting originals. | FC13, FC27 and FC32–FC33, FC35–FC40. Test controlled outages, replay and exact migration of ordinary and selected sources. Rebuilding twice must produce zero economic events. |
| M3-T35/T36 | Execute the [worked inputs](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/blob/main/docs/specification/finance/CORE_FINANCE_MONTH.json) through the pinned pair. Compare every voucher, distribution, authority result, GL and subledger, issued report and restored balance with independent expectations. | January AR 151, AP 72.40, bank 975, profit 96. February AR zero with January reproducible. Require separate fiscal reclose, group proof, real users and independent reconciliation. |

For a historical query require tenant and company authority, book, effective range, recorded checkpoint or issued version, basis and currency. Return signed opening, movements and closing, gross items, unapplied amounts, rates and source references under one authorised snapshot. Validate access on detail, aggregate and export. Never derive historical ageing from a current outstanding column. Expose status, retry disposition, residual and reason after conflicts without disclosing denied records.

M4-T01–T06 exercise signed delivery, live provider, scheduler, production recovery and access. M4-T07–T11 require FC34 on the existing four-week three-company pilot and independent accountant reconciliation. Requalify affected M3 outcomes for changes. Preserve all prior deployment, security and manual CI controls. Running the arithmetic-only example is insufficient for either milestone.

## Specification 1.8 · Multi-company core

[Server contract](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/blob/main/docs/specification/MULTI_COMPANY.md#authority) · [Examples](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/blob/main/docs/specification/MULTI_COMPANY.md#examples) · [Ownership and evidence](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/blob/main/docs/evolution/phase-0/TEAM_ACCEPTANCE_BASELINE.md#company-evidence)

The existing company boundary is the starting point. Implement J14 and REP29 as mandatory Team capabilities for the same native Flutter and Rust/PostgreSQL release. Keep a single-company installation simple. Use only configuration for identities, group size, currencies, partner roles, trade rules, local policies and data sources.

| Task owners | Server outcome and required checks |
| --- | --- |
| M3-T04–T08 | Separate tenant, dated reporting membership, legal company and book. Resolve one sign-in to independently validated assignments. Enforce scoped keys, device identity, local and group grants and revocation per request. Publish versioned master identities and company extensions with override precedence, effective dates and conflict checks. |
| M3-T09–T15 | Create counterpart orders in either direction and coordinate independent seller and buyer effects. Atomically record each local result and outbound event, deduplicate inbound effects by operation, revision and source share. Recover a lost reply, blocked counterpart or partial reversal without double posting. Validate local tax, currency, document numbers, period locks and cash authority. Serialise group credit decisions. |
| M3-T16–T24 | Report permitted quantities by owner. Match goods, title and invoice shares to traceable costs. Translate a frozen group snapshot under approved mappings. Reconcile and eliminate internal balances, turnover, cash movements and unsold margin. Release once on resale. Persist approved versions in a group-only journal. Reissue without changing member books. |
| M3-T25–T31 | Scope route, container, output, file and adapter activity. Allocate pooled Customer Rebates to local owners once. Revalidate each subscription, page, job, export, search and drill-down. Prevent totals exposing unauthorised members. |
| M3-T32–T36 | Rehearse upgrades, single-company and unrelated-tenant isolation, concurrent clients, asymmetric restore, replay and performance on the exact candidate. Check supported protocol versions, company-bound credentials and migration continuity. Keep pin changes dependent on actual qualification. |
| M4-T01–T11 | Check scheduled work, providers, independent credentials, redacted alerts, restore, upgrades and revocation. Require the signed four-week three-company pilot and independent month-end reconciliation. Preserve P1–P10 and release sign-off. |

The historical single-company checks do not qualify these capabilities. Record observed evidence under the existing tasks. Keep focused checks local and the existing minimal manual CI budget. No per-company jobs.

## Specification 1.7 · Customer Rebates and Insight business workflows

Use the [commercial contract](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/blob/main/docs/specification/INSIGHT_BUSINESS_WORKFLOWS.md) and [technical design](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/blob/main/docs/specification/FUNCTIONAL_AND_TECHNICAL_SPECIFICATION.md#commercial-contract). Keep Team on native Flutter with one Rust/PostgreSQL authority. Extend the existing protocol and persistence with negotiated capabilities. No app, source-adapter or widget may issue an independent official posting. Preserve the current backend pin until an exact candidate pair passes qualification.

| Existing tasks | Backend obligations |
| --- | --- |
| M3-T04–T09 | Declare modes and permissions separately. Publish immutable commercial pricing, re-evaluate credit and consume a stage-specific release once. Use fixed decimals, authenticated company scope, typed operation IDs and locked source shares on each command and retry. |
| M3-T10/T12–T14 | [Free-text billing](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/blob/main/docs/specification/INSIGHT_BUSINESS_WORKFLOWS.md#billing) requires a dedicated item-free line type, multiple income and VAT accounts, one voucher and a uniquely addressable customer open item. Extend settlement target validation, partial credit limits, reversals, allocation undo and approved write-offs. Preserve item validation elsewhere. No inventory or ordinary rebate effect. |
| M3-T27 with T08/T10/T13/T14 | Adapt dated CRA and supported TIA terms into one evaluation model. Enforce unique logical ownership, stable row contributions and full-period calculations. Revalidate statement fingerprints and independently approve differences. Keep simulation and review free of GL writes. Authorise accrual separately. |
| M3-T27 with T06/T07/T23/T24 | Reserve net entitlement under lock across statements, adopted credit rows, customer and AP routes. Check source VAT and payee. Store resumable child IDs, voucher results and remaining action. No duplicate payment, adoption posting or disposal after partial failure. Reconcile REP15/20 to the ledger. |
| M3-T16–T22/T25/T26/T28 | Preserve stock purpose, effective and execution time, batch ancestry and cost history. Prevent duplicate duty, linked charges, pickup notes or changes to issued PDFs. Retain the Transport Route authority below. |
| M3-T11/T14/T15/T30–T34 | For enabled profiles enforce worksheet and capture deduplication, classification versions, offline price evidence, shared AI budgets and human review. Migrate historical references separately from obligations. Benchmark the enabled volume and restore interrupted settlement groups and issued attachments. |
| M3-T35/T36 and M4 | Exercise [Q03](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/blob/main/docs/specification/WORKED_ACCEPTANCE_CASES.md#q03) and [Q14](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/blob/main/docs/specification/WORKED_ACCEPTANCE_CASES.md#q14) plus affected cases with two users and devices. Test revocation, contention, retry and restore. Reconcile the signed pilot through month-end, retest changes and preserve release evidence. |

The reviewed item validation, single income-account resolution and restricted settlement targets leave free-text acceptance open. Customer Rebates remains outstanding. [Task evidence](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/blob/main/docs/evolution/phase-0/TEAM_ACCEPTANCE_BASELINE.md#insight-evidence) records the source review separately from runtime results. Keep only the existing manual milestone validation rounds.

## Specification 1.6 · Transport Process and Routes

Use the [Insight operating model](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/blob/main/docs/specification/TRANSPORT_PROCESS_AND_ROUTES.md) and [Q13](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/blob/main/docs/specification/WORKED_ACCEPTANCE_CASES.md#q13) in [M3-T25](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/issues/27). Native Flutter uses the existing Rust/PostgreSQL authority. A Transport Route owns one run. Exclude an additional warehouse load or work hierarchy, parallel posting engine and external ERP runtime dependency. Preserve route-free sales, existing stock and accounting controls, offline POS and the current client pin. These are pending requirements.

| Ownership | Required server work and verification |
| --- | --- |
| M3-T06/T07/T09/T16/T25 | Version plans, runs, bookings, stops, exact order-line shares, releases, scans and amendments. Compute permissions and available demand under lock. Prevent overlapping resources and concurrent double allocation. Revalidate optional proposals on apply. Require an assigned crew and role-specific readiness at the applicable step. |
| M3-T10/T16/T17/T25 | Bind pick and load evidence to vehicle, route, stock units, tracking and source row. Enforce incremental release, supervisor short approval, verified documents and departure. Return durable child outcomes and source links. Keep one economic issue across note and invoice. |
| M3-T06/T07/T25 | Authorise every mobile read and command. Bind event identity to intent. Accept exact retries once, reject changed input, isolate stale or reassigned events for review and keep unresolved work visible. A last stop cannot close a route. |
| M3-T12/T13/T23–T26 | Link each verified return, credit, container, capture, cashier and allocation to one source share. Keep capture, clearing, handover and bank effects separate. Lock the included captures. Transfer the recorded clearing total once. Track counted variances separately and block any unexplained clearing mismatch. Reconcile REP18/19 to valid transactions. |
| M3-T25/T33/T35/T36 | Recheck Documents, Goods, Money and Technical under a lock on the returned route. Seal immutable Feedback, including approved exception scope and role audit. Never infer closure on upgrade. Test two users and devices, stale operations, late adjustments, status lookup after lost replies and restore. |
| M4-T05–T11 | Replay the signed pair through recovery, denied access, pilot, month-end, corrections, upgrade and final sign-off. Verify no second financial or physical effect. Retain the four-week pilot, P1–P10 and manual milestone-only CI. |

Use [the authoritative command contract](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/blob/main/docs/specification/TRANSPORT_PROCESS_AND_ROUTES.md#authority) for resource order, operation identity and versioned results. Evolve protocol and persistence only with compatibility and migration evidence. History, import and report readers must never reconstruct official postings from driver status labels.

## Two milestones

| Milestone | Backend work | Exit evidence |
| --- | --- | --- |
| M3 — Team RC | Require [REST and MCP](#rest-mcp-host) through RM21. Require [retail authority](#retail-host) through RT57. Refresh current capability and exact app/backend pin; qualify group and single-company authority, intercompany operations, consolidation, trading, finance, stock, costs and reports; implement Transport Route, Route Feedback, returns, deposits, collections, free-text billing and Customer Rebates; qualify explicitly selected ordinary modules and reusable adoption/recovery | Approved configuration/source fixtures and exact GL/subledger results; actual command/report/permission evidence; PostgreSQL and MemStore as applicable; current Team integration, retry/concurrency/restore and selected device/native gates. [Financial completeness](#finance-authority) is required before RC. [Stock and warehouse completeness](#stock-host) including SW46 is mandatory. |
| M4 — Team 1.0 | Require RM22–24 on accepted interfaces. Require RT58–60, including a live outlet at month-end. Resolve pilot findings, prove controlled handover and recovery on isolated copies, verify operational monitoring/restore/upgrade and close the commercial release pair | Accepted three-company, multi-user period-end evidence for enabled workflows, recoverability/support readiness, separate product release and customer data/cutover acceptance. Confirm SW47 and SW48 on the signed pair. |

No additional baseline, module or customer milestones are introduced. Solo-only
features, embedded-host adoption and release work wait. Preserve existing Solo
offline contracts and paired common Flutter fixes. A complete Rust rewrite is
not a prerequisite for improving a stable Team flow.

## Work mapping inside M3

| Priority | Server responsibility | Specification references |
| --- | --- | --- |
| Common authority and trading | Company/member/device scope, actual server routing for forms and automation, versioned commands/profiles, decimal amounts, journals, tax, invoice/receipt/delivery, cash/bank, advances, settlement, FX and period controls | BP01/BP02/BP04; F01–F11; G01–G08/G14; A01–A10/A27–A35/A38 |
| Stock and accountant evidence | Stable source lines, goods/billing/payment allocations, original cost plus dated value adjustments, close replay safety, atomic stock/GL links, exact before/after/as-of reports and contribution | BP03; F13–F15/F23; G09/G10; A11–A20/A31; existing ACC/N/C fixtures |
| Distribution | Transport Plan, Route, Stop, Load Line and Feedback. Typed release, warehouse, dispatch, capture, returns, containers, clearing, credits, custody and closure commands with exact source links and recoverable child operations | BP05/BP06/BP08 · F05/F09/F14/F28 · J12/A41 · Q13 |
| Customer Rebates | One owner across CRA and legacy TIA, periodic claims, review, accrual, earlier credit adoption, customer and payable routes, source VAT, interrupted runs and linked corrections | BP07 · F09/F23/F25/F28 · G18 · J13/A26/A42 · Q14 |
| Required factory, fixed assets, projects and retail plus selected modules | Use official commands for production, finite scheduling, both subcontract directions, inspection and settlement. W09 works independently. Require fixed assets and projects through close and recovery. Require standard retail in M3. Keep company activation, wider budgets and additional service variants selectable. | BP09/BP10, F12/F16–F24, A21–25/A28/A30–31, MP01–60, FA01–60, PJ01–60, RT01–60 and RV01–32 |
| HR and payroll | Restricted employment and pay service, dated Malta calculations, EU mobility and privacy, provider continuity, employee settlement and annual close. | F27, G19, J18, REP30–32, HP01–60 and HV01–32 |
| Adoption and operations throughout | Resumable source-neutral opening/history import, continuity of pending work, reporting projections, schema upgrades, backups/restores and measured bulk performance | F25/F26; J11; A36–A40/A43 |

Country implementations outside F27, unrelated specialist handlers and bespoke facility
or insurance-document programmes remain deferred. Generic landed costs and
configurable tax remain common capabilities. Active business policies require complete examples covering effects, reversals and settlements. An unknown live event fails before posting.

Use the [independent accounting cases](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/blob/main/docs/specification/WORKED_ACCEPTANCE_CASES.md#q07) with synthetic data. Adapters, extraction permissions, real ledgers and mapping evidence belong in the restricted deployment project.

Apply the [initial common posting profile](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/blob/main/docs/specification/INITIAL_COMMON_POSTING_PROFILE.md)
inside M3: ordinary returns independent of POS activation, selected rebate-to-AP,
bounded stock conversion, standard-cost returnables, interunit stock effects and
profile-specific physical/negative-stock behaviour. Preserve classification-zero
history and resolve the source context; zero does not mean no GL. Configuration
and usage review is not source-to-voucher or implementation acceptance.

Preserve both selected rebate outcomes, transfer and transit balances, reversible conversions, signed corrections and dated cost allocations. Verify the applicable policy independently.

## Technical obligations

- Official effects remain under one server authority. Revalidate session,
  company, role, period, source revision and configuration at the transactional
  commit boundary. Keep the existing explicitly bounded offline POS exception.
- Extend compatible existing storage and commands. The specification's logical
  entities are responsibilities, not instructions to duplicate every table.
  Preserve old identifiers and histories through versioned migrations.
- Enforce exact decimal and allocation contracts, immutable original facts,
  company-scoped links and replay-safe operation identity. Stock, value, GL and
  party/tax effects of each posting batch commit atomically.
- Large delivery or rebate workflows may coordinate smaller atomic business
  commands with durable child status and retry. Never mark the parent complete
  while required children or differences remain unresolved. Never bypass
  ordinary financial validation with a second generic balancing journal.
- Cost closing posts only unallocated deltas, including when on-hand is zero.
  Link each adjustment to original movements, cost sources and exact GL amounts;
  preserve original/as-of/latest report bases and period/reversal policy.
- Reports, exports and recovery preserve the same tenant/role scope and financial
  meaning as commands. Do not use asynchronously stale projections to authorise
  a financial posting or settlement.
- Keep one candidate evidence record linking F/G/BP/A and existing fixture IDs
  to commands, schema/report files, policy/fixture versions, expected/actual
  outcomes and exact revisions. Source inspection is not numerical acceptance.

<a id="stock-host"></a>

## Specification 1.11 · Mandatory M3 stock and warehouse authority

Follow [the contract](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/blob/main/docs/specification/CORE_STOCK_AND_WAREHOUSE.md), [operations, locks and example payloads](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/blob/main/docs/specification/stock/STOCK_COMMANDS.md), [acceptance procedures](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/blob/main/docs/specification/stock/README.md) and [canonical Team issues](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/blob/main/docs/evolution/phase-0/TEAM_ACCEPTANCE_BASELINE.md#stock-evidence). The existing Rust authority owns every official effect. Use exact decimal transport and storage with versioned migration, PostgreSQL transaction protection, stable line and portion keys and a rebuildable projection. A customer application cannot implement a missing core control or modify stock directly.

| Team tasks | Backend obligations |
| --- | --- |
| T04–T08, T16–T17 | Enforce user, company, book, owner, location, purpose, cost visibility and typed unit conversion. Separate stock identity, custody and financial pools. Recheck active claims, reservation shares, serial exclusivity, capacity, holds and source entitlements under lock. Race different command IDs. Preserve states on failure. |
| T09–T12, T16–T19, T25–T27 | Register, accept, quarantine, put away, replenish, pick, verify, issue once, return, transfer through transit, count at a checkpoint and convert with actual inputs and charges. Carry original source and lot through every change. Preserve Insight routes, Customer Rebates, free-text neutrality, separate deposits and the existing offline till contract. |
| T08, T15, T17–T24 | Preserve provisional, matched and later costs, carrying amounts and independent dated adjustments. Allocate receipt and issue shares precisely and guard residuals across close, recalculation, retry and reversal. Commit monetary and physical changes, allocations, journals, audit, operation result and sync outbox consistently. A zero-quantity value event requires an amount and no movement rate. |
| T23–T24, T28–T34 | Scope queries, exports, queues and native screens. Verify unextended native holds and the [XF06 application](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/blob/main/docs/specification/EXTENSION_FRAMEWORK.md#acceptance). Test reopening, interruption, imported history, recovery, load and ordered continuation without duplicating opening or external events. |
| T35–T36 | Run SW01–SW45, SW50–SW52 and selected SW49 paths on the actual PostgreSQL pin and native build. Check all 115 reference outcomes by scope. Record independent physical and finance approval under SW46, alongside mandatory finance and extension results. |
| M4-T01–T11 | Recheck integrations, deployment, access and recovery. Verify [SW47 and SW48](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/blob/main/docs/team/TEAM_1_0_SCOPE_AND_PILOT.md#stock-pilot) in the existing three-company pilot and release process. Repeat affected evidence after any relevant change. |

**Independent expected values.** SW38 moves 12 units from €116 to €136 without changing quantity. Replaying a charge under a different run ID adds zero. SW50 ties 22 units worth €252 to FC31. SW52 leaves 11 worth €146, six free, four held and one in transit. These are separate examples. Run their [local reference scripts](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/blob/main/docs/specification/stock/README.md) from the Team checkout. They cannot establish server acceptance.

Keep one planned coordinated manual hosted round per milestone. Use existing local Rust, authority, PostgreSQL, protocol and client checks for actual implementation. No automatic CI or new backlog. All application evidence remains pending.

<a id="trading-host"></a>

## Specification 1.13 · Mandatory M3 sales and purchasing authority

Follow the [canonical rules](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/blob/main/docs/specification/CORE_SALES_AND_PURCHASING.md), [typed commands and invariants](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/blob/main/docs/specification/trading/TRADING_COMMANDS.md) and [Team task assignments](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/blob/main/docs/specification/trading/TRADING_WORKSTREAMS.csv). These are implementation requirements. Keep the current pin until the pair has been qualified.

| Server responsibility | Required implementation and evidence |
| --- | --- |
| Scope and replay | Authenticate actor, tenant, company and book. Recheck grants, current revision, policy, posting period, external supplier document identity and exact decimal input. Persist operation intent and result. Test a retry, changed intent and distinct requests racing for one balance. |
| Decision and commitments | Version party eligibility, site, price selection, explicit zero, agreement, rebate basis, credit release, award, certificate, confirmation, approval and service period. Serialize aggregate exposure, available promise, award and commitment across channels. Reject stale or excess use. |
| Posting | Lock stable source line, schedule, receipt, service, return, instalment and layer allocations in canonical order. Derive remaining quantity, amount, discounts, tax and cost from approved facts. Clear original receipt accrual, split price variance by retained and sold portions, and protect the final rounding share. Never infer a unique match from item and average rate. |
| Atomic outcome | Commit links, claims, residuals, numbered documents, direct vouchers, stock history, open items, audit, replay response and outbox together. On failure roll back the command. Correct by linked compensation. Enforce separate authority per company and recover one-sided intercompany work explicitly. |
| Access and recovery | Apply identical checks to Flutter, Studio, extensions, imports, generated documents, queued jobs and provider callbacks. Return authorised drill-through, historical cutoff and dated exceptions. Test denied actions without mutation, restore, crash after commit, exact repeat and upgrade with pending work. |

M3-T35 resolves the seven conflicts and all other findings on the actual PostgreSQL path, including [SP56](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/blob/main/docs/specification/WORKED_ACCEPTANCE_CASES.md#trading-run), FC31 and SW52 on independent books. Require [SP57](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/blob/main/docs/evolution/phase-0/TEAM_ACCEPTANCE_BASELINE.md#trading-evidence) on two devices with independent business reviews. M4 keeps SP58–60 with production services, pilot and signed candidate retests. Preserve the existing finance, stock, extension, Studio and manual CI gates. No runtime evidence is credited by this mapping.

<a id="studio-host"></a>

## Specification 1.12 · Atlas Studio is mandatory for M3

Use the [shared Studio interfaces](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/blob/main/docs/specification/ATLAS_STUDIO.md#technical), [native workflows](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/blob/main/docs/specification/USER_FUNCTIONAL_SPECIFICATION.md#studio-workflows) and [Team evidence record](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/blob/main/docs/evolution/phase-0/TEAM_ACCEPTANCE_BASELINE.md#studio-evidence). Keep the server authoritative for access, draft versions, publication and domain effects. A Studio preview cannot promote a user or post to a live book.

- A owns the shared schema under M3-T04. Filter object graphs, versions, references, test results and traces by actor, app, company and book. Distinguish design, metadata publication, installation, activation and recovery rights. Deny stale revisions and recheck privileges at commit.
- D owns native integration and approved local VS Code navigation. The server may return scoped symbols, stable identifiers and diagnostics. Do not supply arbitrary shell commands, credentials or other tenants' paths. Local tooling verifies the approved checkout and revision. Keep test jobs isolated, resource limited and free of production effects.
- B and C supply stock and trading checks. E persists versioned overlays and migration journals, recovers interrupted changes and restores compatible signed versions. Preserve effects through the existing Rust transaction and audit boundary.
- M3-T35 requires STU01–STU11. T36 requires STU12, XF12, SW46 and independent approvals. Retain all finance and warehouse gates. Require STU13–STU15 through M4. Keep five streams, local checks and the planned manual candidate rounds. Implementation and acceptance remain pending.

<a id="extension-host"></a>

## Specification 1.10 · Mandatory Rust extension host for M3

Use the [Team contract](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/blob/main/docs/specification/EXTENSION_FRAMEWORK.md#rust) and [M3/M4 task evidence](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/blob/main/docs/evolution/phase-0/TEAM_ACCEPTANCE_BASELINE.md#extension-evidence). The executable application registry is separate from master-data overrides. Local manifest installation and client interceptors alone cannot satisfy the server contract.

- **A · T04–T08** owns the versioned schema and typed Rust host. Select one constrained execution mechanism. Resolve trusted activation, grants and hook order across every write path, including internal jobs. Enforce timeouts, revision checks, rollback and idempotent retry. Return stable field errors to Flutter. Only host commands may commit stock, fiscal or financial facts.
- **B and C** provide scoped stock and trade handlers and independent expected results. **D · T28–T29** integrates effective metadata, compatible native components, route and action declarations and the two sample applications. Keep the protocol and pin aligned.
- **E · T31–T33** owns package registry storage, signatures, dependencies, activation, schema migrations and recovery. Keep extension records and durable event intents atomic with the host. Deliver only after commit. Suppress live side effects for historical loads and restoration.
- **T35/T36** block M3 until [XF01–XF12](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/blob/main/docs/specification/EXTENSION_FRAMEWORK.md#acceptance) and financial completeness pass on the paired release. Prove common binaries, two distinct synthetic profiles, a fresh book, unrelated tenant, group and real devices. M4 validates signed operations, pilot, recovery, retests and approval. Evidence remains pending. Keep the same manual CI budget.

## Product and deployment boundary

Use generic domain names for code, schema/API identifiers, flags, tests, UI and
GitHub labels. Reference-customer names/abbreviations do not belong in product
identifiers or synthetic data. Private adapters may map original source symbols
without exporting them as Atlas types. The first live customer uses the same
commercial build as later customers; company identity, accounts, dimensions,
posting profiles, source mappings, dates, credentials and live acceptance stay
in separately controlled deployment records. Prove two independent synthetic
profiles with different mappings and a fresh book (A43). No production deployment
follows automatically from this specification or M3.

## Minimal CI

Follow [the current policy](../CI_POLICY.md): relevant local checks during
implementation and one planned coordinated manual hosted round at each milestone
candidate. Extra runs require a changed candidate, failure or evidence unavailable
locally. Retain both-store, authority, protocol and backup/restore gates where
applicable; do not add push/PR/scheduled triggers or duplicate unit suites.
Documentation publication needs link/structure checks only. Workflow files and
runtime dependency pins are unchanged by this specification update.
