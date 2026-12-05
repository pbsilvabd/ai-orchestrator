# Continuation point — 2026-12-05

Remote main `e8f1c2c02c15d0faa5071e7a09672a3a3caf2ad2` includes FIX48/#52
and H03/#53. The original fourth H03 review was recovered intact from its
OpenCode session, published at [the verified receipt](https://github.com/pbsilvabd/ai-orchestrator/pull/53#issuecomment-7436611085),
and #53 merged at its unchanged reviewed head. Its
[canonical checkpoint](https://github.com/pbsilvabd/ai-orchestrator/pull/53#issuecomment-7432396098)
retains the historical four dispatch attempts and two corrections.

Current maintenance branch: `maintenance/harness-adaptive`. Native Build
coordinates directly, with adaptive convergence and file-backed publication;
the maintenance review/CI receipt belongs on its PR. Product milestones and
security gates are unchanged.

Next functional action: reconcile B31/#51 at `e1a08d4` with the live B30 target
`9285170`, preserving both append-only histories, validate and independently
review that combination, then conditionally merge #51 into `task/B30-free-relay`.
B31 depends on B30's fixture branch, not on #45 merging to main first.
The current authorization covers correction/review and gated merges of #51,
#45 and #43; it does not waive any task-card gate. B30 still requires its
compartment adapter and observed containment/deployment evidence. B20 still
requires an expressly authorized real product worker run and worker-produced
diff; development subagents do not satisfy it. No live run, credentials,
additional expense, infrastructure or security-control change is authorized.

## Historical continuation — 2026-11-28 (superseded)

Verified remote main is `f61e5e14f8c9ca0b3e9be9fbbf4d94e0515e8672`.
B12–B19 and B29/#44 are merged. B30/#45 remains OPEN/DRAFT at
`4d51a393159ce1023718909da022f5b2617d1db5`; stacked B31/#51 remains
OPEN/DRAFT at `e1a08d4388945362e555ec3786e50c7fe60ac394`. Their exact-head
CI runs `46109747250` and `46111699960` passed on Windows/Ubuntu. FIX48 #52
remains OPEN/DRAFT; code-head campaign `46108300145` passed at `9b34a8c`, and
receipt-head campaign `46113674523` passed at reviewed head `9bb1a41`
(merge checkout `a9c0caa`). A second independent review at `9bb1a41` found
remaining stale status text and omission of that latest campaign from the
versioned receipt. This follow-up appends the run and reconciles current status.
Each new head requires its own exact-head CI and independent re-review; keep #52
draft until the current GitHub review/check state clears every gate.
B31's signed software profile is local-fixture evidence only. M2b sign-off is
not newly declared; M3/B20 remains blocked with no real worker-produced project
diff. #46 still lacks proven signer/worker isolation; live use stays closed.

## Next action: verify the resulting FIX48 head before any ready/merge decision

1. FIX48 is published as draft [PR #52](https://github.com/pbsilvabd/ai-orchestrator/pull/52)
   on `task/FIX48-concurrency-stability`, based on `f61e5e1`.
   The default-concurrency Windows baseline reproduced B10-03: `303 pass,
   1 fail, 1 skip` (`'' !== 'before'`). The final focused correction set passed
   88 total / 87 pass / 0 fail / 1 platform skip; the full default suite passed
    310 total / 309 pass / 0 fail / 1 platform skip, and serial diagnostic suite
    passed 309 total / 308 pass / 0 fail / 1 platform skip. These are local results.
 2. Runs `46107344778`, `46108300145` and `46113674523` each passed five consecutive
    default-concurrency originals per OS. The first tested PR head `1a2bd5f`
    at merge SHA `bfbeda97d78137de92e590184cef6e26cdeb4321`; the latter tested
    code/doc head `9b34a8c` at merge SHA `7366b2218583d924614105a4d8dc17c5ff4ca858`,
    and the later receipt head `9bb1a41` at merge SHA
    `a9c0caaada4ddc7fbff79017d2fe4d563bac85b1`. All records reported
    clean/unchanged checkout and exit 0. FIX48 propagation is verified at #45
    `4d51a39` and #51 `e1a08d4`, with exact-head CI passing. Re-review at
    `9bb1a41` requested reconciling remaining status statements; this update
    records that run and status. Never replace a failed original with a retry.
 3. For each resulting #52 head, verify the exact-head checks, reply to review
    feedback and obtain independent re-review. Keep it draft if any blocking
    finding remains.
 4. Keep #45/#51 drafts while any #46 gate remains unresolved. Specify #46's
    actual service/worker/relay/gateway compartments, trusted launch
    channel, workspace/artifact mapping, measured binary, and lifecycle/ownership.
    Only then consider any separately authorized deployment campaign.
 5. Re-review B30's final exact head, reconcile B17/M2b acceptance, then reassess
    B20/#43; no real provider path or task is authorized here.

No provider/catalog, key enrollment, hardware, VM/firewall/network-policy change,
ready transition, or merge is authorized. The selected software SSH profile makes
no hardware-presence claim. #6/#9 are obsolete, and SQLite/memory/routing remain
deferred.

## Historical checkpoints — superseded by the continuation above

The following dated text preserves prior evidence/context, **not current task
selection, remote status or authorization**. Follow the next-action section above.

Remote `main` is `688da04bea29b300eb4cb1815bfbcb9fd0cd35ca` (B19 included). B12–B19 are
merged. B20 remains draft PR #43 and unmerged. B29 is a draft preparation PR on
`task/B29-opencode-free-provider` (see below); it does not claim live availability or M3.
B17/#40 Windows/Ubuntu PR checks passed, and B18/#41 post-merge Windows run
`43589015912` passed. M2b/M3 remain incomplete; the worker provider is fixture-only,
not production model-quality/provider evidence. ADR-007 still selects MCP stdio
revision `2026-07-28`.

## Current implementation status: B29 fixture preparation, blocked for live use

B29 (`task/B29-opencode-free-provider`, base `688da04`) prepares one anonymous free route,
`opencode/deepseek-v4.1-flash-free`, with zero-price metadata validation, expiring
payload-bound operator approval, a service-owned guard plugin and the B11 launch
builder. The pinned OpenCode 2.2.5 host loads the guard through `plugins`, sends only the
fixed model with `Bearer public`, and makes one request after 401/402/429 or a dropped
connection. At the earlier B29 preparation checkpoint, the full suite had 299
passes, 0 failures and 1 platform skip; that is not a result for the current PR
head. Later default-concurrency runs exposed the B10-03 timing failure, and
the Windows CI at `762c133` failed in the maintenance recovery test.

Blocker: on the pinned host a 307 from the model endpoint is followed and the prompt body
reaches the alternate origin. The guard cannot prevent or detect it. Live composition is
therefore refused by `createConfiguredTaskService`, and
[ADR-009](adr/009-free-anonymous-worker.md) is accepted only for fixture
preparation; live activation remains prohibited. The integration harness
`integration/opencode-free.mjs` exits 1 on this scenario by design. B20 remains unexecuted.

## Historical B19 checkpoint (merged as PR #42)

The B19 manual pulse implementation is on `task/B19-opt-in-harness-pulse`, based on
`c268239`, with correction work on top of supervisor checkpoint `91e43e4`. It uses
Windows creation-time Job Object or POSIX process-group containment, halts on timeout
or unverified cleanup, and records original and cleanup phases separately. Retry
eligibility now requires the whole originals run to remain certain; an uncertain retry
produces one `not_run` result for each remaining candidate. POSIX settlement is bounded
and explicitly limited to process-group members (escaped descendants may remain).
History is a distinct B17-gated read-only mode using store validation and an exclusive
report outside the selected home. R5 focused tests passed twice, the full suite and
demo passed, B16's shared-helper workflow was rerun successfully, and the new
`docs/pulses/B19-r5-final.json` pinned-host artifact passed its assertions. The earlier
pinned-host artifacts remain unchanged. The supervisor's earlier focused-test failure
is recorded with its cause still unconfirmed because termination details were not
provided.
GPT-6.1 Sol verified the Luna high corrections and reviewed the complete diff and all
four acceptance rows. Independent final checks: six focused tests passed; full suite
290 passed with one existing POSIX-only skip; demo, syntax and diff checks passed.
Current-code B17 passed 13/13, including the changed shared Windows helper. The
supervisor pulse is `docs/pulses/B19-supervisor-final.json`: 7 pass, 1 injected original
fail, 0 not_run, one separate passing retry, denominator eight. No all-pass gate or
real provider/project service use is claimed.

## Historical next action (2026-11-14): B29 feedback

2026-11-14 fixture correction: `integration/mcp-free-workflow.mjs` now ran with
the pinned OpenCode 2.2.5 client through real MCP stdio and loopback-only
fixture composition. It observed queued/running/succeeded, a scoped diff and
passing test exit, a denied out-of-scope write and two duplicate submissions
without extra attempts/workspaces/model requests. New pinned fixtures preserved
partial effects after a drop and blocked/retained ownership after an uncertain
deadline. One local `node --test` run at `3c30866` passed 303 with one Windows
platform skip; later default-concurrency runs failed the pre-existing B10-03
timing case, while a serial run at `762c133` passed 304 with one skip. The
historical 307 still failed, delivering 7121 body bytes to a second loopback
origin. See the validation entries for native exits. Production `mcp-server.mjs` remains
passive/live-closed; no catalog, real provider, B20, relay or merge was run.
At `113e926`, PR #44's description and remote head were verified and Actions run
`43630565937` passed on Windows (305 tests/304 pass/0 fail/1 skip) and Ubuntu
(305 tests/301 pass/0 fail/4 skip), with the demo returning 429 then 200 on both. This is a green
rerun, not a repair of the create-then-write race in
`test/task-maintenance.test.mjs`: Windows run `43628743462` at `762c133`
failed and the test file is unchanged. Local default-concurrency runs can fail
on pre-existing B10-03 output timing and on five MCP-server output-wait
timeouts (B15-01c/01d/01e/01f/03b); the serial suite passed 304/1 skip.
Next, reply to the three P3 findings at `113e926`, verify the new head and
its CI, and obtain re-review before the maintainer decides draft-to-ready for
the fixture-only PR. Keep PR #44 draft until that decision, not because the
previous head's Windows check was red; neither a green rerun nor a developer
reply establishes deterministic default-concurrency stability or approval.
B30's separate branch cannot implement live use until
B29 is merged and verifiable deployment infrastructure exists; this Windows
host currently reports the required Hyper-V feature disabled. The following
decision checkpoint is historical and remains a live safety gate.

Review follow-up at `3c30866`: an independent reviewer reproduced the pinned
fixture MCP path and the 307 failure; Windows/Ubuntu CI passed at that head.
Four non-blocking P3 findings were published. This correction clarifies ADR-009
and the CLI header, exercises the real service outcome when approval expires
after admission, and records an independent full-suite run that failed the
pre-existing B10-03 timing case before a passing rerun. Revalidate the
correction head and reply to all four review threads before changing draft
status. No B30 gateway or live approval has been exercised.

Re-review at `762c133` verified those four replies, but reported three new
findings: Windows CI run `43628743462` failed in
`test/task-maintenance.test.mjs:183` (`Unexpected end of JSON input` while a
competing process was writing the file); Ubuntu passed. PR #44's body still
named `3c30866` and a green default suite, and the earlier status lines above
were misleading without their historical scope. The PR remains draft. Do not
interpret the independent local fixture-only verdict as a passing CI receipt
or redirect containment; the 307 still sent 7121 body bytes to another origin.

2026-11-14 decision update: ADR-009 is accepted **for fixture-only preparation**;
the live route remains closed. B29 is narrowed without rewriting its original
FAIL: complete B29-04 with an actual fixture MCP client, then re-review the new
head of draft PR #44. B30 is the separate live relay plus independently
verified worker-egress gate; the B30 card is prepared on its own branch, not
implemented in B29. Require pinned-host redirect and WebSocket-negative tests,
fresh authorized catalog evidence, and a maintainer-signed live approval bound
to the relay/egress policy before any real inference. The historical steps below
record the pre-decision state and do not supersede this update.

Historical pre-decision instructions (superseded by the update above):

1. Choose one option in [ADR-009](adr/009-free-anonymous-worker.md): a trusted loopback
   relay owned by the service (new trust boundary, needs its own card), a worker-host
   egress allowlist, a pinned host change exposing redirect control, or recorded
   acceptance of the redirect egress risk. Until a decision is recorded, keep the live
   composition closed and the B29 PR as draft.
2. Do not run the free route, a catalog GET, or B20 without a separate approval naming the
   model, privacy acknowledgement, objective and budget. Real inference is `not_run`.
3. B20 [PR #43](https://github.com/pbsilvabd/ai-orchestrator/pull/43) remains a draft and
   unmerged; its proposed `test/redaction-regression.test.mjs` was not implemented in B29.
   B19 is merged; its supporting diagnostics are not M3 evidence.

## Historical FIX23 checkpoint before PR #24 merged

Review `task/FIX23-authorization` under [FIX23](tasks/FIX23.md). It rejects multiply
linked files before host launch, restricts provider environment to FIXTURE_API_KEY,
and gives subprocess-test cleanup bounded retries for transient Windows cwd locks.
Local validation: 193 passed, one POSIX-only skip; pinned OpenCode 2.2.5 harness
passed hard-link/config-override rejection and original denied/allowed writes.
Independent review and current-head CI are required before merging this correction.
Proceed to B12 only after FIX23 is reviewed and merged. No merge is authorized by
this handoff. The original B11 checkpoint below is historical context.

## B11 checkpoint before FIX23 review

Branch: `task/B11-authorized-opencode`, base `093e050`. The B11 builder and test
fixture implement one exact configured model, `read`/`edit` only, exact relative
writable globs, bounded time/output and an isolated OpenCode environment. `bash` is
rejected. The pinned OpenCode 2.2.5 fixture denied a write outside `src/**` while
ambient configuration and a credential sentinel were present in the parent process.
All model requests went to the loopback fixture provider; no paid or external request
was made. Unit, full-suite, demo, diff and review evidence is recorded in
[validation](validation.md).

The B11 builder is not integrated with `createTaskService` or the scheduler. It only
accepts a loopback fixture provider today, is not an OS sandbox/network firewall, and
does not support production provider credentials. B11 is published as [PR #23](https://github.com/pbsilvabd/ai-orchestrator/pull/23);
review and CI are pending. Do not claim B11/M2b complete until required review,
acceptance and checks are satisfied. PR CI run 41756163116 passed on Windows and
Ubuntu at head `8eb9ac0`; review is pending. Proceed to B12 only after PR #23 is
reviewed and merged by a maintainer. Follow [the feedback protocol](pr-review.md).

The planned two-model development/review cycle requires B11–B20 delegation work,
then a scoped controller design. See the protocol and roadmap. These instructions
do not advance a runtime milestone or authorize merge.

## B03 checkpoint (2026-11-03, branch `task/B03-repo-identity`)

Repository identity validation is enforced on new task submissions. `src/repository.mjs` executes Git commands
via argument arrays without a shell. `baseRef` commit-ish resolves to a full commit SHA stored as immutable
metadata `task.baseCommit`. Branches are checked against Git ref rules, local existence and linked worktrees.
Idempotent replays bypass repository inspection and return the original record. Sibling paths and symlink escapes
fail closed with `authorization_denied`. Dirty parent working trees are accepted with user files unchanged.
141 tests pass; fallback demo returns 429 then 200.

## Earlier B05 checkpoint (merged through PR #14)

B05 checkpoint (2026-11-03), branch `task/B05-service-owner`: service ownership uses an exclusive lock file created before reconciliation. A second owner fails closed; call `service.close()` on graceful shutdown. Initialization failures release the lock. Crash leaves a stale lock for maintainer inspection; no automatic deletion. 129 tests and fallback demo pass.

Proceed with the detailed B03/B06/B07/B10 cards. Executor integration still depends
on the MCP gate and the declared executor prerequisites.
## Earlier B04a checkpoint (merged through PR #13)

B04a implementation checkpoint (2026-11-02), branch `task/B04-lifecycle-guards`:
the store rejects illegal ordinary transitions, immutable identity/request edits,
incoherent state metadata and late terminal lifecycle rewrites. 126 local tests
pass; the fallback demo prints 429 then 200. See the task contract's Store
enforcement section and ADR-008 amendment. This is not completion of M2b.

B01 diagnostics were corrected on the schemas branch (#8). B03 repository identity
and B06 MCP diagnosis are the next independent development items.

Remaining B04-related work is scoped to B12 dispatch production, B14 stop proof
and B18 maintainer-only reconciliation. No generic callback may leave blocked.

Review checkpoint (2026-11-02): see [PR review](review-2026-11-02.md) and
[agent backlog](backlog.md). The review baseline is main `a4cae9c`; its 83 local
tests pass. The old executor/client/acceptance branches are incomplete and must
not be merged as completed steps. Pick an unblocked backlog task from current
main. No milestone, MCP gate result or maintainer decision changed in this review.

1. B04a was merged through PR #13.
2. B05 ownership is implemented and reviewed in PR #14; service handles become
   unavailable after close, and crash locks require maintainer inspection.
3. B03 repository validation and B06 gate diagnosis can proceed independently. The
   MCP gate still has one recorded pass and one failure; resolve the cause before
   real transport integration. B01's existing correction remains on open #8.
4. Build the executor with isolated workspaces and fixture subprocesses; real host
   acceptance follows only when the prerequisites and MCP gate are verified.

Do not add routing, memory, remote access, fallback or automatic merge in M2b. The
HTTP fallback is not selected; change transport only through a new ADR-007 amendment.

## Contract rules that must not drift

- Persist the task before any worker starts; a persistence failure accepts no task.
- Same idempotency key and payload returns the same task ID; a different payload is a
  conflict. No silent duplicate work.
- `blocked` is terminal until a human reconciles it; nothing resumes automatically
  after a restart, and a persisted dispatch is never replayed.
- Only the dedicated B18 maintenance path can reconcile `blocked`; generic updates and
  transports have no override. Recovery evidence, retention and lock limits are in
  [ADR-008](adr/008-task-store.md) and the [maintenance procedure](task-maintenance.md).
- Cancellation is a request. `executionStopped` is `unknown` after abort/crash and
  `effectsReverted` stays `false`.
- Task text and artifacts never grant permissions; authorization is clamped to the
  configured allowlist.
- Success claims need a recorded command and exit code; otherwise report a limitation.
- Result and status access are owner-only; `clientId` comes from configuration.

## Run and validate

`node --test` and `node examples/fallback-demo.mjs` (Node 24.22.1, via fnm). No
dependency installation or credentials are required. Tests must use temporary state
directories, never the developer's real `AI_ORCHESTRATOR_HOME`.

The real smoke harness remains useful as the executor reference:
`node integration/opencode-smoke.mjs <absolute-path-to-opencode.exe>`. The verified
2.2.5 binary lives outside the repository (see integration/README.md). The MCP
capability gate runs separately:
`node integration/mcp-gate.mjs <absolute-path-to-opencode.exe>`.

## Existing API (reuse, do not bypass)

`createState(sessionId)`, `select(state, models, options)`, `success(state, dispatch)`,
`failure(state, dispatch, error, options)`, `nextOperation(state)` in
`src/policy.mjs`. `openSession(directory, sessionId)` in `src/ledger.mjs` provides the
exclusive lock and atomic checkpoint. `runOperation` in `src/runner.mjs` adds
cancellation and the per-invocation budget (ADR-005). Dispatch identity is the original
object from `select`; never rebuild it from current state. State version 1 is rejected
without migration.

The smoke test proved session/context continuity, explicit model switching and denied
writes against the pinned host. SDK retry changes retry/delay, not the readonly model.
Close `child.stdin` because the run waits for EOF. Abort does not undo effects.
`openTaskMaintenance({ home })` in `src/tasks.mjs` provides exclusive local maintenance,
evidence-bound blocked recovery and journaled pruning; use the CLI/procedure instead of
direct file edits. Locks left by a crash require explicit PID/process-tree inspection
and audited recovery; PID absence alone does not prove descendants stopped.

There is no event authentication, exactly-once guarantee or power-loss guarantee.
Ledger scope is a trusted local directory with cooperative writers; network
filesystems are unsupported.

## Workflow

Work on a branch, open a PR and never force push. Every change appends an entry to
[worklog](worklog.md), updates [roadmap](roadmap.md) and this handoff when the next
action changes, and records commands/results in [validation](validation.md). Decisions
and dependency changes need an ADR amendment. Documentation is maintained in English.

Evidence levels stay separate: unit, local HTTP, OpenCode integration and use on this
project. Mocks do not satisfy an integration gate, and direct edits in a development
chat do not count as M3.
