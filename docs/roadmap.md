# Roadmap — delegated workers, tested through our own development

Updated 2026-12-05. Milestones follow dependencies and evidence, not promised dates.
The maintainer owns scope and permissions; the primary LLM supervises delegated work.

## Product objective

AI Orchestrator is a pluggable worker service for a primary LLM running in a
compatible local or web client. The primary LLM plans, delegates, checks progress
and reviews results. AI Orchestrator executes authorized tasks through workers and
returns artifacts and evidence. The primary LLM need not perform each execution step.

The first and primary end-to-end test is development of AI Orchestrator itself:
the primary LLM delegates a small backlog task, a worker changes an isolated branch,
runs tests, and returns a diff and report for review. No automatic merge.

OpenCode 2.2.5 is the selected first worker executor and supervising client.
ADR-007 selects MCP over stdio as the first transport; the loopback HTTP fallback
was not selected. B15's stdio adapter and B16's pinned-client workflow are merged.
B17 implements the thirteen-item acceptance matrix and merged as #40 at `190370f`;
PR checks passed on Windows and Ubuntu. M2b remains incomplete.
See [ADR-006](adr/006-worker-service.md).

## Where we are

Current remote baseline: `85cd51e`; B12–B19, B29/#44, FIX48/#52 and the
harness maintenance PR #54 are merged. B30/#45 is draft, merged with main, with fixture/pinned
host evidence and partial VM/network observations, **not** a completed deployed
service path; the earlier `a4f3954` green Windows/Ubuntu CI (`43806088953`) is
historical and not current-head acceptance. Its independent review requested
changes and four correction rounds closed every finding at `7660b39` with green
exact-head CI, which is review closure only, not acceptance. B20/#43 is a blocked
draft; no real project diff or M3 acceptance.
The [2026-11-22 reassessment](project-reassessment-2026-11-22.md) distinguishes
delivered implementation, missing composition, unrun validation and retired work.
The maintainer selected the software Ed25519 SSHSIG profile recommended in #47.
B31 is published as draft PR #51, stacked on B30, with explicit versioned software and
optional FIDO2 profiles. On 2026-11-27 resumption, head `5a0a34f` had green
Windows/Ubuntu CI and a SHA-specific independent review with no B31 finding, but a fresh
default-concurrency run failed B10-03 again. The continuation adds permanent real-key
service regressions; it does not repair the cross-task races. The
[#48 coordination](https://github.com/pbsilvabd/ai-orchestrator/issues/48#issuecomment-7209671517)
was addressed through the separate FIX48/#52 correction and propagation. B30/#45's
propagated code passed five samples per OS at `784cdb4`; exact-head CI also passed
at documentation head `4d51a39`. FIX48 is merged into the #51 worktree at `7d0a808`;
local default/focused tests pass there. Published head `072294b` passed exact-head
campaign `46110919272`: five samples per OS at common merge SHA `6dc21dd`, all
exit 0 with 458 tests, 453 pass, 0 fail and five existing skips. The prior B31
independent review is bound to `999a0e1`, not this later head.
B31 remains draft; the latest B30 synchronous-verifier correction is integrated
and the combined tree passes the local fixture matrix. Earlier FIX48 campaign receipts and B31
review are SHA-specific. #46 compartment-aware composition and signer/worker
isolation remain unimplemented/unverified; live use remains closed.
Continuation test head `999a0e1` has green exact-head Windows/Ubuntu CI and
[independent review](https://github.com/pbsilvabd/ai-orchestrator/pull/51#issuecomment-7209875814)
with no uncorrected B31 finding; the reviewer-identified FIDO2 test-evidence weakness
was fixed and mutation-tested. Corrected default suite still fails B10-03
(453 total, 447 pass, 1 fail, 5 skip); serial/focused success is not a gate waiver.

### Historical delivery receipts through B19

M0/M1a/M1b remain complete within their original local scope: policy, HTTP
normalization, ledger, runner and 43 local tests. The real OpenCode smoke passed
for context/session continuity, explicit model switching and denied writes.
M2a is complete as documentation: the normative [task contract](task-contract.md)
and [ADR-007](adr/007-task-contract.md) select MCP over stdio with OpenCode 2.2.5 as
the first client and record the reuse/build decision. The B06 MCP capability gate
corrections passed eight isolated runs against the pinned host; the failure was
readiness timing, not protocol incompatibility. The task store and service-surface
corrections are complete. FIX17-18/#22 corrected hidden workspace output and spawn
error handling. B11/#23 is merged; FIX23 corrects post-merge hard-link/environment
authorization findings and a Windows test-cleanup failure. FIX23/#24 is merged and
main CI passed; no published independent review was found. B12 adds a locally
validated opt-in durable single-worker scheduler connected to the B11 builder,
merged through PR #25. B13 artifact collection and its post-merge corrections are
included in main `a147d13`; Windows/Ubuntu checks passed for the merge/follow-up
deliveries. B14 cancellation/deadline handling merged in PR #37 at `dc757c1`, with
Windows and Ubuntu checks passed on the reviewed head. B15 implements the four-tool
MCP stdio server; OpenCode 2.2.5 discovered all four tools and submitted a fixture
task whose queued result reached the model context. B15/#38 is merged at `491de18`.
B16's pinned-client integration checks correlated MCP replies, replay IDs, active
worker cancellation, dispatch-enabled restart and Git isolation. The Windows gate
uses a Job Object for host cleanup. B16/#39 is merged at `681f0a6`; Windows/Ubuntu CI
passed. B17/#40 is merged at `190370f`; its post-merge Windows check passed in
Actions run `43568386630`. B18/#41 is merged at `c268239`; its post-merge Windows
check passed in Actions run `43589015912`. B19's manual opt-in pulse and local
supervisor corrections are on `task/B19-opt-in-harness-pulse`; focused correction
tests and final pinned-host evidence are complete locally. GPT-6.1 Sol independently
verified the corrections, all four rows, the full suite and current-code B17 matrix;
delivery is published as [PR #42](https://github.com/pbsilvabd/ai-orchestrator/pull/42),
which carries the authoritative reviewed-head CI/merge/post-merge receipts.
No production provider is enabled.
There is no production provider, integrated fallback, semantic memory or completed
self-development workflow yet.

The existing runner executes an operation; it is not a durable task scheduler.
Its budget is per invocation, and its ledger does not persist task artifacts or
authenticate clients. The new objective does not imply these features already exist.

## Milestones

| Milestone | Status | Delivery and exit criterion |
| --- | --- | --- |
| M0 — Verifiable foundation | Complete | Policy, pinned plugin audit, ADRs and local tests without AI APIs |
| M1a — HTTP boundary | Complete | Retry-After normalization and conservative loopback failure tests |
| M1b — Operational safety | Complete locally | Correlation, checkpoint, lock, runner cancellation and per-invocation budget; ADR-004/005 limits apply |
| M2a — Contract and reuse decision | Complete (2026-11-02) | Normative [task contract](task-contract.md), [ADR-007](adr/007-task-contract.md), pinned reuse table and a bounded M2b plan |
| M2b — One-worker delegation MVP | B12–B19 merged; B17 technical fixture evidence available, explicit milestone reconciliation pending | A real compatible client submits a task, receives an ID, polls status and retrieves a result from one worker; duplicate submission, cancellation and uncertain restart tested |
| M2c — Safe model fallback in a worker | Pending; depends on M2b | Controlled 429, two failing models, restart, failure after effects and safe return to preferred model validated in the executor |
| M3 - First self-development task | Blocked draft B20/#43; B29 merged fixture-only; B30/#45 fixture implementation and stacked B31 software-signature profile work; FIX48 correction propagated, but deployment/composition #46 remains open; the selected software SSHSIG positive path is tested only with disposable local keys, not a provisioned operator key; real deployment, signer/worker isolation and live activation remain `not_run` under ADR-009/010; FIDO2 dry run remains `not_run` and is required only if that optional profile is selected; bounded catalog GETs at `8e358a4` and `2026-11-15T19:14:36Z` are dated snapshots, not repeated | Primary LLM delegates a real repository task; one authorized worker returns a scoped diff, test evidence and report; human review before merge |
| M4 — Memory and continuity | Planned; depends on M3 | Evaluate ai-memory reuse; retrieve decisions and pending work across sessions without using semantic memory as execution authority |
| M5 — Routing and multiple workers | Planned; depends on M3 and M2c | Capability/cost routing, bounded concurrency, task-level budgets, isolated workspaces and review workers validated against a baseline |
| M6 — Broader clients and release | Future; depends on M4/M5 | Tested client/platform matrix, authenticated remote access where supported, reproducible installation and release evidence |

Historical 2026-11-14 fixture update (superseded for current status): B29/#44 is fixture-only; the local pinned MCP-client
fixture gate passed, and CI run `43630565937` passed on Windows and Ubuntu at
`113e926`. Three new P3 findings need replies and re-review at the next head;
draft-to-ready is a maintainer decision. This rerun did not fix the pre-existing
Windows maintenance test race or default-concurrency timing failures. ADR-009
selects a future B30 service-owned relay **and verified worker egress
containment**. On `task/B30-free-relay`, B30 now has a fixture-only relay, an L7
egress gateway, SSHSIG approval/admission and an isolated WSL2 netns/veth
containment observation (routing-based, no nftables/iptables filtering). The live
route, public catalog, firewall-filtered deployment, real FIDO2 hardware-key
signing dry run and live inference remain closed / `not_run`.

2026-11-15 B30-04/07 offline update (PR #45, draft): the relay and egress gateway can
run as supervised child listeners with a durable ownership lock (an unconfirmed stop keeps
the lock and refuses restart; reconciliation is explicit). The gateway names DNS and TLS
upstream failures as distinct fail-closed latches and refuses an ambient TLS-verification
bypass. Offline live-mode TLS fixtures (disposable CA, test-only resolver in a child) pass.
This is loopback/fixture evidence only: the deployed cross-namespace TLS chain, expired
certificates, a real DNS resolver or origin, the WebSocket bypass experiment, bare-metal/VM
deployment, FIDO2 signing, live inference and merge remain `not_run`. The public catalog GET
for the fixed free model was performed once at prior head `8e358a4` (HTTP 200, 104,821 bytes,
dated snapshot). A second bounded GET at `2026-11-15T19:14:36Z` validated the same model as
zero-price. Neither is repeated, and a fresh read needs a separate narrow authorization.

2026-11-15 second correction (draft, not ready): the supervised relay and gateway are composed
into the trusted service only through the fixture-only `freeListeners` option, with approved-run
and digest gates, launch refusal, uncertain-stop retention, crash-to-blocked dispatch and
close-time stop. Loopback default; from 2026-11-16 the trusted composition also accepts an
explicit `relayHost`, binds the relay to that exact loopback/private address, derives the worker
base URL from it and binds the address into the relay policy digest (wildcard/unspecified, public,
IPv4-mapped and hostname forms are refused). A same-day correction acquires and reconciles task-home
ownership before any listener bind and holds it through a confirmed stop; the handoff is an
opaque, single-use capability, so forged, copied, released, reused or wrong-home handoffs are
refused beside an active owner, and release authority passes to the consuming service at handoff
so the creator cannot release an active service's lock; startup authority is
trusted composition (unsigned operator artifact plus a digest-bound gate, not an SSHSIG), while
each task submission is signature-verified and missing/forged signatures are refused with zero
task/workspace/worker effect. The Windows two-VM deployment is evidenced for the network layer,
for the in-VM WebSocket-upgrade/unapproved-port negatives, and for a host-side L7 gateway on the
relay link in fixture mode (approved request forwarded once to a controlled loopback origin;
unapproved path, absolute-URI, `CONNECT` and credential refused before any upstream fetch, with a
recorded policy digest and body-free logs). Authorized probes on 2026-11-16 validated the real
resolver/trust store/hostname chain to `opencode.ai`, forwarded one empty JSON request through the
live gateway (provider 400, no generation), refused a WebSocket upgrade at the gateway (405) and
re-read the catalog once (still zero-price). The FIDO2 positive signature, the active bypass
experiment, the independent Ubuntu host and deployment on a real private NIC remain open, so B30
is not ready and not merged.

M2 is now split into M2a/M2b/M2c; its earlier host smoke remains useful evidence.
M3 may start with one authorized model and fallback disabled. Two models are
required for M2c, not for proving basic delegation. This changes sequencing without
waiving safety: ambiguous outcomes still block automatic replay.
See [Definition of Done](definition-of-done.md).

## M2b plan (bounded, in order)

Current remaining sequence: **B31 exact-head CI/review, #46 compartment composition
→ one deployment evidence campaign → B30 final review →
B20**. B17/M2b fixture acceptance reconciliation
can proceed independently now, without hardware/live gates. B14–B19 are already
merged. The original ordered build plan below is retained as delivery history,
not a queue to execute again.

Execution tracking: [backlog](backlog.md) now indexes detailed per-task contracts.
Every executable ID delivers one PR after acceptance testing, implementation review,
completed-diff review and correction/revalidation under [task-execution.md](task-execution.md).
B04a/#13, B05/#14, B03/#16, B07/#19, B06/#20, B26/#21, B10/#17, B09/#18 and
FIX17-18/#22 are merged. Eight real pinned-host B06 gate runs passed after bounded
readiness and cleanup handling. B11's launch builder and denied-write experiment are
merged through #23/#24. B12 service dispatch is merged through PR #25 and is
present in main `68d3ea5`, including canonical workspace receipts.
Both PR and post-merge CI passed. B14 follows the B13 post-merge corrections.
B22 is split into sequential B22a/B22b/B22c PRs. These workflow
requirements do not satisfy a runtime or host-integration gate.

B04a hardening checkpoint (2026-11-02): ordinary store transitions, immutable task
identity/request fields and state-dependent metadata are guarded, with 126 local
tests passing at that checkpoint. Process ownership, dispatch, stop proof and
maintainer reconciliation are delivered or under B18 review as detailed in backlog.
This checkpoint does not advance an M2b exit gate.

B05 ownership checkpoint (2026-11-03): service startup acquires an exclusive per-home lock before reconciliation and releases it on close or failed initialization. Stale crash locks fail closed. 129 local tests pass. Executor and M2b acceptance remain pending.


The normative contract is [task-contract.md](task-contract.md); these steps implement
it and nothing beyond it.

1. **Capability gate — passed after B06/#20.** Eight isolated pinned-host runs
   passed after readiness and cleanup corrections. The earlier failure was startup
   timing. MCP remains selected; the HTTP fallback is not selected.
2. **Task store.** JSON records with atomic writes, an idempotency index and startup
   reconciliation; tests for duplication, crash and restart behavior. **Complete
   (2026-11-02).**
3. **Service surface.** The four operations with strict validation, ownership,
   allowlist clamping, limits and sanitized errors. **Fixes locally validated (2026-11-02):**
   83 suite tests and nine review reproductions passed.
4. **Executor adapter.** One OpenCode CLI subprocess in an isolated worktree and
   branch, collecting diff, changed files and test evidence; cancellation is advisory.
   B12 scheduling/dispatch is merged through #25, with real Node/Git fixtures,
   a pinned OpenCode service-dispatch fixture and passing Windows/Ubuntu CI.
   B13 artifacts are merged. B14 covers cancellation and stop evidence.
5. **Client integration.** One real submission, poll and result retrieval through the
   pinned client.
6. **M2b acceptance run.** Execute the acceptance tests in the contract plus one real
   task on a scratch branch, and record the evidence.

The remaining M2b work includes the final acceptance evidence/review cycle; B18
maintainer recovery is merged. M3/B20 then needs
B17/B18, an authorized available real-model execution path and a real approved
repository task. The current adapter is fixture-only, so provider/model support
and authorization must be established before that experiment. B08 schema adoption
and B19 diagnostics are supporting work; later storage, fallback, memory and
routing tasks do not block basic M2b/M3 acceptance.

Do not add routing, memory, remote access, automatic fallback or an automatic merge in
M2b. Do not install candidate dependencies because they appear in the reuse table.

## Primary acceptance experiment: develop this repository

The maintainer's intended next workflow is a simpler implementation model followed
by a more capable review model, PR findings, correction and re-review. The
[PR feedback protocol](pr-review.md) defines today's manual process (B26).
After B20 proves real delegation, scope a sequential two-model controller with
durable phase/feedback receipts, exact-commit review and bounded correction rounds.
This remains planned: it needs a workflow contract/ADR and separate task cards.
It can run one role at a time before general M5 routing/concurrency; it does not
require failure-driven fallback to alternate developer and reviewer tasks.

- Choose a small real backlog item, such as a fixture and regression test.
- First validate the service contract and failures with a simulated worker/provider.
- Configure one real authorized model and an isolated branch with a recorded base.
- The primary LLM submits through the integration and receives a task ID promptly.
- Execution continues between status queries without one long-running client call.
- The primary LLM queries progress and retrieves the worker's diff, changed files,
  test commands/results, attempts, limitations and known or explicitly unknown cost.
- Review the result against the original acceptance criteria; the maintainer
  approves any merge. The worker cannot grant itself broader permissions.
- Repeat submission/reconnect must not silently launch duplicate work. Uncertain
  execution after a crash must remain blocked until reconciled.
- Direct edits or test execution by this development chat do not count as M3.

## Supervision and access boundaries

The primary LLM supervises when its client invokes it. Continuous background
monitoring or notifications need explicit client/runtime support and are not
promised by the service. Polling is sufficient for the first MVP.
A web client must support the interface and reach the service; localhost is not
automatically reachable from the web. Remote exposure and authentication require
an explicit design and authorization, not an implicit tunnel.

Workers receive scoped repository/tool/model permissions. Task text and returned
artifacts cannot enlarge them. Cancellation is a request, not proof that effects
were undone. Agents may propose policy changes but cannot change their own
allowlist, budget, credentials or permissions during the affected run.
Authorization to commit during this development session is not permission for
future workers to merge autonomously.

## Risks and reuse references

| Risk | Response |
| --- | --- |
| Building another general framework | Prefer a small integration; test existing components before custom implementation |
| Client/transport incompatibility | Select one supported client first and document a tested compatibility matrix |
| Duplicate work or uncertain side effects | Stable task identity, persisted lifecycle and conservative reconciliation |
| Concurrent repository edits | Fixed base/runtime and isolated workspace per task; bounded concurrency later |
| Unavailable free models or unknown costs | Simulation first, explicit provider authorization and reported limits |
| Sensitive artifacts or remote access | Task ownership, scoped artifact access and sanitized reports |

Evaluate [Yuri Oliveira's repository](https://github.com/yurioliveira3/ia-hands-on-agents)
for agent-loop/MCP, evaluation and token-accounting ideas in M3/M5. Nothing has
been imported. Pin a SHA and verify licenses, dependencies and compatibility before reuse.
Evaluate [ai-memory](https://github.com/akitaonrails/ai-memory) for M4 rather than
recreating semantic memory. Other candidates are evaluation options, not approved
dependencies or established compatibility claims.

Update evidence at each milestone. See [handoff](handoff.md) for continuation.
