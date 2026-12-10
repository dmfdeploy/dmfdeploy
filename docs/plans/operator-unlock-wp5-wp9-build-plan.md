---
status: active
date: 2026-11-18
tracking_issue: https://github.com/dmfdeploy/dmfdeploy/issues/864
---

# Build plan for the sandbox approval page and audit record (WP5 and WP9)
This plan now holds only its open part. The current design is in [the approval design](../architecture/operator-approval-design.md). The closed decisions, the design detail and the history moved to `docs/archive/plans/operator-unlock-wp5-wp9-build-plan-history.md`, word for word except two link paths that now work from the archive folder. The full plan before the cut is at <https://github.com/dmfdeploy/dmfdeploy/blob/8697e863ca19a4b68bde6465a2e53cc08f55c2b1/docs/plans/operator-unlock-wp5-wp9-build-plan.md>.

## Slices

| Slice | What it delivers | Done when | Depends on |
|---|---|---|---|
| E. Executor run | In dmf-init: the executor tier, with login, the per-session key, generate-root with the recovery keys, the recorded accessor, the drift checks, the scoped mint, the revokes, and the audit lines. It fixes what the first copy holds (decision 152). | WP5's sandbox-lane run and its injected-failure tests; the public tier's server side never holds the recovery keys in clear; the page refuses an executor key that isn't signed by the executor. | A, B, D |

## Slice D build order

### Pull requests

| PR | Repository | Delivers | Left off | Depends on |
|---|---|---|---|---|
| D12 | dmf-infra | Activation: the playbook `655-approval-service.yml`, imported after `650-dmf-cms.yml` (decision 166), with replicas and the slim image by digest through the cluster's registry. It adds `approval-page`, the launcher's signal file and a task that waits for the service's rollout. Where the install has a page name, it turns the console's value on and, unless an override is set, pins the released console (C1). The page listens on 8443, the internal listener on 8080 and the audit owner on 8081. The page's route starts with a limit of 20 connections per client address | Nothing. This is the switch | D1 to D11, D11a, D11b, D11c, D10a, D6a, D6b, D7a, D7c, D7d, D7e, D7f, D7g, D8's rebuild that calls the result route and passes the excluded list, D9a, D12a, D12b, R1, R2, C1 |
| D12c | dmf-infra | The approval service takes up a renewed page certificate without a playbook run (decision 167, open point 35). It's built before the first renewal of the page's certificate is due | Decided in its pull request | D12 |

### Gates, sizes and callers

| PR | Gates before it merges | Tests | Size | Callers and races |
|---|---|---|---|---|
| D12 | [G8](https://github.com/dmfdeploy/dmfdeploy/blob/8697e863ca19a4b68bde6465a2e53cc08f55c2b1/docs/plans/operator-unlock-wp5-wp9-build-plan.md#launcher-capability-signal-g8), whose contract is decided (decisions 121 and 122), device tests | The capability line and replicas change together; the console's tag with an override set (the override wins), with a page name and no override (the pin) and with no page name (no pin); the console's value on only with a page name; one second enrollment and one removal through the deployed console; a D12 checkout stops an older launcher (row 41); rows 55 to 58; rows 61, 63, 65 and 76, which need an environment; a read of the service's record of refused steps on the real cluster with D12b's command (decision 151); the playbook's place after `650-dmf-cms.yml` and the starting limit of 20, which cases 61 and 65 can change (decision 166) | In its pull request | See "Releases and launchers" |
| D12c | None | A renewed page certificate is in use without a playbook run (decision 167) | In its pull request | None |

## Three kinds of approval and three tools

This direction is not decided and builds nothing. It rests on a read of the
identity provider's source at version 2026.8.6, with no live test.

1. **Unsealing the secret store after a restart** uses an enrolled approval
   passkey and one tap. Only a key that a person's device releases can unseal,
   and a fresh sign-in releases none. A design check was made on 2026-12-10, and nothing is decided.
2. **A user confirms a sensitive action within their own role** through the identity provider's
   fresh passkey sign-in, with the bookkeeping in the console and no approval service or keys. The
   provider honours [`prompt=login`](https://github.com/goauthentik/authentik/blob/version/2026.8.6/authentik/providers/oauth2/views/authorize.py#L552-L560) and, above zero, [`max_age`](https://github.com/goauthentik/authentik/blob/version/2026.8.6/authentik/providers/oauth2/views/authorize.py#L535-L550). Its passkey stage can require
   [user verification](https://github.com/goauthentik/authentik/blob/version/2026.8.6/authentik/stages/authenticator_validate/models.py#L70-L83) on every run when it allows passkeys only, requires user verification, has no
   skip threshold and refuses a missing device. [Policy bindings](https://github.com/goauthentik/authentik/blob/version/2026.8.6/website/docs/add-secure-apps/bindings-overview/index.mdx) limit a flow or an application by group, and the provider writes [sign-in](https://github.com/goauthentik/authentik/blob/version/2026.8.6/authentik/events/signals.py#L58) and [authorisation](https://github.com/goauthentik/authentik/blob/version/2026.8.6/authentik/providers/oauth2/views/authorize.py#L673) events. It can't bind a specific action to the
   confirmation, and its [token](https://github.com/goauthentik/authentik/blob/version/2026.8.6/authentik/providers/oauth2/id_token.py#L101-L123) marks a passkey only for a passwordless passkey sign-in and never
   marks user verification. So the console holds the pending action, shows it, matches the
   confirmation to it on return, checks that it is fresh and belongs to this request, refuses a
   different user, checks the user's current role, consumes the pending action once, acts and writes
   its own record. The console's bookkeeping binds the action, with no signature. A second person's
   approval is a [paid preview feature](https://github.com/goauthentik/authentik/blob/version/2026.8.6/website/docs/add-secure-apps/access-requests/index.mdx) that grants application access, so it isn't planned.
3. **Install-level operations that need root authority in the secret store** belong to the executor, which paused on
   2026-12-10 because the checked design would place the unseal key in the cluster. They go with the proposed
   [high-security mode](https://github.com/dmfdeploy/dmfdeploy/discussions/1128).

Before any of this is built, each kind needs a design check and a size budget, and the plan names
the standard part before own code ([code principles](../CODE-PRINCIPLES.md)). Kind 2 also needs the console to verify the
sign-in token it receives. Today it doesn't: it reads userinfo and never checks the ID token or its
nonce ([#1131](https://github.com/dmfdeploy/dmfdeploy/issues/1131)).

## Open points

3. **The device results** listed in the device test section, before the
   sandbox rollout.
7. **The cross-device flow needs more research** (the operator, 2026-11-30).
   Today the page steers to the device that holds the passkey and refuses a
   result that doesn't report `platform`, and the lane accepts that a taken QR
   option lets a laptop see the PRF output for one approval (decision 104). An
   alternative would have to keep the PRF output on the device that holds the
   passkey, even when the person starts on a laptop. No such design is known
   yet. The investigation and its alternatives are in
   [Discussion #1056](https://github.com/orgs/dmfdeploy/discussions/1056).
   The finding on Chrome on the Mac (decision 105) is related, and it isn't
   part of that investigation.
8. **A first approval-gated operation for slice E to test.** The operator
   named a candidate on 2026-11-30, which is still to be decided: the permanent delete at the end of
   the media workload lifecycle. Slice E's planning answers first whether the
   catalogue holds operations of that kind, and what the approval then
   releases. Today the catalogue's entries are changes that the executor runs
   with a scoped token, which it can mint only with the recovery keys, and a
   workload's permanent delete is a console action that needs neither. A
   rotation of the recovery keys, offered as an operation after a removal, is
   decided when slice E is planned, and it is a candidate for the first
   approval-gated operation. Decision 81 stands: a removal itself rotates no
   keys.
11. **Two results that no route gives the page** (2026-11-30). The new device
    can't learn whether its enrollment committed, so the finished screen N4 of
    "The administrator's path" has no route. And after a refusal that follows a
    lost answer, the page can't tell whether the change was made; only
    the list at the start of a removal session shows the enrolled passkeys. The
    operator decides whether either needs a route, and if so which: an answer of
    an existing route, or the screens of the installer and the approving device
    alone. First half settled by decision 115: the new device learns the result,
    and by decision 124: the route is a call that reads the registry. Decisions
    135 and 136 fix the route's retained time and who may ask. D7c builds it.
    Second half open: the page
    after a refusal that follows a lost answer.
23. **No notice tells an administrator that a passkey was added or removed**
    (2026-12-01). The operator asked for this gap to be an open point on
    2026-12-01. At the time of writing, the audit record holds one entry for
    each enrollment and each removal. The audit owner's listener has two write
    routes for them and no route that reads. The record's reader isn't called by
    the service, so nothing shows those entries to an administrator. The
    console starts sessions and reads its own audit lane in its activity panel,
    and it shows no banner, message or other notice for a passkey change. The
    token revoker reads the record for token entries only. So no notice exists
    outside the approval page.

    NIST SP 800-63B-4 says, in section 4.1.2.1: "When an authenticator is
    added, the CSP SHALL notify the subscriber via a mechanism independent of
    the transaction binding the new authenticator, as described in Sec. 4.6."
    Section 4.6 says: "Events that require notification SHALL cause a
    notification to be sent to the notification addresses stored in the
    subscriber account." For removal, section 4.5 says: "The CSP SHOULD notify
    the subscriber when an authenticator is invalidated, as described in Sec.
    4.6." The OWASP Passkey Security Cheat Sheet, under "Credential
    Management", says: "Notify the user through an existing trusted channel
    when a passkey is added or removed."

    The options, with no decision:

    1. **A notice on the next console load.** The console would read the
       enrollment and removal entries, or a summary of them. The plan has no
       route that reads the audit record for the console, so it needs one
       (G5, G4). It adds a console read and a banner, and no field to the audit
       record. The console starts a later enrollment, so the administrator who
       started it sees the notice too.
    2. **A message through a channel the administrator already has.** It needs
       the plan to name the channel and where its address is stored, which the
       plan doesn't hold, and a rule for what a failed send does to the
       change. It adds one outbound message for each enrollment and removal, and
       may add an entry or a field for the send, which G5's field list doesn't
       hold.
    3. **Store the backup flags and warn when the backup state changes.** The
       registry stores no flag today, and the server decides nothing from the
       backup-state flag ("Registration and PRF evidence (G6)", "Backup
       flags"). It needs a field in the registry, which changes D7 and D7a,
       and a place to show the warning. It adds a stored flag, and an audit
       field only if the answer says so. It warns about a change in sync
       state, and doesn't by itself tell anyone that a passkey was added or
       removed.

    The plan adds no decision here. The operator's answer adds to the case
    table the check for the option it chooses. Open.
24. **A second approver for destructive operations** (2026-12-01). One passkey
    approves alone stays for the sandbox lane, and decision 14 of the operator
    unseal plan (`operator-unlock-tier2-plan.md`) stands. The operator named the
    managed and facility modes for a second approver, which is not built. ADR-0049
    holds the managed service mode as proposed reference text, and no plan or
    decision defines a facility mode. This point therefore reads both as lanes
    other than the sandbox lane. What a second approver is, and which operations
    count as destructive, are open. The plan adds no decision and no case row
    here. Open.
29. **Where "ask the person who runs the installation" points** (2026-12-03).
    The operator runs the installation, so the phrase may address the person who
    reads it. It stays in W12, W16 and W20, and in "After an unknown outcome",
    until the console shows the service's recent refused steps
    (dmfdeploy/dmfdeploy#1091). Then every row that holds the phrase points to that place, and
    the phrase goes. Decision 151 records the wait. The place isn't designed:
    the issue's first questions are the cheapest true place and whether the
    finer reasons of the passkey checks reach the service's record. Open.
30. **How an install made before slice E gets a real first copy** (2026-12-03).
    Decision 152 item 3 lets the installer's step seal test content until
    slice E fixes what the first copy holds. Every later copy of such an install
    is made from that content. The options: slice E replaces the copies of an
    install that exists, or such an install is made again. Slice E's plan
    answers it. Open.
31. **A lost answer of an earlier request at A2** (2026-12-03). Decision 152
    item 1 gives "Try again" to the last request only. A lost answer of the
    `begin`, of the second read of `credential` or of the first request still
    shows W21 with no button. Whether the page can say more there, or offer a
    way on, is open. The plan adds no decision and no case row here. Open.
35. **The service keeps the old certificate until its next start**
    (2026-12-08). The service reads its certificate files only at start
    (decision 167, item 3). cert-manager renews the page's certificate 30 days
    before it ends (`renewBefore` is `cert_manager_local_ca_renew_before`, 720
    hours) and writes the new one into the Secret. The running service keeps
    the old certificate, so a restart of the service or a run of
    `655-approval-service.yml` is needed inside those 30 days, or the page's
    certificate ends while the service still uses it. Row D12c makes the
    service take up a renewed certificate without a playbook run, and it's
    built before the first renewal is due. Until it's built, the restart after
    each renewal is a step for the administrator that decision 59 doesn't
    cover, and row D12b's docs name it. The operator accepted this risk on
    2026-12-08 (decision 167, item 3): row D12 keeps its order and doesn't
    wait for row D12c. The first renewal comes about 23 months after an
    install. If nobody restarts the service, the page stops being trusted
    when the old certificate ends, and approvals stop until a restart.
