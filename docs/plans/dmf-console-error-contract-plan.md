---
status: draft
date: 2026-12-28
tracking_issue: https://github.com/dmfdeploy/dmfdeploy/issues/611
---

# The smallest slice of the outcome and error contract for v0.1-polish

This plan finds the part of the outcome and error contract (#611) that the
`v0.1-polish` milestone needs. It names what can wait for a later milestone.

## Claims about today's code

Commit read: dmf-cms `4cc43560691e` (release 0.45.1), frontend under
`frontend/src/`. The issue cites an older commit (`f3d374b`); several of its
lines have moved or changed. "read" means the lines were read. "grep" means a
count from a search that excludes tests.

| Row | Claim | Where | Verified |
|---|-------|-------|----------|
| 1 | `apiCall` parses the body as JSON before it checks the status. A non-JSON error body throws a parse error and never an `APIError`. | `api/client.ts:24-26` | read |
| 2 | `apiCall` sets no timeout and creates no cancel signal, and no hook in `api/hooks.ts` passes one. A caller could, because `options` is spread into `fetch`. | `api/client.ts:12-18` | read, grep `AbortSignal\|timeout` in `api/`: 0; grep `signal` in `api/hooks.ts`: 2, both in comments (`252`, `610`) |
| 3 | `APIError` carries `status`, `body` (a string) and `message`. It has no kind and no "request was sent" flag. | `api/client.ts:1-10` | read |
| 4 | `App.tsx` redirects to `/auth/login` on any `/api/me` error when no user is held. A 5xx or a network error counts as signed out. | `App.tsx:55-65` | read |
| 5 | With a user already held, a later 401 does not redirect, because the user check comes first (#343 stays open). | `App.tsx:59-64` | read |
| 6 | The default retries every failed read once, with no rule by status (`retry: 1`). Four reads turn retry off: `useCurrentUser` (`/api/me`), `usePlatformTrust`, `useAdminHealth` and `useAdminUsers`. One sets it explicitly: `useInstanceTopology`, `retry: 1` with a 300 ms delay. | `main.tsx:11`; `api/hooks.ts:61`, `71`, `234`, `242`, `599` | read |
| 7 | Administration page: a failed invitation goes only to `console.error`. | `pages/Admin.tsx:123-131` | read |
| 8 | Finalise: a failed permanent delete goes only to `console.error`. | `frontend/src/pages/MediaWorkloads/stages/FinaliseStage.tsx:350-353` | read |
| 9 | Topbar: "View as" and "Reset" call `mutate` with no error handler. The menu closes at once. | `components/Topbar.tsx:301,350` | read, grep `setViewAs\.\|clearViewAs\.`: 2 |
| 10 | Settings: the enrollment link copy does not wait for or check the clipboard write, and shows no confirmation. The setup-request copy in the same file does wait and shows an error. | `pages/Settings.tsx:60-62` (setup-request copy: `77-83`) | read |
| 11 | Settings already separates a 401 from other `/api/me` failures. | `pages/Settings.tsx:37` | read |
| 12 | The bell summary returns "N firing" before it looks at `stale` (line 30). The panel shows the retained firing alerts as a list (`142-143`) before it reaches its stale texts (`154-159`), so retained firing alerts are not labelled stale in the panel either. | `components/NotificationBell.tsx:30,142-143,154-159` | read |
| 13 | `classifyWorkspaceHealth` already computes `stale` from `settleQuery`. | `lib/workspaceHealth.ts:30-50` | read |
| 14 | A shared helper `settleQuery` already makes a failed refetch win over retained data. 26 files use it (25 consumers and the helper). | `lib/queryState.ts` | read, `grep -rlE settleQuery frontend/src \| grep -v __tests__`: 26 |
| 15 | A failed operation clears its tracker after 3 seconds (error) or 1 to 3 seconds (terminal), in two near-copies. | `frontend/src/pages/Catalog/index.tsx:596-620`, `frontend/src/pages/MediaWorkloads/stages/JobProgress.tsx:139-160` | read |
| 16 | Provision clears the tracker on a terminal state, then records the deploy outcome through `markDeployOutcome`. The older closed issue #408 may be partly addressed. | `frontend/src/pages/MediaWorkloads/stages/ProvisionStage.tsx:263-269` | read only |
| 17 | `ReasonConfirm` no longer says "nothing was changed" for every error. It calls `requestFailureText`, which says so only for a 4xx body without an `upstream` field. | `ReasonConfirm.tsx:197-203`, `lib/requestFailureText.ts:8-26` | read |
| 18 | The refusal text still says "Check your access" for any such 4xx, whatever the cause. | `lib/requestFailureText.ts:18-19` | read |
| 19 | The text "The desired state was not recorded" (#488) no longer exists in the frontend. A 503 now gets the "could not confirm" text. | grep `desired state was not recorded`: 0 | grep, live behaviour not run |
| 20 | `CreateWorkload` says "Check your access and the reason" for a refusal. | `CreateWorkload.tsx:1025` | read |
| 21 | The backend has no `response_model` and no custom exception handler. `docs_url=None` hides the docs page, but `openapi_url` is not set, so `/openapi.json` is still served. | `src/dmf_cms/main.py:3703-3706` | grep `response_model\|exception_handler`: 0; grep `openapi_url`: 0 |
| 22 | Backend error bodies: 217 `JSONResponse(` calls and about 140 `{"error": ...}` bodies. `detail=` appears 7 times, none as a FastAPI argument. No single error shape is declared. | `src/dmf_cms/main.py` | grep, counts approximate |
| 23 | The backend answers 401 as `{"error":"unauthorized"}` and 403 as `{"error":"forbidden"}`. | `main.py:312-326`, second gate `340-345` | read |
| 24 | `apiCall` uses the body's `error` field only as message text. `isConsoleRefusal` reads `upstream`; `capacityRefusal` reads `error` and `kind`. No code reads `reason` from an error body. | `api/client.ts:30`, `lib/requestFailureText.ts:12`, `lib/capacityRefusal.ts:33` | read |
| 25 | `/admin` shows an error line ending "Retrying automatically" for any failed health read, whatever the status, and polls every 30 seconds. A 403 gets the same line. The three routes `/admin` reads answer 403 `{"error":"forbidden"}` below the administrator role. | `pages/Admin.tsx:149-153`, `api/hooks.ts:229-236`; backend: `main.py:312-326` (`_require_min_role`: 401 without a session, 403 below the role, using the effective user, so an administrator under view-as gets 403 too), `main.py:4386-4393` (`/api/admin/health`), `main.py:4488-4495` and `4594-4601` (users, groups) | read only |
| 26 | The purge route refuses a missing confirmation with 400 `confirmation-required` and a wrong one with 422 `confirmation-mismatch`. The seven kinds have no place for either. | `main.py:6840`, `6846` | read |

**Places that call the API or handle its errors their own way: 12 places.**
All 36 reads and writes go through `apiCall` in `api/hooks.ts`, and the only
`fetch` is inside `apiCall`. Own error handling, outside the text helper:

1. `App.tsx:55` (redirect on any error).
2. `Admin.tsx:129` (`console.error`).
3. `FinaliseStage.tsx:352` (`console.error`).
4. `CreateWorkload.tsx:363,366` (`console.error`, own refusal mapping).
5. `JobsLane.tsx:269` (`console.error`).
6. `Catalog/index.tsx:604` (`console.error` and 3-second clear).
7. `JobProgress.tsx:145` (3-second clear).
8. `Topbar.tsx:301,350` (no handler; 2 sites).
9. `Settings.tsx:37,60,56,73` (401 test, clipboard, raw `err.message` at 56 and 73).
10. `ApprovalSessionCard.tsx:88` (shows `err.message` unless 404).
11. `lib/capacityRefusal.ts:32` (parses `body` itself).
12. `hooks.ts:260,579` (throws its own 503; catches 404).

## Standard parts considered

- **TanStack Query (already used).** Its `retry` function can skip 401, 403
  and 404, and `QueryCache` or `MutationCache` `onError` can run one global
  handler. This fits the 403 and the redirect rules. It does not tell the
  operator anything, so it needs a typed error to read. Use it.
- **`AbortSignal.timeout` with `AbortSignal.any`.** Platform parts, no
  library. A timeout error is named `TimeoutError`, so `apiCall` can map it
  to a `timeout` kind with no extra code. Fits. Use it.
- **RFC 9457 problem details on the backend.** A standard JSON body
  (`type`, `title`, `status`, `detail`). FastAPI does not produce it, so one
  exception handler is needed, and 140 bodies would have to change or be
  wrapped. It fits as the target format. It does not fit the milestone: the
  client tells the kinds of an error reply apart by its status and whether
  its JSON body names an `upstream` (claims 3 and 24).
- **A client generated from the API description.** It gives typed errors
  only when each route declares its error responses, so it depends on the
  response models issue (#1050). Not now.

## Decided on 2026-12-28

1. **Eight failure kinds:** `unauthenticated`, `forbidden`, `not-found`,
   `conflict`, `invalid`, `server`, `network`, `timeout`. Decided as seven
   kinds by the maintainer, extended to eight after review: routine 400 and
   422 refusals, such as purge's confirmation checks (claim 26), had no kind.
   `invalid` covers 400, 413, 415 and 422. The status alone does not show
   that the console refused the request: an error reply whose body is a
   JSON object with an `upstream` field, which the console passed through
   from a service it calls, is `server` whatever its status. The text says "nothing was changed" only for a 4xx
   `forbidden`, `invalid`, `not-found` or `conflict` reply whose body is a
   JSON object without an `upstream` field. An `unauthenticated` reply says
   the session ended and asks the person to check whether the action ran.
   Every other failure says the outcome is unknown. `timeout` and `network`
   stay apart: a timeout on a write means "outcome unknown."
2. **The backend's error body does not change now.** The client tells the
   kinds of an error reply apart by its status and whether its JSON body
   names an `upstream` (claim 24). Changing 140 bodies is a backend
   migration that no milestone defect needs.
3. **One error model with the response models issue (#1050):** that issue declares an `ErrorBody` model once, with the fields the client reads today (`error`, `kind`, `upstream`), and this slice adds no second body shape.
4. **The two older closed issues, #408 and #428:** write the two tests the
   issues ask for first, run them against current code, then decide. Claim 16
   shows Provision may already keep its outcome.
5. **The shared confirm dialog issue (#612) leaves the milestone.** Its
   honest-outcome part is its error copy: "nothing was changed" only for the
   console's own refusal, and otherwise the session-ended or "outcome
   unknown" text, as decision 1 defines them. This slice does that in pull request 1, with the text by
   kind and body in `requestFailureText`, which `ReasonConfirm` calls
   (`ReasonConfirm.tsx:197-203`). The rest of #612 keeps its own issue.
6. **The slice is about 250 lines in three pull requests.**

## The smallest slice for the milestone

What an operator sees that is untrue today, and the fewest changes that stop it:

| Operator sees | Change | Size |
|---------------|--------|------|
| Signed out after a server error or lost connection (#611) | `apiCall` checks status first, reads the body as text, and throws an `APIError` with `kind` and `dispatched`. It adds a timeout. `App.tsx` redirects only on `unauthenticated`. | 2 files, about 70 lines plus tests |
| An action fails and nothing appears (#611) | One small `ActionOutcome` component: stays until dismissed on failure, uses `role="status"`, takes the typed error, and reuses `requestFailureText`. Use it in the administration page, Finalise purge, Topbar view-as and Settings: the enrollment link copy. | 1 new file about 60 lines, 4 files about 15 lines each |
| "Check your access" for a cause that is not access (#488) | Move the text choice into `requestFailureText`, keyed on `kind`: "check your access" only for `forbidden`. A 4xx that is not 403 and is the console's own refusal (decision 1) follows its kind: `invalid` says the console refused the request as sent, and `not-found` and `conflict` keep their own text. | 1 file, about 25 lines |
| "N firing" shown as if current (#611) | `summaryText` checks `stale` first and says "last-known." The panel list (claim 12) gets a "last-known" line before it when `stale` is true. | 1 file, about 12 lines |
| A 403 on `/admin` labelled "Retrying automatically" (#611) | `Admin.tsx` shows a permission line for `forbidden`, and `useAdminHealth` stops its interval on it. | 2 files, about 15 lines |
| A signed-out session that stays on screen after a 401 on refetch (#343) | Covered by the first row: `App.tsx` reacts to an `unauthenticated` error even when a user is held. | in the first row |

The failed-job clearing (#408, #428) waits for the two tests (decision 4).
Total: about 7 files changed, 1 added, about 250 lines with tests, in 3 pull
requests. The recount narrowed the 403 item to `/admin` and dropped the
JobsLane and turned-off button items: claims 14 and 25 show no gap there today.

## What moves to a later milestone

Four future issues, written as their titles:

- dmf-cms: one outcome component for tracked operations, replacing the two
  3-second timers in `Catalog/index.tsx` and `JobProgress.tsx`.
- dmf-cms: a shared last-known label with age for retained data in the
  bell and Monitoring.
- dmf-cms: live-region announcements for outcome and staleness banners,
  after the UI invariant harness (#609).
- dmf-cms: one backend error body and a generated client, with the response
  models issue (#1050).

## Order of pull requests

1. **Typed `apiCall`, redirect rule, text by kind** (about 130 lines with
   tests). Tests:
   - A 500 on `/api/me` does not redirect. A 401 from the console does, and
     a 401 whose body names an `upstream` does not.
   - A refetch 401 from the console with a held user redirects (#343).
   - A non-JSON 502 gives `kind: server`.
   - A stalled request ends in `timeout`.
   - A 503 does not say "check your access" (#488).
   - A `network` error on a write says the outcome is unknown.
   - A failure after the request was sent renders "nothing was changed" in
     `ReasonConfirm` only for the console's own refusal (decision 1).
   - A purge 400 `confirmation-required` and 422 `confirmation-mismatch`,
     each a JSON body without `upstream`, give `kind: invalid`, and the text
     says nothing was changed.
   - A 400 whose JSON body names an `upstream` gives `kind: server`, and on
     a write the text says the outcome is unknown. Both are asserted.
2. **`ActionOutcome` and the four silent failures** (about 120 lines). Tests:
   a rejected invitation, purge, view-as and clipboard write each render the
   outcome and keep it until dismissed. Axe check on the component.
3. **Bell, `/admin` 403, and the #408 and #428 tests** (about 70 lines plus any
   fix the tests need). Tests: a failed health read with retained alerts reads
   "last-known" in the summary and before the panel list; a 403 on `/admin`
   shows a permission line and stops polling; a failed outcome is still
   visible after 10 seconds in Provision and Finalise.

Pull request 1 is the thinnest end to end. Each is one review.

## Not checked

- No test, build, or lint run. The code was read only.
- Live behaviour of #488, #408, #428 and #343 on a running console.
- The 403 behaviour of `/media-workloads`.
- Whether the frontend hides `/admin` by role (`ProtectedRoute` was not read).
- Backend error counts are line counts and say nothing about shape.
- Discussions or ADRs on error handling: a search of the umbrella `docs/`
  found no ADR on console errors or response models. The response models
  issue (#1050) has no milestone.
