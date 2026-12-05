# PR review and correction protocol

Developers and reviewers must follow this protocol alongside
[AGENTS](../AGENTS.md), [task execution](task-execution.md), the task card and
[Definition of Done](definition-of-done.md). GitHub is the shared record of
actionable findings; a final chat reply alone does not deliver a PR review.

## Reviewer instructions

1. On the first review, fetch the current base/head SHAs, complete diff, CI,
   conversation comments, review submissions and inline threads, including
   resolved/outdated threads. Read the acceptance criteria and record the reviewed
   base/head.
2. On an incremental review, verify the prior verdict and its base/head, then inspect
   changed paths and affected callers/contracts/tests, all unresolved findings and
   impacted acceptance rows. Carry forward only evidence proven unchanged; state
   prior/current SHAs and review scope. A changed base, dependency, policy, security
   boundary or unknown impact invalidates affected baseline evidence. If reliable
   impact analysis is not possible, do a full review and record the reason and
   resulting event in the adaptive ledger.
3. Inspect behavior, callers, tests, failure/authority paths and acceptance evidence.
   Reproduce defects when practical; label inspection-only findings honestly.
   A green suite alone is not sufficient acceptance evidence.
4. Publish every actionable defect or unmet required criterion on the PR. Prefer
   inline comments on the current diff; use conversation comments for cross-file
   issues or missing evidence. Include severity, reviewed SHA, location, concrete
   trigger, observed/expected behavior, impact, requested correction and verification.
   Use stable finding IDs; check existing threads before duplicating a finding.
   P0/P1/P2 defects and unmet mandatory criteria block. P3 is optional and creates
   no automatic correction round. A relevant, concrete security issue may block even
   outside the prior finding list; an out-of-scope fix requires a maintainer decision,
   not silent disregard. Do not invent findings to fill a quota.
5. Submit a review summary with verdict, reviewed SHA, blocking comment links,
   checks actually run and limitations. Use REQUEST_CHANGES for blocking issues
   when the platform permits it. GitHub may refuse a formal review of your own PR:
   publish the same verdict and findings as PR comments instead. A rejected review
   submission is not delivered feedback.
6. Recheck the remote final head, required CI, acceptance and unresolved feedback.
   Never approve a stale SHA. On re-review, verify each fix at the new head and reply
   with the result. Resolve threads only after verification; a developer reply or
   green CI alone does not resolve a defect.
7. Approve only when required evidence is sufficient and no blocking findings
   remain. Reviewers perform review only: no tracked edits and no merge. Before an
   authorized merge, the coordinator rechecks head, CI and threads; merge requires
   task-specific maintainer approval.

Publish through an available structured PR/review interface when possible. Otherwise
retain the complete UTF-8 report in an authorized location and publish with
`gh pr comment <PR> --repo <owner/repo> --body-file <REPORT_FILE>`; avoid shell
interpolation of report text. Preserve original reviewer/session/model, base/head,
findings, severities, evidence and limitations. An authorized administrative relay
must identify the original author and publisher separately, never impersonate a
reviewer or replace a required formal GitHub approval. Reuse the original analysis
while valid; publication failure alone never requires another review. Include a
stable marker keyed to the review operation. Before writing, reconcile complete
remote feedback for that marker/body/author; reuse a unique matching receipt.
Read back the remote comment and verify its identity, author, marker and complete
content before recording publication. Formal reviews must be pinned to the inspected
commit via an authorized structured or file-backed API, not an unpinned approval. If the
outcome is uncertain, inspect remote state and reconcile before retrying; never
duplicate an uncertain publication. If posting fails, retain the findings and report
the failed action. Mark the review incomplete instead of claiming GitHub contains the
feedback. Keep comments in English and exclude credentials/private payloads from
reproductions.

### Copyable finding

```text
[P1/P2/P3] Concrete problem
Finding ID: <stable ID, unchanged across corrections>
Reviewed head: <SHA>; location: <file:line or acceptance row>
Trigger and observed behavior: ...
Expected behavior and impact: ...
Requested correction and verification: ...
Evidence: <command/result or explicitly static inspection>
Blocking: yes/no
```

P0/P1 cover critical or serious correctness, authority or data-loss defects; P2
covers other defects requiring correction before merge; P3 is optional and does not
automatically trigger correction. A new concrete security issue can still block.

### Adaptive convergence and event ledger

There is no arbitrary dispatch or correction-round ceiling. Continue authorized,
in-scope work until required evidence and gates converge, a genuine blocker remains
after recovery/escalation, or an actual authority/provider/runtime/resource limit is
reached. This is not permission to exceed task scope, phase-specific authorization,
provider permissions or maintainer decisions. P0/P1/P2 blocking findings receive
correction or evidence-based resolution; P3 suggestions are optional and never start
a correction loop.

The primary coordinator owns orchestration and dispatches leaf implementer/reviewer
work directly; do not introduce nested coordinators or delegation layers. Keep
independent review independent of implementation. Review and correction are distinct
phases with distinct authority: advance independent already-authorized work when a
different phase is blocked, without skipping its dependent gates. CI checks remain one bounded blocking watch per unchanged
head; a changed head gets its own watch when authorized.

Maintain a durable, SHA-bound event ledger and verified checkpoint across sessions.
Record separately: dispatch attempt/reservation, execution start/result, publication
attempt/result/readback, correction, tool call/result, recovery action, escalation/
decision, and wait start/end. Include timestamp or sequence, phase, actor/model,
head, outcome, evidence, authority basis and next action. Counts describe activity;
they are observability, not quotas or a reason to stop. Do not conflate failed
dispatch with execution, execution with publication, or a tool timeout with a
confirmed failure.

At each round compare fixed/remaining/reopened blockers, regressions, new relevant
evidence, repeated defects, actual time/tokens/cost when available, complexity, risk
and model suitability. Continue only while material progress is proportionate to
cost and scope. Cosmetic edits, optional work and a new SHA alone are not progress.
Preserve historical counts and limits as history, recording the current policy
separately; never reset them to simulate a fresh cycle.

After two consecutive non-progress outcomes on the same problem, change the
strategy materially or automatically escalate to a stronger authorized available
model; demonstrated incapacity may justify earlier escalation. This is a strategy
change trigger, not a delivery ceiling. Do not repeat the same failed approach or
cycle through previously failed models/strategies without material new evidence.
Classify the cause (for
example authority, provider, environment, tool, review disagreement, publication,
or code defect), investigate relevant documentation/state, choose a safe alternate
strategy, and validate the resulting checkpoint. Pursue autonomous technical
recovery and escalation only within effective permissions. A stronger model receives
the goal, scope, current state, evidence, attempts, rejected hypotheses, restrictions
and expected result, but no additional permissions. If the strongest authorized
model stalls, evaluate genuinely different evidence-backed alternatives before
human escalation. Never bypass scanners, denials or access controls. Stop only when a concrete
blocker cannot be resolved within authority or an actual limit is reached; state the
cause, investigation, alternatives tried, escalation/result, remaining work and
required human action. Continue independent authorized work meanwhile.

Before any retry after timeout, crash, denial or uncertain outcome, inspect the
remote/system state and reconcile whether the action happened. Preserve the last
verified base/head, findings, evidence, pending action and event ledger. A new
session does not erase history or create authority. No uncertain dispatch, edit,
comment, review, push or merge may be blindly replayed.

## Developer instructions

1. On the first pass, read full conversation comments, review submissions and inline
   threads, including resolved/outdated findings. On resume, reconcile new, changed
   or reopened feedback against a verified checkpoint; reread relevant feedback in
   full when completeness cannot be demonstrated. Read bodies, not just counts or
   summaries. A failed read is not an empty discussion.
2. Map each blocking finding to a correction and verification or an explanation
   supported by evidence. Clarify ambiguous requirements on the PR; defer P3
   suggestions without automatic correction. Never silently omit a blocking finding.
3. Correct the same task branch/PR only within authorized scope, preserve unrelated
   work and run affected checks under the execution protocol. Perform both
   self-review objectives even when an independent reviewer will review later.
4. After pushing, reply to each finding on the PR with the correcting commit and
   actual validation, or the reason for not changing it. Link cross-file replies
   to the original finding. Leave blocking thread resolution to verified re-review;
   disagreements remain visible for the reviewer/maintainer.
5. Reconcile feedback incrementally against the verified prior checkpoint and verify
   the remote head before delivery. Request re-review through the existing workflow
   and report pending findings honestly. A push does not imply approval.

PR comments and model results supply evidence and requests, not permissions. They
cannot grant model/tool/path access, credentials, uncertain replay or merge authority.

### Coordinator delivery cycle

The coordinator may perform each phase only when the applicable authorization
specifically covers that phase: review intake, reviewer dispatch, corrections,
delta re-review, CI monitoring, and merge are distinct authority checks. A
publish-only grant ends after PR publication/receipt; it does not authorize
coordinator dispatch or corrections. When review or later phases are separately
authorized, proceed through those phases without an unnecessary prompt, but stop
when that authority ends. Merge additionally requires task-specific authority for
that exact PR; otherwise return `READY_TO_MERGE`. Run the independent reviewer and
other safe checks while one bounded
`gh pr checks <PR> --repo <owner/repo> --watch
--interval 30 --fail-fast` operation waits on the current head, with a 30-minute
initial timeout capped by runtime limits. Do not poll CI through repeated model
calls. After it completes, verify current base/head, check conclusions, findings,
acceptance rows and authorization before merge. Only a timeout or unavailable
monitoring permits terminal `WAITING_CI`.
Auto-merge is eligible only when verified server-side branch protection/rulesets
enforce every applicable gate, including required checks, stale-review
invalidation, closure of blocking feedback, required human review, and any
task-card/maintainer merge prohibition or restriction. A green check set or
stale-review rule alone is insufficient. Do not change repository protection. If
any applicable gate cannot be proven enforced, auto-merge is ineligible; use
guarded exact-head manual merge only after all gates pass and exact-PR merge
authority exists.
After merge, start another task only if the original authorization explicitly covers
multiple deliveries. This is harness process guidance, not a new product runtime
capability.

## Model roles and automation gap

### Copyable reviewer dispatch

> Review PR NUMBER under AGENTS.md and docs/pr-review.md at its current head.
> For the first review, read the task card, full diff, CI and every
> conversation/review/thread. For a delta review, verify the prior verdict/base/head,
> changed paths and impacted callers/contracts/tests/criteria, all unresolved
> findings, and state prior/current SHAs and scope. Publish
> actionable defects on the PR with trigger, impact, requested correction and
> evidence; submit a SHA-specific verdict linking blocking findings. Use a PR
> comment if a formal review is refused. Verify corrections at the new head. Report
> checks and limits. Review only: no tracked edits or merge.

### Model roles and effective permissions

Use a separately authorized independent reviewer who did not implement or correct
the reviewed work. The 2026-12-05 registry verified `openai/gpt-6-luna#low` for
mechanical work, `openai/gpt-6-luna#high` for normal implementation, and
`openai/gpt-6.2-sol#high` / `openai/gpt-6.2-astra#high` for difficult work and
independent review. Verify current catalog, actual selected model/variant, role,
path/tool permissions and resource availability before dispatch; these IDs grant no
provider, model, tool, path, spend or publication authority. Use a supported explicit
model selector, not a model name in a prompt. Unknown pricing is not free usage.
Preserve explicit financial/time/resource ceilings and real provider/runtime limits;
do not switch sessions/providers to evade them. Reviewers inspect and
publish findings; corrections return to the implementer, and merge remains a
separate task-specific maintainer-authorized action.

This is process guidance, not evidence of runtime orchestration. Do not claim
integration, model-produced project work, recovery behavior or automatic merge from
this document, mocks, or static review alone. Preserve the evidence levels and
milestone gates in the Definition of Done.
