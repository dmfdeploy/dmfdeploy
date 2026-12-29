---
status: active
date: 2026-12-28
tracking_issue: https://github.com/dmfdeploy/dmfdeploy/issues/311
---

# The smallest safe recovery from a failed rollback that blocks the facility

This plan finds the smallest change that gives an operator a sanctioned, audited way out of a blocked facility (#311), so the milestone `v0.1-polish` can close. It names what can wait.

## 1. Claims about today's behaviour

| Row | Claim | Repo | File:line | How verified |
|---|---|---|---|---|
| 1 | The operation store lives in memory only. A console restart empties it. | dmf-cms | `src/dmf_cms/operations.py:263-270`, `main.py:1327` | Read |
| 2 | Three states count as dirty: `failed_rollback_required`, `rollback_incomplete`, `run_status_unknown`. They end a run but still block. | dmf-cms | `operations.py:99-116`, `main.py:994-996` | Read |
| 3 | A dirty operation is deleted once it is 3600 s past its last update, so the block is not permanent: it ends after about an hour or at a restart. The delete is lazy: it runs at the next store call (any create, find or list), and no timer runs it. An operator who waits an hour must make one more console request for the block to go; the teardown attempt itself is that request, so retrying after the hour works. (The issue says "permanently.") | dmf-cms | `operations.py:581-592`, `main.py:1327`; the design says the same: [the run-guard plan, "advisory block expires with the console op TTL"](https://github.com/dmfdeploy/dmfdeploy/blob/34672e2f2dfb107e4a9530fc541a3571e81e4b27/docs/archive/plans/DMF%20L3%20Run%20Preflight%20and%20Rollback%20Plan%202026-07-16.md) | Read |
| 4 | Any dirty operation blocks every new deploy, teardown and rollback, except the rollbacks claim 5 names, on every target. The same check also blocks a finalise-purge (`main.py:979`, `7033-7060`), and it also runs for async deploy and rollback (`5612-5625`, `6106-6115`, `6200-6210`). | dmf-cms | `main.py:874-997`; refusals at `5765`, `5920-5933`, `6025-6033` | Read |
| 5 | Only a rollback has exemptions: the deploy it recovers, and a retry of the same rollback. | dmf-cms | `main.py:981-993` | Read |
| 6 | The 409 body holds `error: facility-busy`, `advisory: true`, `blocking_operation` and `request_id`. It has no sentence for the operator and no way out. | dmf-cms | `main.py:5920-5933` | Read |
| 7 | For a console refusal the UI shows one fixed text. It says the request did not go through, that nothing was changed, and to check access. The Finalise step passes no own text. | dmf-cms | `frontend/src/lib/requestFailureText.ts:18-26`, `components/ReasonConfirm.tsx:197-203`, `pages/MediaWorkloads/stages/FinaliseStage.tsx:743` | Read |
| 8 | The UI never calls `/api/runs/...`. Rollback and verify-drain exist only as API routes. | dmf-cms | `frontend/src` (no match for `api/runs`), `main.py:6061`, `6247` | Searched |
| 9 | A newly dispatched manual rollback creates a new operation. It never edits the original dirty operation. A request can instead reattach to an active rollback of the same run (async: `find_active` and `get_or_create`, `main.py:6095-6133`), and the sync path can return an already-active job without creating an operation (`6150-6195`). The sync branch also makes a new operation when it dispatches (`6229-6236`). | dmf-cms | `main.py:6061-6244`, `operations.py:343-364` (`find_active`), `366-421` (`get_or_create`) | Read |
| 10 | A rollback finishes clean only with AWX status `successful` and marker `rollback_complete`. Otherwise it ends `rollback_incomplete`: `rollback-outcome-unverified` when no marker is found, else `rollback-incomplete:<token> <kv>`. | dmf-cms | `main.py:2761-2795` | Read |
| 11 | The drain check starts only when AWX status is `successful` and the marker is `rollback_incomplete` with `surfaces=monitoring` alone. | dmf-cms | `main.py:2788`, `drain.py:95-110` | Read |
| 12 | `verify-drain` accepts only `rollback_incomplete` with detail `monitoring-drain-pending`. The route does not check the AWX status itself. Only the drain code writes that detail. | dmf-cms | `main.py:6247-6319`, `2216-2223` | Read |
| 13 | Every path of the rollback play ends in a failed task: the terminal step ends with an unconditional `fail`, and a refusal or failure before it fails and is re-raised. So AWX should report the job `failed` (claim 14). At the terminal step the verdict function returns `rollback_incomplete` and lists `monitoring` on every input. The token `rollback_complete` cannot be produced. | dmf-runbooks | `roles/l3_run_guard/tasks/rollback_terminal.yml:19-21,73-82`, `rollback.yml:111-136` (the rescue re-raises), `roles/l3_run_guard/filter_plugins/l3_budget.py:1200-1226` | Read |
| 14 | By the code, with one step only a run can show: the play ends in a failed task (claim 13), so AWX should report the job `failed`; the drain check needs `successful` (`drain.py:106`, gated at `main.py:2788-2791`), so it never starts and `verify-drain` is never eligible. The chain inside both repos holds. That AWX reports `failed` for a play ending in a `fail` task is not shown by any code here. | both | as in claims 11 and 13; `tests/test_drain.py:70` uses status `successful` | Read; the AWX step is inferred and was not run |
| 15 | The only code that moves dirty operations out of the dirty set is the verified-drain path. | dmf-cms | `main.py:2135-2214` | Searched all `update(` sites |
| 16 | A direct launch of a lifecycle template is refused `409 use-catalog-endpoint`. | dmf-cms | `main.py:4151-4157` | Read |
| 17 | A teardown that fails after it started ends `run_failed`, which is not dirty, so a retry is not blocked by that operation. (Whether the teardown failure after a cold wake (#424) ends this way was not shown by the code; the issue reports a clean retry the next day.) | dmf-cms | `main.py:2833-2838` | Read |
| 18 | No acknowledge or clear route exists. Routes under `/api/runs` are `rollback` and `verify-drain` only. | dmf-cms | `main.py:6061`, `6247` | Searched |
| 19 | Every console write that starts AWX work (deploy, teardown, launch, rollback, switch-source, purge), and verify-drain, already emits one audit line: actor, role, request id, mandatory reason, outcome. The audit line goes to the `dmf_cms.audit` logger (`main.py:198,1251`); the Activity History reads it back with a Loki range query (`audit_events.py:1207`). Whether the record outlives a restart depends on the log pipeline and its retention, which were not checked. Actions missing from its class table are dropped. `rollback` and `verify-drain` are excluded from the lane today. | dmf-cms | `main.py:1111-1251`, `351-378`, `audit_events.py:667-676,701-706` | Read |
| 20 | Roles run viewer, operator, engineer, administrator. Rollback and verify-drain need operator. | dmf-cms | `security.py:21`, `main.py:6061-6070` | Read |
| 21 | The recovery runbook calls the gap open, names a console restart as the way out, and omits the one-hour expiry. It also says "permanently blocked" (line 280). | dmf-runbooks | `docs/runbooks/media-path-recovery.md:277-318` | Read |

| State | Written by | Blocks what | Cleared by |
|---|---|---|---|
| `waking`, `launching`, `launched`, `running` | Dispatch and watcher | New deploy, teardown, rollback | The watcher reaching a final state |
| `run_complete` | Watcher (job finished well); drain verification | Nothing | Time (3600 s) |
| `run_failed` | Watcher (never started, teardown failed, deploy refused before it changed anything); the purge path (`main.py:2739-2743`, `2750`); drain verification for the run's deploy and superseded rollbacks | Nothing | Time |
| `error` | Dispatch (including a refused `facility-busy`) | Nothing | Time |
| `failed_rollback_required` | Watcher, deploy failed after it started (`main.py:2825-2826`) | Everything except the rollback of its own run | 3600 s, console restart, verified drain of its run |
| `rollback_incomplete` | Rollback watcher (`2766-2795`) or give-up path (`2332`) | Everything except a retry of the same rollback | Same as the row before |
| `run_status_unknown` | Watcher gave up on a started deploy, teardown or purge (`2332`, `2733-2735`) | Everything; a deploy in this state is exempt only for the rollback of its own run (`main.py:983-985`), a teardown or purge is not | Same as the rows before (no drain path for teardown) |

Commits read (read only): dmf-cms `4cc43560691e` (release 0.45.1), dmf-runbooks `c669972c2dd2`. Paths are repo-relative.

## 2. What the operator meets today

1. A deploy job fails after it started. The line shows "Rollback required." The console starts a rollback by itself while `auto_rollback` is on; it defaults to on (`settings.py:397`, env `DMF_CONSOLE_L3_AUTO_ROLLBACK` at `612`, gate described at `main.py:2930-2932`).
2. The rollback fails or ends without a marker. The line shows "Rollback incomplete." The deploy operation stays `failed_rollback_required`.
3. The operator starts a teardown in Finalise. The API answers `409 {"error":"facility-busy","advisory":true,"blocking_operation":{...}}`. The panel shows the fixed text of claim 7.
4. Someone with API access posts `/api/runs/<run_id>/rollback`. On the async path (autoscale on) it answers 202 and makes a new operation (`main.py:6136`); the sync path answers 200 with a job id and also makes one. It ends `rollback_incomplete` again.
5. Teardown again: the same 409 and the same text.
6. A direct launch of the finalise template answers `409` with `error: use-catalog-endpoint`, `catalog_key` and `request_id` (`main.py:4155`). No text is shown, and the UI does not offer it.
7. `verify-drain` answers `409 not-eligible`, because the detail it needs is never written (claims 12 and 14).
8. Ways out that exist: wait up to one hour, or restart the console. Neither is in the console UI: no non-test match for `facility-busy` or the expiry in `frontend/src`, and none in the 409 body. A restart also drops every other operation and its watcher.

## 3. Options

| | Changes | Repo and size | Risk | Stays untrue after it |
|---|---|---|---|---|
| (a) Administrator acknowledge | New route to acknowledge one dirty operation by its id. It takes a reason and writes an audit line. It sets the operation to `run_failed` with `detail=operator-acknowledged`. It refuses an operation that is not dirty or whose AWX job is not finished. | dmf-cms. S backend, S-M frontend | Low to medium. It lifts an advisory block, and the launcher's lock and snapshot checks still apply. | The facility may still hold leftovers. Nothing in the console proves it is clean. The record says an administrator chose to go on. |
| (b) Let drain verification clear it | Accept a failed AWX status when the marker says `rollback_incomplete` with `surfaces=monitoring`, so the existing drain check runs. | dmf-cms. S | Medium. The drain check has no live-run evidence in these repos. | A rollback with no marker (the live case in #311), a helm or NetBox leftover, a lost watcher, a deploy or teardown in `run_status_unknown`. The check reads only monitoring. |
| (c) Rollback ends clean | Play ends `successful` when helm and NetBox readbacks are clean, still emitting `rollback_incomplete surfaces=monitoring`. The console then verifies the drain alone. A true `rollback_complete` needs a monitoring read the play does not have (large). | dmf-runbooks (M, with its release path: tag, mirror, AWX pin) plus dmf-cms tests | Medium. It changes what AWX status means for rollback. Tests now assert the failure. | Every rollback that really fails, and every console that lost the operation. |
| (d) Truthful text, documented manual way out | The 409 carries a sentence: what blocks, until when, how to leave. The runbook is corrected: one hour or a restart. | dmf-cms S, dmf-runbooks S (docs) | Low. | The operator still waits or restarts and loses all operation history. No audited choice. |
| (e) Teardown may pass a dirty block on its own target | `_facility_busy_check` stops blocking a teardown of the same catalog key as the dirty operation. | dmf-cms. S | Medium. A `run_status_unknown` deploy may still be running. | Deploy stays blocked. The act is audited only as a teardown. Redesigns an advisory rule. |

What the operator must have checked before the block is lifted, and what goes wrong if the facility is not clean:

- (a) and (e): the AWX job of each blocking operation is finished (the console checks this for (a)); the marker's dirty surfaces in the operation's detail were read (`helm`, `netbox`, `monitoring`); the facility lock is released (a lock-and-snapshot read in the cluster, as in the recovery runbook). If leftovers remain, a new deploy can collide with old helm releases or NetBox records, count capacity twice, or leave monitoring targets pointing at gone services. The launcher refuses some of this; the rest shows up as a second failed deploy.
- (b) and (c): helm and NetBox readbacks clean (the marker says so) and the monitoring check passes. If the marker or check is wrong, the console records a clean rollback that is not, and the operator sees no warning at all. This is the worst failure, because the record is false.
- (d): the operator decides alone, without a record. A restart during a live run drops that run's watcher, so its outcome is never recorded.

## 4. Standard part first

Reused unchanged: the `ReasonConfirm` panel (arm, mandatory reason, shown error); `_require_min_role` and `_require_reason`; `_audit_awx_write` and its log line (claim 19); the Activity History reader; the operation store and its `update`; the `Operation` JSON the 409 already carries.

New for (a): one route; a small helper that resolves one operation; a class entry for the new action in `audit_events.py` and a label in `frontend/src/lib/auditEventsState.ts` (otherwise the Activity lane drops it). The completeness guard `tests/test_audit_events_outcome_completeness.py` checks outcome tokens of deploy, teardown and rollback only, so it may not cover a new action; it was not run. Also new: one sentence in the 409 body, one mutation hook and an administrator-only panel in Finalise, and a corrected runbook section. No new store, table, log pipeline, role, or endpoint family.

## 5. Smallest slice for the milestone

Decided on 2026-12-28: (a) plus (d), console only, with the runbook text fixed in the same round. It is the only option that works for the case in #311 (no marker, failed job), needs no change to the runbook play or its release path, and writes the audit record the issue asks for ("who cleared it and why"). (b) and (c) fix a rare benign case but not the observed one.

Split for review: first the route and the 409 sentence (API, testable alone), then the panel.

## 6. Decided on 2026-12-28

1. An administrator-only acknowledge action, with a reason and an audit entry, lifts the block. An administrator's recorded word is enough for now. The automatic check that the facility is clean is later work, as its own issue.
2. It lifts the block for deploy too. The refusal text says to tear down first.
3. It is refused while the job still runs or cannot be read.
4. The word "permanently" is corrected on the issue (in a comment) and in the runbook: up to one hour at the next action, or a console restart.
5. #311 closes with this slice. The catalog-only refusal (`use-catalog-endpoint`) stays.

## 7. What moves later

One grouped future issue holds these items:

- The automatic check that the facility is clean before a block lifts.
- The rollback play change (end `successful` when helm and NetBox readbacks are clean) and the drain check after it, so the console verifies a failed rollback's drain.
- State across console restarts, or an advisory block that is no longer a lock (the issue's fifth point; large).
- A console button for rollback and drain verification (today they are API only).
- The break-glass question: whether an audited direct finalise exists (a Discussion first; the issue's fourth point).

## 8. Open points

Still open for the maintainer: the busy check also blocks a finalise-purge (claim 4). Should the acknowledge action say anything about purge? For example, does an acknowledged block let a purge through, and does the refusal text name it?

## 9. Order of pull requests

1. dmf-cms: route, 409 sentence, audit class. Tests (backend): an acknowledged dirty operation lets a teardown dispatch (the same call before the acknowledgement answers 409; on today's code the route is a 404); a viewer, operator or engineer, or a missing reason, is refused; an in-flight operation is refused. The audit line holds action, actor, reason, and outcome. The completeness guard still passes.
2. dmf-cms, Finalise panel. Frontend test: a `facility-busy` body shows the sentence and the blocking operation, and the text "Check your access" does not appear. Only an administrator sees the acknowledge panel. Success closes it and turns teardown on again. The test fails on today's code.
3. dmf-runbooks: correct `docs/runbooks/media-path-recovery.md` (one hour or restart, the new route). Test: the docs check passes. Merge after 1, so the route name is real.

The contract between console and runbooks is unchanged by this slice. The console reads a marker whose token is `rollback_complete` or `rollback_incomplete`, with `surfaces=<dirty list>`, and decides the state from the AWX status and that marker (claim 10).

## 10. Not checked

- No test, no program from the clones, no cluster read and no AWX call was run. Every claim is from reading code at the commits named in section 1.
- The central finding (claim 14) rests on one step only a run can show. That step is AWX reporting `failed` for a play that ends in a `fail` task.
- The live deploy that produced #311 was not read. Only the issue text and its comments were.
- The drain check was not run, and PromSD or Prometheus behaviour was not read.
- The audit reader's class table and the head of the completeness test were read. The rest of the audit tests, the log pipeline, and its retention were not.
- The umbrella ADRs were searched by name only.
- The issue where the console says "absent" while a job runs (#753) is related but separate. Whether a blocked facility triggers it was not checked.
- The frontend role check for the administrator-only panel was located (`frontend/src/lib/roles.ts`) but not read.
