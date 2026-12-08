---
status: active
date: 2026-11-18
tracking_issue: https://github.com/dmfdeploy/dmfdeploy/issues/864
---

# Build plan for the sandbox approval page and audit record (WP5 and WP9)

This plan turns WP5 (approval page and session) and WP9 (audit record) of the
[operator unseal plan](operator-unlock-tier2-plan.md) into a build order for the
sandbox lane. That plan holds decisions 1 to 48 and the properties each package
must meet. This plan adds the operator's decisions of 2026-11-17 and 2026-11-18, the design
properties that two reviews asked for, the residual risks, and the slices.

Everything in this plan applies to the **sandbox lane only**. Where it changes
one of decisions 1 to 48, a work package or an ADR, it says so.

## Decisions of 2026-11-17

The operator made these decisions in the session of 2026-11-17, after a scouting
report, a research report on private networks, a device test, and two reviews.

49. **No VPN in the sandbox lane.** A media engineer stands up a sandbox
    without a domain of their own and without installing VPN software on their
    devices.
50. **Two network modes, chosen at install.** dmf-init asks which mode the
    sandbox uses, and the approval page gets a fixed name in each. Every
    passkey binds to that name as its relying party ID.
    - **LAN or air-gapped.** The sandbox announces `dmf-<install-id>.local` on
      the LAN through DNS-SD and mDNS. It needs no public DNS, so it also works
      without internet. The name doesn't depend on the computer's IP address,
      so a passkey is expected to survive an address change. The rollout waits
      for a test that confirms it.
    - **Public, with a fixed IP.** For a VPS. The page is
      `unlock.<ip>.<wildcard-DNS-domain>`, a name from a public wildcard DNS
      service that maps a name to the IP it contains, and a fixed public IP is
      a requirement. Public mode uses the install's local CA, as LAN mode does
      (amended by decision 76). **If the
      IP is lost, the sandbox is lost**: the name changes, every passkey stops
      working, and the way back is a rebuild with new passkeys. The recovery
      package restores only and doesn't enroll a passkey (decision 79). dmf-init,
      the console and the sandbox documentation say this plainly, at install
      and before any change of hosting.
51. **A name-constrained private CA that the console and the page share**
    (amended by decisions 58 and 76). dmf-init creates the CA on the
    administrator's workstation at install. The CA may sign only the install's
    own names. The sandbox lane has one CA, which the console and the page
    share. Its key is in dmf-init's store for the env, in the recovery package,
    and, by decision 58, on the node, where the certificate manager renews
    both certificates. The original rule kept the key off the node; decision
    58 reverses that. Public mode uses the same CA (decision 76). Each
    administrator device either taps through the certificate warning or
    installs and trusts the CA once, at enrollment, from the workstation
    (decision 76; see "Trusting the certificate authority"). The CA install
    follows ADR-0040, whose local-CA tier already asks for a one-time CA
    install.
52. **A public page in public mode.** Public mode has no private network, so
    the page is reachable from the internet. This amends decision 18, the
    private-network limit in ADR-0052, and WP5's "reachable only on the private
    network", for public mode only, with the precautions in the public mode section.
    In LAN or air-gapped mode, those hold as written.
53. **Where the code lives.** The code lives in the dmf-init repository.
    dmf-infra deploys the service in the same early layer as the platform
    landing page (playbook 600), on the landing page's pattern, but not in its
    pod. During a restore, dmf-init runs the same code. No new repository is
    created.
54. **The restore certificate.** For a restore with the node gone, dmf-init
    issues a short-lived certificate for the page's name with the CA key from
    its store, or from the package copy of the CA key when the store is gone
    (amended by decision 58). The page answers under that name:
    - in LAN or air-gapped mode, from the workstation, which announces the
      `.local` name itself;
    - in public mode, from a replacement VPS that holds the same IP; dmf-init
      starts the page there first, then restores, with a certificate that it
      issues from the CA key in the package (decision 76). If the IP is gone,
      decision 50 applies.

    The CA key lets its holder impersonate the page. That is less than the
    package already gives its holder (the recovery keys and the seal key), but
    it outlives a key rotation, so the CA is reissued when the package or the
    workstation store is compromised (see "Trusting the certificate
    authority"). This applies in both modes, because each has a CA.
55. **Executor and revoker adjustments** (amended by decisions 83, 87 to 89,
    91 and 92; details left to the orchestrator):
    - A new install never attaches the `generate-root` policy to `ops-admin`,
      so the password and the recovery keys aren't a second path to a root
      token (decisions 91 and 93).
    - The executor doesn't use the generated root token for the change. It
      creates one scoped, use-limited orphan token that lives 15 minutes at
      most, and it revokes the generated root token before the first write
      (decision 83).
    - The standing revoker runs as a Deployment that scans every 60 seconds
      (decision 87). It also scans for tokens with the root policy whose
      accessor isn't recorded, and revokes them. This closes the one crash
      window that the operator unseal plan leaves open. It also revokes a
      break-glass root token on its next run, which is intended: in steady
      state, no root token outlives its approval. The installer's initial token
      is revoked at the end of the install, before the revoker starts
      (decision 90). The revoker reads the audit record through a read-only
      mount (decision 88). If it can't read the record, it treats no accessor
      as recorded, revokes every root-policy token older than the grace period,
      and raises an alert (decision 89). It measures the grace period from the token's creation
      time on the server (decision 92). Decisions 65 to 69 set the grace period
      and the scan.
    - These identities amend ADR-0051 rule 3. The executor may start a root
      token request and finish it only with recovery keys from an approved
      session. The revoker may list, look up, and revoke tokens by accessor.
      The amendment is accepted on RFC Discussion #907, with decisions 83, 91
      and 93 applied in dmfdeploy/dmfdeploy#944.
56. **Later, a public certificate.** A later option, outside this plan, lets an
    engineer with their own domain use a certificate from a public ACME
    certificate authority through their DNS, which removes the CA install.
    That is ADR-0040's own-domain tier.

## Decisions of 2026-11-18

The operator made these decisions after a review of this plan against the
sandbox lane's goal. They are final. The
[decision record](https://github.com/dmfdeploy/dmfdeploy/issues/864#issuecomment-6973603471)
has the full text.

**Certificates and names**

57. **Withdrawn by decision 74.** **Public mode uses a publicly trusted certificate** from an ACME issuer
    for its IP-based name. The private CA protects nothing there, and dropping
    it removes a device step. The page answers the ACME challenge path even
    while no approval is pending. This amends decisions 50 and 51 for public
    mode. It needs an amendment of ADR-0040, through an RFC first.
58. **One CA for the console and the page in the sandbox lane.** Each install
    has one name-constrained CA, and each device installs it once (amended by
    decision 76: a device that taps through installs nothing). Its key
    stays on the node, where the certificate manager renews both
    certificates, and a copy goes into the recovery package for the restore
    certificate (decision 54). This amends decision 51's "key off the node":
    the off-node key protected little where root on the node holds everything.
59. **The page certificate lasts as long as the CA.** A user-installed CA
    isn't held to the short lifetimes that browsers apply to public CAs, so
    renewal never becomes a recurring task.
60. **Click-through doesn't replace the CA install.** Browsers refuse passkeys
    on a page with a certificate error, as ADR-0040 records. A short test on
    the iPad confirms this for its browser. (Amended by decision 76 and
    corrected by decision 78: browsers built on WebKit accept passkeys after a
    tap-through.)
61. **Order.** The address-change test and the `.local` test on an
    Android-powered device run before slice C, because they can change its
    naming code. Slice A doesn't wait for them.
62. **Public text describes outside services by what they do** and leaves out
    their names. This update applies the rule.

**What the sandbox claims**

63. **Console login with the enrolled passkeys** comes later, outside WP5.
    Until then, console passkeys and approval passkeys stay separate.
64. **Losing every enrolled passkey, or the workstation together with the
    recovery passphrase, means a rebuild,** as losing the IP does in public
    mode. dmf-init says so at install.

**The ADR-0051 amendment (decision 55)**

65. **The callers of `ops-admin`'s generate-root policy move or retire**
    (amended by decisions 91 and 93: they retire outright). The
    credential rotation becomes a catalogue entry. The `dmf-env` temporary
    root helper retires on environments that run the executor. The role
    README's manual procedure points to a rebuild.
66. **A rebuild is the way back when the executor can't run,** in the sandbox
    lane. OpenBao's recovery mode repairs storage and gives no root token.
    Long-lived sites decide separately before they drop the policy from
    `ops-admin`.
67. **The identity verifier checks who holds each policy.** Across every
    enabled auth method and identity group, only the executor holds
    `generate-root`, and only the revoker holds the revoker's policy.
68. **The revoker's grace period is 5 minutes, and it scans every minute**
    (amended by decision 92: the server's creation time starts the grace period).
    The executor writes an intent entry before it finishes a root token
    request. The revoker revokes an unrecorded root token when no intent is
    open or the token is older than the grace period, so a token left by a
    crash lives 6 minutes at most.
69. **The installer's initial root token is the one exception** (amended by
    decision 90: every install step uses it) to the rule
    that no root token is created unless its audit record is written. It
    exists before the record. The installer revokes it and writes the
    record's first entry, which says so. (Slice B writes no entry: the first
    entry moves to slice D, where the executor's volume gets its first
    workload. See the [decision comment](https://github.com/dmfdeploy/dmfdeploy/issues/864#issuecomment-7012945072).
    Decision 97 moves the `install` entry on to slice E.)

**Slice A, the audit record**

70. **The record lives on a node volume that only the executor writes to.**
    The console reads it through the executor. (In slice D, the one process
    that writes the record is the audit owner, decision 99.)
71. **Retention is 13 months or 64 MiB,** whichever comes first. This covers a
    year of monthly check-ins.
72. **The failed-attempt counter lives on its own small volume,** owned by the
    public tier, so a compromised public tier can't reach the record.
73. **The approval service gets a slim second build target** in the dmf-init
    repository. The audit module uses only the standard library, so both
    images share it.

## Decisions of 2026-11-18, second set

These follow a device test of passkeys on pages with certificate errors, and a
review of a project-run name service. The
[decision record](https://github.com/dmfdeploy/dmfdeploy/issues/864#issuecomment-6976610389)
has the full text and the test results. Numbering continues from decision 73.

74. **Decision 57 is withdrawn.** A public certificate on a name under a public
    wildcard DNS service can't be relied on. The service's domain isn't on the
    Public Suffix List, so all its users share one certificate budget, which
    runs out. ADR-0040's archive recorded the same gap on 2026-06-08.
75. **The sandbox is an unsafe, ephemeral learning environment.** It
    demonstrates the approval workflow and protects nothing. The
    documentation, dmf-init and the console say so plainly.
76. **One local CA per install issues the certificates for the console and the
    page, in both modes.** A device either taps through the warning (browsers
    built on WebKit) or installs the CA once (browsers built on Chromium, and
    any browser that refuses). The documentation leads with the tap-through
    path. When the page gets the error "WebAuthn is not supported on sites
    with TLS certificate errors", it switches to guided CA install steps with a
    QR code. This amends decisions 50, 51, 58, and 60.
77. **Project-run sandbox names stay deferred.** The refined design, and the
    gates that must pass before anyone builds it, go into ADR-0040 through an
    RFC.
78. **ADR-0040's statement that tapping through a certificate warning can't
    work with passkeys is corrected.** It holds for browsers built on
    Chromium. Browsers built on WebKit allow it. The same RFC carries the
    correction.

## Decisions of 2026-11-18, third set

These follow a review of WP6, the per-passkey encrypted copy and enrollment,
against decision 75. The
[decision record](https://github.com/dmfdeploy/dmfdeploy/issues/864#issuecomment-6977341381)
has the full text. Numbering continues from decision 78. Long-lived sites keep
the WP6 text in the operator unseal plan as it stands.

79. **The recovery package restores, and that's all it does in the sandbox
    lane.** It doesn't enroll a passkey or approve an operation. Losing every
    passkey means a rebuild, as decision 64 says. This settles the conflict
    with decisions 32 and 45, and closes open point 2.
80. **One passkey finishes a sandbox install.** dmf-init and the console keep
    recommending a second passkey from a different sync account until one is
    enrolled. The page recommends, or warns, to enroll a second device. The
    documentation says that losing a lone passkey means a rebuild. This amends
    decision 26 for the sandbox lane.
81. **Removing a passkey deletes its credential and its copy, and rotates no
    keys, in the sandbox lane.** The removal record states the limit: the
    removed device has seen the recovery keys during earlier approvals. This
    amends decision 17 for the sandbox lane.

The design details are in the WP6 section of the operator unseal plan.

## Decisions of 2026-11-18, fourth set

Numbering continues from decision 81. The
[decision record](https://github.com/dmfdeploy/dmfdeploy/issues/864#issuecomment-6980461877)
has the full text.

82. **In LAN mode, only the approval page moves to `.local`.** The page is
    served at `dmf-<install-id>.local`. The console and the other apps keep
    the install's base domain. The install's local CA is constrained to that
    base domain and the page's name. Moving every app to `.local` stays out of
    slice C, because every route and OIDC redirect would change shape.

## Decisions of 2026-11-18, fifth set

These follow a scout of dmf-infra and dmf-env for the executor, the revoker, and
the catalogue. Numbering continues from decision 82. The
[decision record](https://github.com/dmfdeploy/dmfdeploy/issues/864#issuecomment-6985438079)
has decisions 83 to 92, and a
[later comment](https://github.com/dmfdeploy/dmfdeploy/issues/864#issuecomment-6985525581)
has decision 93.

83. **The executor mints a scoped, use-limited, short-lived token.** From the
    generated root token, it creates one orphan token with only the catalogue
    entry's pinned policy, a use limit equal to the number of requests that
    entry declares, and a lifetime of 15 minutes at most. It revokes the
    generated root token before the first write. OpenBao revokes the scoped
    token after its last use. This narrows the ADR-0051 amendment text.
84. **In slice B the executor is an identity only.** Its Kubernetes auth role,
    ServiceAccount, policy, and network rule exist, with no workload, because
    no image exists until slice D builds one.
85. **The revoker is a small standard-library script** mounted from a
    ConfigMap, on the landing page's pattern.
86. **dmf-infra holds the catalogue:** one data file plus the pinned policy
    files, rendered into a ConfigMap that the approval service reads in slice D.
87. **The revoker runs as a Deployment that scans every 60 seconds.** A CronJob
    can delay or skip runs, and a stuck run would block the next ones.
88. **The revoker reads the audit record through a read-only mount** of the
    executor's volume.
89. **If the record can't be read, the revoker revokes every unrecorded root
    token older than the grace period and raises an alert.** The executor can't
    mint while the record is broken, because its gate refuses. (Clarified on
    2026-11-18: with the record unreadable, no accessor counts as recorded, so
    the revoker revokes every token with the root policy that is older than
    the grace period. A failure of the revoker's own read or mount therefore
    fails closed.)
90. **Everything during install runs with the installer's initial token,** which
    the installer revokes at the end, before the revoker starts. This widens
    decision 69 to the rotation play and the secret seeding at install. The
    record's first entry, which decision 69 assigns to the installer, moves to
    slice D (see the [decision comment](https://github.com/dmfdeploy/dmfdeploy/issues/864#issuecomment-7012945072)).
    (Amended by decision 97: the `install` entry moves to slice E.)
91. **The new model applies to new installs.** The installer never attaches the
    `generate-root` policy to `ops-admin`. Existing sandboxes keep the old
    model until they're rebuilt, so no live removal step is built. (Amended by
    decision 93: no environment keeps the old model, and environments
    installed before slice B are rebuilt.)
92. **The identity verifier checks an allowlist of login methods** (userpass,
    Kubernetes, AppRole, token) and every role, user, token role, identity
    entity, and group under them. **The revoker measures the grace period from
    the token's creation time on the server;** the intent entry only decides
    whether a request is still open.
93. **No existing environment needs a migration path.** The live sandbox can be
    reset completely, so no environment keeps the old model, and nothing is
    built to carry an installed environment across. The old callers retire
    outright where slice B replaces them. Environments installed before slice B
    are rebuilt. After slice B, seeding happens only inside the install. A
    release that adds a seeded secret reaches an installed environment only by
    a rebuild, until the approval executor can write such secrets, which a
    later slice delivers. `upgrade-in-place` stays as the upgrade path for
    environments installed after slice B, without a seed stage.

## Decisions of 2026-11-21

These follow a live end-state test of slice B. Numbering continues from
decision 93. The
[progress comment](https://github.com/dmfdeploy/dmfdeploy/issues/864#issuecomment-7060931751)
on the tracking issue has the test result.

94. **Reviewer mode becomes the install default.** A from-scratch sandbox
    install on the final branches of steps 4 to 7 passed the seed-in-install
    check, then failed in the install stage: every Kubernetes auth login on the
    fresh OpenBao returned 403, for both the revoker and the executor identity.
    The cause is that `openbao_kubernetes_reviewer_enabled` defaults to
    `false`. On that path, the install stores the OpenBao pod's own
    ServiceAccount token as the TokenReview credential, and that account has no
    TokenReview grant. The task that writes the config has `failed_when: false`,
    so the bad config shows only at the first login. The defect is on `main`
    today: the executor identity, merged earlier, can't log in on a default
    install either. Nothing used a Kubernetes auth login until now, and step 7
    is the first step to start a client that needs one. The fake OpenBao can't
    show this, so the static and fake tests passed. ADR-0051 decides the fix
    (reviewer mode, and its record that the stored pod token fails): OpenBao
    runs as its own ServiceAccount, and a ClusterRole grants that account only
    `create` on `tokenreviews`. The change landed as its own dmf-infra pull
    request before step 7
    ([dmfdeploy/dmf-infra#168](https://github.com/dmfdeploy/dmf-infra/pull/168),
    merged 2026-11-21). It is safe alone on `main`, and it repairs the
    executor login there too.

## Decisions of 2026-11-29

The operator answered the decisions of the slice D build order. Numbering
continues from decision 94. The cross-device exclusion (O1) and algorithms and
platforms (O8) wait for the device session.

95. **Older checkouts aren't supported (O11).** The operator confirmed the
    non-goal in "Releases and launchers": "agree old versions do not exist only
    new builds from here". An older launcher with a D12 checkout stops, and an
    install from an older pinned or cached checkout is rebuilt.
96. **D4 is our own verifier on the `cryptography` package (O4).** No complete
    WebAuthn library is used. A library would still leave the checks the plan
    cares most about to us (`crossOrigin`, `topOrigin`, trailing bytes after
    the attestation object, the credential ID length, `fmt` `none` only, the
    curve), and would add packages for attestation formats the verifier
    refuses. `cryptography` is a new dependency of dmf-init, and the slim image
    carries it.
97. **The `install` entry moves to slice E (O6).** This amends decision 90.
    G2, case 38, the installer's install-result step, and the audit owner's
    watcher and barrier leave slice D. In slice D the record starts at
    `genesis`, and every enrollment and removal is still recorded through the
    audit gate. The installer still revokes its initial token (decision 90). An
    environment installed between slice D and slice E never gets an `install`
    entry: no install result exists for it, so its record keeps that gap.
98. **The first enrollment uses the design in "First enrollment" (O2):** a
    one-time code shown in the terminal only, a fingerprint that the
    administrator compares, ten wrong codes burn the record, and the record
    expires after ten minutes.
99. **The audit owner runs as its own service account,
    `approval-audit-owner`, with no OpenBao role (O5).** It is the one process
    that writes the record in slice D.
100. **Limits and lifetimes are as O3 proposes:** a session lasts 10 minutes;
     per-source backoff after 5 failures in 10 minutes, doubling from 1 to 30
     seconds; a global slowdown of 1 second above 60 failures a minute; 10
     wrong bootstrap codes. G4 may tighten them.
101. **The page answers `404` when nothing is pending, in LAN mode and in
     public mode (O7).**
102. **The public tier holds sessions (O9),** in the state module (D3), with
     the lifetime of decision 100. D1's `expires_at` is only an integer, so D1
     has no gate left.
103. **The verifier refuses a counter that doesn't rise (O10)** when both the
     stored and the reported counter are non-zero. A stored zero skips the
     check.

## Decisions of 2026-11-30

The operator answered the three decisions that waited for the device session
(see "Device test, 2026-11-30"). Numbering continues from decision 103.

104. **The page steers to this device and refuses the rest (O1).** This amends
     decisions 29 and 41 for the sandbox lane. The page asks for a passkey on
     this device only, with the steering options in "Cross-device flow (O1)",
     and refuses a result that doesn't report `platform`. A browser can still
     offer the QR option. If the person takes it, a laptop can see the PRF
     output for one approval, and the lane accepts that as a residual risk.
     Hardware security keys aren't admitted in the sandbox lane. Admitting
     them later needs its own device test with a key and a PIN. This isn't the
     last word on the cross-device flow: open point 7 records the
     investigation that the operator asked for.
105. **The server refuses an assertion without user verification, and the
     plan claims no device guarantee (G6).** This amends decision 44 and the
     row G6 of the design records. On 2026-11-30, Chrome on the Mac returned
     the PRF output on an assertion whose signed flags reported no user
     verification. The rule is now that the server refuses an assertion
     whose user-verified flag is 0, and decision 42 already returns a copy
     only after a verified assertion. The plan no longer claims that an
     authenticator withholds the PRF output without user verification, and
     "Residual risks" names the missing device guarantee. Chrome on the Mac
     stays supported. Decision 44's other conditions stand.
106. **ES256 only, with attestation `none` (O8).** The verifier accepts ES256
     and refuses every other algorithm with a clear message at enrollment. A
     device without the PRF feature also gets a clear refusal at enrollment.
     The supported platforms are the ones the device session covered: Safari on
     iPadOS and macOS, Chrome on macOS and Android, and Samsung Internet on
     Android. The session of 2026-11-30 didn't record which algorithm each
     passkey used, so the first enrollment on the real page confirms it for
     each device before the switch-on (D12). A device that needs RS256 can't
     enroll, and the operator then decides whether to add RS256.

The operator also decided three points on 2026-11-30 that the device session,
the channel record (G5) and the copy design record (G3) left open.

107. **The Mac stability repeat of decision 44 is done.** On 2026-11-30, Safari
     and Chrome on the Mac each gave two clean key-pair runs with the same
     public-key fingerprint (see "Device test, 2026-11-30"). These runs count
     as the Mac stability repeat that decision 44 asks for before a Mac
     approves.
108. **Cluster administrators are trusted in this lane (G5).** A path that
     needs a cluster administrator's rights is outside the property of
     "Service-to-owner channel (G5)". This changes no rule or test of G5.
109. **Every later enrollment reuses the fingerprint comparison of decision 98
     (G3).** The administrator compares the fingerprint on both devices before
     the enrollment is approved. Without it, a compromised approval service
     could present a credential of its own at a later enrollment and receive a
     copy. "Copy design (G3)" holds the rule.

The operator also decided the fingerprint's length on 2026-11-30.

110. **The fingerprint is the first 10 bytes, shown as four groups of four
     base32 characters (G9).** That is 16 characters in all. It corrects the
     "five groups" of "First enrollment (decision 98)", because 10 bytes encode
     to 16 base32 characters. "Bootstrap confidentiality (G9)" fixes the bytes.

## Decisions of 2026-11-30, second set

The operator answered two more points on 2026-11-30. Numbering continues from
decision 110.

111. **A later enrollment finishes in two requests, and the first releases the
     approver's own copy (G3, G11).** This amends the `finish` of
     `enroll-approve`, which took the new copy in the same request as the
     assertion. The enrolled device must decrypt its own copy before it can make
     the new passkey's copy, and no step released that copy. The first request
     holds the verified assertion and no copy. After the assertion verifies, the
     service answers with that approver's own copy, so decision 42 stands: a copy
     is released only after a verified assertion. The same answer holds a
     one-time secret of 32 random bytes. The second request posts the new copy,
     with no assertion and with that secret, into the enrollment's transaction
     (G1), which still checks the registry version under the state lock (case 24).
     The service compares the secret in constant time and accepts it once, so
     another holder of the session link can't post a copy of its own between the
     two requests. The retry of an unknown commit is the one exception (decision
     152). The secret follows the page's rules for every secret: it never
     reaches a URL, a log or storage. The operator chose it over a second
     assertion, which adds a prompt. The
     operator rejected releasing the copies at `begin`, because that breaks
     decision 42. A small dmf-init pull request, D7a, carries the change.
112. **The console shows no second-passkey recommendation (D9).** This amends
     decision 80, which had the console keep recommending a second passkey. The
     recommendation shows only on the approval page and at dmf-init's finish
     step, as "The second-passkey warning" lists, and the approval service gets
     no read route for it. D9 keeps session start and loses the recommendation.

## Decisions of 2026-11-30, third set

The operator answered the removal gap and the label of a passkey later on
2026-11-30. Numbering continues from decision 112.

113. **A removal session starts with a step that lists the enrolled passkeys,
     before it names a credential (G1, G11).** This amends the `begin` of a
     removal. The step is in the existing `begin` route, and no route is new. It
     names no credential, and its answer carries the list of enrolled passkeys,
     each with its label and date, as a field. The administrator then chooses,
     and the next `begin` names the credential, as it does today. That
     message is G11's: the `request_digest` of `remove-approve` stays over the
     removed credential. A device can remove another device and never itself,
     and the last passkey is never removed, so decision 45 and cases 21 and 22
     stand. A lost phone is removed from the laptop. This list, with its label
     and date, goes only to a removal session, and the service builds it from its
     registry. Decision 134 amends one sentence that stood here: it said that the
     list goes only to a removal session, and it now covers this list only. A
     later enrollment's excluded list is a different message that holds IDs and
     nothing else. The administrator can't name a passkey that the page can't
     show, and a new route would add a public call that G4 doesn't list.
114. **Each enrolled passkey has a label and a date, and the label comes from
     the device (G1, G9).** The server records the time when an enrollment
     completes, and the administrator does nothing for it. The page proposes the
     label from the device, in the form of decision 147 item 6, in one field
     that the administrator may change before confirming. If the field is left alone, the
     proposal is stored, so no typing is required. The label comes from the
     device and nobody verifies it. It helps a person choose from a list. The
     label must be unique among the enrolled passkeys, and the service checks
     that (decision 147). It follows the rules for every value the client
     sends: a size limit, a fixed set of allowed characters or an escape at
     display, and it never reaches a log. This adds a field to the registry, and
     the label to an enrollment's messages. It changes D7 and D7a, which are
     merged, and the page. The enrollment's audit entry gains no field (G5), so
     the label and the date stay out of the record. D7b carries the server's
     part (see "Slice D build order"), and D8 carries the page's.

## Decisions of 2026-12-01

The operator answered the questions about how a device trusts the page's name,
and several open points, on 2026-12-01T12:50Z. Numbering continues from
decision 114.

115. **The new device learns that its enrollment finished (open point 11, first
     half).** The operator answered yes. This settles only that the new device
     learns the result. The route that gives it the answer is still open. The
     second half of open point 11, the page's view after a refusal that follows a lost answer, stays
     open.
116. **The installer shows the certificate steps for the first device, and the
     console's settings page shows them for later devices.** The operator chose
     this for the steps that tell an administrator how to trust the certificate
     authority on each platform. "Trusting the certificate authority" holds the
     guidance.
117. **The approval service's own listener offers the CA file, and an already
     trusted device shows the fingerprint to compare.** The operator chose this
     for where a device gets the CA file and how the administrator checks it.
     "Trusting the certificate authority" holds the guidance. The exposure
     record (G12) still decides which port and mechanism the listener uses.
118. **Android's install-then-compare order is accepted.** The operator
     accepted it for the CA steps. The steps tell the administrator to remove the
     CA if the fingerprints differ.
119. **The date of an enrollment is the time when the service builds the
     change (open point 12).** This amends decision 114, which says that the
     server records the time when an enrollment completes. The rest of decision
     114 stands.
120. **Case 39 is corrected to the transaction record (G1) and the merged code
     (open point 10).** The operator decided that the text of case 39 changes
     and the transaction record stands. No code changes.
121. **The launcher's signal is one fixed token, passed as a variable on the
     command that runs the playbook (open points 13 and 14).** "Launcher
     capability signal (G8)" holds the contract.
122. **A malformed signal counts as absent, and the role stops with the same
     message (open point 15).** "Launcher capability signal (G8)" holds the
     contract.

## Decisions of 2026-12-01, second set

The operator answered the five design questions about adding a device on
2026-12-01T14:12Z, and agreed on the same date that the first enrollment's QR
code is in the installer's web interface (decision 128). Numbering continues
from decision 122.

123. **The link carries the screen's name, which only the page reads
     (2026-12-01T14:12Z).** The operator chose this. The QR code or link carries the
     screen's name in the part of the link after `#`. No call carries it, and
     the server never sees it. The screen that asks "What do you want to do?"
     stays for a link with no readable name. "Limits and the uniform refusal
     (G4)" holds what a changed name can do.
124. **The new device asks the server whether its passkey is enrolled
     (2026-12-01T14:12Z).** The operator chose this. The server reads the registry
     at the moment of the call, and the answer isn't sealed to a key. This
     settles the route that decision 115 left open. "Limits and the uniform
     refusal (G4)" holds the call. The approving device asks too, after a lost
     answer of its last request, with the new passkey's credential ID
     (decision 152).
125. **The page shows words before the prompt that creates a passkey
     (2026-12-01T14:12Z).** The operator chose this for now. The words before
     the prompt stay. Decision 134 amends the last two sentences of this
     decision, which said that the page sends no list of enrolled passkeys to a
     later enrollment, and that the server sending the enrolled passkey IDs was
     tested at the next device sitting before anything promised it. That test
     ran on 2026-12-01 ("Device test, 2026-12-01"), and decision 134 records the
     operator's answer. Of decision 113, only the sentence that decision 134
     names changes.
126. **Two screen-lock prompts stay on the new device, each with its own
     screen (2026-12-01T14:12Z).** The operator chose this. A screen holds the step number,
     one sentence of why, and one button. The next device sitting notes what
     each prompt on Android Chrome says.
127. **The console's card shows the QR code for the new device and a
     "Continue on this device" control (2026-12-01T14:12Z).** The operator chose this. The
     second QR code, for an approving device, appears only after a tap on
     "Use another device to approve".
128. **The first enrollment's QR code is in the installer's web interface
     (2026-12-01T14:12Z).** The operator expected the installer's interface to
     show a QR code for the first enrollment (2026-12-01T12:52Z), and chose
     that the code is in the installer's web interface. The QR code carries the
     link of decision 123, which holds the session ID and the screen name and
     never the one-time code. The installer's enrollment screen shows the QR
     code, the page's address and the code, and the code stays on that screen
     only, never in a URL, a log or a stored output (G9). This amends the word
     "terminal" of decision 98: "First enrollment (decision 98)", step 1, and
     "Bootstrap confidentiality (G9)", "Where the code may appear", step 3, now
     name the installer's web interface. Decision 98's own line stays. D11
     builds the screen. It isn't built. Decision 133 fixes the screen name in
     the link.

## Decisions of 2026-12-01, third set

The operator answered the questions about how the approval page is exposed on
2026-12-01T15:44Z and 2026-12-01T15:47Z, and the question about the screen
names in the link on 2026-12-01T17:35Z. Numbering continues from decision 128.

129. **The page uses the existing ingress controller with TCP passthrough (open
     point 16, 2026-12-01T15:47Z).** The operator chose this (option 4 of
     "Exposure record (G12)"). The page keeps port 443, links carry no port,
     and the service keeps its own TLS.
130. **The service reads the peer address only and never a header (open point
     17, 2026-12-01T15:44Z).** The operator chose this, and the answer assumes
     decision 129. All clients behind the ingress controller share one
     per-source limit. Reading the client's address from a listed proxy is left
     for the managed mode.
131. **No NetworkPolicy for the installer (open point 18,
     2026-12-01T15:44Z).** The operator chose this (option B of "Exposure
     record (G12)"). Token review alone refuses other callers.
     Case 17 states which routes and callers token review covers.
132. **One total bound on simultaneous connections sits in the ingress, and the
     service has no connection limit (open point 19, 2026-12-01T15:44Z).** The
     operator confirmed this reading of the answer of 2026-11-30, and the
     answer assumes decision 129. Decision 137 amends the words "one total":
     the bound is a limit per client address on the page's route. The rest of
     this decision stands.
133. **The screen names in the link are `first`, `new`, `approve` and `remove`
     (open point 20, 2026-12-01T17:35Z).** The operator chose these names for
     decision 123's link. D8's rebuild, D9a and D11 no longer wait for the
     names. Of decision 128, only the last clause changes: it named a wait for
     the names, and it now points here.

## Decisions of 2026-12-01, fourth set

The operator answered the question about the excluded list at 2026-12-01T20:52Z,
and the two points about the new device's result at 2026-12-01T20:55Z.
Numbering continues from decision 133.

134. **At a later enrollment, the registration options name the enrolled
     passkeys' IDs as the list that the browser excludes (2026-12-01T20:52Z).**
     The operator chose this (option 3b), after the device sitting of
     2026-12-01 ("Device test, 2026-12-01"). This amends decision 113, which
     says "The list goes only to a removal session, and the service builds it
     from its registry." That sentence now covers the removal's list only, with
     its label and date. This also amends the last two sentences of decision
     125, which say "The page sends no list of enrolled passkeys to a later
     enrollment" and that sending the IDs is tested before anything promises it.
     The words before the prompt (decision 125) stay.
     - **What the options hold.** The service builds the list from its registry
       and puts it in the answer of the register step's `begin` at a later
       enrollment. It holds the credential IDs and nothing else from the
       registry: no label and no date. A first enrollment's options hold no list, when its `begin` passes its checks.
     - **What it promises.** The promise is "no second passkey in the same
       password manager", where the browser honors the list. It isn't a promise
       about a device. A password manager that holds none of the listed passkeys
       isn't covered, and the page never says which device or store holds a
       passkey.
     - **What the sittings showed.** Each line is an observation of one device
       on one day ("Device test, 2026-12-01" and "Device test, 2026-12-02"). On
       2026-12-01, with the list sent, Chrome on the Mac mini and Safari on the
       iPad rejected the create call, and no passkey was created. On
       2026-12-02, with the list sent (option 3b), Chrome on the Android phone
       didn't reject the create call at a later enrollment: a passkey was
       created twice, and one of the two was enrolled. These results are not a
       rule about a browser or a system. The plan has no test of the Android
       system browser, and the Android test is stopped for now.
     - **What it costs.** The list reaches every holder of a later enrollment's
       link before that holder proves anything. A holder whose `begin` passes
       its checks on a live later-enrollment session learns the IDs and how
       many there are. A later enrollment's register `begin` that fails its checks (expired, used, unknown or otherwise refused) gets the uniform refusal and no list, except a label in use (decision 147), which gets a `200` `in-use` and no list. The operator accepted this, and was told before the
       sitting ("Residual risks").
     - **What stays.** The removal's listing step, with label and date, goes
       only to a removal session (decision 113, case 46). The excluded list is
       in the registration options. It is not the result call of decision 124. D7d builds the
       server's part, and D8's rebuild builds the page's part (cases 73 to 75).
135. **The result of decision 124 stays available until the session's original
     expiry, and the page's static files stay served until then (open point 21,
     2026-12-01T20:55Z).** The operator chose this over a shorter time. After
     the original expiry, a result call gets the uniform refusal. Case 68 holds the checks, and D7c
     builds them.
136. **Any holder of the link who knows the new passkey's credential ID may ask
     for the result (open point 22, 2026-12-01T20:55Z).** The operator chose
     this. When the call passes its checks, the answer is `done` or "not yet",
     with no secret and no count of passkeys. It isn't sealed to the new
     passkey's key. This answer is the result call's alone. Case 68
     holds the checks, and D7c builds them.

## Decisions of 2026-12-02

The operator answered the morning list, recorded 2026-12-02T07:45:37Z.
Numbering continues from decision 136.

137. **The bound on simultaneous connections is a limit per client address on the
     page's route (open point 19, 2026-12-02T07:45:37Z).** The operator chose
     this. This amends decision 132, which says "One total bound on
     simultaneous connections sits in the ingress". Decision 132's other parts
     stay: the bound sits in the ingress, and the service has no connection
     limit. Only "one total" changes. The bound is a limit per client address on
     the page's route, and the missing single total is a known limit of the
     sandbox lane ("Residual risks"). The reason is in the controller's
     documentation. The controller's documentation for its TCP connection limit
     says it counts by remote address, and its documentation for entry points
     lists no option that bounds the number of connections. The plan doesn't say
     which address the controller sees for a LAN client. Case 61 and case 65
     record that at D12. D10a builds the limit.
138. **The announcement names the address where the main ingress controller
     listens, in every ingress mode, and the mode that publishes only node ports
     is refused for the LAN lane (2026-12-02T07:45:37Z).** The operator chose
     this. The mode that publishes only node ports (`nodeport-only`) has no
     port 443 to announce: the role sets the controller's Service to a node port
     only in that mode. One rule covers the single-node mode, the modes with
     a load-balancer address pool, and the mode with a cloud provider's
     address. The decision writes no address for any mode. Today the role
     announces the node's address (`lan_mdns_node_address`, which defaults to
     `k3s_node_ip | default(ansible_host)`). Case 60 changes: the render takes
     the address from the mode, and the render fails for the mode that publishes
     only node ports in the LAN lane. D10a builds it.
139. **The second ingress controller stays, and the page relies on its network
     policy (2026-12-02T07:45:37Z).** The operator chose this. The page's
     network policy admits only the main controller's pods. A connection
     through the second controller is refused by the page's policy if the
     network plugin enforces policies. The plan holds no check that shows
     whether it does. Case 76 records whether such a connection reaches the
     service, and doesn't show why it doesn't arrive. The second controller's
     own class for the route kind that the page uses (a TCP route) is looked at
     with the live check (D12).
140. **The refusal text of W17 stays as merged (2026-12-02T07:45:37Z).** The
     operator kept the merged wording ("the password manager that the prompt
     used"). Row W17 doesn't change.
141. **The sentence "Each call succeeds at most once in a session" is corrected
     to the merged code (2026-12-02T07:45:37Z).** The operator decided that the
     sentence changes to match the code, as decision 120 does for case 39. No
     code changes. "Limits and the uniform refusal (G4)", "Session lifetime"
     now says that a call that moves a session to its next stage succeeds once,
     and that case 2 refuses a replay of `finish`. It also says that a register
     step's `begin` may repeat while the session is in stage `new`, and that the
     `credential` call and the result call may repeat. Case 73 holds the repeat
     of `begin`.
142. **The label keeps the plain character set in the first version
     (2026-12-02T07:45:37Z).** The operator chose this. The decision adds no
     character and removes none: the set stays as case 53 and the label check
     of dmf-init hold it (1 to 40 characters from the ASCII letters `A` to `Z` and `a` to `z`,
     the digits `0` to `9`, the space and the marks `,'.-`, with an ASCII letter
     or digit first). Letters outside that ASCII set aren't part of the first
     version.
143. **The label goes into the passkey's visible name (open point 25,
     2026-12-02T07:45:37Z).** The operator chose option 2. When the page asks the browser to make a
     passkey, its registration options carry the label of decision 114 as the
     name to show for the passkey, within the limits of case 53, and nobody
     verifies the label (decision 114). What a password manager or an
     authenticator stores and shows is outside the page's control, and the
     device tests record it. D8's rebuild builds it on the page, because the
     merged code sets no name for display and the register step's answer holds
     no field for one. Case 77 holds the check.

## Decisions of 2026-12-02, second set

The operator answered a further question, recorded 2026-12-02T12:58:36Z.
Numbering continues from decision 143.

144. **On N3, the page asks for the result on its own, every 5 seconds, at most
     120 calls per session, until the answer is `done` or the session's 10
     minutes pass, and no tap is needed (2026-12-02T12:58:36Z).** The operator
     chose this. The call is the result call of decision 124. Two assumptions
     came with the choice. First, the numbers are the same as
     A1's polling: every 5 seconds, and at most 120 calls per session over its
     10 minutes. That is an assumption. No source states an interval
     or a limit for N3, and the numbers are A1's. Second, only one enrollment
     runs at a time. That is also an assumption. D8's rebuild
     builds the polling on the page. No case holds its check: case 68 covers
     the service's answer to the result call, and case 72 covers the approving
     screen's refused calls. The plan adds no case here, and records no
     interval or limit as tested or measured. The approving device's calls
     after "Try again" are not polled: each tap makes at most two, and the 10
     minutes bound them (decision 152).

## Decisions of 2026-12-02, third set

The operator answered on the evening of 2026-12-02. Numbering continues from
decision 144.

145. **Five answers on the page's texts (2026-12-02T18:42:59Z).** The operator
     chose these. They change R1, R2, W14, W18, "The second-passkey warning",
     requirement 3 of "What the flow meets" and the step counters.
     1. **The removal list tells entries apart.** R1 shows each entry's label
        and date. The date shows as "12 Nov 2026". A position number or a part
        of an ID never shows (case 52). R2 names the chosen entry with the
        same strings as R1.
     2. **One second-passkey sentence for any count.** The sentence is "Keep at
        least two passkeys, so a lost device or account doesn't lock you out."
        It replaces "One passkey is a single point of loss". At R2 the warning
        shows only when the page's own list held exactly two passkeys, and it
        shows nothing else. It never shows after a removal. It never blocks
        anything.
     3. **A failed check of the message at R2** shows one sentence, W18: "This
        page didn't remove the passkey." No cause shows.
     4. **W6's wording stays** as in its row.
     5. **No screen shows a step counter.** The page builds none. The plan
        loses the counters.

## Decisions of 2026-12-02, fourth set

This follows a review of the removal view. Numbering continues from decision
145.

146. **Withdrawn. Decision 147 replaces it.**

## Decisions of 2026-12-02, fifth set

The operator answered on the evening of 2026-12-02. Numbering continues from
decision 146.

147. **A label is unique, and the page proposes a name with the date and time
     (2026-12-02T21:07:25Z).** It has these items:
     1. **A label is unique among the enrolled passkeys.** Two labels are the
        same when they are equal after removing spaces at both ends, reducing
        each run of spaces to one, and ignoring the case of ASCII letters (the
        label's characters are ASCII, decision 142). A position number or part
        of an ID still never shows (case 52).
     2. **The service refuses a label in use before the browser makes a
        passkey.** The register step's `begin` carries the label. The label
        in use is the last check of that `begin`. A `begin` whose label is in
        use fails that one check, after it has passed every earlier one. It
        gets a `200` with the one word `in-use`, no message and no excluded
        list, and the session stays as it was. It counts as no failure. This
        is the one check whose failure gets a `200` and no refusal, and the
        one `200` that G4 adds. The register step's
        `finish` keeps its label key and refuses a label in use with the
        uniform refusal and stores nothing. A first enrollment never meets a
        label in use, because its registry is empty. A holder of a live
        later-enrollment link can test names this way, one at a time, while
        the session is live and in stage `new` ("Residual risks").
     3. **The page tells the person to choose another name.** At N1, an
        `in-use` answer shows W19, makes no create call, and leaves the name
        field and "Make passkey" working.
     4. **An entry without a label or a date is invalid data.** No path of the
        service writes one. The page treats a listing that holds one as a
        misshapen answer (W12) and draws no entry. Nothing in the plan or the
        page handles entries made before this change.
     5. **What this replaces.** The second half of decision 145 item 1 (the
        time of day), decision 146, R1's and R2's texts for "No label", the
        time and the entries without a control, and cases 79 and 81.
     6. **The proposed name holds the date and the time
        (2026-12-02T22:05:26Z).** The operator left the form to the project.
        The form is the device text that the page builds today, a comma and a
        space, the day without a leading zero, the short English month, a
        space, and the 24-hour time with a period between hours and minutes.
        Examples: "iPad, Chrome, 2 Dec 21.45", "This device, 2 Dec 21.45".
        There is no year, because R1 shows the service's full date next to the
        name. A period replaces a colon, because a colon isn't in the label's
        character set (decision 142), and the set stays as it is. The longest
        device text that the page builds is 25 characters, so the longest name
        is 39 and fits the limit of 40, and no code shortens a name. The
        date and time come from the device's clock in its local time, so the
        name's date can differ from the date that the service stores. The name
        stays editable, and the `in-use` answer of item 2, the refusal at
        `finish` and W19 stay as the safety net.

     The decision changes decision 114, decision 134, decision 145 item 1,
     decision 146, G4 item 3, R1, R2, N1, W19, cases 79 and 81 to 84, and the sources table row
     "N1 and N2".

## Decisions of 2026-12-03

The operator answered on the morning of 2026-12-03. Numbering continues from
decision 147.

148. **Row D11 goes ahead in three parts, with the size of its parts
     (2026-12-03T08:40:53Z).** The operator chose this. It has these items:
     1. **D11 goes ahead in three parts, each dormant until part 2.** Part 1a
        is the seal of the first copy in Python. Part 1b is the encrypting
        side's checks, the installer's client for the three routes of D7 and
        the link builder. Part 2 is the screens I1 to I3 with the step, the
        skip, the signal and the pause. "Pull requests", row D11, names the
        parts.
     2. **The estimate is the one of "Gates, sizes and callers", row D11.**
        The figures are estimates, as that section says.
     3. **Part 2 may be split again when open point 26 is answered.** This
        decision doesn't split it.

     The decision changes row D11 of "Pull requests" and of "Gates, sizes and
     callers", and the count of pull requests.

## Decisions of 2026-12-03, second set

The operator answered the rest of the morning list. Numbering continues from
decision 148.

149. **Six answers on rows, risks and the announcement
     (2026-12-03T09:13:51Z).** The operator chose this. It has these items:
     1. **P1 sends nothing, and the code goes with the first request of the
        register step (2026-12-03T08:49:18Z).** The page keeps the code and
        sends it in `begin` of the register step on N1. Row W1 is withdrawn
        (table review, 2026-12-03): the service refuses a wrong, used or
        burned code and an ended session the same way, the page can't tell
        them apart, and no screen shows W1. W3's first-enrollment row takes
        its causes. Open point 28 holds what the page offers after that
        refusal.
     2. **"Recommended" stays in every mode, and "Warning" waits for a signal
        of the public mode (2026-12-03T09:00:46Z).**
     3. **A later round builds the unknown-outcome message at A2
        (2026-12-03T09:02:07Z).** It comes after the round for the page's
        texts, with a facts step first. Open point 27 holds it.
     4. **The announcement reads the address of the ingress controller's
        Service from the running cluster (2026-12-03T09:07:11Z).** Two
        facts must hold before D10a builds the read. The step that announces
        the name runs after the Service has its address, in every install
        order the playbooks allow. The announcing tool can announce a name
        for an address that isn't the node's own. Nothing renews the
        announcement after a change of the load balancer's address (decision
        151). This item amends decision 138.
     5. **The risk of names tested at register `begin` is accepted for now
        (2026-12-03T09:13:51Z).** A later hardening can revisit it.
     6. **The number of the limit per client address is chosen during the
        live check (D12) (2026-12-03T09:13:51Z).** The plan sets no default.

     The decision changes rows P1, I1 and W3 of "The administrator's path"
     and withdraws its row W1. It changes row P1 of "What feeds each screen",
     the rules of W14, case 60 and the row on names tested at register `begin`
     in "Residual risks". In "Exposure record (G12)" it changes the sentence
     on the bound's number and the two sentences on decision 138's address.
     It adds open points 27 and 28.

## Decisions of 2026-12-03, third set

The operator answered the review of the page's messages. Numbering continues
from decision 149.

150. **The page's texts: a short line, a detail behind the info symbol, and
     English source text with keys (2026-12-03T10:23:00Z).** The operator chose
     this. It has these items:
     1. **A message is one short line, with an optional detail behind an info
        symbol (2026-12-03T08:44:31Z).** The detail holds what a reader needs
        only sometimes. The reader is a non-technical administrator
        (2026-12-03T08:55:41Z). The operator left the form of the symbol open,
        and it must match the console's design (2026-12-03T09:17:04Z). The
        symbol opens on a tap, a click or a key press, and a mouseover does
        nothing, so a phone and a desktop behave the same.
     2. **English is the source text, and every message has a stable key
        (2026-12-03T09:57:43Z, 2026-12-03T10:17:14Z).** A key holds one whole
        sentence with named placeholders, and no text is joined from parts. The
        page still shows English only. This decision adds no translation, no
        detection of the browser's language and no library.
     3. **The texts are the final table's texts (2026-12-03T10:17:14Z).** The
        rows of "The administrator's path" and "When something goes wrong" hold
        them. The words "your fingerprint, face, or PIN" replace "your screen
        lock" in the messages that contain it (2026-12-03T10:15:21Z). The date in
        the removal list keeps its form "12 Nov 2026" (2026-12-03T10:01:42Z).
     4. **Seven rows change in meaning as well as in words.** A lost answer shows
        its own text and no longer "Nothing was added" (2026-12-03T08:44:31Z),
        and it has no button, except at A2 after the last request or its result call (decision 152)
        (2026-12-03T08:46:38Z). The four checks of the
        service's values that showed one text share one short text
        (2026-12-03T08:59:54Z). A refusal drops the aside "and the service
        doesn't say why" and, at the second "Confirm" of the new device, shows
        the general refusal (2026-12-03T08:55:41Z). The text after a cancel no
        longer says "if the 16 characters differ" (2026-12-03T09:55:12Z). A
        fast failed prompt on the two "Confirm" screens says "Tap 'Confirm' to
        try again" and no longer names "Make passkey" (2026-12-03T08:46:38Z).
        The question before a removal keeps the fact about the recovery keys in
        its line (2026-12-03T10:01:42Z). The hint to remove an unused passkey
        stays, behind the symbol, at a refused second "Confirm"
        (2026-12-03T10:01:42Z).
     5. **Three texts get rows: a cancelled prompt, a failed passkey step and a
        name that breaks the rule (2026-12-03T08:57:52Z).** They are rows W22,
        W23 and W24.
     6. **Two texts leave: the one that nothing shows (2026-12-03T08:58:28Z) and
        the catch-all for a refusal and a lost answer
        (2026-12-03T10:17:14Z).** The plan holds neither, so no row goes. Their
        uses move to W21 (a lost answer) and W12 (a refusal).
     7. **After a refused first request at a first enrollment, the page offers
        "Type the code again" (2026-12-03T10:23:00Z).** The button opens P1,
        and the name that the person typed stays and shows again on N1. This
        settles open point 28.

     The decision changes the rows N1, N1b, N2, A1, A2 and R2 of "The
     administrator's path", and its rows W2 to W6, W8 to W12, W16, W17 and W19.
     It adds the rows W20 to W24 and a second row for W8, and it gives W3's
     first-enrollment row a button. It changes the sentence after the new
     device's table about N1's line, the rules of W14, the sentence under S
     about a link with no session, and the row of W-screens in "What feeds each
     screen". It adds a rule to the opening of "When something goes wrong" and
     changes one clause of "The rule for a restart message". It adds row D8a to "Pull requests" and "Gates, sizes and callers",
     changes the count of pull requests, and makes R1 wait for D8a. It settles
     open point 28.

## Decisions of 2026-12-03, fourth set

The operator answered where an administrator can look when a step fails.
Numbering continues from decision 150.

151. **A page's own stop shows a reference, the live check writes down how to
     read the service's record, and nothing renews the announced address
     (2026-12-03T11:38:16Z).** The operator chose this. It has these items:
     1. **The page shows the name of its own check behind the info symbol
        (2026-12-03T11:35:32Z).** A message that the page shows because one of
        its own checks stopped it ends its detail with the line "Reference:"
        and the message's own key, for example "Reference: binding". These are
        W4, W5, W6, W7, W10, W18 and W20. A refusal or a lost answer shows no
        reference, so the page still tells no cause of a refusal. The key isn't
        translated.
     2. **The console shows the service's recent refused steps
        (2026-12-03T11:35:32Z).** It is its own issue, dmfdeploy/dmfdeploy#1091, built after
        the passkey approval work reaches its live check, and a plan change
        comes first. This decision builds none of it and fixes no route.
     3. **The live check (D12) reads the service's record of refused steps on
        the real cluster (2026-12-03T11:38:16Z).** The docs get a section "When
        a step fails" with the command that reads the record and the meaning of
        each reason word.
     4. **The announcement reads the address when the installer runs, and
        nothing renews it (2026-12-03T10:27:21Z).** The step waits until the
        ingress controller's Service has an address, and it stops with a clear
        message when none appears. After a change of the load balancer's
        address, the docs say to run the step again. This amends item 4 of
        decision 149, whose third fact, the renewal, no longer holds.
     5. **"Ask the person who runs the installation" stays until the console
        shows refused steps (2026-12-03T11:35:32Z).** Open point 29 holds it.

     The decision changes item 4 of decision 149, the rule for a message's
     form, the row of W-screens, and the paragraph "After an unknown outcome".
     In "Exposure record (G12)" it changes the sentence and the bullet that
     name decision 138's address, and it changes case 60's row. It changes rows
     D8a and D10a of "Pull requests", row D12 of "Gates, sizes and callers",
     and the paragraph before D12 that lists the device tests. It adds the
     rule for a reference and open point 29.

## Decisions of 2026-12-03, fifth set

The operator answered four open items. Numbering continues from decision 151.

152. **"Try again" at A2, a text for a lost connection at a removal's list, and
     the answers to open point 26 (2026-12-03T15:09:21Z).** The operator chose
     this. It has these items:
     1. **A2 offers "Try again" after a lost answer of its last request
        (2026-12-03T14:59:24Z).** A tap on "Try again" has three steps. First,
        the page asks the service whether the approval arrived. It uses the
        result call of decision 124 with the new passkey's credential ID. If
        the answer is `done`, the page shows A3's text. Second, if the answer
        is "not yet", the page sends the same second request again, with the
        same new copy and the same secret. Third, if the service refuses that
        second send, the page asks the result call once more. If the answer is
        `done`, the page shows A3's text. A "not yet" or a refusal shows W12's
        text for the last request, and a lost answer shows W21 with "Try again".
        A tap after a refused send only asks the result call: `done` shows A3's
        text, and a "not yet" or a refusal shows W12's text for the last
        request. W12 shows because "not yet" is also what the service answers
        while a change is unknown, so the page doesn't claim that the passkey
        wasn't added. The page keeps the secret and the sealed new copy in
        memory only. It drops them at `done`, at a refused second send, or at
        the session's 10 minutes by its own clock, whichever comes first. A
        refused send and the 10 minutes don't tell the page the outcome. The
        page wipes the opened
        keys as soon as it has sealed the new copy. The button shows only after
        a lost answer of the second request (W21), after its answer that
        says the change hasn't finished (W16), and after a lost answer of the
        result call that "Try again" makes. A lost answer of the `begin`, of
        the second read of `credential` or of the first request shows W21 with
        no button. Each tap makes at most two result calls, and the calls are
        not polled. No text is new: each state shows a text that the plan
        already holds, and the button's label is "Try again".
     2. **A lost answer at a removal's list or choice has its own text
        (2026-12-03T15:00:30Z).** It is new row W25: no request that makes a
        change was sent there, so the text carries no warning. A refusal at
        these two steps still shows W12. The text is "The service didn't
        answer. Check your connection and open the link again.", and it has no
        detail behind the info symbol.
     3. **Four points of open point 26, for now (2026-12-03T15:09:21Z).**
        (a) What the first copy holds is fixed by slice E. Until then the
        installer's step seals test content, bytes that hold no key material,
        and never the install's key file. (b) The service's capability report
        is its own pull request, row D7e, on a protected route of the internal
        listener. (c) The installer's step sits right before the pause
        "Complete passkey enrollment" (decisions 154 and 156). (d) "No, cancel" at I2 ends the enrollment with a
        clear message, and the person runs the step again.
     4. **Five details of open point 26, by the stricter option
        (2026-12-03T15:09:21Z).** The signal's token and its variable's name
        sit in one shared place that D11 and D12 both read. The installer
        reaches the cluster through a port-forward on the node's loopback
        address, which each call opens and closes (decision 154). Case 42's warning shows once on the final
        screen and never blocks. The installer's screens get a test runner. The
        one-time code reaches I1 through its own route, never the run's event
        stream.

     The decision changes item 4 of decision 150, decisions 111, 124 and 144,
     and the rule for a restart message. It changes the rows A2, R1, I2 and I3
     of "The administrator's path" and the introduction to its first enrollment.
     It changes the rows W12, W16 and W21 of
     "When something goes wrong" and adds the row W25. It changes the rows A2,
     A3 and W-screens of "What feeds each screen". It changes the sentence about
     the secret in "Copy design (G3)" and the test beside it, and the sentence
     about the token in "Launcher capability signal (G8)", and the sentence on
     the result call in "Limits and the uniform refusal (G4)". It changes the bullet
     on the service's report in "Releases and launchers", case 45, and the row
     of slice E in "Slices". It changes rows D8a, D11 and D12 of "Pull
     requests" and it adds the row D7e to both tables. It changes the count of
     pull requests. It settles open points 26 and 27, and it adds open points
     30 and 31.

## Decisions of 2026-12-03, sixth set

Part 2 of row D11 is split, as item 3 of decision 148 allows. Numbering
continues from decision 152.

153. **Part 2 of row D11 goes in eight pull requests, the installer's screen
     texts wait for the operator's review, and the plan records three rows as
     built (2026-12-03T19:40:17Z).** Item 3 of decision 148 allows the split,
     because open point 26 is answered (decision 152). The operator hasn't
     ruled on the form of the split and can change it. It has these items:
     1. **Part 2 has eight pull requests, in this order.** This carries out
        item 3 of decision 148. Part 2a is a test runner for the installer's
        frontend and an info symbol component. Part 2b is the install step
        with its skip, its pause, the route for the code, the port-forward and
        the shared place for the signal's token and its variable's name, in
        four pull requests (decisions 156, 157 and 160). Part 2c is the screens
        I1 to I3 with their keyed texts and the warning of case 42, in three
        pull requests (decisions 158 and 160). Part 2a waits for no other
        part. Part 2b waits for D7e. Part 2c waits for part 2a, for the route
        of part 2b2 and for part 2b3.
     2. **The keyed texts of the installer's screens come with part 2c,**
        after the operator's review of the texts. Part 2a builds no text of the
        first-passkey screens.
     3. **The runner is the console's test stack.** Part 2a uses the same
        test runner, browser stand-in and component test library as the
        console's frontend. The installer's screens and the console converge
        in v0.3 and share code. CI fails when a test fails.
     4. **Open point 32 asks** whether the installer's older pause "Establish
        your first passkey" stays, and what each passkey is called. The
        operator answers it with the texts.
     5. **The plan records D7c, D7d and the second part of D10 as built.** They
        are merged: D7c as dmf-init#103, D7d as dmf-init#102 and D10's second
        part as dmf-infra#239. The sentences that said they were not built now
        say they are.

     The decision changes row D11 of "Pull requests" and the count of pull
     requests below that table. It changes the sentences that say D7c, D7d or
     the second part of D10 isn't built: the introduction to "The
     administrator's path", rows N1 and N2, N3 and N4 of "What feeds each
     screen", "What exists today" in "Exposure record (G12)", and open point 11.
     It adds open point 32.

## Decisions of 2026-12-03, seventh set

The operator answered three questions on the install step. Numbering continues
from decision 153.

154. **How part 2b's step reaches the approval service, and what it builds
     (2026-12-03T19:56:27Z).** The operator chose items 1 to 3. The operator
     hasn't ruled on items 4 to 15 and can change them. It has these items:
     1. **Every call of the step runs on the node over the installer's
        existing SSH connection.** No kubeconfig leaves the node, and the
        node's SSH rules don't change. The installer's token is made and used
        on the node, and never stored on the installer's machine. The operator
        chose this.
     2. **The installer gets a result question at the service, as its own
        pull request.** It is row D7f. The operator chose this.
     3. **The service gets a start command, as its own pull request.** It is
        row D6a. The deploy stays with row D12. The operator chose this.
     4. **A call is one remote command, with one token for each command.** The
        command runs a fixed program in Python 3 on the node, with the standard
        library only. The program makes a token with `kubectl` for
        `approval-installer`, with the audience `approval-service` and a life
        of 600 seconds. It opens a port-forward to the internal Service on the
        node's loopback address, on a port that `kubectl` picks. It sends the
        one request, closes the port-forward and prints the status and the
        body. The request arrives on standard input. The token is in no file
        and no argument list, and the installer shows no output of the
        command. A port-forward that stays open ends after 60 seconds.
     5. **The client keeps its request building and its parsing, and takes
        one transport.** The transport that runs the remote command replaces
        the one that read a token file, which nothing called.
     6. **The signal is one file of the checkout.** The file is
        `k3s-lab-bootstrap/launcher-signal.txt`, and it holds one line,
        `dmf_launcher_signal=can-enroll`. The launcher reads the file and
        passes the line as an extra variable on every playbook command. It
        sends nothing when the file is missing or reads wrong. Row D12 adds
        the file, the role's read of it and the role's check.
     7. **`approval-page` is an optional line.** The installer reads it and
        doesn't require it. When it is missing, the step skips, and its row
        shows the state "skipped".
     8. **The step is a new kind of step, a task that can pause.** It runs
        the installer's own code, pauses for the screens, and puts only fixed
        words in the event stream.
     9. **The code reaches I1 through a route.** The route is
        `GET /api/bootstrap/enrollment/{run_id}`, behind the installer's
        session check. The record stays in memory, and the step drops it when
        it ends.
     10. **Only part 2b's step reads the capability report.** It reads the
         field `first_passkey` there, before it starts a session (decision
         162). A recoverable pause is a pause whose resume runs the check
         again. Row D12's assertion of the report is its live check.
     11. **The step sits right before the pause "Complete passkey
         enrollment".** That is after `configure` in every install (decision
         156). Row D12 puts the service's role in a playbook that runs before
         the step.
     12. **The result question is `POST /v1/bootstrap/result`.** The body
         holds the session and nothing else. The answer is `done` or `pending`
         with `200`, and `404` for an ended or an unknown record. The service
         doesn't tell those two apart. After a lost answer of its confirmation,
         the installer asks the result question once, right after. "Try again"
         at I2 asks it again, once for each press. The installer never asks in
         a loop. An answer `404` means that the installer doesn't know the
         outcome. The step then ends and says that it doesn't know the result.
         It reports the enrollment neither as done nor as failed. The button
         that runs the step again then reads `first_passkey` first (decision
         162). When the
         record's 10 minutes pass on the installer's own clock while the
         outcome is unknown, the step ends the same way, without another ask. A
         question after the expiry always gets `404`, because the service keeps
         a finished record's entry only until the record's original expiry
         (decision 135, and "Its expiry" in "Bootstrap confidentiality (G9)").
     13. **The start command is `dmf-approval-service`.** It takes the
         volumes, the catalogue, the page's name and origin, the console's
         service account, the ports, and the audit owner's address and token file
         as flags. It starts no operation session.
     14. **The step asks `credential` at a fixed interval.** The interval is 5
         seconds at first, for the record's 10 minutes, and each ask has its
         own token. The live check may widen it.
     15. **The result question and the start command come before part 2b, in
         that order, and part 2b may split again.** It splits if its source
         passes about 400 lines.

     The decision changes items 3(c) and 4 of decision 152. It changes the
     introduction to "First enrollment" in "The administrator's path", rows I2
     and I3 of "What feeds each screen", and open points 14 and 26. It changes
     the sentences on the installer's mint and port-forward in
     "Service-to-owner channel (G5)" and in "Exposure record (G12)", and rows
     G5 and G8 of "Design records". It changes the fourth and sixth properties
     and the paragraph on the signal's spelling in "Launcher capability signal
     (G8)". It changes the row on RBAC in "Deployment objects (D10)" and cases
     41, 58 and 63. It changes row R1 and the bullets "Activation gates on what
     runs" and "Installer before activation" in "Releases and launchers". It
     adds rows D6a and D7f to "Pull requests" and to "Gates, sizes and
     callers". It changes rows D11 and D12 of "Pull requests", row D11 of
     "Gates, sizes and callers", and the count of pull requests.

## Decisions of 2026-12-03, eighth set

The operator answered ten questions on the texts of the installer's first
approval passkey step and screens. Numbering continues from decision 154.

155. **The texts of the installer's first approval passkey step and screens
     (2026-12-03T19:56:27Z).** The operator chose items 1 to 8. The operator
     hasn't ruled on items 9 to 12 and can change them. It has these items:
     1. **This passkey is the "approval passkey" in every text of the step and
        its screens.** The installer's older pause "Establish your first
        passkey" stays. A later change renames that pause's texts to "sign-in
        passkey", and this decision writes no text for that pause. The
        operator chose this.
     2. **A session lasts 10 minutes, and each thing has its own name.** The
        wait text of I1 says "A session lasts 10 minutes", which is true at any
        moment. The texts say "the QR code" and "the 8-character code", never
        "the code" alone. The operator chose this.
     3. **An ending message shows in the install's existing stop card.** Every
        failure and the cancel at I2 end the step, and the card holds the
        message, the last lines of the log and a button to run the step again.
        I1, I2 and the pauses show as screens of the installer. The operator
        chose this.
     4. **The warning of case 42 shows once, on the install's last screen, and
        never blocks.** It shows when the step ends as enrolled, which
        includes a first approval passkey that the field `first_passkey`
        reports (decision 162). It shows with the symbol and the word
        "Recommended". I3 no longer holds it. The text
        is "Add an approval passkey that lives in another account. Keep at
        least two approval passkeys, so a lost device or account doesn't lock
        you out." Behind the info symbol: "This screen doesn't know which
        account holds this passkey." The operator chose this.
     5. **A refused confirmation has two states.** The first refused send
        leaves the registry as it was ("Transaction protocol (G1)"), so its
        text says that the installer didn't add an approval passkey and how to
        start again. A refusal after "Try again" doesn't show that the first
        send changed nothing, so its text first kept W12's warning not to
        start a new session until the result is known. Decision 162 replaces
        that warning: the text tells the person to select the button to
        check, and the button asks the service first. The operator chose
        this.
     6. **A failure before the confirmation says that no approval passkey was
        added, and how to start again.** It carries no warning against a new
        session, because the installer has sent only the start and reads. A
        code that stopped working before the 10 minutes ended has its own text,
        and its detail names both causes: ten wrong tries and a restart of the
        service. The operator chose this.
     7. **I2 offers "Try again" after a lost answer of the confirmation and
        after an answer that says the change hasn't finished.** A tap first
        asks the result question (decision 154). If the answer is `done`, I3
        shows. Otherwise the step goes on by the rule of decision 152 item 1.
        The operator chose this.
     8. **A skipped step shows a visible line on its row.** When the checkout
        lacks `approval-page`, the install's list of steps shows a line on the
        step's row that says the installer skipped it (decision 154 item 7).
        The operator chose this.
     9. **The keys follow decision 150 item 2.** One key holds one whole
        sentence or label, with named placeholders, and no text is joined from
        parts. A text that differs by state has one key for each state, so the
        two refused states of item 5 have two keys.
     10. **Two states follow "Try again" at I2.** A result question that
         finds no record ends the step with a text that tells the person to
         select the button to check (decision 162). The step ends the same
         way, with the same text, when the record's 10 minutes pass on the
         installer's own clock
         while the outcome is unknown (decision 154 item 12). A result
         question that gets no answer leaves I2 on screen with "Try again".
     11. **The full table of the installer's texts comes with part 2c.** The
         plan holds the sentences of I1 to I3 and these rules. The table, with
         its keys, is built from the table that the operator reviewed
         (decision 153 item 2). Row D11b changes three texts of that table
         and adds one (decision 162). No other part builds a text.
     12. **Two points wait for the operator.** The page's start button on S
         keeps "Set up the first passkey" while the installer says "approval
         passkey". The installer's two texts that follow an unknown outcome,
         a repeated refusal and "not finished", leave out "ask the person who
         runs the installation", because the installer's reader is that person.
         The page keeps the phrase (open point 29).

     The decision changes the paragraph on the first enrollment's order in
     "The administrator's path", and rows I1, I2 and I3 of "First enrollment".
     It settles open point 32.

## Decisions of 2026-12-04

The plan's words on part 2b differ from the code in a few places, and the
code's count for part 2b passes the size that decision 154 sets. Numbering
continues from decision 155.

156. **The place of part 2b's step, the split of part 2b, a lost answer of a
     read, and three corrections (2026-12-04T03:54:22Z).** The operator
     confirmed items 1 to 4 in decision 166. It has these items:
     1. **The step sits right before the pause "Complete passkey
        enrollment".** The installer has two older pauses for the sign-in
        passkey. "Establish your first passkey" shows only when the
        setup-request gate is on, and it comes before `configure`. "Complete
        passkey enrollment" comes after `configure` in every install. Item 11
        of decision 154 gave the title of the first pause and said "after
        `configure` in every install", which holds only for the second. Both
        older pauses stay. The later change that item 1 of decision 155 names
        renames the texts of both to "sign-in passkey".
     2. **Part 2b goes in four pull requests.** The count for part 2b is
        about 645 source lines, which passes the 400 of item 15 of decision
        154, so part 2b splits by that rule (decision 157). Part 2b1 is the
        node transport, the client's new calls, the optional `approval-page`
        line and the reader of the signal. Part 2b2 is the new kind of step,
        the route for the code and the step. Part 2b3 is the skip, the step's
        place in the install and the step's state in the install's list. Part
        2b2 waits for part 2b1, because it calls the transport and the client
        that part 2b1 adds. Part 2b3 waits for part 2b2. Part 2b4 is the
        precise endings of decision 160. Part 2 has eight pull
        requests, and part 2c waits for the route of part 2b2 and for part
        2b3.
     3. **A lost answer of one `credential` read doesn't end the step.** The
        step asks again at the next interval of item 14 of decision 154. Two
        lost answers in a row end the step, with the message that item 6 of
        decision 155 gives for a failure before the confirmation. A lost
        answer of the start still ends the step at once.
     4. **Three sentences say what the code and the rows hold.** (a) Case 63
        holds the two endings of item 12 of decision 154: a result question
        that gets `404`, and the record's 10 minutes on the installer's own
        clock while the outcome is unknown. (b) The bullet "The slim image" in
        "Releases and launchers" lists the rows that row R1 lists. (c)
        "Release smoke check (G10)" says that the approval service has the
        command `dmf-approval-service` (row D6a), and that the check runs that
        command.

     The decision changes item 3(c) of decision 152, item 1 of decision 153
     and item 11 of decision 154. It changes the introduction to "First
     enrollment" in "The administrator's path", and case 63. It changes row D11
     of "Pull requests" and the count of pull requests below that table. It
     changes row D11 of "Gates, sizes and callers". It changes the bullet "The
     slim image" in "Releases and launchers". It changes the table and the
     paragraph on the approval service's command, and the sentence on its test
     configuration, in "Release smoke check (G10)". It changes open points 26
     and 32.

157. **Part 2b goes in four pull requests (2026-12-04T05:07:27Z).** The operator
     confirmed it in decision 166. Part 2b2 passed its size while it
     was built. With the new kind of step, the route for the code and the
     step, its source is about 380 lines, and the skip, the step's place in
     the install and the step's state in the install's list would bring it to
     about 430. Item 15 of decision 154 lets part 2b split again and gives
     about 400 lines as the size for a split, so part 2b2 splits. Part 2b1
     stays as decision 156 gives it. Part 2b2 is the new kind of step, the
     route for the code and the step. Nothing in the install calls the step
     until part 2b3, and part 2b2 waits for part 2b1. Part 2b3 is the skip,
     the step's place in the install and the step's state in the install's
     list, and it waits for part 2b2. Part 2b4 is the precise endings of
     decision 160. Part 2 has eight pull requests, row D11
     takes ten of the forty, and part 2c waits for part 2a, for the
     route of part 2b2 and for part 2b3.

     The decision changes item 2 of decision 156, and the heading and item 1
     of decision 153. It changes row D11 of "Pull requests" and the count of
     pull requests below that table. It changes row D11 of "Gates, sizes and
     callers".

158. **Part 2c goes in three pull requests
     (2026-12-04T06:55:08Z).** The operator confirmed it in decision
     166. The count for part 2c is about 413 source lines. Item 15 of
     decision 154 gives about 400 lines as the size for a split, and part 2c
     passes it, so part 2c splits. Part 2c1 is the keyed table of the
     installer's texts, the texts of the step's endings that decision 159
     lets show in the install's stop card, and the skipped step's row in the
     install's list. It waits for part 2a, for the route of part 2b2 and for
     part 2b3. Part 2c2 is the screens I1 to I3 with the step's pauses and
     the poll of the enrollment route, without the warning of case 42. It
     waits for part 2c1. Part 2c3 is the warning of case 42 on the install's
     last screen (decision 160). It waits for part 2c2. Part 2 has eight pull
     requests, and row D11 takes ten of the forty.

     The decision changes item 1 of decision 153 and its heading, item 2 of
     decision 156 and the last sentence of decision 157. It changes row D11 of
     "Pull requests" and the count of pull requests below that table. It
     changes row D11 of "Gates, sizes and callers".

159. **The step skips when the install has no page name, and the stop card
     shows an ending's text only where it holds on every path
     (2026-12-04T08:30:48Z).** The operator confirmed items 1 and 2 in
     decision 166. It has these items:
     1. **The step also skips when the install has no name for the page.**
        Part 2b3 builds it so. The step ends as skipped with the same notice
        as for a checkout without the line `approval-page`, and it makes no
        call. An install with no page name has no page to enroll at. Both
        causes give the step's row the same state and the same line (item 8
        of decision 155). That line says that the install doesn't include the
        approval page, and an install with no name for the page doesn't
        include it for the person who installs.
     2. **Part 2c1 shows an ending's text only where it holds on every path
        to that ending, and the rest waited for a later change.** The step's
        endings are coarser than the texts of decision 155. One ending covers
        several paths, and a text can hold on some of them and not on others.
        So part 2c1 follows one rule. The stop card shows an ending's line
        only when every sentence of the line holds on every path that gives
        the ending. When the line fails that test, the card shows the
        install's existing error text, with the button that runs the step
        again. The card shows the detail behind the info symbol only when
        every sentence of the detail holds on every path, and it leaves the
        detail out otherwise. Every key stays in the table. At this decision
        the rule gave three groups.
        The first group shows its line and its detail. It holds four endings:
        the person cancels, the 10 minutes pass, the record ended before the
        10 minutes, and the service refuses the first send of the
        confirmation. Decision 160 makes the first three precise in part 2b4.
        Until part 2b4 merges, they show the third group's text.
        The second group showed its line without the detail. It held three
        endings. In the first, the service refuses the step before the
        confirmation, or doesn't accept the installer's token at the first
        send. In the second, the service gives no usable answer before the
        confirmation. The details of these two point to log lines, and the
        step wrote none until row D11a merged. Row D11b shows them
        again. The line "The service didn't answer." counts as the
        short form for no usable answer, and this decision makes it so. In the
        third, one of the installer's own checks stops the step. Its detail
        said that a check of an answer failed and that the lines show which,
        and neither held for an unexpected error or a failed seal. Decision
        162 changes it to say that the lines show what stopped the step, which
        holds on every path once the step writes a line for each ending. This
        ending also shows its reference line, which the table of the
        installer's texts holds (decision 155 item 11).
        The third group showed the install's existing error text, with the
        button. Until part 2b4 merges, it also holds the first three endings
        of the first group. It held the two endings with an unknown
        outcome: the service refuses a repeated send of the confirmation, or
        the outcome stays unknown. Their texts told the person not to start a
        new session until they knew the result. The card's one button started
        one, and the installer couldn't learn the result. One of the two texts
        also said that the 10 minutes had passed, and that didn't hold on
        every path. Until rows D11a and D11b merged, these two endings set
        aside the texts that items 5 and 10 of decision 155 give them, and the
        card showed no warning against a new session. Decision 162 ends the
        set-aside and the operator chose it: the button asks the service
        first, and the texts of both endings tell the person to select the
        button to check. Once row D11b merges, the card shows these texts and
        the details of the second group (decision 164).
        Decision 160 makes the step's endings precise in three places, so that
        the cancel, the 10 minutes passed and the record ended before the 10
        minutes show their texts. Decision 162 settles the three paths that
        end with an unknown outcome before the 10 minutes, the details that
        point to log lines, how the installer learns the result after an
        unknown outcome, and what the two texts for it say. Rows D7g, D11a
        and D11b come before row D12 lets an install reach the step. Then the
        texts come back. Open point 33 records the questions and their
        answers.

     The decision changes the sentence on part 2c1 in decision 158. It changes
     row D11 of "Pull requests" in its sentence on part 2c1 and in its cell on
     the skip. It sets aside, until a later decision, the text of the second
     state of item 5 and the text of item 10 of decision 155. It adds open
     point 33.

160. **The step's endings become precise in three places, and a progress
     line states what the installer knew (2026-12-04T10:00:40Z).** The
     operator confirmed items 1 to 6 in decision 166. It has these items:
     1. **Three places give each path the word whose text holds on it.**
        (a) A cancel that arrives after the first confirmation went out is
        ignored, as is any action that the step doesn't expect there. The
        step waits at the pause again. The screens offer no cancel at that
        point, and row I2 shows "Try again". (b) When the service doesn't
        know the record at the first confirmation, or at a read of the
        evidence, the installer reads its own clock after the answer. Before
        the record's 10 minutes, the step ends as "the record ended before
        the 10 minutes". At or after them, it ends as "the 10 minutes
        passed". (c) The service can't have applied a first confirmation that
        it answers with "unknown session", because it checks the record
        before it writes. So "didn't add an approval passkey" holds at both
        endings.
     2. **Three endings show their line and their detail again.** They are
        the cancel, the 10 minutes passed, and the record ended before the 10
        minutes. The rule of decision 159 stays: the card shows an ending's
        text only where it holds on every path to that ending. After item 1,
        it holds on every path to these three. They show their text again
        once part 2b4 has merged. Item 2 of decision 159
        changes in place, so that the plan states one list. Its first group
        now holds these three endings and the refusal of the first send. Its
        third group held the two endings with an unknown outcome, and these
        three until part 2b4 merged. Decision 159's sentences on the two with
        an unknown outcome stay as they are.
     3. **A progress line or a notice states what the installer knew at its
        last read of the service.** It counts as true when it was true at
        that read. The rule of decision 159 covers the pauses and screens of
        part 2c2 in this sense. Two things follow in part 2c2. The screen
        shows no line after "No, cancel". The pause that waits for the
        service shows its line without its detail. That detail says that the
        install stays paused until the service reports that it's ready, and
        "Check again" can end in a refusal.
     4. **Open point 33 changes.** Its first question is settled for the
        three places of item 1. It stayed open for three paths that end with
        an unknown outcome before the 10 minutes, where no text fitted: any
        other error after the first confirmation went out, a repeated
        confirmation that the service doesn't know, and a result question
        that the service doesn't know.
     5. **The warning of case 42 comes in its own pull request, part 2c3.**
        The page learns that the step enrolled the passkey from the step's
        ending in the run's stream. A retry of a later step starts a new run
        at that step, and its stream holds no ending of the steps before it.
        A reload loses the page's state, and the installer's record of a
        failed run on disk holds no step's ending. So the warning on the
        last screen wouldn't show after a retry of a later step or after a
        reload. Part 2c2 is the screens I1 to I3 with their pauses and the poll
        of the enrollment route, without the warning. Part 2c3 is the warning
        on the last screen. It makes the installer keep each finished step's
        ending in its own record of the run, and hand the earlier endings to
        a run that starts at a later step, so that the warning also shows
        after a retry and after a reload. Part 2c3 waits for part 2c2. It is
        about 50 source lines and about 150 test lines, and part 2c2 loses
        about 22 source lines of its estimate.
     6. **The precise endings come in their own pull request, part 2b4.**
        Part 2b4 makes the step's endings precise in the three places of item
        1 and lets the three endings of item 2 show their text again. It
        waits for part 2c1, because it changes the list of endings that part
        2c1 adds. It is about 30 source lines and about 90 test lines. Part 2
        has eight pull requests, part 2b has four, part 2c has three, and row
        D11 takes ten of the forty.

     The decision changes item 2 of decision 159: its first group, its third
     group and the paragraph that follows the groups. It changes the heading
     and item 1 of decision 153, item 2 of decision 156, decision 157 in its
     heading and its last two sentences, and decision 158. It changes row D11
     of "Pull requests" and the count of pull requests below that table. It
     changes row D11 of "Gates, sizes and callers". It changes open point 33.

161. **Row D11 is built (2026-12-04T12:05:04Z).** The operator confirmed it in
     decision 166. Every part of row D11 has merged: parts 1a and 1b,
     part 2a, parts 2b1 to 2b4, and parts 2c1 to 2c3. The step stays skipped
     in every install until row D12 adds the line `approval-page` to the
     checkout. The decision changes the sentences that say D11, or the part
     that calls D7f, isn't built.

     The decision changes the sentence on the builders in "The
     administrator's path", the sentence on the link forms in "The screens",
     the introduction to "First enrollment" and row I1 of "What feeds each
     screen". It changes rows D7e and D7f of "Pull requests" and of "Gates,
     sizes and callers".

162. **After an unknown outcome the button checks first, and the step writes
     a log line for each ending (2026-12-04T12:45:34Z).** The operator chose
     items 1 to 3. The operator confirmed items 4 to 7 in decision 166. It
     has these items:
     1. **The button that runs the step again first asks the service whether
        a first approval passkey exists.** The texts of the two endings with
        an unknown outcome tell the person to select the button to check.
        They no longer warn against a new session, because the step starts
        one only after that answer (item 4). This replaces what decision 159
        set aside, which is the text of the second state of item 5 and the
        text of item 10 of decision 155. Those two sentences change in place.
        The texts at I2, which show inside one run, don't change. The
        operator chose this.
     2. **The step writes one fixed log line for each ending.** The line
        holds no code, no token and no session. The details that point to
        log lines then hold, and they show again. The detail of the ending
        "one of the installer's own checks stops the step" changes its words,
        because that ending also covers an unexpected error and a failed
        seal. It says that the lines show what stopped the step. Decision 163
        says how the step writes the lines, one for each path to an ending.
        The operator chose this.
     3. **The text of the ending where the outcome stays unknown no longer
        names the 10 minutes.** Three of its paths come before the 10
        minutes: any other error after the first confirmation went out, a
        repeated confirmation that the service doesn't know, and a result
        question that the service doesn't know. The text says that the
        installer couldn't learn the result of this session. The operator
        chose this.
     4. **The step asks the service before it starts a session.** The service's
        capability answer gains one field, `first_passkey`. It says whether a
        first approval passkey exists: `none`, `pending` for a first
        enrollment's change that hasn't finished, or `enrolled`. This is row
        D7g. The step reads the
        field before it starts a session. If the field is `enrolled`, the step
        ends as enrolled, with the line of I3, and the warning of case 42 shows
        then too, because one approval passkey exists, and the advice to add a
        second one applies. This changes item 4 of decision 155 in place. The
        operator chose that item, and this change follows from item 4 of
        decision 162, which decision 166 confirmed. If it is `pending`,
        the step ends with a new ending, "the approval passkey's enrollment
        hasn't finished" (decision 164). Its text tells the person to select
        the button to check again. If it is `none`, the step starts as it
        does today. Today a
        run after a lost answer ends as "the service refused" although the
        passkey exists, and a run while a change is pending can make the person
        enroll twice. After the service refuses the start or the first
        confirmation, the step reads the field once more. `enrolled` ends the
        step as enrolled, `pending` ends it with the ending "the approval
        passkey's enrollment hasn't finished", and `none` ends it as today. A
        refusal can come from a passkey that came into the registry after the
        first read. With a change pending, the text that says the installer
        didn't add an approval passkey could turn false when the owner accepts
        the change later.
     5. **The service asks the owner once more when a change is pending.**
        When the field would say `pending`, the service first asks the audit
        owner once more to finish the change, through the retry that a
        confirmation already uses. With the registry empty, a pending change
        is the first enrollment's, and the owner's answer settles it: the
        field says `enrolled` if the owner accepted the change, `none` if the
        owner refused it, and `pending` if the owner still gives no answer.
        Without the retry, a pending change can stay pending for as long as the
        service runs, and the button could show `pending` each time. The
        service sends the entry through the path that a confirmation uses,
        because that path records the owner's answer on the session that owns
        the change. The call stays on the installer's protected route.
     6. **Three new rows, and their order.** Row D7g is the field in the
        capability answer, in the service, with the retry of item 5, and the
        check of the installer's client that accepts the field (decision
        163). Row D11a is the step in the installer's Python: it reads the
        field before it starts a session, ends with the new ending, reads the
        field once more after the service refuses the start or the first
        confirmation, and writes the log lines. Row D11b is the installer's
        frontend: the texts of the two endings with an unknown outcome and of
        the pending change, the three details that point to log lines, and
        the entries that let them show. Row D11a depends on row D7g, and row
        D11b depends on row D11a. Row D12 waits for all three, so an install
        can't reach the step before them. Row D11 stays built (decision 161),
        and rows D11a and D11b add to the step after it. Row D7g is about 35
        source lines and about 90 test lines, row D11a about 85 and about 220,
        and row D11b about 25 and about 55. Release R1 holds row D7g, and
        release R2 holds rows D11a and D11b. With these rows the count of pull
        requests rose from thirty-five to thirty-eight, and dmf-init had
        thirty-three of them. Decision 166 adds two more.
     7. **Open point 33 is settled, and open point 34 is new.** Items 1 to 4
        answer the three questions of open point 33. Open point 34 recorded
        that after a reload while a run was still going, the installer's page
        didn't attach to that run, at the approval step as at every other
        pause. The page offers a resume from the failed step only when it
        loads after the run has ended with an error. Whether the page should
        attach to a running run, as its own part that also covers the older
        pauses, stayed open until decision 166 settled it.

     The decision changes items 10 and 12 of decision 154 and items 4, 5,
     10 and 11 of decision 155. It changes item 2 of decision 159: its
     second group, its third group and the paragraph that follows the
     groups. It changes decisions 157, 158 and 160 in their sentence on
     the count of pull requests. It changes the introduction to "First
     enrollment" in "The screens", row I3 of "What feeds each screen",
     "Its expiry" in "Bootstrap confidentiality (G9)" and case 63. It adds
     rows D7g, D11a and D11b to "Pull requests" and to "Gates, sizes and
     callers". It changes rows D11 and D12 of "Pull requests", the count
     of pull requests below that table, rows R1 and R2 of "Releases and
     launchers" and its bullets "The slim image", "Activation gates on
     what runs" and "Installer before activation". It changes open point
     33 and adds open point 34.

163. **The plan follows rows D7g and D11a as built (2026-12-04T13:37:52Z).** The
     operator confirmed it in decision 166. It has these items:
     1. **The step writes one fixed log line for each path to an ending.**
        Item 2 of decision 162 stays the operator's choice, and this item
        says how the step carries it out. Three endings have more than one
        path with a line of its own: the service refuses the step before the
        confirmation, the service gives no usable answer before the
        confirmation, and one of the installer's own checks stops the step.
        Their lines name the call, the check or the kind of error that
        stopped the step. No line holds a value from the service, a code, a
        token or a session.
     2. **Row D7g also changes one check in the installer's client.** The
        client accepts the capability answer only with exactly the keys that
        it knows, so row D7g changes that check to accept the field, and a
        test of a full run against the service passes with it. Row D11a
        holds the client's record of the field and the step's reads.
     3. **The sizes as built.** Row D7g is 36 source lines and 380 test
        lines. Row D11a is 138 source lines and 319 test lines, where item 6
        of decision 162 estimated about 85 and about 220. The count of pull
        requests doesn't change.

     The decision changes items 2 and 6 of decision 162. It changes rows D7g
     and D11a of "Pull requests" and of "Gates, sizes and callers".

164. **The plan takes row D11b's texts and size from its pull request
     (2026-12-04T16:40:00Z).**
     The operator approved the words of the installer's texts, and confirmed
     the rest in decision 166. It has these items:
     1. **Row D11b shows the approved texts.** Once row D11b merges, the stop
        card shows the line and the detail of the two endings with an unknown
        outcome and of the new ending for a pending change, and the details of
        the three endings that point to log lines show again. The detail of
        the ending for a stopped check then says that the lines show what
        stopped this step, and the new ending's line says that the approval
        passkey's enrollment hasn't finished. The plan names the ending that
        way.
     2. **A test pins the fixed texts of the copy checks.** The step writes
        the message of a refused copy check into its log line. A test in
        dmf-init reads the source of the copy checks and checks that each
        refusal there is built from fixed text: through a helper called with
        literals, or from a fixed message. It has no row and doesn't change
        the count of pull requests.
     3. **The size of its pull request.** Row D11b's pull request changes 21
        source lines and 59 test lines, where item 6 of decision 162
        estimated about 25 and about 55.

     The decision adds a sentence to item 2 of decision 159. It changes item 4
     of decision 162 in the name of the new ending, and row D11b of "Gates,
     sizes and callers".

165. **Row D11b has merged (2026-12-04T22:03:02Z).** The operator confirmed
     it in decision 166. Row D11b merged as
     dmfdeploy/dmf-init#136. The sentences that held only before that merge
     now say what held then, or what holds now. The decision adds no rule.

     The decision changes item 2 of decision 159 in its heading, in the
     sentence before its groups and in its second and third groups. It
     changes items 2 and 4 of decision 160, and item 6 of decision 162 in
     the order of the rows.

## Decisions of 2026-12-07

166. **Two new rows, one tag, row D12's values and the confirmation of
     decisions 156 to 165 (2026-12-07T08:20:42Z).** The operator chose items
     1 to 6 (items 1, 2, 4 and 5 at 2026-12-07T08:13:57Z, items 3 and 6 at
     08:17:19Z, and the table of item 5 at 08:20:42Z). The operator hasn't
     ruled on the design of row D6b's TLS (its options, where the handshake
     runs, and a bad or renewed certificate), on the rows' names or on their
     order, and can change them. It has these items:
     1. **The service ends the page's TLS itself.** Decision 129 stands. Row
        D6b builds the listener's TLS in dmf-init before the tag.
     2. **Open point 34 is settled with its first design, in row D11c.** The
        installer names the run of an install that is still going, and after
        a reload the page attaches to it through the stream's replay from its
        first event, with no new text. Row D11c is built before the tag.
     3. **One dmf-init tag serves as releases R1 and R2,** cut after rows D6b
        and D11c are on `main`. The plan doesn't set its version.
     4. **Row D12's values.** Ports 8443 for the page, 8080 for the internal
        listener and 8081 for the audit owner. A starting limit of 20
        connections per client address, which the live check (cases 61 and
        65) can change; this amends item 6 of decision 149. A new playbook,
        `655-approval-service.yml`, imported after `650-dmf-cms.yml`.
     5. **A batch of the installer's texts** is built before the tag only
        from a table that the operator approved, and it never holds the tag.
     6. **Decisions 156 to 165 are confirmed as a block.** Items 1 to 3 of
        decision 162 stay the operator's earlier choice.

     The decision adds rows D6b and D11c to both tables of rows and to what
     rows D12, R1 and R2 wait for. It changes row D12 (rows D12a and D12
     since decision 167), rows R1 and R2, "The slim image" and the count below
     "Pull requests". It changes the headers
     of decisions 156 to 165, the counts in decisions 157, 158, 160 and 162,
     and items 4 and 7 of decision 162. It changes "Release smoke check
     (G10)" on the first tag, "Exposure record (G12)" on the bound's number,
     and open points 16 and 34.
167. **Row D12 goes in three rows, and the page's restart after a new
     certificate is recorded (2026-12-08).** The operator hasn't ruled on the
     split, the rows' names, the mount's mode and group, the place of the
     console's pin or the order of rows D12a, D12b and D12, and can change
     them. The operator accepted the manual restart of item 3 on 2026-12-08.
     Decisions 59 and 166 stand.
     It has these items:
     1. **Row D12 splits into rows D12a, D12b and D12,** which merge in that
        order. Row D12a prepares the role and the console's chart value, and
        no playbook includes the role. Row D12b writes the docs. Row D12
        stays the switch.
     2. **Row D12a sets the listener's TLS that row D12 turns on.** The
        service's Deployment passes `--page-cert-file` and `--page-key-file`
        and mounts the Secret `dmf-approval-page-tls` read only, with
        `defaultMode: 0440`. The security context of the service's pod, and
        of the audit owner's pod, has `fsGroup: 65534`.
     3. **The restart after a new certificate.** The service reads its
        certificate files only at start, so it needs a restart each time
        cert-manager writes a new certificate into the Secret. The page's
        certificate lasts as long as the CA (decision 59). The service's pod
        template carries a hash of the certificate, so a run of
        `655-approval-service.yml` after a new certificate restarts the pod.
        Row D12b's docs name the command that restarts it. Nothing restarts
        the service on its own today. Row D12c makes the service take up a
        renewed certificate without a playbook run, and it's built before the
        first renewal is due. Until then, a restart is needed after each
        renewal (open point 35). The operator accepted this risk on
        2026-12-08, and row D12 doesn't wait for row D12c. By default, renewal
        starts 30 days before the certificate ends, and the first renewal
        comes about 23 months after an install. If nobody restarts the
        service, the page stops being trusted when the old certificate ends,
        and approvals stop until a restart.
     4. **Row D12's pin of the console is a vars file** that playbooks 630 and
        650 load, and it applies where the install has a page name and no
        override, so a run of one playbook keeps it. Other installs pick the console's version as
        before.

     The decision adds rows D12a and D12b to both tables of rows and to what
     row D12 waits for, and row D12c after row D12 in both tables. It changes row D12, the count below "Pull requests"
     and the paragraph after it, "The console", decision 166's closing
     paragraph, "Activation gates on what runs", "Launcher capability signal
     (G8)" on the role and the console's tag, and open point 16.

## How an administrator approves an operation

In steady state the sandbox unseals itself, so approvals are rare: the monthly
check-in (decision 10, a passkey confirmation with no root token), enrolling or
removing a passkey, a restore, and the few changes that need a root token. A
change works like this; a restore is the same, except that dmf-init starts it.

1. **In the console**, the administrator asks for the change and clicks
   **Approve**. The console asks the approval service for a session over the
   cluster-internal address only, authenticated by its Kubernetes service
   account token. The public address never creates sessions.
2. **The console shows** a QR code with the session link, a short code such as
   `4F7-K2Q`, and the address where the approval happens, such as `dmf-ab12.local`.
   For a later enrollment, the card shows the QR code for the new device and a
   "Continue on this device" control. A second QR code, for an approving device,
   shows only after a tap on "Use another device to approve" (decision 127).
3. **On the administrator's device**, the QR code opens the approval page; on a
   laptop with its own passkey, a link does. The page shows what will happen,
   in plain words that the approval service writes from its own catalogue of
   approvable operations, for example "Rotates the password of `ops-admin`" or
   "Replaces all data with the snapshot of 2026-11-10." Nothing on the page
   comes from the console. The administrator reads it, checks that the short
   code matches the console's, and confirms with Face ID, a fingerprint, or a
   PIN.
4. **The device decrypts** its copy of the recovery keys and encrypts them
   again to the executor of this one session. The executor carries out the
   change.
5. **The page says "Approved, return to the console"**, and the console shows
   the result and the new audit entry.

The page is separate from the console on purpose:

- A passkey binds to one name, and the page needs a fixed one.
- The page must work when the console, OpenBao or ESO is down.
- Nothing runs without a passkey assertion on the page, so a compromised
  console can't approve on its own. The short code shows only that the console
  and the page refer to the same session. It can't show that the operation is
  harmless, because a compromised console could ask for a harmful one. That is
  why the page states the consequence in its own words, and why the
  administrator reads it.

The page keeps the console's look and a name shown in advance, but the real
check is the browser itself. On a wrong address, a different name, it doesn't
offer the passkey at all, because a passkey binds to its name. A spoofed page
under the right name is refused only on devices that installed the CA. A device
that tapped through the certificate warning offers the passkey there too (see
"Trusting the certificate authority"), which the sandbox accepts under
decision 75. If a device has no passkey for the address, the page says so and
names the expected address, so nobody enrolls again by mistake.

A removal starts with a list. The page doesn't show the operation text of step 3.
It first shows the enrolled passkeys, each with its label and date (decision
113), and the administrator chooses one. The approval of that removal then runs
as above, on a device other than the passkey it removes.

## The administrator's path

This section describes what the administrator sees and does when adding a device
or removing one, in the words the page would use. The operator confirmed the
target flow on 2026-12-01T12:50Z and answered the questions about it on
2026-12-01T14:12Z and 2026-12-01T15:37Z. Decisions 123 to 128 and 133 hold the answers
that changed a record. The answers that only choose a screen's words or
behavior appear where that screen is. A screen's words appear in quotation
marks, and none of them uses "copy", "bind", "assertion" or "PRF". The brackets
name the plan's source for each point. A point that the plan doesn't hold says
"not in the plan".

**Working text.** The section marks as working text only what an open point
leaves open. The result's retained time and who may ask for it are settled
(decisions 135 and 136). The screen names in the link are decision 133's. The
second half of open point 11, the page after a refusal that follows a lost
answer, is open. Decision 143 settles open point 25: the page asks for the label
as the passkey's visible name. Each place where the section uses a working text
says so. Every other point in the section is the operator's answer. The page's rebuild (D8)
builds the page's screens, D7c builds the route that screen N4 waits for, D7d builds the excluded list that N1 and W17 rest on, D9a
builds the card, and D11 builds the installer's screens. All of them are built.

**A screen says only what the page can know.** A screen states a cause, a
result or a time only where the page has evidence of its own: its own state, its
own result from the device, or an answer that the table of feeds names. No screen
says that nothing changed unless a cited case guarantees it. A text tells a
person to start again only where the page holds an answer from the server that
nothing was changed. No page holds such an answer today, so no screen says "start
again". Where nothing backs a statement, the table of feeds says "no route", and
the open points list it as a question for the operator.

**A synced passkey is on several devices.** No text says that a passkey is on
one device only, or that only one device can approve with it. A text that
mentions the device in a condition, such as "if this device already holds a
passkey", claims nothing about any other device.

### What the flow meets

The operator confirmed these seven requirements of the target flow on
2026-12-01T12:50Z. The screens named for each are in "The screens".

| # | Requirement | Screens |
|---|---|---|
| 1 | No choice after the scan: the QR code names the screen (decision 123) | P1, N1, A1 and R1, reached from the link. S stays for a link with no readable screen name |
| 2 | "Continue on this device" on the first device, one click, opens the page on the comparison (decision 127) | K2, K3 and A1 |
| 3 | One instruction per screen | P1, N1, N1b, N2, N3, A1, A2, R1 and R2 |
| 4 | Both devices say that it is done | N4, A3 and I3 |
| 5 | No accidental second enrollment | N1's line before the prompt (decision 125) |
| 6 | The name is filled in (decision 114). A name that is in use gets W19 (decision 147) | N1 |
| 7 | An own screen before each prompt that stays (decision 126) | N1, N1b, N2, A2 and R2 |

### The path in order

This is the later enrollment, for an administrator with the console open on a
first device and a new device in hand.

1. On the first device, the administrator opens the console's settings page and
   presses **Add a device**. The card shows a QR code for the new device (K2).
2. The new device scans the code. If the device doesn't yet trust the
   installation's certificate authority, the certificate step comes now, after
   the scan and before the first prompt (T1 to T4). The page then opens with
   nothing to choose (N1). The administrator may change the proposed name and
   taps **Make passkey**. The screen lock asks once.
3. The next screen explains the second screen-lock prompt before it comes (N2).
4. The last screen shows 16 characters (N3).
5. On the first device, the administrator presses **Continue on this device** in
   the card. The page opens in a new tab, directly on the comparison (A1). The
   administrator compares the 16 characters, taps **They match**, then taps
   **Approve** on the approving screen (A2), and uses the screen lock once.
6. Both devices say that it is done (A3 and N4).

Nobody types or transfers a link. The only values a person compares or types are
the 16 characters and, at the first enrollment, the installer's 8-character code
[decisions 98 and 123].

At the first enrollment, the installer shows a QR code, the page's address and
the 8-character code (I1). The new device scans the QR code, passes the
certificate step if it needs one, enters the 8-character code (P1), and then
takes the same screens as a later
enrollment (N1 to N3, then N4). The installer shows the comparison and the end
(I2 and I3).

### What the administrator needs to know

- **A fingerprint** is a short code that a screen works out from something, such
  as a certificate or a new passkey. When two screens show the same code, they
  refer to the same thing.
- **The comparison stays.** At a first enrollment and at every later one, the
  administrator compares the 16 characters of the new passkey's fingerprint
  on two screens (decisions 98, 109 and 110). The 16 characters show that the new
  device and the screen that approves it refer to the same new passkey. Without
  the comparison, a service that someone has taken over could present a passkey of
  its own and receive access to the recovery keys ("Copy design (G3)").
- **The screen-lock prompts stay, each with its own screen.** A prompt is the
  system's own dialog for Face ID, a finger on the sensor or the device PIN. The
  page can't change it, so the page shows a screen before each prompt that holds
  the step number, one sentence of why and one button, and the prompt comes only
  after the tap (decision 126). The new device shows two prompts: one to create the
  passkey and one to confirm it with the page. Samsung Internet shows three,
  because it gives no output at creation and the page asks for one extra prompt
  ("The PRF output before bind"). The approving device shows one. The counts of two
  and one are [not in the plan: the sitting's counts]. A removal shows one on the
  approving device, as the single `remove-approve` message of G11 asks for; the
  sitting didn't test it. The next sitting notes what each prompt on Android
  Chrome says (decision 126).
- **A session runs out after 10 minutes** [decision 100]. The administrator
  starts a new one from the console, or from the installer at a first
  enrollment, unless an earlier try of the same change may have an unknown
  outcome (W16).
- **A link must be opened fresh.** A link opened in a tab that already shows the
  page can leave the old screen in place [not in the plan: the sitting's
  finding]. The page reacts to a changed link (requirement 1 of "Requirements
  from the sitting").
- **The certificate step comes once per device,** after the first scan and before
  the first prompt, and a tap-through warning returns after a browser restart
  ("Trusting the certificate authority").

### The screens

Each row holds the one sentence the screen reads, its one action, what it shows
while it waits, what comes next, and the rows of "When something goes wrong" that
apply. "What feeds each screen" names what feeds each row. The screens of the
approval page are P1, N1, N1b, N2, N3, N4, A1, A2, A3, R1, R2 and S. K1, K2, K2b
and K3 are the console's card, T1 to T4 are the certificate step, and I1 to I3
are the installer's. The identifiers R1 and R2 here are the removal's screens,
and they are not the releases of "Releases and launchers".

**The link names the screen (decision 123).** The name is in the part of the link
after `#`, which only the page reads. Decision 133 fixes these four names:

| Name | The screen it opens |
|---|---|
| `first` | P1, on the new device of a first enrollment. The installer's QR code carries it (decision 128) |
| `new` | N1, on the new device of a later enrollment |
| `approve` | A1, on the approving device of a later enrollment |
| `remove` | R1, on the approving device of a removal |

D8's rebuild reads the link in one of two forms: `#<22-character session ID>`,
or `#<22-character session ID>.<name>`, with a dot between the session ID and
the name. The name is one of `first`, `new`, `approve` and `remove`. A link
whose session ID is followed by an unknown name, or by no name, opens the start
screen S. The console's card (row D9a) and the install's first enrollment (row
D11) must build their links in this form. Both are built.

A link with a readable session ID and no readable name opens S. A named screen
on a session of another kind gets the uniform refusal on a step that the kind
check rejects, and the page then shows its general text W12. The call
`credential` has no kind check, so it is subject to its other checks only
("Limits and the uniform refusal (G4)", case 67).

#### The console's card

The card shows the heading "Approval sessions", the sentence of K1 and the two
buttons. For a started session it shows the QR code, the short code, the address
and the expiry. The short code has no screen that reads it at an enrollment, and
it stays for now (the operator's answer of 2026-12-01T14:12Z). The card shows
nothing while its value is off (case 43). A session lives in the card's state
only.

| Screen | The one sentence read | The one action | While it waits | What comes next | Wrong |
|---|---|---|---|---|---|
| K1. The card at rest | "Add a device to this installation, or remove one. A session lasts 10 minutes." | Press "Add a device" or "Remove a device" | "Starting the session." | K2 or K3 | None |
| K2. A session to add a device | "Scan this code with the new device." Below it: "Continue on this device" and "Use another device to approve" | Scan with the new device. Or press "Continue on this device", which opens the page in a new tab, so the card stays on screen. Or press "Use another device to approve" | The card shows the QR code, the address and the expiry. It doesn't know the session's progress | N1 on the new device. A1 in the new tab. K2b after the second press | The card's own message when the start fails |
| K2b. The second code, for an approving device | "Scan this code with a device that has a passkey for dmf-ab12.local." | Scan with that device | The card keeps the first code too. Nothing else changes | A1 on the scanning device | W11 |
| K3. A session to remove a device | "Scan this code with a device that already has a passkey, or continue here." Below it: "Continue on this device" | Scan, or press, which opens the page in a new tab | As K2 | R1 | W11 |

K2b shows only after a press on "Use another device to approve" (decision 127).
Its code carries the same session ID as K2's code and a different screen name,
`approve` (decision 133, case 70).

#### The certificate step

The step stays separate from the flow, and it keeps its own screens. A device
trusts the installation's certificate authority once, after the first scan and
before the first prompt. The operator chose that order on 2026-12-01T14:12Z.
Decision 76 says only that a device installs the authority once, and the plan
states no order elsewhere. A browser built on WebKit shows its warning when the
page loads, and the administrator taps through. A browser built on Chromium
refuses passkeys on a page with a certificate error, and the page then shows T4.
A tap-through warning returns after a browser restart ("Trusting the certificate
authority").

The installer shows the platform's steps for the first device, and the console's
settings page shows them for a later device (decision 116). The approval
service's own listener offers the file, and an already trusted device shows the
fingerprint to compare (decision 117). On Android, the steps install the
authority first and then compare, and tell the administrator to remove it if the
fingerprints differ (decision 118).

| Screen | The one sentence read | The one action | While it waits | What comes next | Wrong |
|---|---|---|---|---|---|
| T1. The installer, first device | "Your device must trust this installation once. Choose your device to see the steps." Then the platform's steps | Choose the platform. Install and trust the certificate, or on a browser built on WebKit tap through the warning | None | The page that the scan opened, on P1 | W15 |
| T2. The console's settings page, later device | "Compare this fingerprint with the one in your device's certificate details. The steps for your device say when to compare." Then the platform's steps | Choose the platform and follow the steps | None | The page that the scan opened, where the enrollment continues at N1 | W15 |
| T3. The device's own check | "In the certificate details on this device, find the fingerprint. It must match the one on the other screen." | Compare | None | The page that the scan opened, where the enrollment continues | W15 |
| T4. The page, after the browser's certificate error | "This browser needs the installation's certificate before it can make a passkey." Then the steps and a QR code (decision 76) | Follow the steps, then reload this page | None | N1, or P1 at a first enrollment | W15 |

#### First enrollment

The first passkey is made at install, with the installer's screen and an
8-character code ("First enrollment (decision 98)"). The installer's web
interface shows the QR code of the link (decision 128). D11, which builds the
installer's screens, is built. Its step runs right before the installer's
pause "Complete passkey enrollment" (decisions 152, 154 and 156). A run of
the step that starts again first asks the service whether a first approval
passkey exists, and I3 shows at once when one does (decision 162).

| Screen | The one sentence read | The one action | While it waits | What comes next | Wrong |
|---|---|---|---|---|---|
| I1. The installer shows the first enrollment | "Scan the QR code with your device, then enter the 8-character code shown here. The 8-character code appears only here." The QR code, the page's address and the 8-character code | Scan with the new device | "Waiting for an approval passkey on your device. A session lasts 10 minutes." | P1 on the device. I2 once the device is ready | W2 |
| P1. Enter the code (page, new device) | "Enter the code that the installer shows." | Type the 8 characters and tap "Continue" | None. The page sends nothing at "Continue" | N1 | None |
| I2. Compare and confirm (installer) | "Does your device show these 16 characters?" | Answer "Yes, they match" or "No, cancel". "No, cancel" ends the enrollment with a message in the install's stop card, and the person runs the step again (decisions 152 and 155). After a lost answer, or an answer that says the change hasn't finished, "Try again" shows, and a tap asks the result question first (decision 155) | "Confirming." | I3 | W9, W12, W16, W21 |
| I3. Done (installer) | "The approval passkey is enrolled." The second-passkey warning of case 42 shows once on the install's last screen, if it applies, and never blocks (decisions 152 and 155) | None | None | None | None |

After a refused first request, W3 shows with a button, "Type the code again"
(decision 150). The button opens P1, and the name that the person typed stays and
shows again on N1.

#### The new device

The same screens serve a first and a later enrollment. If the browser needs the
extra confirmation, N1b shows between N1 and N2.

| Screen | The one sentence read | The one action | While it waits | What comes next | Wrong |
|---|---|---|---|---|---|
| N1. Make the passkey | "The next prompt asks for your fingerprint, face, or PIN to make a passkey for dmf-ab12.local." The name field holds the proposal, for example "iPad, Chrome, 2 Dec 21.45" (decision 147 item 6). Under it: "If the prompt offers a passkey you already have for dmf-ab12.local, you can cancel the prompt." | Tap "Make passkey". Change the name first if wanted | "Making the passkey. Confirm with your fingerprint, face, or PIN when asked." | N2, or N1b | W3, W4 to W8, W17, W19 to W24 |
| N1b. One more confirmation (only if the registration returned no output) | "One more prompt asks for your fingerprint, face, or PIN." Behind the info symbol: "This browser didn't return what the page needs when it made the passkey." | Tap "Confirm" | "Confirm with your fingerprint, face, or PIN when asked." | N2 | W4, W8, W20, W22, W23 |
| N2. Confirm the passkey for this session | "The next prompt asks for your fingerprint, face, or PIN to confirm the new passkey for this session." | Tap "Confirm" | "Confirming. Use your fingerprint, face, or PIN when asked." | N3 | W8, W10, W12, W20 to W23 |
| N3. Compare | "Check that the approving device shows these 16 characters: ABCD EFGH JKLM NPQR." At the first enrollment: "that the installer shows" | Compare. Tap "Cancel" if they differ | "Approve on the other device. A session lasts 10 minutes." A "Cancel" button stays visible. The page asks the service for the result with its own credential ID (decision 124). It asks on its own, as decision 144 sets out | N4, once the page has the answer `done`. Until the route is built (D7c), or while the answer is "not yet", the page stays here. If the session's 10 minutes pass first, W2's text for the new device shows | W2, W9, W10 |
| N4. Done (new device) | "This passkey is enrolled. It can approve from now on." | None. The screen holds this message and nothing else. It shows no second-passkey warning, which A3 shows at the same moment (the operator's answer of 2026-12-01T15:37Z) | None | None | None |

N4's words rest on the answer `done`, which says only that the registry holds
this passkey at the moment of the call. The registry holds each credential
together with its copy, and an enrollment adds exactly one of each in one
transaction ("Transaction protocol (G1)", the registry record and "One copy";
case 24), so an entry that the registry holds has its copy. N4 therefore claims
nothing that the answer's entry can't back.

The name field stays on N1 and gets no screen of its own (the operator's answer
of 2026-12-01T15:37Z; decision 114). N1's line before the prompt says what the
device will do and that a person can cancel the prompt when it offers a passkey
they already have for the address. It says nothing about
which device or store holds a passkey, and it claims no more than decision 80
supports. At a later enrollment, the browser may refuse to make a second passkey
because of decision 134's excluded list. The page words that refusal in W17,
which says only what the page knows.

N1b shows only after the page's own result from the device holds no output at
registration ("The PRF output before bind").

Decision 136 says who may ask for the result, and decision 135 says how long the
answer stays available. N3 asks under decision 124, and the answer is `done` only
when the call passes its checks and the registry holds the credential.

#### The approving device

| Screen | The one sentence read | The one action | While it waits | What comes next | Wrong |
|---|---|---|---|---|---|
| A1. Wait and compare | "Check that the new device shows these 16 characters: ABCD EFGH JKLM NPQR." Before the 16 characters show: "Waiting for the new passkey's details. Keep this page open." Behind the info symbol: "They appear after the new device finishes its steps." After 60 seconds without them: "Still waiting. Keep this page open, or open the link again from the console." Behind the info symbol: "The new device may not have finished, this link may be for a different step, or the session may have ended." | Tap "They match" or "They differ, cancel" | The page asks for the details again every 5 seconds until it has them, and keeps them once it has them ("Copy design (G3)", "The fingerprint at a later enrollment") | A2 | W2, W9, W10, W11, W12, W20 |
| A2. Approve | "The next prompt asks for your fingerprint, face, or PIN to approve the new passkey." | Tap "Approve" | "Adding the new passkey. Keep this page open." After a lost answer of the last request, W21 shows with the button "Try again" (decision 152) | A3 | W2, W11, W12, W16, W20, W21, W23 |
| A3. Done | "The new passkey was added. It can approve from now on." The second-passkey warning if it applies, and nothing else | None | None | None | None |

**A refusal at A1 can't be told apart.** The merged service refuses the approving
page's first call, `credential`, until the new device's confirm step has passed,
with the same refusal as an ended session. The same refusal also comes for any
other check that the call fails. The kind check doesn't refuse `credential`, so
a screen name that doesn't fit the session's kind doesn't cause a refusal by
itself (case 67). Every refusal is the
same `404` ("Limits and the uniform refusal (G4)"), so the page can't say which
cause it met. A1 therefore shows the "Still waiting" sentence after 60 seconds,
and it names only what the page can check: it asked and got refused. The
operator chose the interval of 5 seconds and the hint after 60 seconds on
2026-12-01T14:12Z. Each refused call is counted for that session only and adds a
line to the failed-attempt counter's ring. A session adds at most 120 lines over
its 10 minutes, and the ring keeps the last 1,000 (case 72, case 14). If 10
minutes have passed since the page opened the link, A1 shows W2's text for other
screens.

#### Removal

The removal's list and its screens keep their cases (decision 113; cases 46 to
51). A removal shows one prompt, on the approving device.

| Screen | The one sentence read | The one action | While it waits | What comes next | Wrong |
|---|---|---|---|---|---|
| R1. The list | "These passkeys are enrolled. Choose the one to remove." Each entry shows its label and its date. The list holds every enrolled passkey. An entry without a label or a date doesn't draw (decision 147 item 4) | Tap one entry | "Loading the passkeys." | R2 | W2, W12, W13, W25 |
| R2. Remove | "Remove Anna's iPad, added 12 Nov 2026? It can no longer approve anything. Removing it doesn't change the recovery keys, and the next prompt asks for your fingerprint, face, or PIN." Behind the info symbol: "If it approved a new device or an operation, it has seen the recovery keys, and removing it doesn't change them." If the list held exactly two passkeys, the second-passkey warning shows under this sentence, before the action. The list holds no approval history, so the screen doesn't say whether it has | Tap "Remove" | "Removing the passkey. Keep this page open." | "The passkey was removed." and nothing under it | W11, W12, W13, W16, W18 |

R2's sentence about the recovery keys rests on decision 81, which says that a
removed device has seen the recovery keys during earlier approvals. An approval
of an operation and an approval of a new device each decrypt the approving
device's own copy ("How an administrator approves an operation", step 4; "Copy
design (G3)"). A removal's approval carries an empty `recipient` (G11, the row
for `remove-approve`), and the plan doesn't show that it handles the recovery
keys, so the sentence doesn't count it.

#### The start screen

S shows only when the link has a readable session ID and no readable screen name
(decision 123).

| Screen | The one sentence read | The one action | While it waits | What comes next | Wrong |
|---|---|---|---|---|---|
| S. Start (page) | "What do you want to do?" | Choose one of "Set up the first passkey", "Add a passkey on this device", "Approve a new device" or "Remove a passkey". The page then shows that screen only | None | The chosen screen | W2 |

A link with no session ID, or one that the page can't read, gets no screen with
a choice. The page shows "Open the link from the console or the installer." Behind the
info symbol: "This page works only with the link that the console or the
installer gives you." That text rests on the page's own state:
the address holds no session. S feeds on no route, because a link names a
session and no answer says what kind it is until a step runs. The page asks the
person, with one start control on screen at a time.

### When something goes wrong

The public listener answers a refused call with the same bytes whatever the
reason ("Limits and the uniform refusal (G4)"), so the page words a refusal from
its own state and never from the answer. A refusal alone never tells the page
its cause: the same answer comes for a wrong code, an ended session, a failed
check, a changed list or a link meant for another step. So a message names one
cause only where the page has evidence of its own, and the table says what that
evidence is. Every other refusal gets the general text of W12, which names the
possible causes and claims none. A message never shows a code, a session ID or a
credential ID. The excluded list of decision 134 is in the registration options
that the page hands to the browser. It is not a message, and the page shows none
of it.

**The rule for a message's form.** A message is one short line. A detail that a
reader needs only sometimes goes behind an info symbol that opens on a tap or a
key press (decision 150). Each message has a stable key, and English is its
source text. A key that isn't in the table is an error at the lookup, so a
wrong key fails a test and never shows. A table cell holds the short line in
quotes, and a detail follows it as `Behind the info symbol: "..."`.

**The rule for a reference.** A message that the page shows because one of its
own checks stopped it ends its detail with the line "Reference:" and the
message's own key, for example "Reference: binding" (decision 151). These are
W4, W5, W6, W7, W10, W18 and W20, and their cells don't repeat the line. A row
that has no other detail, W6, W7 and W18, shows the symbol with the reference
alone. The key isn't translated. A refusal, a lost answer and the page's own
clock show no reference, and no reference comes from an answer of the service.

**The rule for a restart message.** A message tells the person to start again,
or to cancel and start again, only where the page holds an answer from the
server that nothing was changed, or where the only requests sent were a read
and a `begin`, which change nothing (W25). Some texts show after
a request that makes a change was sent, by this page or by another screen or
device, while the page holds no answer about that change's outcome. Such a text
tells the person in its visible line not to start a new session until the
result is known. These are W2, W3, W9, W10, W12, W16, W20 and W21. W9 carries
it on both devices, because one text serves both. A text shown after only a
`begin` or a read, or with an answer in hand, doesn't need it. The page's
own clock, its own check and its own result from the device aren't answers from
the server. A refusal is the
uniform refusal and says nothing about a change. The only definite answer in
the merged code, `refused` from the audit owner, never reaches the page
("Transaction protocol (G1)", "A definite refusal and an unknown outcome"). No
page holds an answer that nothing changed, so no screen says "start again".
W25 says to open the link again, because only a read and a `begin` were sent
there (the rule for a restart message). A text that says "try again" for the
same step on the same screen, after the
page's own cancel or the page's own failed prompt, isn't a restart of the
change, and the table keeps it.

| # | What happened [source] | What the page says | What the administrator does |
|---|---|---|---|
| W2, new device | The page's own clock shows that more than 10 minutes have passed since it opened the link, on N3 or after it. The new device can't tell an ended session without a change from a change that is done or whose outcome is unknown (W16) [decision 100, case 3] | At a first enrollment: "This session has ended. Check the installer to see if the passkey was added, and don't start a new session until you know." Behind the info symbol: "If it says the change hasn't finished, follow its text." At a later enrollment: "This session has ended. Check the approving device to see if the passkey was added, and don't start a new session until you know." Behind the info symbol: "If it says the change hasn't finished, follow its text." | Look at the other screen. Don't start a new session for the same change while its outcome may be unknown |
| W2, other screens | The page's own clock shows that more than 10 minutes have passed since it opened the link. Another tab or device may have sent a change whose outcome is unknown (W16), and no answer says it didn't [decision 100, case 3]. A refusal without that evidence gets W12 | "The 10 minutes for this session have passed. Don't start a new session until you know the result." Behind the info symbol: "A change that another screen or device sent may be complete or may still finish. If another screen says the change hasn't finished, follow its text." | Don't start a new session for the same change while its outcome may be unknown |
| W3, first enrollment | The register step is refused. The code may be wrong, used or burned, another device may have registered first, or the session may have ended, and the page can't tell which [cases 29, 30, 31 and 33, "First enrollment (decision 98)", "Limits and the uniform refusal (G4)"] | "This didn't work. Follow the installer's text, and don't start a new session until you know the result." Behind the info symbol: "The code may be wrong. Someone else may have used this code first, or the session may have ended. If the installer doesn't show your 16 characters, the change may still finish." | Follow the installer's text, or tap "Type the code again" |
| W3, later enrollment | The register step is refused. Another device may have registered first, or the session may have ended, and the page can't tell which [cases 30 and 31, "Limits and the uniform refusal (G4)"] | "This didn't work. Follow the approving device's text, and don't start a new session until you know the result." Behind the info symbol: "Someone else may have started this session first, or the session may have ended. If the approving device doesn't show your 16 characters, the change may still finish." | Follow the approving device's text |
| W4 | No output for the passkey's key, in the page's own result from the device [case 35] | "This passkey can't protect the recovery keys. Try another device or browser." Behind the info symbol: "The page stopped before it enrolled the passkey." | Use another device |
| W5 | The page's own result reports that it isn't a passkey on this device [case 36, decision 104] | "Use a passkey that's on this device." Behind the info symbol: "Security keys and a phone nearby aren't accepted here." | Create the passkey on this device |
| W6 | The page's own result names an algorithm other than ES256 [decision 106]. A refusal by the verifier alone gets W12 | "This device made a passkey that this page doesn't accept. Try another device or browser." | Use another device |
| W7 | The page's own result shows no PRF feature [decision 106]. A refusal by the verifier alone gets W12 | "This device can't use a passkey to protect the recovery keys. Try another device or browser." | Use another device |
| W8, first tap on N1 | The first tap on "Make passkey" does nothing on Samsung Internet ("Device test, 2026-11-30", "The PRF output before bind"). The page knows only that no result came back | "If nothing happened, close the browser completely, open the link again, and tap 'Make passkey'." | Restart the browser and reopen the same link. Don't start a new session for the same change while its outcome may be unknown |
| W8, on N1b and N2 | The prompt ends within one second on the extra "Confirm" screen or on the "Confirm" screen of N2. The page knows only that no result came back | "The prompt didn't finish. Tap 'Confirm' to try again." | Tap "Confirm" again |
| W9 | The 16 characters differ [decision 109, case 32] | "Cancel on the other device too, and don't confirm there. Don't start a new session until you know the result." Behind the info symbol: "Someone else may have made a passkey." | Cancel on every screen |
| W10 | The page's own check finds a binding that doesn't match [case 34]. The check stopped the page before it sent anything, and no answer says that no other screen or device sent the change | "The details from the service don't match what the new device made. Cancel here, and don't start a new session until you know the result." Behind the info symbol: "Another screen or device may already have sent the change." | Cancel here. Don't start a new session for the same change while its outcome may be unknown |
| W11 | The device returned no passkey. The device gives the same result when it has no passkey for the address and when the administrator cancels, so the page can't tell which ["How an administrator approves an operation"]. "Try again" is the same step on the same screen | In a removal: "The prompt returned no passkey. Try again, or use a device that has a passkey for dmf-ab12.local." Behind the info symbol: "Using a device that has one keeps you from enrolling again by mistake." On the approving device at a later enrollment: "The prompt returned no passkey. Try again, or use a device that has a passkey for dmf-ab12.local." Behind the info symbol: "Using a device that has one keeps you from enrolling again by mistake. On the console, 'Use another device to approve' shows a code for such a device." (decision 127) | Try again, or use a device that has a passkey |
| W12 | A step of a change is refused, and the page has no evidence of its own for the cause. The cause may be an ended session or a link meant for a different step. It may also be a failed check, a list of passkeys that changed, or a record that the audit owner refused. The bind step on N2 is one of the refused steps. A refusal of the result call that "Try again" makes at A2 also gets W12 ["Limits and the uniform refusal (G4)", "Transaction protocol (G1)", "A definite refusal and an unknown outcome", case 24, case 67]. A lost answer at a removal's list or choice is no refusal and gets W25 | At an approval step, and at the last request of an approval: "The service refused this step. Don't start a new session until you know the result." Behind the info symbol: "The session may have ended, the link may be for a different step, or the passkeys may have changed. If this repeats, ask the person who runs the installation." At N2: "The service refused this step. Don't start a new session until you know the result." Behind the info symbol: "The session may have ended, the link may be for a different step, or the passkeys may have changed. If this repeats, ask the person who runs the installation. You can remove the unused passkey in the device's passkey settings." In a removal: "The service refused this step. Don't start a new session until you know the result." Behind the info symbol: "A passkey can't remove itself, so if you chose this device's own passkey, use another device. If this repeats, ask the person who runs the installation." | Don't start a new session for the same change while its outcome may be unknown. If another screen says the change hasn't finished, follow its text |
| W13 | The page's own list holds one passkey [decision 113, cases 21 and 22]. The page offers no entry to remove, so no refusal is needed. The page can't know before the approval which passkey the device will use, so a removal of the approving passkey itself is refused and gets W12 | "The last passkey can't be removed. Add a passkey first." | Add a passkey |
| W14 | The second-passkey warning [case 42, "The second-passkey warning"] | See the rules below | The warning never blocks anything |
| W15 | The device doesn't trust the address ("Trusting the certificate authority") | Nothing: the page doesn't load, and the browser shows its own warning. Screens T1 and T2 say what to do | Do the trust step |
| W16 | The audit owner gives any answer other than `written` or `refused`, or none, so the outcome is unknown. The service keeps the change pending, sends it again, and starts no other passkey change until the owner answers `written` or `refused` ["Transaction protocol (G1)", "A definite refusal and an unknown outcome"]. A removal shows W16 for this answer, and A2 shows it after the second request, with "Try again" (decision 152) | "This change hasn't finished yet. Keep this screen open and tap 'Try again', and don't start a new session until you know the result." Behind the info symbol: "It may still finish, and you can't add or remove another passkey until it does. If it still hasn't finished, ask the person who runs the installation before you start anything new." | Try again on the same screen. Don't start a new session for the same change |
| W17 | At a later enrollment, the browser's create call on N1 rejects with the error that the browser's specification gives when a credential in the excluded list matches (decision 134). The page knows only that the browser refused for the list, from that error. It doesn't know which device or store holds the passkey. Any other error gets the rows above ("Device test, 2026-12-01"; cases 73 to 75) | "The browser didn't make a second passkey for dmf-ab12.local. Don't try again with the same password manager." Behind the info symbol: "The browser refuses when the password manager that the prompt used already holds an enrolled passkey for this address." | None on this screen. The page doesn't tell the person to try again |
| W18 | The page's own check of the service's message fails on the confirm step of a removal, before any prompt (the check of purpose, entry, host, session and empty recipient). The page stopped before it asked for a passkey and sent nothing more | "This page didn't remove the passkey." | None. The page offers no action |
| W19 | At N1, the register `begin` answered `in-use`, so the name is the same as an enrolled passkey's name (decision 147). The page stopped before it asked the browser for a passkey | "A passkey with this name is already enrolled. Choose another name." Behind the info symbol: "Capital letters and extra spaces don't make a name different." | Change the name and tap "Make passkey" again |
| W20 | One of the page's own checks of the service's values fails: the register offer, the excluded list of decision 134, or the `released` or `done` answer of an approval. On the screens of an enrollment, an error in the page's own work that is neither a refusal nor a failure that another row names gets this text too. The page can't tell what went wrong, and no answer says whether another screen sent a change. N1 shows it for the register offer and the excluded list, and A2 for the two answers. N1b, N2 and A1 show it for an error in the page's own work | "Something went wrong, so this page stopped. Don't start a new session until you know the result." Behind the info symbol: "The page stopped to be safe. If this repeats, ask the person who runs the installation." | Don't start a new session for the same change while its outcome may be unknown. If this repeats, ask the person who runs the installation |
| W21 | A request of an enrollment gets no answer from the service, for example when the connection is lost. The page can't tell whether the step worked. N1, N2 and A2 show it. A removal shows W25 for a lost answer of its list or choice and W16 for its last request, and A1 asks again | "The service didn't answer. Don't start a new session until you know the result." Behind the info symbol: "This step may or may not have worked. Check your connection." The page shows no button, except at A2 after the second request or after the result call that "Try again" makes, where "Try again" shows (decision 152) | Check the connection. Don't start a new session for the same change while its outcome may be unknown |
| W22 | The person denies or ignores the passkey prompt, or it times out: the browser's `NotAllowedError` after the first second. N1, N1b and N2 show it. At A2 and in a removal the same case is W11 | "You canceled the prompt, or it timed out. Try again." | Try again |
| W23 | The passkey call fails for a reason the page doesn't name. A cancel, a time-out and a fast failure have their own texts. N1, N1b, N2 and A2 show it. In a removal the same case is W11 | "The passkey step failed. Try again, or use another device." | Try again, or use another device |
| W24 | The typed name breaks the rule of the label (decisions 142 and 143), and the page stops before any request. N1 shows it | "Use 1 to 40 characters: A to Z, digits, and spaces." Behind the info symbol: "Also allowed: , ' . - The name starts with a letter or a digit." | Change the name and tap "Make passkey" again |
| W25 | A removal's list or choice gets no answer from the service, for example when the connection is lost. The list call is a read, and the choice call is a `begin` that builds a message, so no request that makes a change was sent. R1 shows it [decision 152] | "The service didn't answer. Check your connection and open the link again." | Check the connection and open the link again |

Row W1 is withdrawn (decision 149).

After an unknown outcome, the text stays "ask the person who runs the
installation" (W12, W16, W20) until the console shows the service's recent
refused steps (open point 29). The operator will revisit it once decision 124's
route is built, and the second half of open point 11 stays open.

W14's rules stay as case 42 and "The second-passkey warning" have them: it shows
for one passkey, for unknowns only, and for two passkeys in one claimed group, and
it clears for two explicitly claimed groups. Its text states only what is true
for the count. Decision 145 gives one sentence for any count: "Keep at least two
passkeys, so a lost device or account doesn't lock you out." At A3 the text is:
"Add a passkey that lives in another account. Keep at least two passkeys,
so a lost device or account doesn't lock you out." Behind the info symbol:
"The number of passkeys per account is what you reported. This page doesn't
verify it." This text holds for each count
that case 42 shows the warning for: one passkey, unknowns only, and two passkeys
in one claimed group. At R2 the text is the one
sentence alone, because the count there is the list's own count of passkeys.
It shows one word, "Recommended" (or "Warning" in public mode), with an icon.
The page has no signal of the public mode, so it shows "Recommended" in every
mode today. "Warning" waits for such a signal, and no row of "Pull requests"
builds one (decision 149).

### What feeds each screen

| Screen | Fed by |
|---|---|
| K1 | The card's own state |
| K2, K2b and K3 | The service's answer to the start: the session, the code and its time (decision 127, D9a). Nothing for the session's progress |
| T1 | The installer, which serves the certificate and shows its fingerprint ("Trusting the certificate authority") and the steps (decision 116). The administrator picks the platform, because the browser's user agent reports a Mac on an iPad |
| T2 | The console's settings page, which shows the fingerprint and the steps (decision 116), and the approval service's own listener, which offers the CA file (decision 117). No row of "Pull requests" builds the console's steps yet |
| T3 | Nothing on the page's side. The device's own settings |
| T4 | The page's own result: the browser's error "WebAuthn is not supported on sites with TLS certificate errors" (decision 76) |
| I1 | The installer, from the answer that creates the bootstrap record: the session, the code and its time |
| P1 | Nothing. The page keeps the code and sends it in `begin` of the register step on N1 |
| N1 and N2 | `begin` and `finish` of the register step, then `begin` and `finish` of the bind step. At a later enrollment, `begin` of the register step also carries the excluded list of decision 134, which D7d builds. The label proposal is from the device and needs nothing. The register `begin` and `finish` both carry the label (decisions 114 and 147). `finish` takes it today |
| N1b | The page's own result from the device: no output at registration ("The PRF output before bind") |
| N3 | Nothing for the 16 characters, which the page works out from its own result and the session ID ("Bootstrap confidentiality (G9)"). For the wait: the result call of decision 124, which D7c builds. Decisions 135 and 136 fix its retained time and who may ask |
| N4 | The result call of decision 124 (answer `done`), which D7c builds (open point 11) |
| I2 | The installer, from its own calls to the internal listener, and from the result question after a lost answer (decision 154) |
| I3 | The answer that confirms the record, or the result question's `done` after a lost answer (decision 154), or the capability answer's field `first_passkey` with the value `enrolled`, which the step reads before it starts a session (decision 162) |
| A1 | `credential`, which returns the new passkey's stored values once the new device's confirm step has passed. Before then it gets the uniform refusal |
| A2 | `begin` of the enroll-approve step, then the first request of `finish` (the approver's own stored values and the one-time secret), then the second request. After a lost answer of the second request, or an answer that says the change hasn't finished, a tap on "Try again" makes the result call of decision 124 with the new passkey's credential ID |
| A3 | The answer of the second request of `finish`, or the result call's `done` after "Try again" |
| R1 | Decision 113's answer: the removal session's first `begin`, which names no credential |
| R2 | `begin` of the remove-approve step, which names the credential. The words are the page's own. "The passkey was removed." comes from the answer of `finish` that says the change is written |
| S | No route. A link names a session, and no answer says what kind it is until a step runs. The page asks the person |
| W-screens | The page's own state and its own result from the device, except W19, which comes from the register `begin`'s `in-use` answer (decision 147). W20 comes from the page's own check of the service's values, or from an error in the page's own work that no other row names. W21 comes from a request that gets no answer, and W25 from such a request at a removal's list or choice. The reference of a row that shows one is the key of the page's own check, and no answer feeds it. No refusal names a reason (G4). The `in-use` answer is a `200` and is no refusal. W12's pointer to the list is backed by R1 inside a removal session. W17 is fed by the page's own result from the browser, and no answer of the server feeds it. The removal's list of passkeys, with label and date, is shown only inside a removal session. Decision 134's excluded list holds IDs only and is for the browser, and the page shows none of it. A way to see the enrolled passkeys outside a removal session, or to learn an earlier try's result, is no route (open point 11). W16 is fed by the answer that says the change hasn't completed ("Transaction protocol (G1)", "Commit") |

### Requirements from the sitting

The device sitting of 2026-11-30 showed six faults in the page. Each is a
requirement on the screens above [not in the plan: the sitting's findings]:

1. A link opened in a tab that already shows the page loads that session. The
   page reacts to a changed link, or it says "Reload this page once to open the
   new session."
2. The warning shows its label once. It never reads "Recommended: Recommended".
3. The warning's text is true for the number of passkeys (W14). With two passkeys
   it never says "One passkey is a single point of loss".
4. After the passkey is made, the new device says it waits for the other side and
   keeps a "Cancel" button visible (N3).
5. One start control shows at a time (S).
6. A finished page clears its buttons, its 16 characters and its start controls
   (N4, A3).

## Design properties from the reviews

- **Two tiers, and what the split does and doesn't protect.** The service
  runs as two processes with separate identities. The executor holds the
  Kubernetes-auth identity, accepts no traffic from outside the cluster, and
  has a NetworkPolicy to match. The device encrypts the recovery keys to a key
  that the executor makes for each session, and the public tier relays only
  that ciphertext. So the code that parses internet input can't reach the
  executor's identity, and the public tier's server side never handles the
  keys in clear.

  The split doesn't take the public tier out of the trust boundary. The
  public tier serves the page's JavaScript, which runs in the passkey's origin
  and handles the PRF output and the decrypted keys. A compromised public tier
  could serve code that sends them elsewhere, and TLS doesn't protect against
  the server itself. The plan accepts this risk for the sandbox lane and
  narrows it in three ways. The page's code is static, built into the image,
  and served read-only by a small server that answers only plain file
  requests. The session API is separate from it. The executor signs its
  per-session key, so the page refuses a substituted key.
- **A closed catalogue of approvable operations.** The service holds the list:
  each operation's plain-language consequence, its pinned policy and digest,
  and the parameters it accepts. The console can only choose an entry and
  supply parameters that the catalogue validates. Slice B defines it, and
  slice D renders from it.
- **Failed attempts don't fill the audit record.** Unauthenticated failed
  attempts go to a separate counter with its own cap; the chained record keeps
  room for authenticated entries. Rate limits are keyed per session and per
  source address, so an attacker can't lock the administrator out with a
  single global limit.
- **Enrolling and removing passkeys needs an enrolled passkey.** A console
  session alone can never add or remove a passkey. After the first enrollment
  at install, a new passkey needs approval by an enrolled one. In the sandbox
  lane the recovery package restores only (decision 79). No passkey approves
  its own removal
  (decision 45).
- **The page's certificate stays valid.** Its lifetime equals the CA's
  (decision 59), and the certificate manager renews it on the node. The console warns 30 days before expiry.
  The check-in and approvals keep working until the certificate expires. The
  node holds the certificate and its key as a plain Kubernetes Secret; the
  service needs no ExternalSecret, no OpenBao, and no console to start. It
  terminates its own TLS, so no other component sees the session traffic.

## Public mode

Public mode is weaker than LAN mode, and the plan says so:

- The page answers only while an approval is pending, or while a finished
  enrollment's result can still be asked (decision 124). It returns 404 at
  every other path and time.
- Rate limits and the failed-attempt counter apply, and the console and
  dmf-init warn that this sandbox approves over the public internet.
- The page serves a certificate from the install's local CA, as in LAN mode
  (decision 76). Devices tap through the warning (browsers built on WebKit) or
  install the CA. A device that taps through accepts any certificate, so the
  private CA pins nothing against someone who controls the IP or the wildcard
  DNS answer for it. Public mode still relies on the fixed IP staying the
  operator's and on the wildcard DNS service.

## Trusting the certificate authority

The CA install is the fallback, and tap-through is the default. A device takes one of two
paths (decision 76):

- **Tap through, for browsers built on WebKit.** The administrator taps through
  the certificate warning, and the browser then accepts passkeys on the page.
  On iPadOS, the page loads only when you go back and reload it after tapping the "visit this website" link. The
  warning returns after a browser restart, so it is routine.
- **Install the CA, for browsers built on Chromium.** These browsers refuse
  passkeys on a page with a certificate error. When the page gets the error
  `WebAuthn is not supported on sites with TLS certificate errors`, it offers
  the guided CA install.

After a tap-through, the browser no longer refuses a spoofed `.local` page, so
an attacker on the LAN could imitate the page. The plan accepts this, because
the sandbox is an unsafe, ephemeral learning environment (decision 75).

- **One CA install covers the console and the page.** The CA exists in both
  modes (decisions 58 and 76). Its key is on the node, so the certificate
  manager renews both certificates there, and a copy is in the recovery
  package.
- **The first device gets the CA from the workstation, and a later device gets
  it from the approval service.** dmf-init serves the CA
  download for the first enrollment from the workstation and shows the CA's
  fingerprint there; the console shows the fingerprint too. For a later device,
  the approval service's own listener offers the CA file, and an already trusted
  device shows the fingerprint to compare (decision 117). The administrator
  compares it with the fingerprint in the device's certificate details. The
  installer shows the steps for each platform for the first device, and the
  console's settings page shows them for later devices (decision 116). They show
  where to find the fingerprint on each platform. The administrator picks the platform, because the browser's user
  agent reports a Mac on an iPad.
- **On Android, the steps install the CA before the administrator compares.**
  The steps tell the administrator to remove the CA if the fingerprints differ
  (decision 118).
- **After the CA is trusted, a spoofed `.local` name can't approve.** This
  holds only for devices that installed the CA. Another device on the LAN can
  claim the name, but it can't present a certificate from the CA. The browser
  refuses the page and doesn't offer the passkey. A spoofed name can block
  approvals; it can't approve or capture key material.
- **The CA has a lifetime and a reissue rule.** dmf-init sets the CA's
  lifetime at install. It reissues the CA, and every device trusts the new one,
  when the recovery package or the workstation store is compromised. A lost
  device alone doesn't require it, because devices never hold the CA
  key. The key on the node (decision 58) is inside the accepted local-root
  risk. Decommissioning removes the CA from every device, as WP7 required for a
  kit.

## Residual risks

| Threat | What limits it | Accepted for the sandbox lane |
|---|---|---|
| Root on the node during an approval | The page, the executor and the keys meet on the node | Yes, the lane's accepted local-root risk |
| Compromised workstation (CA key, dmf-init store, package) | It equals the package holder. The CA key is also on the node (decision 58), so root on the node reaches it too | Yes, stated |
| Stolen recovery package with a weak passphrase | The passphrase and its key derivation, which WP6 specifies | Yes, with a passphrase policy |
| Compromised console | Separate page, catalogue text, passkey required | Yes, the administrator must read the page |
| Compromised public tier | Static, read-only page code; signed executor key; no executor identity in the public tier | Yes, a compromise can capture keys during an approval |
| Attacker on the LAN squatting the `.local` name | On devices with the CA installed, the browser refuses the page. On tap-through devices, nothing: an attacker can imitate the page and capture key material during an approval | Yes, under decision 75 (unsafe, ephemeral learning environment) |
| Passkey sync-account takeover | A second passkey in another sync account, which the sandbox recommends but doesn't require (decisions 40 and 80); LAN mode is private | Yes. With one passkey, a takeover of its sync account gives the attacker an approver. In public mode the page is reachable, so this is the largest residual risk there |
| Stolen phone with a known passcode | Device user verification | Yes, as decision 8 accepts |
| Loss of the IP or of the wildcard DNS service (public mode) | None beyond the requirement | Yes, "lose the IP, lose the sandbox" |
| Someone who controls the IP or the wildcard DNS answer (public mode) | None for tap-through devices, which accept any certificate; the CA pins nothing against them | Yes (decisions 75 and 76) |
| The QR option taken during an approval | The page's steering options and its refusal of a result that doesn't report `platform`. Both are advisory or client-reported, so a laptop can see the PRF output for one approval | Yes (decision 104). The investigation in open point 7 looks for a design that keeps the PRF output on the passkey device |
| The excluded list at a later enrollment (decision 134) | The list holds credential IDs only, with no label and no date. It is in the register step's `begin` at a later enrollment alone, and a first enrollment's `begin` that passes its checks gets none. It reaches no log and no field of the audit record (cases 73 and 52) | Yes, the operator accepted it (2026-12-01T20:52Z), and was told before the sitting. Every holder of a later enrollment's link learns the IDs and their count before proving anything, but only from a `begin` that passes its checks on a live later-enrollment session. A later enrollment's register `begin` that fails its checks (expired, used, unknown or otherwise refused) gets the uniform refusal and no list, except a label in use (decision 147), which gets a `200` `in-use` and no list. Such a holder can already learn whether this session's credential is enrolled by the result call (decisions 124 and 136), but only if the holder knows the new passkey's credential ID and the result call passes its checks. That answer holds no count. A register `begin` that answers `in-use` (decision 147) holds no excluded list and no count |
| No single total on connections to the page (decision 137) | The limit per client address on the page's route, and the service's own limits (G4) | Yes, as a known limit of the sandbox lane |
| An authenticator that returns the PRF output without user verification (seen with Chrome on the Mac) | The server refuses an assertion whose user-verified flag is 0 and returns a copy only after a verified assertion (decisions 42 and 105). The output alone releases no copy. No device guarantee | Yes (decision 105) |
| Names tested at a later enrollment's register `begin` (decision 147) | A holder of a live later-enrollment link can send names one at a time before proving anything. An `in-use` answer leaves the session as it was and counts as no failure, so the session's stage `new`, within its lifetime, is the only bound. A name tells only that a passkey of that name is enrolled, and nothing else. The service checks a name's shape and whether it is in use, and nothing else relies on a name | Yes, as far as this: the operator chose on 2026-12-02 (decision 147) that the page says when a name is in use, knowing that a holder of the link can try names one at a time. The operator accepted the risk for now on 2026-12-03 (decision 149). A later hardening can revisit it |

## Device test, 2026-11-17

A throwaway page at `https://dmf-devtest.local:18443`, behind a
name-constrained test CA, ran on an iPad with iPadOS 27, with a VPN connected.
Chrome on iPadOS uses the same engine as Safari, so its row isn't independent
evidence for Chrome on Android or on a desktop.

| Browser | Name resolves | CA install | Enroll with PRF and user verification | PRF output stable | Decrypt round trip |
|---|---|---|---|---|---|
| Safari | Yes | Yes, through a profile, then the Certificate Trust Settings switch | Yes, synced passkey | Yes, also after a browser restart | Yes. Not rechecked after the restart, because the page's storage was cleared |
| Chrome | Yes | Uses the same system trust store | Yes, synced passkey | Yes | Yes |

## Device test, 2026-11-18

A throwaway page behind a local CA served one variant per certificate error
(self-signed, unknown issuer, and others), each checked to fail for its
intended reason only.

| Device and browser | Result |
|---|---|
| iPadOS, Safari | Passkey with PRF and user verification works after a tap-through (go back and reload). The warning returns after a restart. |
| iPadOS, Chrome | Works after a tap-through. It runs on WebKit there. |
| macOS, Safari | Works after a tap-through. |
| macOS, Chrome | Refuses: "WebAuthn is not supported on sites with TLS certificate errors." |
| Chrome and the Samsung browser on Android | Refuse with the same error. `.local` names resolve. |
| Android, Chrome, CA installed | No warning, and the passkey prompt appears. The enrollment wasn't completed, because the device was borrowed. |

**Before the sandbox rollout**, these need a result:

- an address change of the node: the passkey still approves, and the name is
  still announced;
- an enrollment on Android with the CA installed, on a device with its owner's
  account;
- a device with no VPN;
- an iPhone, which is optional because it is expected to match the iPad;
- the `.local` announcer on a Linux k3s node, and from dmf-init on the
  workstation, including in a container;
- a certificate from another CA, and a certificate from this CA for a name
  outside its constraint, which the browser must both refuse;
- a passkey assertion without user verification, which the server must
  refuse (decision 105);
- a restore with the real recovery package and an enrolled passkey, in both
  modes;
- a session created through the public address in public mode, which the
  service must refuse.

## Device test, 2026-11-30

A throwaway page behind a name-constrained test CA ran the three steps of the
device session (see "Decisions for the operator") on five browsers, each with
a new passkey on the device itself. The page asked for user verification at
the key-pair enrollment, and every one reported it.

| Device and browser | Key pair (G3) | Assertion without user verification (G6) | Steering options set (O1) |
|---|---|---|---|
| iPad, Safari 27 | Matches the plan: X25519, no fallback | Not tested: the page set `userVerification` to `discouraged`, and the authenticator verified anyway | No QR option seen; `platform` at registration and assertion |
| Mac, Safari 27 | Matches the plan: X25519, no fallback | Not tested: verified anyway | No QR option seen; `platform` at both |
| Mac, Chrome 158 | Matches the plan: X25519, no fallback | Flag 0, and the PRF output came back, the same as on the verified assertion. Run twice, with the same result | No QR option seen; `platform` at both |
| Android, Samsung Internet 31 | Matches the plan: X25519, no fallback | Not tested: verified anyway | No QR option seen; `platform` at both |
| Android, Chrome 158 | Matches the plan: X25519, no fallback | Not tested: verified anyway | No QR option seen; `platform` at both |

- **Key pair:** on each browser, a verified assertion returned a PRF output of
  32 bytes, the X25519 import worked, the encrypt and decrypt round trip
  worked, wrong associated data was refused, and two clean runs gave the same
  public-key fingerprint.
- **Without user verification:** only Chrome on the Mac skipped user
  verification when the page discouraged it. Its signed flags showed the
  user present and not verified, so a server that checks the flag refuses the
  assertion (decision 105). Where Chrome on the Mac stored its passkey isn't
  known.
- **Steering:** the page set `authenticatorAttachment` to `platform` and the
  hint `client-device` at registration, and the hint with `transports` set to
  `internal` at assertion. No browser showed the QR option, every result
  reported `platform`, and every registration listed `internal` and `hybrid`
  among its transports. The step was planned for the Mac, and it also ran on
  the iPad and on Android. The QR option wasn't taken, so the run doesn't show
  what a taken QR option reports with the steering options set.
- **Algorithms:** the page offered ES256 and RS256 and didn't record which one
  each device chose. Decision 106 admits ES256 only, and the first enrollment
  on the real page confirms the algorithm for each device.
- **Not run:** a hardware security key (decision 104 doesn't admit one).

### The PRF output before bind

The same page also asked which call gives it the PRF output before `bind`. It
asked for user verification, offered ES256 alone, set `authenticatorAttachment`
to `platform`, and asked for the output at registration (`prf.eval`). It then
asked at two assertions: the first with `prf.eval`, the second with
`prf.evalByCredential`. It showed only a short digest of each output, never the
output.

| Device and browser | Registration | First assertion | Second assertion |
|---|---|---|---|
| iPad, Safari 27 | 32-byte output | Same as registration | Same as registration |
| Mac, Safari 27 | 32-byte output | Same as registration | Same as registration |
| Mac, Chrome 158 | 32-byte output | Same as registration | Same as registration |
| Android, Chrome 158 | 32-byte output | Same as registration | Same as registration |
| Android, Samsung Internet 31 | `prf.enabled` true, no output | 32-byte output | Same as first assertion |

- **What it answers:** four browsers give the output at registration. Samsung
  Internet gives it only at the first assertion. So the page takes the
  registration's output when present. Otherwise it runs one assertion, whose
  result the server ignores, before `bind`. The page's design (D8) stays as it
  is.
- **Samsung Internet, first try:** tapping the register step showed no dialog
  and gave `NotAllowedError`. After the browser restarted, registration worked
  with a new passkey.
- **Algorithm:** every registration used ES256 when the page offered it alone,
  with user verification, backup eligible and backed up flags set, and
  attachment `platform`. This describes these devices and leaves decision 106
  as it is.
- **Not run:** Chrome on iPadOS (the plan already says it runs on WebKit), and
  a taken QR option.

## Device test, 2026-12-01

A throwaway page behind the test CA ran a later enrollment with decision 134's
list switched on. The registry held five enrolled passkeys, and the create call
listed all five IDs as excluded. The step was to add a passkey without
approving anything, in a password manager that held an enrolled passkey for the
address.

| Device and browser | What the person saw | Result |
|---|---|---|
| Mac, Chrome | No refusal before the prompt. One dialog offered to create a passkey in the browser's password manager. After the person pressed Create, no screen-lock prompt came | The create call was rejected, and no passkey was created |
| iPad, Safari | One dialog offered to create a passkey, protected by a screen-lock confirmation. The person confirmed it | The create call was rejected after the confirmation, and no passkey was created |

- **What it shows:** with the list sent, two browsers on two operating systems
  refused to create a second passkey in a password manager that held an
  enrolled one. The refusal came only after the person agreed, and on the iPad
  after a screen-lock confirmation.
- **What it doesn't show:** neither system gave a reason, and the sitting didn't
  record the error's name. The registry held five passkeys before and after.
  A password manager that holds none of the listed passkeys isn't covered by
  the list, and the sitting didn't run one.
- **Names:** every passkey that the test page made carried the same visible name,
  so several passkeys for the address in one password manager can't be told
  apart (open point 25, settled by decision 143).
- **Not run:** Android (see "Device test, 2026-12-02"), a full enrollment with
  an approving device that holds several passkeys for the address, and a
  removal.

## Device test, 2026-12-02

This section covers Chrome on one Android phone, on 2026-12-02. The test page
was the same later enrollment as above, with decision 134's list switched on
(option 3b): the register step's `begin` carried the excluded list, and the page
passed it to the create call.

- **What happened:** at a later enrollment, the browser on the phone created a
  passkey twice. The first creation, at about 08:30Z, was left pending and ended
  with its session, so it was never enrolled. The second became passkey 6,
  committed at 2026-12-02T09:16:21Z. One of the two was enrolled.
- **What the phone's password manager showed:** one passkey for the address
  after the first creation, and two after the second. Both carry the name
  "dmf-administrator" and are stored on the device only, with nothing that
  tells them apart.
- **Not known:** whether passkey 5, made earlier in Chrome on the same phone,
  still signs in on the phone, and which two of the three passkeys made on the
  phone the store holds.
- **What it doesn't show:** nothing about another browser or another phone. The
  plan has no test of the Android system browser, and the Android test is
  stopped for now.

## Slices

Each part of a slice is one pull request per repository, so a slice with several parts can have more than one in a repository (slice C has two in dmf-infra), and each one ships switched
off until the slices it depends on are in.

| Slice | What it delivers | Done when | Depends on |
|---|---|---|---|
| A. Audit record | Audit module done: dmfdeploy/dmf-init#55, merged 2026-11-18. In dmf-init: a stdlib-only audit module with a chained, numbered, append-only record, on a node volume that only the executor writes to. Retention is 13 months or 64 MiB, whichever comes first: it trims whole segments and keeps the hash of the last trimmed entry. Tamper and gap detection. A gate refuses a root token when its record can't be written, and a full record never blocks an unseal. Intent entries for the revoker. The record's first entry, which decision 69 assigns to the installer, moves to slice D (decision 90), and then to slice E (decision 97). The failed-attempt counter lives on the public tier's own small volume. The slim second build target of decision 73 moves to slice D, where the approval service first needs an image. | The retention (13 months, 64 MiB) and the overflow behavior are recorded and tested, including a full record that doesn't block an unseal and a flood of failed attempts that doesn't trim authenticated entries. | None |
| C. Modes, name, and CA | Done: dmfdeploy/dmf-env#43, dmfdeploy/dmf-init#56, dmfdeploy/dmf-infra#155 and #156, dmfdeploy/dmf-cms#221, merged 2026-11-18. Four parts in five pull requests (C3 has two) in order, listed below the table. In both modes the install gets one CA, made on the workstation and shared by the console and the page. The CA lasts 730 days (two years). The page detects the Chromium certificate error and shows the guided CA install with a QR code. The cluster's own self-signed CA is replaced for new installs only. | A fresh install in each mode serves a valid certificate under the right name; in LAN mode the fingerprint matches in both places and one CA install covers the console and the page. | The address-change device test (decision 61) |
| B. Executor identity and catalogue | Seven steps, B0 to B6, listed below the table. They take ten pull requests: B0 to B2 are one each in dmf-infra, and B3 to B5 take seven more in the merge order below (four in dmf-infra, two in dmf-env, one in dmf-init). B6, the dry run, has no pull request. The steps build the executor's identity with no workload, the catalogue and its pinned policies, the standing revoker, the identity verifier, the install path, and a dry run against the fake OpenBao. The ADR-0051 amendment is accepted on #907, and the ADR text is in dmfdeploy/dmfdeploy#944. The steps ship in the seven-step merge order of 2026-11-19, described below the list. All of slice B merged by 2026-11-22. | The executor alone can't finish a root token request. After the install, no path to a root token outside the executor remains in dmf-infra or dmf-env. Drift is refused before the mint; recovery works after a crash at each step; the scan revokes an unrecorded root token, doesn't race an in-flight mint, and a token left by a crash lives 6 minutes at most. | None. It no longer waits for the amendment |
| D. Page, session, and enrollment | In dmf-init: the public tier, and the slim second build target of decision 73 that the approval service runs from. Sessions are single use and bound to one catalogue entry and its parameters. WebAuthn uses user verification and the relying party ID. The page shows the short code and the catalogue text. Enrollment and removal need an enrolled passkey. The encrypted copy is released only after a verified assertion (decision 42). Rate limits, and a 404 when nothing is pending. The record's `install` event moves to slice E (decision 97). It starts with a fixture credential and a fixture copy, so it doesn't wait for WP6. The real encrypted copy then follows the WP6 sandbox design in the operator unseal plan: a key pair from the PRF output, and the enrolled device makes the new copy. | WP5's negative tests; the rate-limit and 404 tests; an enrollment that another LAN device can't take over; a console session that can't add or remove a passkey; a compromised-console test in which the page shows the real operation. | A, B (the catalogue), C. The real encrypted copy depends on the WP6 key-pair device test (decision 37) |
| E. Executor run | In dmf-init: the executor tier, with login, the per-session key, generate-root with the recovery keys, the recorded accessor, the drift checks, the scoped mint, the revokes, and the audit lines. It fixes what the first copy holds (decision 152). | WP5's sandbox-lane run and its injected-failure tests; the public tier's server side never holds the recovery keys in clear; the page refuses an executor key that isn't signed by the executor. | A, B, D |

The order is A first, then B, and C once the device tests of decision 61 pass, then D and E. Slice B no longer waits for the ADR-0051 amendment.

Slice C is four parts, C0 to C3, in five pull requests (C3 has one in dmf-cms and one in dmf-infra), in this order:

1. **C0, dmf-env:** the network mode and the page's name
   ([dmfdeploy/dmf-env#43](https://github.com/dmfdeploy/dmf-env/issues/43)).
2. **C1, dmf-init:** the mode question, the name-constrained CA made on the
   workstation and kept with the env, the CA download and fingerprint, and the
   warnings.
3. **C2, dmf-infra:** import the CA, make the leaf certificates under the right
   names and renew them, and announce the page's `.local` name.
4. **C3, dmf-cms:** the fingerprint and the warnings in the console.

Slice B is seven steps, B0 to B6, in ten pull requests: three for B0 to B2, and
seven for B3 to B5 in the merge order below the list. Seven are in dmf-infra,
two in dmf-env, and one in dmf-init. B6 has no pull request of its own. Start
with step B0. Steps B1 and B2 can run in parallel. Steps B3 to B6 follow in
order.

0. **B0, test fake:** extend the OpenBao fake with a token store (policies,
   orphan flag, use limit, creation time, lifetime, accessors), the token and
   accessor calls, Kubernetes login and role reads, generate-root enforcement
   per token, and the reads the verifier needs. The other steps depend on it.
1. **B1, executor identity:** the ServiceAccount, the Kubernetes auth role with
   only the `generate-root` policy and a short lifetime, its NetworkPolicy
   (cluster-internal callers only), and the allow rule on OpenBao ingress. No
   workload (decision 84).
2. **B2, catalogue and pinned policies:** the data file, with each entry's name,
   consequence text, pinned policy file, SHA-256 digest, parameter schema, and
   request count for the use limit. The first entries are the `ops-admin`
   password rotation and any seeding entries. The openbao role installs the
   policies, and a ConfigMap carries the catalogue (decision 86). A test checks
   the digests for drift.
3. **B3, revoker:** its ServiceAccount, Kubernetes auth role, and policy, and a
   standard-library scan script in a ConfigMap. A Deployment runs the script
   every 60 seconds (decisions 85 and 87). It reads the audit record through a
   read-only mount (decision 88) and measures the grace period from the token's
   server creation time (decision 92). If it can't read the record, it treats
   no accessor as recorded, revokes every root-policy token older than the
   grace period, and alerts (decision 89). It starts only after the install.
4. **B4, verifier coverage:** the allowlist of login methods and the
   policy-holder check across roles, users, token roles, identity entities, and
   groups (decision 92), plus the live policy digests.
5. **B5, install path and caller retirement:** the installer does every root
   step with its initial token and revokes it at the end (decision 90). It never
   attaches `generate-root` to `ops-admin` (decision 91). The 2.6 preflight
   checks the executor role. The 120 rotation's `ops-admin` path and the
   README procedure retire outright (decision 93). B5 takes five pull
   requests, steps 3 to 7 of the merge order below. In dmf-env, one adds the
   seed command, and a later one retires the temporary root helper and the
   post-install seed path (decisions 90 and 93). In dmf-init, one drops the
   post-install seed step. In dmf-infra, one seeds inside the install, and one
   activates the new model. Slice B isn't done until all five are in.
6. **B6, dry run:** end to end against the fake, including a crash after the
   intent, after the mint, and before the write.

### Merge order (2026-11-19)

The B0 to B6 list above says what each step builds. The pull requests don't
merge in that order. On 2026-11-19 the order changed to one rule: each pull
request is safe alone on the `main` of the moment it merges, and delivery comes
before activation. Code that changes behavior arrives after the code that it
needs, and the step that turns the new model on comes last.

B0 to B2 merged earlier, each as its own pull request, and sit before step 1:
the test fake
([dmfdeploy/dmf-infra#157](https://github.com/dmfdeploy/dmf-infra/pull/157)),
the executor identity
([dmfdeploy/dmf-infra#159](https://github.com/dmfdeploy/dmf-infra/pull/159)),
and the catalogue
([dmfdeploy/dmf-infra#158](https://github.com/dmfdeploy/dmf-infra/pull/158)).
The seven steps below cover B3 to B5. B6, the dry run, has no pull request of
its own in this table; the live end-state tests of 2026-11-21 and 2026-11-22
(decision 94) took its place.

The design order of B0 to B2 is B0 first, because the other steps use the test
fake. What merged differs: the catalogue (dmf-infra#158, 2026-11-18) and the
executor identity (dmf-infra#159, 2026-11-19) merged before the test fake
(dmf-infra#157, 2026-11-19).

| Step | Maps to | Repository | Content | Why it's safe alone | State |
|---|---|---|---|---|---|
| 1 | B3 | dmf-infra | The revoker is installed with zero replicas and never starts. | Nothing scans, so every temporary-root path still works. | Merged, [dmfdeploy/dmf-infra#160](https://github.com/dmfdeploy/dmf-infra/pull/160) |
| 2 | B4 | dmf-infra | The verifier's code and tests. The existing checks keep running. The new checks that fail before activation (the `generate-root` holders) don't run yet. | Today's checks still run, and the new ones wait for step 7. | Merged, [dmfdeploy/dmf-infra#161](https://github.com/dmfdeploy/dmf-infra/pull/161) |
| 3 | B5, dmf-env part | dmf-env | A `seed-install` command that seeds OpenBao only. The AWX role stays the single writer of the AWX key. The wrappers pass `openbao_install_seed_command`. The temporary root helper and the post-install seed path stay. | The current dmf-infra ignores the extra variable, and the old seed path still runs. | Merged, [dmfdeploy/dmf-env#44](https://github.com/dmfdeploy/dmf-env/pull/44) |
| 4 | B5, install path | dmf-infra | The install seeds from the command. Playbooks 106 and 120 retire. `ops-admin` keeps `generate-root`, and the revoker stays stopped. | dmf-env already passes the command. The old post-install seed still works, because the revoker is stopped and `ops-admin` still holds `generate-root`, which OpenBao 2.6 and later require. Seeding twice is safe: every write is a no-op, is skipped, or errors. | Merged, [dmfdeploy/dmf-infra#171](https://github.com/dmfdeploy/dmf-infra/pull/171) |
| 5 | B5, dmf-init part | dmf-init | The post-install `seed-bao` step goes. The Manage "Upgrade in place" action stays. A fresh dmf-init clone takes `main`, so the merge order protects it; a cached checkout is protected by the capability guard that this step ships (see the section below the list). It needs the dmf-init fix that gives the upgrade-in-place script test a provider merged first. | The install already seeds, once step 4 is in. | Merged on 2026-11-22, [dmfdeploy/dmf-init#60](https://github.com/dmfdeploy/dmf-init/pull/60) |
| 6 | B5, dmf-env part | dmf-env | The temporary root helper and the post-install seed path go. `upgrade-in-place` loses only its seed stage and stays as the upgrade path (decision 93). | Step 5 leaves no caller, once it is in. | Merged on 2026-11-22, [dmfdeploy/dmf-env#47](https://github.com/dmfdeploy/dmf-env/pull/47) |
| 7 | B5, activation | dmf-infra | `ops-admin` loses `generate-root`. The revoker starts, with a pause and resume around the install, the rescue rule, and the `absent()` alert clause. The new verifier checks run. | Every temporary-root path is gone, and `ops-admin` no longer holds `generate-root`. | Merged on 2026-11-22, [dmfdeploy/dmf-infra#174](https://github.com/dmfdeploy/dmf-infra/pull/174) |

Each step was designed to depend on the one before it. Step 3 merged before
step 2: dmfdeploy/dmf-env#44 on 2026-11-20 at 12:31 UTC, and
dmfdeploy/dmf-infra#161 at 22:17 UTC. That was safe, because the current
dmf-infra ignores the extra variable that step 3 passes. A fresh dmf-init clone
takes `main`, so the order of the merges protects it. dmf-init also reuses
cached repositories and allows refs other than `main`, so a cached checkout is
protected by the capability guard. Reversing a pair breaks or skips seeding:

- **Steps 4 and 5 reversed:** dmf-init no longer seeds after the install, and the
  install doesn't seed yet, so a fresh install skips the seed.
- **Steps 5 and 6 reversed:** dmf-init still calls the temporary root helper that
  step 6 removes, so the install fails after the seed step.
- **Steps 6 and 7 reversed:** `upgrade-in-place` still runs the old seed stage,
  which needs the `generate-root` grant that step 7 removes.

Two fixes merge before the steps that build on them:

- **Before step 5:** the dmf-init fix that gives the upgrade-in-place script
  test a provider. The fix makes the test write the provider that dmf-env main
  reads, and step 5 is built on it.
- **Before step 6:** the dmf-env fix that lengthens the playbook runner's time
  limit for the eight stage playbooks. The upgrade's stage playbooks defaulted
  to 900 seconds, which cut off the stage playbooks of a sandbox upgrade. The fix
  gives those eight playbooks a longer limit, and step 6 is built on it. Without
  it, an upgrade in place still stops at 900 seconds.

### The marker pull request, and no earlier environments

Steps 1 to 7 and the fixes that precede them merged on 2026-11-22 or earlier:
the dmf-init test provider fix
([dmfdeploy/dmf-init#59](https://github.com/dmfdeploy/dmf-init/pull/59)), the
dmf-env time limit fix
([dmfdeploy/dmf-env#46](https://github.com/dmfdeploy/dmf-env/pull/46)), and the
AWX wake fix
([dmfdeploy/dmf-infra#172](https://github.com/dmfdeploy/dmf-infra/pull/172)).
The marker pull request merged between steps 4 and 5
([dmfdeploy/dmf-infra#173](https://github.com/dmfdeploy/dmf-infra/pull/173),
2026-11-22).

The marker pull request adds `k3s-lab-bootstrap/install-capabilities.txt`, where
dmf-infra declares what its install provides. The first non-comment line is
`openbao-seed-in-install`. dmf-init reuses the repositories already in its data
root and never fetches them again, so a checkout from before step 4 would run an
install that never seeds, now that step 5 removes the `seed-bao` step. The
declaration merges first. The check that reads it ships in step 5: before it
starts or retries an install, or runs a Manage upgrade or playbook rerun, dmf-init
refuses a cached checkout that doesn't declare a capability it needs. This guard
is the one that lasts. Because the declaration is already on `main` when step 5
merges, a fresh clone passes the check.

**Non-goals and the boundary:** two separate rules apply.

1. dmf-init and the install don't support environments or bootstrap runs started
   before slice B. Rebuild them (ADR-0051): remove the environment and install
   again. A retry of a run that failed at the removed `seed-bao` step says so and
   refuses. dmf-init has no migration, provenance stamp or legacy cursor logic.
2. dmf-init refuses any cached dmf-infra checkout that doesn't declare a
   capability it needs, whenever it was fetched. That includes a checkout fetched
   during slice B, after step 4 and before the marker pull request. Removing the
   environment doesn't help, because the retry uses the same checkout. Remove
   `<data root>/repos`, select a ref that has the marker if the selected ref isn't
   `main`, and install again.

Two reviews shaped this order. A sequence review moved the removal of
`generate-root` from step 4 to step 7, after a check showed that seeding twice
is safe. A route review found that gating step 6 on the dmf-init release left
workstation runs of `upgrade-in-place` unprotected. Decision 93 settles that:
the command stays, without its seed stage.

## Slice D build order

Slice D builds the approval page, the session and enrollment. Slice E builds
the executor run and reuses everything here. Slices A, B and C are merged.

An engineer new to this work can take the first pull request (D1) from this
page alone. Every later pull request waits for named **design records**: short
sections of the plan that fix one contract, with the tests that prove it. This
page fixes the order, the gates, the case table, and the two design records that
open point 1 of the build plan asks for (the session message and the
cross-device flow). It also fixes eleven records of the table below. They are the catalogue
reader (G7), the transaction protocol (G1), limits and the uniform refusal (G4), the service-to-owner channel (G5), and registration and PRF evidence (G6).
They are also the copy design (G3), purpose semantics (G11), bootstrap confidentiality (G9), the launcher capability signal (G8), the release smoke check (G10), and the exposure record (G12). Each design record is reviewed and approved before the pull request
that needs it starts.

Each pull request is safe alone on the `main` of the moment it merges, and
delivery comes before activation. D12 turns the page on. A release is an
explicit operator step, placed after the last code it must contain.

### Decisions this build order records

- **A sandbox install finishes with one passkey** (decision 80 stands). The
  page and dmf-init's finish step recommend a second passkey until
  one is enrolled, and warn in public mode. The console shows no recommendation
  (decision 112). The warning never blocks an install or an approval.
- **Fixtures are test code only.** The fixture credential is a real signing key
  that test code holds, and the test authenticator makes representative,
  standards-conforming bytes. The fixture copy is an opaque ciphertext stand-in.
  None shows what a real device emits, so device tests stay separate, and
  nothing in a running service loads a fixture.
- **The executor run belongs to slice E.** Slice D keeps one small process, the
  audit owner, because only one process may write the record (decision 70).

### Pull requests

| PR | Repository | Delivers | Left off | Depends on |
|---|---|---|---|---|
| D1 | dmf-init | The session message: canonical bytes, field types, challenge, request digest, refusal of malformed input, vectors | No caller | None |
| D2 | dmf-init | The catalogue reader | No caller | D1 |
| D3 | dmf-init | The state module: sessions, registry, copies, limits, journal | No service starts it | D1 |
| D4 | dmf-init | The WebAuthn verifier: registration, assertion and `bind`, and a test authenticator | No caller | D1 |
| D5 | dmf-init | The audit owner, the slim image target and the second release job | Nothing deploys the image. No new event type or field | None |
| D6 | dmf-init | The approval service: the approve flow, both listeners | Operation sessions answer `409 executor_unavailable` until slice E | D2 to D4 |
| D6a | dmf-init | The service's start command, `dmf-approval-service` (decision 154): an entry point that starts both listeners, which the release smoke check runs | No playbook and no manifest. Nothing deploys it before D12 | D6 |
| D6b | dmf-init | The page listener's TLS (decision 166): the options `--page-cert-file` and `--page-key-file` of `dmf-approval-service`, a context of TLS 1.3 or later loaded at start, and the handshake in the connection's own thread. A start with only one option, or with a file the service can't use, stops. Without the options the page listener stays plain | Nothing passes the options before D12 | D6a |
| D7 | dmf-init | Enrollment and removal on the server, and the first-enrollment routes | The first enrollment needs a token that only D11 creates | D3 to D6 |
| D7a | dmf-init | The two-request finish of a later enrollment (decision 111): the first request releases the approver's own copy after a verified assertion, and the second takes the new copy | No caller until D8's page | D7 |
| D7b | dmf-init | The removal session's listing step and the label and the date of each passkey (decisions 113 and 114): the list in the answer of the first `begin`, and the label and date in the registry and in an enrollment's messages | No caller until D8's page | D7, D7a |
| D7c | dmf-init | The result call (decision 124): the retained session and its one call, kept until the session's original expiry, with the page's static files served until then (decision 135), and open to any holder of the link who names the credential, when the call passes its checks (decision 136) | No caller until D8's rebuild | D7 |
| D7d | dmf-init | The excluded list of a later enrollment (decision 134): the credential IDs of the registry, and nothing else from it, in the answer of the register step's `begin` that passes its checks. A first enrollment's answer to such a call holds none | No caller until D8's rebuild passes the list to the browser | D7, D7b |
| D7e | dmf-init | The service's capability report: a version and a capability list on a protected route of the internal listener (decision 152) | Called by the step of D11's part 2b, which skips until D12 | D6 |
| D7f | dmf-init | The installer's result question (decision 154): `POST /v1/bootstrap/result` on the internal listener, for the installer's identity only. It answers `done` or `pending` for a first enrollment, and `404` for an ended or unknown one | Called by the step of D11's part 2b, which skips until D12 | D7 and D7e |
| D7g | dmf-init | The service's report of a first approval passkey (decision 162): the field `first_passkey` in the capability answer, with the value `none`, `pending` or `enrolled`. With a change pending, the service first asks the audit owner once more. The installer's client accepts the field (decision 163) | Called by the step of D11a, which skips until D12 | D7 and D7e |
| D8 | dmf-init | The copy format and the page. The label field and the removal view come after D7b | Operation approvals stay unreachable | D4, D6, D7, D7a. The label field and the removal view also D7b. The page's rebuild reads the screen names of decision 133. Its part of the excluded list (decision 134) and W17 also D7d |
| D8a | dmf-init | The page's texts (decision 150): the keyed table of English texts, the info symbol, the final texts, the texts that depend on the screen, the lost answer's own case, the reference of a page's own stop and "Type the code again". Decision 152 adds "Try again" at A2 after a lost answer and the removal's own text for a lost answer at its list or choice. It takes five pull requests | No new screen | D8 |
| D9 | dmf-cms | Session start for a second enrollment and a removal | Hidden until a value says the service exists | D6 |
| D9a | dmf-cms | The card's second QR code for an approving device, the "Continue on this device" control and the link builder's screen name (decisions 123 and 127) | Hidden until a value says the service exists, as D9 | D9 and decisions 123 and 133 |
| D10 | dmf-infra | The deployment at zero replicas. Its second part builds nothing before its first check, that the cluster's ingress controller can route by the name in the TLS hello and pass the stream through ("Exposure record (G12)") | Zero replicas, no capability line | R1 |
| D10a | dmf-infra | A limit per client address on the page's route (decision 137), and the announcement's address in every ingress mode, read when the installer runs, with a wait for the Service's address and a stop with a clear message when none appears, and with the refusal of the mode that publishes only node ports in the LAN lane (decisions 138 and 151) | Zero replicas and no switch, as D10 leaves them | D10, whose second part is merged |
| D11 | dmf-init | The install's first enrollment, dormant until the service reports its capability, in three parts. Part 1a is the seal of the first copy in Python. Part 1b is the encrypting side's checks, the installer's client for the three routes of D7 and the link builder. Part 2 is the screens I1 to I3 with the step, the skip, the signal and the pause, and a test runner for the screens, in eight pull requests (decisions 148, 152, 153, 156, 157, 158 and 160). Part 2a is the test runner and the info symbol. Part 2b is the install step, in four pull requests (decisions 154, 156, 157 and 160). Part 2b1 is the node transport, the client's new calls, the optional `approval-page` line and the reader of the signal. Part 2b2 is the new kind of step, the route for the code and the step, and it waits for part 2b1. Part 2b3 is the skip, the step's place in the install and its state in the install's list, and it waits for part 2b2. Part 2c is the screens I1 to I3 with their keyed texts and the warning of case 42, in three pull requests (decisions 158 and 160). Part 2c1 is the keyed table of the installer's texts, the texts of the step's endings that decision 159 lets show in the install's stop card, and the skipped step's row in the install's list. Part 2c1 waits for part 2a, for the route of part 2b2 and for part 2b3. Part 2c2 is the screens I1 to I3 with the step's pauses and the poll of the enrollment route, without the warning of case 42, and it waits for part 2c1. Part 2c3 is the warning of case 42 on the install's last screen, and it waits for part 2c2. Part 2b4 makes the step's endings precise in the three places of decision 160 and lets three endings show their text again, and it waits for part 2c1. Rows D11a and D11b come after row D11 and add to its step (decision 162) | Skips with a notice while the checkout lacks `approval-page`, and when the install has no page name (decision 159) | D6a, D7, D7e, D7f and D8. The installer's link carries the screen name of decisions 123 and 133 |
| D11a | dmf-init | The step's check of the field (decision 162). The step reads `first_passkey` before it starts a session, ends as enrolled or with a new ending, reads the field again after the service refuses the start or the first confirmation, and writes one fixed log line for each path to an ending. The installer's client returns the field with the capability names (decision 163) | Skips with a notice while the checkout lacks `approval-page`, and when the install has no page name (decision 159) | D11 and D7g |
| D11b | dmf-init | The installer's frontend for decision 162: the texts of the two endings with an unknown outcome and of the pending change, the details of three endings that point to log lines, and the entries that let them show | The stop card shows them only after the step ends so, and the step skips until D12 | D11a |
| D11c | dmf-init | The page's attachment to a running install after a reload (decision 166): the installer's list of installs names the run of an install that is still going, and the page attaches to it through the stream's replay from its first event, with no new text | A reload still loses what the page held in memory, such as the passphrase | D11b |
| D12a | dmf-infra | The preparation of the switch (decision 167). The role stops before it deploys the page when the launcher's signal isn't `can-enroll`, and when the Secret `dmf-approval-page-tls` lacks `tls.crt` or `tls.key`. The service's Deployment passes the certificate options of D6b and the other options it needs, and mounts the Secret read only with `defaultMode: 0440`. Both pods have `fsGroup: 65534`, and the service's pod template carries a hash of the certificate. The ports default to 8443, 8080 and 8081 and the page's limit to 20 (decision 166). The console's chart value `approval.enabled` is off by default, and the install's check of the deployed console's tag runs only when it is on and compares with the tag that the install set. The page certificate's default duration becomes the CA's 17520 hours (decision 59) | No playbook includes the role, and the console's value stays off | D6b |
| D12b | dmf-infra | The docs of the approval service: "When a step fails" with the command that reads the service's record of refused steps and the meaning of each reason word (decision 151), the page's limit, and the restart after a new certificate (decision 167) | Nothing to turn on | D12a |
| D12 | dmf-infra | Activation: the playbook `655-approval-service.yml`, imported after `650-dmf-cms.yml` (decision 166), with replicas and the slim image by digest through the cluster's registry. It adds `approval-page`, the launcher's signal file and a task that says why the service's pod isn't ready. Where the install has a page name, it turns the console's value on and, unless an override is set, pins the released console (C1). The page listens on 8443, the internal listener on 8080 and the audit owner on 8081. The page's route starts with a limit of 20 connections per client address | Nothing. This is the switch | D1 to D11, D11a, D11b, D11c, D10a, D6a, D6b, D7a, D7c, D7d, D7e, D7f, D7g, D8's rebuild that calls the result route and passes the excluded list, D9a, D12a, D12b, R1, R2, C1 |
| D12c | dmf-infra | The approval service takes up a renewed page certificate without a playbook run (decision 167, open point 35). It's built before the first renewal of the page's certificate is due | Decided in its pull request | D12 |

Forty-three pull requests: thirty-five in dmf-init, two in dmf-cms and six in dmf-infra.
D11 takes ten of them (decisions 148, 153, 156, 157, 158 and 160). D8a takes five of them (decisions 150 and 152).
D2 stands alone because it waits for its own contract (G7). D4 and D7 stay
apart because a reviewer reads the verifier and the takeover and transaction
work line by line. D7a stays apart because it amends D7's finish of a later enrollment, and D8's
page can't make a copy without it. D7b stays apart because it changes the registry's contents
and a removal's first step on the server, and D8's removal view can't list passkeys without it.
D7d stays apart, as D7a does, because it changes the answer of one step of a later enrollment that D7 merged, and it exposes IDs to every holder of the link whose `begin` passes its checks (decision 134), so a reviewer reads it alone.
The label and the date may come in a separate small row after the list. This plan keeps one
row, because both change the same registry entry and the same tests. D8 joins the page with the copy format, because the page
can't enroll or approve without it. D10 and D12 stay apart because D10's
objects are tested at zero replicas. D10a stays apart because decisions 137 and 138 change
objects that D10's second part builds, and a reviewer reads that change alone.
D12a and D12b stay apart from D12 so that the switch's own change stays small
(decision 167).

### Gates, sizes and callers

Every gate is a row in "Design records" (G) or "Decisions for the operator" (O).
Sizes are estimates (files; lines of source and tests) and guide review only. D7c, D7d and D9a have no estimate yet.

| PR | Gates before it merges | Tests | Size | Callers and races |
|---|---|---|---|---|
| D1 | None. G11 needs no new D1 vectors, because it changes neither the purpose list nor the `recipient` rule | Vectors below, each refused class | 2 and 2; 200 and 300 | None break |
| D2 | G7, fixed in [Catalogue reader (G7)](#catalogue-reader-g7) | G7's vectors, with the real ConfigMap layout | 2 and 2; 200 and 250 | None |
| D3 | [G1](#transaction-protocol-g1), [G4](#limits-and-the-uniform-refusal-g4) | The state, limit and crash tests of G1 and G4 | 3 and 2; 450 and 450 | A second process on the state volume refuses to start |
| D4 | [G6](#registration-and-prf-evidence-g6), [G11](#purpose-semantics-g11) | Rows that name D4, with byte-level vectors | 4 and 3; 450 and 450 | None |
| D5 | [G1](#transaction-protocol-g1), [G5](#service-to-owner-channel-g5) | Idempotent append, job graph, entry points start with their configuration | 3 and 3, plus build files; 170 and 170 | The launcher image keeps its name, tags and digest output |
| D6 | [G11](#purpose-semantics-g11), [G4](#limits-and-the-uniform-refusal-g4) | Rows that name D6, on both listeners | 4 and 2; 450 and 450 | The launcher's `create_app` isn't touched |
| D6a | [G5](#service-to-owner-channel-g5), [G10](#release-smoke-check-g10) | The script maps to the function; a missing required flag stops the start and opens no listener; both listeners answer; the smoke check runs the command | 2 and 1, plus build files; 90 and 120 | The slim image's default command stays the audit owner's. Nothing deploys the command before D12 |
| D6b | None | A request over TLS 1.3 gets the same answer as on the plain listener; a plain request, a TLS 1.2 client and a handshake that stalls end with no HTTP answer and nothing logged; a start with one option or with a file the service can't use stops; the internal listener stays plain | 3 and 1; about 85 and 300 | Nothing passes the options before D12 |
| D7 | [G1](#transaction-protocol-g1), [G3](#copy-design-g3), [G9](#bootstrap-confidentiality-g9), [G11](#purpose-semantics-g11) | Rows that name D7; the fingerprint at a later enrollment ([G3](#copy-design-g3), decision 109) | 3 and 3; 500 and 500 | None |
| D7a | [G1](#transaction-protocol-g1), [G3](#copy-design-g3), [G11](#purpose-semantics-g11) | Rows 44 and 45, with rows 24 and 28 | 2 and 2; 150 and 250 | None until D8's page calls it |
| D7b | [G1](#transaction-protocol-g1), [G11](#purpose-semantics-g11) | Rows 46 to 54 and 82, with rows 4, 21, 22, 24 and 37 | 3 and 3; 200 and 300 | None until D8's page calls it |
| D7c | [G4](#limits-and-the-uniform-refusal-g4), [G1](#transaction-protocol-g1) | Row 68, with rows 2, 3 and 15 | Not estimated | None until D8's rebuild calls it |
| D7d | [G1](#transaction-protocol-g1), [G4](#limits-and-the-uniform-refusal-g4) | Rows 73 and 52, with rows 46 and 68 | Not estimated | None until D8's rebuild passes the list to the browser |
| D7e | [G8](#launcher-capability-signal-g8) | Not estimated: the report is read only with the internal listener's access, and a caller without it gets a refusal | Not estimated | None until D12 |
| D7f | [G5](#service-to-owner-channel-g5), [G4](#limits-and-the-uniform-refusal-g4) | The installer's identity only (row 17); each state of decision 154's result question; a body that holds more than the session | 2 and 1; 50 and 170 | None until D12 |
| D7g | [G1](#transaction-protocol-g1), [G5](#service-to-owner-channel-g5) | Each value of the field; the field after a restart; with a change pending, one more send of the entry, with its answer recorded on the session that owns the change; a caller without the installer's identity gets a refusal | 36 and 380 lines as built (decision 163) | None until D12 |
| D8 | [G3](#copy-design-g3), [G6](#registration-and-prf-evidence-g6), [G11](#purpose-semantics-g11) | Cross-language vectors; page rows, including rows 66, 67, 69, 71, 72, 74 and 75; the fingerprint at a later enrollment on both pages ([G3](#copy-design-g3), decision 109); rows 52 and 53 for the label field; row 77; rows 78, 80, 83 and 84; the removal view, after D7b; device tests | 12 and 3; 700 and 350 | The page stays out of the launcher's `static/app` mount |
| D8a | None | Page tests for each text, for the info symbol and for the keyed table | estimate: 14 and 8; 600 and 920 | The page only |
| D9 | None | The console shows nothing while the value is off; session start sends an entry name only; the console shows no recommendation | 4 and 3; 250 and 200 | None |
| D9a | None | Rows 66, 70 and 71 | Not estimated | None |
| D10 | [G5](#service-to-owner-channel-g5), [G12](#exposure-record-g12) | Rendered manifests (see "Deployment objects"); rows 60, 62 and 64, in D10's second part | 8; 380 and 230 | The record volume keeps one writer |
| D10a | [G12](#exposure-record-g12) | Rows 60 and 64 as changed, with case 60's refusal of the mode that publishes only node ports | 3; 60 and 100 | None until D12 activates the page |
| D11 | [G8](#launcher-capability-signal-g8), whose contract is decided (decisions 121 and 122), [G9](#bootstrap-confidentiality-g9) | Rows 31, 41 and 42; rows 55, 58 and 59; row 71 | 11; 1,070 and 1,185. Part 1a: 80 and 170. Part 1b: 250 and 355. Part 2: 740 and 660 (decision 148). Part 2b alone: about 645 and 1,480 (decisions 157 and 160), in part 2b1 (about 180 and 520), part 2b2 (about 380 and 780), part 2b3 (about 55 and 90) and part 2b4 (about 30 and 90). Part 2c alone: about 413 and 735 (decisions 158 and 160), in part 2c1 (about 160 and 220), part 2c2 (about 203 and 365) and part 2c3 (about 50 and 150), so part 2's total is low | Merges and ships in R2 before D12 |
| D11a | [G9](#bootstrap-confidentiality-g9) | Each value of the field before the start and after the service refuses the start or the first confirmation; the new ending; one fixed log line for each path to an ending, with no code, token or session in it | 138 and 319 lines as built (decision 163) | Merges and ships in R2 before D12 |
| D11b | None | Page tests for each changed text, for the entries and for the details that show | 21 and 59 lines in its pull request (decision 164) | Merges and ships in R2 before D12 |
| D11c | None | The list's new field for an install run that is still going and for each other kind of run; a reload during a running step, at an older pause and at the approval step | 4 and 4; about 30 and 160 | Merges and ships in R2 before D12 |
| D12a | None | The signal check comes before every object; the Secret's check; the Deployment passes both certificate options and mounts the Secret read only, with `defaultMode: 0440` and `fsGroup: 65534`; the ports and the limit's defaults; the console's values file is unchanged while its value is off; the console's tag check is skipped while the value is off, and while it is on compares with the tag that the install set, an override included; no playbook includes the role (decision 167) | In its pull request | None until D12 |
| D12b | None | The docs section "When a step fails" with the command and the meaning of each reason word (decision 151); the limit; the restart after a new certificate (decision 167) | In its pull request | None |
| D12 | [G8](#launcher-capability-signal-g8), whose contract is decided (decisions 121 and 122), device tests | The capability line and replicas change together; the console's tag with an override set (the override wins), with a page name and no override (the pin) and with no page name (no pin); the console's value on only with a page name; one second enrollment and one removal through the deployed console; a D12 checkout stops an older launcher (row 41); rows 55 to 58; rows 61, 63, 65 and 76, which need an environment; a read of the service's record of refused steps on the real cluster with D12b's command (decision 151); the playbook's place after `650-dmf-cms.yml` and the starting limit of 20, which cases 61 and 65 can change (decision 166) | In its pull request | See "Releases and launchers" |
| D12c | None | A renewed page certificate is in use without a playbook run (decision 167) | In its pull request | None |

### Releases and launchers

| Step | After | The operator | Check |
|---|---|---|---|
| R1 | D6a, D6b, D7c, D7d, D7e, D7f, D7g, D8 with its rebuild that calls the result route and passes the excluded list, D8a and D11c, on `main` | Tags dmf-init. The tag also serves as R2 (decision 166) | Both images built and their digests recorded; each entry point starts with a test configuration and its dependencies ([G10](#release-smoke-check-g10)) |
| C1 | D9 and D9a on `main` | Releases dmf-cms | The release holds D9 and D9a, and its value defaults to off |
| R2 | D11, D11a, D11b, D11c and D6b on `main` | The tag of R1 (decision 166) | The launcher asset is attached and its image holds D11, D11a and D11b |

- **The slim image.** D10 pins R1's digest, and it stays unless slim code changes.
  D12 activates that image, so R1 holds D6a, D6b, D7c, D7d, D7e, D7f, D7g, D8 with its rebuild and D8a,
  and decision 124's result route and decision 134's excluded list are in the activated image.
  R1 also waits for D11c, which the launcher image holds (decision 166).
- **Activation gates on what runs.** The service reports a version and a
  capability list on a protected route of the internal listener, which row D7e
  builds (decision 152). Row D7g adds the field `first_passkey` (decision
  162). D11's step reads it (decision 154), and
  D12's live check asserts it. Where the console's value is on, D12's install
  step asserts that the deployed console's image tag equals the tag that the
  install set (decision 167). Where the install has a page name, that tag is
  the override when one is set and otherwise the pin. With no page name, the
  value is off by default, nothing is pinned, and the tag follows dmf-cms's
  `VERSION` unless an override is set.
- **The console.** dmf-infra takes the console's image tag from `cms_image_tag`,
  which follows dmf-cms's `VERSION` unless `cms_image_tag_override` is set. D12
  pins C1's version in a vars file. Where the install has a page name and no
  override is set, the tag follows that pin, so the existing check that the
  tag's manifest exists covers C1, and D12 turns on D9's value there
  (decision 167). An override wins over the pin, and an install with no page
  name has no pin.
- **The publish job.** Today `launcher` needs the whole `build-push` job. D5
  puts the slim image in its own job with its own cache scope, and `launcher`
  needs only the launcher image job. A test pins the graph.
- **Installer before activation.** D11, D11a and D11b ship in R2 before D12. Until D12 the
  checkout lacks `approval-page`, so the step skips with a notice, as installs
  do today. After D12 it runs when the service reports its capability, and the
  install pauses when it doesn't, and a resume asks again (decision 154).
- **Older launchers.** The guarantee that can be enforced: an older launcher
  running a checkout from D12 onward stops before it deploys the page, with a
  message to update the launcher (G8). D12 doesn't merge before R2 is published.
- **Non-goal.** Older pinned or cached checkouts aren't supported. A launcher
  with a checkout from before D12 never runs D12's role, so an install made that
  way has no approval passkey and is rebuilt. The project supports no legacy
  before a first stable install (decision 93). Decision 95 confirms this.

### Session message (D1)

The message is what the service and the page both compute, and the challenge is
its hash. All of it is ASCII, so no escaping or Unicode rule is needed. The audit
record's canonical function allows non-ASCII text and is not reused.

| Field | Type and rule |
|---|---|
| `v` | Integer, exactly `1`. Any other value is refused |
| `purpose` | One of `approve`, `register`, `bind`, `enroll-approve`, `remove-approve` |
| `session` | 22 characters, base64url of 16 bytes, no padding |
| `epoch` | 22 characters, same encoding |
| `entry` | `[a-z0-9-]`, 1 to 64 characters |
| `policy_sha256` | 64 lowercase hex characters |
| `request_digest` | 64 lowercase hex characters |
| `rp_id` | A hostname: labels of `[a-z0-9-]`, 1 to 63 characters, none starting or ending with a hyphen, joined by single dots, no trailing dot, at most 253 characters in all |
| `registry_version` | Integer, 0 to 2^53 - 1 |
| `recipient` | Empty, or 43 characters, base64url of 32 bytes |
| `nonce` | 22 characters, base64url of 16 bytes |
| `expires_at` | Integer, Unix seconds, 0 to 2^53 - 1 |

Every field is required and no other field is allowed.

**Canonical bytes.** A JSON object, keys sorted by their UTF-8 bytes, no
whitespace, integers in plain decimal, strings only from the sets above,
encoded as UTF-8. The decoder refuses duplicate keys, `null`, booleans, floats,
a sign, a leading zero, an exponent, whitespace outside the structure, an
unknown or missing field, and any base64url or hex value that doesn't decode and
re-encode to itself (uppercase hex, padding, a non-zero trailing bit).

**Decoding rule.** The decoder accepts input of at most 1,024 bytes (the longest
valid message is 765). It parses one JSON object, checks every field against the
table, re-encodes the result with the canonical encoder, and accepts only when
the re-encoded bytes equal the input. That comparison is the rule, and the
refusals above are the classes D1's vectors cover. So unsorted keys fail it, and
so does any escape sequence: no field's set holds a quote or a backslash, and the
encoder never writes an escape. Only `recipient` may be an empty string. Every
other string field refuses one, because its rule needs at least one character.
D1's tests hold one refused vector for each class. The structure classes are an
unsorted key, a duplicate key, an escape (`\u0061` for `a`), whitespace, a
missing field, an unknown field, and input over 1,024 bytes. The value classes
are `null`, a boolean, a float, a sign, a leading zero, an exponent, an empty
string in a field other than `recipient`, a value too long for its field,
uppercase hex, padding, and a non-zero trailing bit.

**Request digest.** SHA-256 over the canonical JSON of
`{"entry": <name>, "params": {<parameters>}}`. In D1 a parameter name is
`[a-z0-9_]`, 1 to 64 characters, and a value is an integer in the range above or
a string from `[A-Za-z0-9._-]` of 1 to 256 characters. `params` holds at most 32
names and may be empty. Both sides build these bytes with the canonical encoder,
and nothing decodes them. D2 decides which parameters an entry accepts.

**Challenge and signature.** The challenge is the 32-byte SHA-256 of the
canonical bytes. The page passes it as the WebAuthn `challenge`, and the browser
places `base64url(challenge)` in `clientDataJSON`. The authenticator signs
`authenticatorData || SHA-256(clientDataJSON)`. The challenge sits inside
`clientDataJSON`, so the signature covers it. The service verifies the signature
over the bytes it received and never re-serializes `clientDataJSON`.

**What D1 claims.** Encoding, types, the challenge and the refusals above, with
one positive vector for each of the five purposes. Which `recipient`, `entry`
and `registry_version` values are valid together for a purpose is not in D1. G11
fixes it. The purpose list and the `recipient` rule are the
parts a later decision may change, and any change brings new vectors to D1's
tests in the same pull request.

```
request   {"entry":"ops-admin-password-rotation","params":{"password_length":32}}
digest    0c7646cd3862b7a8707a759db02dc3d5e003b5579de0ecaa092f8818197f7d3e
message   {"entry":"ops-admin-password-rotation","epoch":"EBESExQVFhcYGRobHB0eHw",
          "expires_at":1790000000,"nonce":"QEFCQ0RFRkdISUpLTE1OTw",
          "policy_sha256":"2e08fe196b5610e6cc585c171e375395478243551b2be2bdf393d92a86b0a5d7",
          "purpose":"approve","recipient":"ICEiIyQlJicoKSorLC0uLzAxMjM0NTY3ODk6Ozw9Pj8",
          "registry_version":3,
          "request_digest":"0c7646cd3862b7a8707a759db02dc3d5e003b5579de0ecaa092f8818197f7d3e",
          "rp_id":"approve.dmf.example.com","session":"AAECAwQFBgcICQoLDA0ODw","v":1}
challenge 653d2b43716d4586a54da322b2e709d33e8940d6388f163d13cd02e477da1a63
base64url ZT0rQ3FtRYalTaMisucJ0z6JQNY4jxY9E80C5HfaGmM
```

The calls (D6) are `POST` with JSON and a 16 KiB limit checked before any parse:
`begin` returns the consequence text, short code, message fields and options,
`finish` returns the copy on success only, and `submit` takes the recipient's
ciphertext once and is unreachable until slice E.

### Verifier checks (D4)

All checks run in order, and a failure on the public listener returns the
uniform refusal. D4 builds them on the `cryptography` package (decision 96).

**Registration** (purpose `register`). The record is in the right state and
unexpired, and its nonce is unused. `clientDataJSON` has `type`
`webauthn.create`, the recomputed challenge, the exact origin, and `crossOrigin`
false or absent. `topOrigin` is absent (G6). The attestation object is CBOR with
`fmt` `none` and an empty `attStmt`. The RP ID hash matches, the user-present,
user-verified and attested-data flags are set, and nothing follows the parsed
structures. The credential ID is 16 to 1023 bytes, equals the raw ID, and is
unknown. The COSE key is EC2, ES256, P-256, with a valid point. Registration
adds nothing to the registry. It creates a **pending credential**, held in the
session, which can do one thing: pass `bind`.

**Bind** (purpose `bind`). A new nonce and challenge, then the assertion checks
below, except that the credential is the session's pending credential and not a
registry entry. The user-verified flag must be set, the key is the pending
credential's, and the nonce is single use. A pending credential can't pass
`approve`, `enroll-approve`, `remove-approve` or another session's `bind`. A
credential joins the registry only in the enrollment transaction (D7).

**Assertion** (`approve`, `enroll-approve`, `remove-approve`). The session is
`pending`, unexpired and of the current epoch. The nonce is unused. The
credential is in the registry now and in the options `begin` returned.
`clientDataJSON` has `type` `webauthn.get`, the recomputed challenge, the exact
origin (with the port if it isn't 443), and `crossOrigin` false or absent. The RP
ID hash matches. The user-present and user-verified flags are each set, tested
alone. The ES256 signature verifies over `authenticatorData ||
SHA-256(clientDataJSON)`. Counter: a stored zero means the credential reported
zero at its last use, and the check is skipped. With both counters non-zero, one
that doesn't rise is refused (decision 103), because it can mean a cloned
authenticator. The one-time challenge prevents replay.

### Catalogue reader (G7)

D2 reads the catalogue that slice B renders into the ConfigMap
`setup-catalogue` (decision 86). D10 renders a copy into `dmf-approval` from the
same template, and the approval service mounts it as a directory with one file
for each key. The reader loads that directory once and refuses the whole
catalogue on any error below. It never offers part of a catalogue. What the
service does with a refused catalogue is D6's to decide.

**Layout.** The directory holds the key `catalogue.yml`, with the bytes of the
catalogue file, and one key for each entry, with the bytes of its policy file.
The reader follows the symbolic links that a ConfigMap mount uses, and refuses a
key whose real path leaves the mount. It ignores names that start with `..`,
which the mount creates. The other names must be exactly `catalogue.yml` and the
keys of the entries, so a missing or an extra key is refused. The reader
resolves `..data` once and reads every key through that one folder, so a
ConfigMap update during a load can't mix two versions.

**From `policy_file` to a key.** `policy_file` is relative to the role's
directory. The reader accepts it only as `files/policies/catalogue/<name>.hcl`,
where `<name>` is `[a-z0-9-]`, 1 to 64 characters, and the key is `<name>.hcl`.
So the path has no `..` or `.` segment, no empty segment, no leading slash and no
backslash. Two entries with the same `policy_file` are refused, so no two
entries share a key, and no key can be `catalogue.yml`. The template takes the
base name of any path, so this rule is what keeps a file from outside the
catalogue's folder from being read as an entry's policy.

**Parser.** D2 adds PyYAML to the dependencies of dmf-init's package. Today the
launcher image installs it for the playbooks, beside ansible-core, and the
package doesn't declare it, so the service's image wouldn't have it. The
reader's loader starts from PyYAML's safe loader, with these changes:

- A key that appears twice in one mapping is refused. The safe loader keeps
  the last value without a word.
- Anchors, aliases and explicit tags are refused, and the file holds exactly one
  document.
- YAML 1.1's implicit types are off. A plain scalar is an integer only in plain
  decimal (`0`, or a digit from `1` to `9` followed by digits) and a string
  otherwise. So `yes`, `null`, `1.5`, `0o17`, `1_000` and `1:00` are strings, and
  the type checks refuse them where an integer is required.
- The file is UTF-8, with no byte order mark.

**Schema.** The top level holds exactly `schema_version`, the integer `1`, and
`entries`, a list of at least one entry. Each entry holds exactly these fields:

| Field | Type and rule |
|---|---|
| `name` | String, `[a-z0-9-]`, 1 to 64 characters, the session message's `entry` rule. Unique |
| `consequence` | String, 1 to 1,000 characters, with no control or format character (Unicode categories Cc and Cf) other than a line feed |
| `policy_name` | String, `[a-z0-9-]`, 1 to 128 characters. Unique |
| `policy_file` | The path rule above. Unique |
| `policy_sha256` | 64 lowercase hex characters, equal to the SHA-256 of the entry's key |
| `requests` | A list of at least one item. Each item holds exactly `path` and `capability`, both non-empty strings, and no item appears twice |
| `request_count` | Integer, equal to the number of items in `requests` |
| `parameters` | A mapping of at most 32 names, which may be empty. A name follows the session message's parameter rule: `[a-z0-9_]`, 1 to 64 characters |

Each parameter holds `type`, `minimum` and `maximum`, may hold `default`, and
holds nothing else. `type` is `integer`, the only type on `main`. Another type
is refused until a design record adds it. `minimum`, `default` and `maximum`
are integers from 0 to 2^53 - 1, with `minimum` ≤ `default` ≤ `maximum`.

**Defaults and unknown values.** The reader also checks a request's parameters
for D6. A name that the entry doesn't list is refused. A listed name without a
value takes its default, and one with neither a value nor a default is refused.
A value is an integer within the parameter's bounds. The result lists every
parameter of the entry with its value, and that full set is what the request
digest covers and the page shows, so no default is applied on one side only. An
entry with empty `parameters` takes none.

**What the page shows and what the digest covers.** The page shows parsed text:
`consequence` after YAML has folded its lines, and each parameter with its
value. The session message's `policy_sha256` covers the bytes of the policy
file, and nothing else. No digest in the session message covers `consequence`,
the parameter bounds or the request list. The service trusts them as the
ConfigMap delivers them, from the install that rendered it. The reader checks
`policy_sha256` against the key's bytes when it loads, so the digest in a
session message is that of the policy file in the ConfigMap. It also refuses a
policy file unless its bytes end in one line feed with no other whitespace
before it. The role writes the file to OpenBao with all trailing whitespace
trimmed and one line feed added, so with this rule the same digest covers the
policy that OpenBao holds.

**Tests.** Each expected value is a literal or comes from the fixture's bytes,
never from the reader.

- **The real layout.** A directory built the way a ConfigMap mount builds it (a
  `..data` link to a dated folder, and one link for each key) holds the
  catalogue and the policy file from dmf-infra's `main`, byte for byte. The
  reader returns one entry, the digest of the worked example above, the folded
  consequence, and `password_length` with default 32 and bounds 20 and 64.
- **Layout.** A missing key, an extra name, and a key link whose real path
  leaves the mount are refused. A load during which `..data` moves to a new
  folder reads every key from the folder it resolved first, or is refused.
- **Paths.** A `..` segment, a `.` segment, an empty segment, a leading slash, a
  backslash, a path outside `files/policies/catalogue/`, an uppercase name, a
  name of 65 characters, and a duplicate `policy_file` are refused.
- **Parser.** A duplicate key in the top level, in an entry and in a parameter;
  an anchor; an alias; an explicit tag; two documents; a byte order mark;
  invalid UTF-8; and `yes`, `null`, `1.5`, `0o17`, `1_000` and `1:00` where an
  integer is required.
- **Top level.** A missing `entries`, an unknown top-level key, `schema_version`
  `2`, and an empty `entries` list are refused.
- **Entry fields.** A missing field and an unknown field are refused, and so is
  each of these: `name` uppercase, 65 characters long, or used twice.
  `consequence` empty, 1,001 characters long, or holding a tab or a
  right-to-left override; it's accepted with a line feed and at 1,000
  characters. `policy_name` uppercase, 129 characters long, or used twice.
  `policy_sha256` in uppercase hex, 63 or 65 characters long, or with a
  character that isn't hex. `requests` empty, with an item whose `path` or
  `capability` is empty, missing or not a string, with an item that has an extra
  key, or with an item listed twice. `request_count` one more than the list.
  `parameters` with 33 names or with a name that has a hyphen.
- **Parameter fields.** A missing `type`, `minimum` or `maximum`; an unknown
  key; a type other than `integer`; `minimum` above `maximum`; a bound of 2^53;
  a negative bound or default; a bound or default that isn't an integer; and a
  default below `minimum` or above `maximum` are refused. A default at each
  bound and a parameter without a default are accepted.
- **Missing values.** A request without `password_length` gets 32. A request
  without a value for a parameter that has no default is refused.
- **Unknown values.** A request with a parameter the entry doesn't list is
  refused.
- **Request values.** A value at `minimum` and at `maximum` is accepted. A value
  one below, one above, a string such as `"32"`, and a boolean are refused.
- **Digest.** One changed byte in a policy key, and a policy file with no final
  line feed, with two, or with a space before it, are refused.

### Transaction protocol (G1)

In slice D, every change of the registry is a transaction: the first
enrollment, a later enrollment and a removal. Each one writes one audit entry,
`enroll` or `remove`, through the audit owner (D5), and changes the registry
and its copies in the state module (D3). The audit entry is the commit point:
once it's in the record, the change is published, and until it is, nothing
changes. D7 runs the transactions. An operation approval writes no entry and
changes no file in slice D, because operation sessions answer `409` until
slice E.

**Where the state lives.** The approval service is the only process on the
`approval-state` volume. It takes an exclusive lock on the volume at start and
holds it while it runs, so a second process refuses to start. The volume holds
two files:

- `registry.json`: the registry version, and each credential with its copy,
  its label and its date (decision 114). The service takes the date when it
  builds the change (decision 119), so the new registry in `pending.json` holds
  the date before the commit, and a commit that comes late after an unknown
  outcome or a restart keeps it.
- `pending.json`, present only while a transaction is in flight: its request
  ID, the exact audit entry, the registry version it starts from, and the full
  new `registry.json`.

Both are written the way the audit record writes its anchor: to a temporary
file, flushed to disk, renamed over the old file, then the directory flushed.
A reader sees the old file or the new one, never a mix. Sessions, nonces and
bootstrap records live in the service's memory only, so a restart ends them,
and a session of an earlier start is an unknown ID (case 3). That is the epoch
the verifier checks.

**One transaction at a time.** The service runs a transaction under one state
lock, from its first check to its end, and starts no other while one is in
flight. Under the lock it checks, in order:

1. The session is in the right state, and its `registry_version` equals the
   registry's. A copy made against an older version is refused (case 24). For a
   later enrollment, this runs when the second request of `finish` arrives
   (decision 111).
2. For a removal, the removed credential isn't the approving one (decision 45),
   and at least one credential remains afterwards. Because no other
   transaction can be in flight, the registry it checks is the one its commit
   replaces, so the last passkey is never removed, alone or in a race
   (case 22).

It then writes `pending.json`, sends the entry to the audit owner, and acts on
the answer.

**Append once per request ID.** For each transaction the service makes a
request ID of the form `v<n>-<r>`: `n` is the registry version the transaction
starts from, in plain decimal, and `r` is 32 random lowercase hex characters.
It goes in the entry's `request_id` field, which `enroll` and `remove` already
have, and the service sends the same bytes on every try. The audit owner takes
its in-process mutex and the record's file lock, which every append already
takes. Inside them it reads the newest `enroll` or `remove` entry in the
record, `L`, and decides:

- `L`'s request ID holds version `n - 1`, or the record holds no such entry and
  `n` is `0`: it appends the entry.
- `L` has the same request ID and the same fields (the stored entry without
  `seq`, `time`, `prev` and `hash`): it appends nothing.
- Anything else, including the same request ID with other fields, a request ID
  that doesn't have the form above, or a version that isn't the next one: it
  appends nothing and answers `refused`.

In the first two cases it flushes the segment that holds the entry, and the
record's directory, to disk, then answers `written` with the entry's `seq` and
`hash`. A complete line that a crashed owner left unflushed is made durable
before any answer counts on it.

So each version is written at most once, in order, and only for one request ID.
A delayed try of a transaction that has committed finds a later version in `L`,
however much of the record has been trimmed since, and appends nothing. The
fence lives in the newest entry, and the record never trims its newest entry.
In slice D every entry after `genesis` is an `enroll` or a `remove`, because
the audit owner is the one writer (decision 99) and appends only the service's
entries, so `L` is always the newest entry. A writer, or a restore, that slice E
adds must keep this property or replace it.

**A definite refusal and an unknown outcome.** The owner answers `refused` only
in the cases above and when the entry fails the schema. Each one depends only on
the bytes of the try and on `L`, and while the service's transaction is in
flight, `L` is either the previous version or its own entry. So no later try of
the same bytes can be written.

Everything else is an **unknown outcome**: a timeout, a reset connection, an
owner that isn't running, a failed write to disk, a broken record (the chain
doesn't verify, its last entry can't be read, or the anchor exists with no
segment), or any other answer. A broken record proves nothing about an earlier
try, which may have been written before it broke.

On `refused`, the service deletes `pending.json`, leaves the registry as it
was, and refuses the enrollment or removal. On an unknown outcome, it never
assumes either result: it keeps `pending.json`, sends the same bytes again, and
starts no other transaction until it has `written` or `refused`. With a broken
record, that lasts until the node is restored or the sandbox is rebuilt
(decision 66). The enrollment doesn't complete and the registry doesn't change
(case 39).

**Commit.** On `written`, the service renames the new `registry.json` into
place, then deletes `pending.json`. The new registry adds or removes exactly
one credential and its copy, takes every other copy byte for byte from the old
file, and raises the version by one. The page hears "done" only after the
rename, and "refused" only after `refused`. While the outcome is unknown, it
hears that the enrollment or removal hasn't completed.

**Recovery at start.** Before either listener opens, the service reads
`pending.json`, if it exists:

- The registry's version is the transaction's starting version: the service
  sends the entry again and acts on the answer as above. Until it has `written`
  or `refused`, it doesn't serve.
- The registry's version is one higher: the rename happened, so the entry was
  written. The service deletes `pending.json`.
- Any other version: the service refuses to start. No order of writes above
  leads there.

A leftover temporary file is deleted. Crashes land as follows:

| The process stops | What is on disk | At the next start |
|---|---|---|
| The service, before `pending.json` is renamed into place | The old registry | Nothing to recover. The session is gone, and nothing changed |
| The service, after `pending.json` and before or during the send | `pending.json`, the old registry | Sends the entry. A copy the owner already wrote answers `written` |
| The service, after `written` and before the rename | `pending.json`, the old registry, the entry in the record | Sends again, gets `written` with the same `seq`, renames |
| The service, after the rename and before deleting `pending.json` | `pending.json`, the new registry | Deletes `pending.json` |
| The owner, before its write | No entry | The service's try is unknown and it sends again |
| The owner, during its write | A last line without a final line feed | The next append cuts it off, as the record does today. It was never acknowledged |
| The owner, after its write and before or during the flush | A complete line, which a machine crash may still lose | The next try finds it, flushes it and answers `written`. If a machine crash lost it, the next try writes it again |
| The owner, after the flush and before the answer | The entry, on disk | The service's try is unknown. The next try answers `written` with that `seq` |

**What this adds.** The audit owner gains the version rule and the flush before
`written`, inside its existing lock (D5). The state module gains the two files,
the volume lock and recovery at start (D3). Without the version rule, a lost
reply or a delayed try leads to two entries for one enrollment. Without the
flush, a found entry can be lost after the registry changed. Without
`pending.json`, a crash after the entry is written leaves an entry and no
registry change. Nothing else is new: the locks, the atomic rename and the
cut-off of a half-written line are the record's own.

**Tests.** Each expected record and registry is a literal or comes from the
fixture's bytes.

- **Delayed append:** the owner holds a first try before its lock while a second
  try of the same bytes is written. When the first goes on, the record holds one
  entry, and both answers carry the same `seq` and `hash`.
- **Delayed append after retention:** the owner holds a try, a second try of
  the same bytes is written and committed, and with a small segment size enough
  later transactions follow to trim that entry. When the held try goes on, it
  appends nothing and the registry doesn't change. The same holds when the
  service restarts in between.
- **Lost reply:** the owner writes the entry and the answer is dropped. The
  service sends again, the record holds one entry, and the registry changes
  once.
- **Unflushed entry:** the owner stops after its write and before its flush, and
  again after the file's flush and before the directory's. The next try flushes
  the entry before it answers `written`. With the unflushed data dropped, the
  next try writes the entry once.
- **Unknown outcome:** with the owner stopped, an enrollment leaves the registry
  unchanged, keeps `pending.json`, and refuses a second transaction. When the
  owner returns, the first one commits.
- **Duplicate ID with another payload:** a try whose request ID equals `L`'s and
  whose fields differ is refused, and the record is unchanged. So is a try with a
  stale or a skipped version, and one with a malformed request ID.
- **Broken record:** an enrollment leaves the registry unchanged and
  `pending.json` in place, and no other transaction starts (case 39).
- **Crashes:** each row of the crash table above, for the service and for the
  owner, ends with one entry and the registry at the expected version, or with
  no entry and the old registry. The service doesn't serve before recovery
  finishes.
- **Two simultaneous enrollments** against the same registry version: one
  commits, the other is refused for its stale version, and the record holds one
  `enroll` entry.
- **Two simultaneous removals** from a registry of two: one commits, the other
  is refused, and one credential remains. Removing the only credential is
  refused with no entry.
- **One copy:** an enrollment adds exactly one credential and copy, and every
  other copy is byte-identical to the old file's. A removal takes exactly one
  away.
- **Second process:** a second service on the same state volume refuses to
  start.

### Limits and the uniform refusal (G4)

This record fixes what the public listener answers, which requests a limit
may touch, and how long a session lives. It uses the numbers of decision 100
unchanged, the `404` rule of decision 101, and the sessions that the public
tier holds (decision 102). The rules are the same in LAN mode and in public
mode. The internal listener keeps its own answers (cases 12, 17 and 18), and no
limit applies to it.

**Sessions and bootstrap records.** A bootstrap record is named by a session
ID too (step 1 of "First enrollment"). In this section, a live session is a
live approval session or a live bootstrap record, and a call that names either
one is a session call. So the page's calls during a first enrollment pass
steps 3 to 5 like an approval's calls, a success gets the `200` of item 3, and
a wrong code is a step 5 failure.

**The uniform refusal.** It is one fixed response: status `404`, the same
headers and the same body bytes, whatever the path, the method or the reason.
The public listener sends only three kinds of response:

1. **The uniform refusal.** It is the answer to everything that the next two
   items don't cover.
2. **The page's static files,** with `200`, while at least one session or
   bootstrap record is live, or retained after a completed enrollment (see
   "Session lifetime"). This tells an outsider that something is pending, as "Public mode" states. It doesn't name
   the session.
3. **A successful session call,** with `200`: a call that names a live
   session, is valid for its state and passes every check. The result call on
   a retained session is one too, when it passes its checks (decision 124). The
   label in use is the last check of a register `begin`. A `begin` that fails
   that one check, after it has passed every earlier one, is answered `200`
   with the one word `in-use` and nothing else. It is the one check whose
   failure gets a `200` and no refusal, and it counts as no failure (decision
   147). It never happens at a first enrollment.

So no `400`, `401`, `403`, `405`, `409`, `413` or `429` leaves the public
listener. An expired, used, unknown or earlier-start session, a failed
assertion, a wrong code, an oversize body, a wrong method and a paused source
all get the same bytes. The one exception is a result call that passes its
checks on a session retained after a completed enrollment. `409 executor_unavailable` is the internal listener's
answer to the console (case 12). The response time isn't uniform: a request
that does no work is answered sooner. Timing tells a client only whether its
own request named a live session, which it can't do without the session ID,
and holding the ID already shows the session through a successful `begin`.

**The order of the checks** on the public listener:

1. Nothing is live and nothing is retained: the uniform refusal, without
   reading the body and without counting a failure.
2. A `GET` of a static file: `200`. Any other request outside the session
   calls: the uniform refusal, and no failure is counted.
3. A session call that isn't a `POST`, or has a body over 16 KiB: the uniform
   refusal. The service reads at most 16 KiB and one more byte, and a body
   that has that extra byte is oversize. If its source or the whole
   listener is paused, no failure is counted. Otherwise it is a counted
   failure.
4. The call names no live session, and isn't the result call on a retained
   session: the same as step 3. The uniform refusal, counted only if neither
   its source nor the listener is paused.
5. The call names a live session, or is the result call on a retained session:
   no limit applies. The service runs the
   call's checks. A pass gets its `200`. A fail gets the uniform refusal, except
   a label in use at a register `begin`, which gets the `200` `in-use` and isn't
   counted (item 3 of "The uniform refusal"). A fail that gets the refusal is
   counted for that session only, and leaves the session as it was, with two
   exceptions. A wrong bootstrap code counts toward the ten that burn the
   record (decision 98). A valid assertion by a registered credential that has
   no stored copy ends the session as `failed` (case 7). Only a valid
   assertion can do that, so a flood of bad assertions can't.

**What a limit touches.** A limit touches only the session calls of steps 3
and 4 on the public listener: a wrong method, an oversize body, or a call that
names no live session. A wrong-method or oversize call is in step 3 even if it
names a live session. Each of these calls fails whatever the limit does, so a
limit changes no answer. It only saves the work of the call and the counter's
write. A limit never touches the static files, the internal listener or a
`POST` of at most 16 KiB that names a live session, or that is the result call
on a retained session (step 5). Without that last
rule, a flood from the administrator's address would pause the administrator's
own valid assertion.

**The limits,** with the numbers of decision 100. A failure counts here only
in step 3 or 4 above.

- **Per source.** The source is the client address that the service sees
  ([G12](#exposure-record-g12) fixes which address that is). When a source has 5 counted failures in
  the last 10 minutes, it is paused for 1 second. Each further counted failure
  doubles the pause, to at most 30 seconds. A paused source's calls aren't
  counted, so its next counted failure comes after the pause ends. When fewer
  than 5 counted failures remain in the last 10 minutes, the next pause starts
  again at 1 second.
- **Global.** When the whole listener has more than 60 counted failures in the
  last minute, each further counted failure pauses every source for 1 second.
  So the listener counts at most 60 failures in a minute, plus one a second
  beyond that.
- **The counter.** Every counted failure, and every failure on a live session,
  goes to the failed-attempt counter of slice A, never to the audit record. Its
  ring keeps the last 1,000 (case 14).
- **The bootstrap code.** Ten wrong codes burn the record, whatever their
  source (decision 98).

The service decides whether a failure counts, records it and updates both
pauses under one lock, so two calls at once can't both slip past a pause that
the first of them starts.

The limit state lives in the service's memory, like the sessions, and a
restart clears it. The per-source table holds only sources with a counted
failure in the last 10 minutes, and the global pause bounds those to about
1,200 entries. An attacker who changes addresses reaches only the global pause.

**The bound on a shared or translated address.** A limit adds no delay and no
refusal to a step 5 call. So a flood from the
administrator's own address, or from any other, can't make a limit refuse or
delay the administrator's valid assertion. The flood's own calls fail as they
would without it, and a flood of bad assertions on a live session doesn't end
the session (case 13). What no limit here bounds is capacity: a flood big
enough to use up the listener's connections or processor slows or denies
every client alike. The session's lifetime limits how long one session can be
held up. After it ends, the administrator starts a new session from the
console.

Someone who holds the session link can send failed calls on that session
without a pause until the session ends. Each one costs one parse of at most
16 KiB and one signature check, and adds a line to the counter's ring, never
to the record.

**Session lifetime.** A session lives 10 minutes from its creation, and its
`expires_at` is the creation time plus 600 seconds. Nothing extends it. Its flow
ends when it expires, when the service restarts, or when the last call of its
flow succeeds. After the last call of a completed enrollment (a later
enrollment, or the first enrollment's confirmation), the session stays known as a retained session and answers one
call only, the result call (decision 124). Decision 135 retains it until
its original expiry, and no longer. Any other
session, such as an operation approval or a removal, ends with its last call
and is an unknown session after that. A call that moves a session to its next stage succeeds once, and case 2 refuses a
replay of `finish`. A register step's `begin` may repeat while the session is in stage `new`
and its checks pass, and the `credential` call and the result call may repeat (decisions 124, 136 and 141). So `begin`, `finish` and then `submit` fit in one session.
The last call is `submit` for an operation approval (slice E), and the
confirmation that moves the record to `done` for the first enrollment. D7
fixes it for a later enrollment and a removal. A later enrollment's `finish`
takes two requests (decision 111). The first releases the approver's own copy,
and the second posts the new copy and commits, so the flow ends on the second. A removal's
first `begin` lists the enrolled passkeys, its second names the credential, and
each succeeds once (decision 113). A failed call doesn't end a
session, except in case 7 (step 5). A bootstrap record also expires after
10 minutes (decision 98), or ends when it is done or burned. An ended session
or record is the same as an unknown one: the uniform refusal. A retained
session answers a valid result call for as long as it is retained, and every
other call that names it gets the uniform refusal. A result call that fails its
checks also gets the uniform refusal. While a later enrollment is still live in
stage `bound`, its own `credential` and `enroll-approve` calls stay available
and succeed when their checks pass (decision 111). A result call that passes its
checks answers "not yet" only while the registry doesn't hold the credential.

**The result call (decision 124).** The new device asks whether its passkey is
enrolled, and so does the approving device after "Try again" (decision 152).
Decisions 124, 135 and 136 fix it. It is this:

- The request names the credential ID that the session enrolled. The call
  answers `done` only if the registry holds that credential at the moment of
  the call and the call's other checks pass. The service reads the registry then and keeps no earlier read.
- On a live session in stage `bound`, `released` or `committing`, the same call
  answers "not yet" while the registry doesn't hold the credential, when it
  passes its checks.
- On a retained session, every call other than the result call gets the
  uniform refusal, as before. On a live session, the other calls of its flow
  stay as decision 111 and this section fix them. A result call that names
  another credential, a session in stage `new` or `registered`, or a
  credential that the registry no longer holds gets the uniform refusal. So
  does any call after the retained time ends, which is the session's original expiry
  (decision 135), and any call after a restart.
- The answer to a call that passes its checks holds no copy, no secret and no count of passkeys. It isn't
  sealed to a key (decision 136).
- Any holder of the link who knows the credential ID can ask (decision 136).
  When the call passes its checks, the holder learns only whether this session's credential is enrolled. The result call reads the
  registry itself, so it doesn't pass the registry check of case 33 for a first
  enrollment's record.

**The excluded list at a later enrollment (decision 134).** On a live `enroll`
session, a `begin` of the register step that passes its checks answers with
registration options. Those options name the credential IDs that the registry
holds as the list that the browser excludes, and hold nothing else from the
registry: no label, no date and no count field. The call needs the session ID
and nothing that the holder proves first, so any holder of the link who sends a
`begin` that passes its checks on a live later-enrollment session learns the
IDs and, by counting them, how many passkeys are enrolled. A `begin` that is expired, used,
unknown or otherwise refused gets the uniform refusal and no list (case 73). A first enrollment's
options, when its `begin` passes its checks, hold no list, because its registry is empty (case 33). The removal's
list with label and date goes only to a removal session (case 46). The service
builds the excluded list from its registry at the moment of the call, writes no
ID of it to a log (case 52) and adds no field to the audit record.

**The screen name in a link (decision 123).** The link carries a screen name
after `#`, which only the page reads. No call carries it, and the server never
sees it. A link with a readable session ID and no readable name opens the start
screen. The name isn't the code. A person who changes it makes the page
open another screen, which gives that person no more than a different choice at
the start screen gives today. The server's refusal of a step that the
session's kind doesn't allow stands. Four steps check
the kind: `register` and `bind` allow `bootstrap` and `enroll` sessions,
`enroll-approve` allows `enroll` only, and `remove-approve` allows `remove`
only. Case 46 holds the list step. Such a step, called from a
screen on a session of another kind, gets the uniform refusal, and the page
shows its general text. A call without a kind check isn't refused for that
reason. For example, the kind check doesn't refuse `credential` from an
`approve` screen opened on a bound `bootstrap` session. The route's other
checks apply unchanged (the registry check of case 33 and the check of the
request's form), and a call that passes them returns the values that session's
own `bind` fixed and nothing of another session.

**Tests.** D3 tests the limit and lifetime rules with an injected clock. D6
tests the answers on the listener. Each expected value is a literal.

- **Per-source pause:** 4 counted failures within 10 minutes cause no pause.
  The fifth to the tenth cause pauses of 1, 2, 4, 8, 16 and 30 seconds, and
  the eleventh causes 30 again. Calls during a pause aren't counted, whether they
  name an unknown session, use a wrong method or carry an oversize body, and
  the same holds during the global pause. Once the
  failures age past 10 minutes, the next pause is 1 second.
- **Global pause:** 60 counted failures in a minute from 60 sources cause no
  pause. One more pauses every source for 1 second. After a quiet minute,
  nothing is paused.
- **A flood that shares the administrator's source:** from one address,
  1,000 calls with unknown session IDs and 1,000 bad assertions on the live
  session. The administrator's valid assertion from the same address then
  succeeds with no added wait, the session was still `pending` before it, the
  record didn't grow, and the counter's ring holds 1,000 entries.
- **A flood from another source:** the same flood from a second address, and
  from 100 rotating addresses. The administrator's valid assertion from the
  first address succeeds with no added wait. The administrator's address
  isn't paused by the other source's failures, only by the global pause.
- **Lifetime:** a session is live 599 seconds after its creation and unknown at
  600. 100 failed assertions don't end it. A successful `begin` and then a
  successful `finish` each get `200`, the session is still live after them,
  and a second `finish` gets the uniform refusal.
- **Bootstrap code:** 9 wrong codes leave the record open. The tenth burns it,
  from any mix of sources, and the right code then gets the uniform refusal.
- **One refusal:** with nothing live, every path and method. Then, with a
  session live, an unknown, an expired, a used and an earlier-start session, a
  failed assertion, a wrong code, an oversize body, a wrong method and a call
  from a paused source. Each gets the same status, headers and body bytes as
  the literal. Both modes.
- **First enrollment:** with only a bootstrap record live, the page's calls
  name it by its session ID. The right code and a valid registration each get
  a successful `200`, and a wrong code gets the uniform refusal and leaves
  both pauses unchanged.
- **Size boundary:** a body of exactly 16 KiB reaches the call's checks. A body
  of 16 KiB and one byte gets the uniform refusal, sent with a length header
  and sent in chunks with no length, and the service reads no more than one
  byte past 16 KiB.
- **Only three kinds of answer:** with a session live, every session call and
  method in every session state gets the uniform refusal, a successful `200`,
  or the `200` `in-use` of a register `begin` whose label is in use (decision
  147). Only a static file gets any other `200`.

### Service-to-owner channel (G5)

The approval service (D6 and D7) sends each `enroll` and `remove` entry to the
audit owner (D5), which writes it to the record. The owner runs in `openbao`
with the record volume. The service runs in `dmf-approval`. This record fixes
who may call the owner, what a call may say, and how the owner stays the one
writer. It also fixes how the installer reaches the service's internal
listener, because that call uses the same token review.

**Identities and audiences.** Each caller proves its identity with a projected
service account token whose audience names the receiver. A token for one
receiver is refused by the other, so a token that leaks from one channel can't
be used on the other.

| Caller | Service account | Audience | Receiver | Allowed routes |
|---|---|---|---|---|
| The approval service | `dmf-approval:approval-service` | `approval-audit-owner` | The audit owner | `POST /v1/enroll`, `POST /v1/remove` |
| The installer (D11) | `dmf-approval:approval-installer` | `approval-service` | The service's internal listener | The first-enrollment routes of D7 |

The audit owner runs as `openbao:approval-audit-owner` with no OpenBao role
(decision 99). It calls nothing but token review. The console's calls to the
internal listener are D6's routes and don't use this channel.

**Token review.** The receiver reads the bearer token from the request and
sends a TokenReview with its own audience. It accepts the call only when
`status.authenticated` is true, `status.audiences` holds its audience, and
`status.user.username` is exactly the full name of the account in the table for
that route: `system:serviceaccount:dmf-approval:approval-service` on the owner,
and `system:serviceaccount:dmf-approval:approval-installer` on the
first-enrollment routes. It
caches no result: approvals are rare, and a cache would outlive a deleted pod's
token. A token is projected with a lifetime of 600 seconds, the shortest the
API server allows, and the kubelet replaces it before it expires. The service
reads the token file on every call and never keeps it in memory, so rotation
needs no restart. The receiver needs one permission, `create` on
`tokenreviews`, through a ClusterRole that holds nothing else, bound to
`approval-audit-owner` and `approval-service`.

**The owner's routes.** The owner serves two routes and nothing else. Every
other path or method gets `404` and reads no body.

- `POST /v1/enroll` writes an `enroll` entry. The body is a JSON object with
  `request_id`, `credential_id` and `reason`, may hold `claimed`, and holds no
  other key.
- `POST /v1/remove` writes a `remove` entry. The body holds `request_id`,
  `credential_id` and `reason`, and no other key.

The route sets `event`. The owner sets `actor` to the service account it
authenticated, `approval-service`, and writes no `role`. The entry doesn't
name the passkey that approved: the owner can't check that claim, and D5 adds
no field. A body that carries
`event`, `actor`, `role` or any other key fails the schema and gets `refused`,
as G1 gives for a schema failure. So a caller can't choose the event type or
the actor, and a stolen token can append only an `enroll` or `remove` that
passes G1's version rule. There is no route that reads the record: G1's check
reads the newest entry inside the owner. A body over 16 KiB fails the schema.

**Which answer is which.** A failed token review answers `401`, and a token
review the API server doesn't answer gives `503`. The service treats both as an
unknown outcome, never as `refused`: they don't depend only on the bytes of the
try, so G1's rule that a refusal is final doesn't hold for them. The owner
answers `refused` only in G1's cases. The service's call times out after 10
seconds, which is also an unknown outcome.

**One writer.** Three things keep a second writer away from the record:

1. **One in-process mutex.** The owner takes one mutex around the whole
   append, from reading the newest entry to the flush. Without it, two calls in
   one process could both read the same newest entry, and G1's version rule
   would let both append.
2. **One volume lock.** At start, the owner takes an exclusive lock on a file
   in the record's directory and holds it while it runs. A second owner on the
   same volume refuses to start. The volume is node-local and both pods that
   mount it run on one node (see "Deployment objects (D10)"), so the lock is
   one kernel's lock. Without it, a second owner process, such as a pod that
   is still stopping, could append alongside the first. The record's own lock
   per append stays.
3. **A rollout that never runs two owners.** The Deployment has one replica
   (zero until D12) and the strategy `Recreate`, so the old pod stops before
   the new one is made. If an old process outlives its pod, the new owner
   fails at its volume lock and restarts until the lock is free. Only the
   owner mounts the record volume read-write. The revoker keeps its read-only
   mount.

**Who can reach the channel.** A NetworkPolicy in `openbao` admits traffic to
the owner's port only from pods in `dmf-approval` with the service's label.
Token review is the authorization, and the policy narrows who can try. Anyone
who can make a pod run as one of these service accounts, or make a token for
one, can call as it. The paths there are many, among them a resource that
produces pods, a token Secret and an ephemeral container, and a list of them
is easy to leave short. So the property is stated once: no subject outside
this allowlist holds a right, at any scope, that reaches a token of the three
accounts or a pod in `openbao` or `dmf-approval` that runs as one of them. The
property covers rights granted through the Kubernetes API. Root on a node is
outside it, because the lane accepts local root access to the node as a known
risk (the scope of the [operator unseal plan](operator-unlock-tier2-plan.md),
and "Residual risks"). A path that needs a cluster administrator is outside it
too, because the operator decided on 2026-11-30 that cluster administrators
are trusted in this lane (decision 108).

| Allowed subject | Why |
|---|---|
| Cluster administrators | They install and operate the cluster and hold every right anyway. The installer runs as one |
| The cluster's own controllers | They turn Deployments and Jobs into pods, and fill token Secrets. Without them no pod runs |
| The nodes' kubelets | A kubelet requests the projected token for each pod it runs |

The three accounts hold no right in those namespaces. Their one right is
`create` on `tokenreviews`, which reaches no token or pod.

**The installer's mint and port-forward.** The installer runs with the
install's administrator credential, which can already mint a token and
port-forward, so no Role is added for it. Each call runs on the node. There the
installer mints a token for `approval-installer` with the audience
`approval-service` and a life of 600 seconds (10 minutes), port-forwards to the
service's internal port on the node's loopback address, sends the token on that
call and closes the port-forward. The token is in no file and no argument list,
and the installer's machine never holds it (decision 154).

**Residual risk.** The channel runs inside the cluster without TLS, as other
in-cluster calls of the platform do. Someone who can read pod traffic on the
node can replay a token for up to 600 seconds. That needs root on the node,
which already defeats the record (see "Audit record design").

**Tests.** Expected answers and records are literals or come from the fixture's
bytes.

- **D5, unauthorized calls:** with a stand-in for token review, a call with no
  token, an unauthenticated token, a token for the audience `approval-service`,
  and tokens for `dmf-approval:default`, `dmf-approval:approval-installer` and
  `openbao:approval-audit-owner` each get `401`, and the record is unchanged.
  Token review that doesn't answer gives `503`, and the record is unchanged.
  A review that returns the literal username
  `system:serviceaccount:dmf-approval:approval-service` with the audience
  `approval-audit-owner` lets the call append.
- **D5, routes:** every other path and method gets `404`. A body with `event`,
  `actor`, `role` or an unknown key gets `refused`, and so does a body over
  16 KiB. An `enroll` body is stored with `event` `enroll` and `actor`
  `approval-service`. A body sent to `/v1/remove` with `claimed` is refused.
- **D5, rotation:** the service's client reads a token file that changes
  between two calls and sends the new token on the second.
- **D5, one writer:** a second owner on the same directory refuses to start.
  Two calls that run at once with the same bytes leave one entry, as G1's
  delayed-append test does.
- **D10, selectors:** every NetworkPolicy's pod and namespace selectors are
  checked against the workloads that actually exist in the cluster, so each
  selects only the pods it names. A workload added later by someone else is
  caught.
- **D10, rights:** every subject that holds a right, at any scope, that
  reaches a token of the three accounts or a pod in either namespace that runs
  as one, is on the allowlist. A test account given only `create` on Secrets in `dmf-approval`
  makes the test fail, and so does one given only `create` on Deployments.
- **D12, calls from an unauthorized pod:** a pod in another namespace, and a
  pod in `dmf-approval` that runs as another account, each fail to append, and
  the record is unchanged.

### Registration and PRF evidence (G6)

D4 decides which bytes of a registration and an assertion to trust. This record
fixes what it reads, what it ignores and what it refuses. It follows decisions
104 to 106 and claims no device guarantee. Purpose semantics are G11's, and the
copy design is G3's.

**What the server can't know.** The PRF output stays in the browser, so the
server can't check that an authenticator withheld it. On 2026-11-30, Chrome on
the Mac returned it on an assertion with the user-verified flag 0. The client
also reports `clientExtensionResults` and `authenticatorAttachment`, and no
signature covers them. With attestation `none`, nothing signs a registration
either, so its flags describe the client and prove nothing about the device. The
first signed evidence from a new credential is its `bind` assertion. Every rule
below rests on bytes the server parses itself.

**User verification at assertion.** Property: a copy is released only after
the person verified at the authenticator. Without the rule, a page that
discourages verification collects a signed assertion with the flag 0, and an
authenticator like Chrome on the Mac adds the PRF output. The rule: the server
refuses an assertion whose user-verified flag is 0, for `approve`,
`enroll-approve`, `remove-approve` and `bind`. It tests the flag alone, in the
flags check of D4, before the signature, and it reads nothing about the PRF
output. The page's request for user verification is advisory. This is a server
rule only, and the refusal still leaves the session `pending` (G4).

**Origin fields.** Property: a ceremony run in a frame with an ancestor of
another origin, or by another site's page, is never accepted. A frame whose
ancestors all share its origin isn't covered: the browser reports it as it
reports a top-level page. One check serves both ceremonies. `topOrigin` must be
absent: any value, including an empty string or `null`, is refused.
`crossOrigin` must be `false` or absent: `true` and any value that isn't a
boolean are refused.

**Backup flags.** Property: the backup-eligible (BE) and backup-state (BS) flags
say whether a passkey can sync, and the plan admits synced platform passkeys.
Without a rule, an impossible pair passes. Both ceremonies accept BE 0 with BS 0, BE 1 with BS 0, and BE 1
with BS 1. BS 1 with BE 0 is refused. The verifier checks each assertion's pair
against this set alone. A change of BE between registration and assertion isn't
detected, because the registry stores no flag. The server makes no decision
from BS.

**Attested credential data (registration).** Property: the registry holds only
a key that the verifier can use. The attested-data flag is set and the AAGUID is
read and ignored. The credential ID follows D4's rules. The COSE key has exactly
the labels `kty` 2, `alg` -7, `crv` 1, `x` and `y`, with 32 bytes each, no
duplicate label, and a valid point. Any other algorithm, curve or key type is
refused (decision 106). The page refuses the same results first, with the clear
message, and the server's refusal is the backstop for a client that skips the
page. An assertion with the attested-data flag set is refused.

**Extension data.** Property: no decision rests on data that an authenticator
or a client may add or leave out. The extension-data flag may be set in both
ceremonies. If it is set, the extension bytes must be one CBOR map with
nothing after it. In a registration they follow the attested credential data
and its COSE key. In an assertion they follow the fixed 37-byte header. The server refuses a flag with no bytes, bytes that
aren't a map, a map that is cut short, and any byte after the map. It reads
nothing inside the map and stores nothing from it. That includes `hmac-secret`,
`credProtect`, `credBlob` and every unknown key, so a present or missing
`hmac-secret` decides nothing. The server ignores `clientExtensionResults`
completely, including `prf` and `credProps`, and doesn't require it. The page
reads `prf.enabled` and refuses a device without it (decision 106 and case 35),
and refuses a result that doesn't report `platform` (decision 104 and case 36).
The server can't enforce either, and neither refusal is a guarantee.

**Tests.** Each expected value is a literal. Each assertion fixture is bytes
that test code signs with the fixture key, and each registration fixture is an
unsigned attestation object with `fmt` `none`. The flag values are UP 0x01, UV 0x04, BE
0x08, BS 0x10, AT 0x40 and ED 0x80.

- **User verification:** an assertion with flags `0x01` and a valid signature
  is refused on all four purposes, with the literal uniform refusal. The
  session is still `pending`, no copy leaves, and the PRF bytes in the
  fixture's client results change nothing. The same fixture with flags `0x05`
  is accepted.
- **`topOrigin`:** client data with `"topOrigin":"https://sandbox.example"`,
  with `""` and with `null` is refused in registration and in assertion. The
  same data without the field is accepted.
- **`crossOrigin`:** `true`, `"false"`, `0` and `null` are refused in both
  ceremonies. `false` and an absent field are accepted.
- **Backup flags:** registration flags `0x45`, `0x4D` and `0x5D` are accepted,
  and `0x55` is refused. Assertion flags `0x05`, `0x0D` and `0x1D` are accepted,
  and `0x15` is refused. A credential registered with `0x45` and asserting with
  `0x0D` is accepted, as is `0x4D` then `0x05`. The verifier makes no decision
  from the change.
- **Attested data:** an `alg` of -257, a `crv` of 2, a `kty` of 3, a 31-byte
  `x`, a point off the curve, a duplicate label and an extra label are each
  refused at registration. A registration with flags `0x05`, attested-data
  flag clear and otherwise valid, is refused. An assertion with flags `0x45` is
  refused.
- **Extension data:** with ED set, the map `{"hmac-secret": true}` is accepted
  in both ceremonies, and so is a map with an unknown key. The stored registry
  entry is byte-identical to the one from the same registration without the
  map. A CBOR array, a map cut short, one byte after the map, and ED set with
  no bytes are each refused.
- **Client results:** the same registration with `clientExtensionResults`
  absent, `{}`, with `prf.enabled` false and true, and with an unknown key gets
  the same server result each time.

### Copy design (G3)

The copy is the recovery keys, encrypted to one passkey's key. This record fixes
the bytes of the key, the encryption and the stored layout. It follows decision
37, the sandbox lane design of the unseal plan and decisions 104 to 106, and it
claims no device guarantee: no rule below relies on an authenticator to withhold
the PRF output. [G11](#purpose-semantics-g11) fixes the `recipient` values of
the session message, and this record fixes the key digest that G11 places there.

| Item | Frozen value |
|---|---|
| PRF salt | The 32 bytes `SHA-256("dmf-copy-prf-v1")`, passed as the PRF input `eval.first`. A new salt is a new version, and it comes with a new copy version |
| Private key `sk` | RFC 9180 `DeriveKeyPair(ikm)` for KEM `0x0020`, with `ikm` the PRF output. The PRF output must be exactly 32 bytes. The labels are the RFC's: suite ID `"KEM" \|\| 0x0020`, then `dkp_prk` and `sk`. The version lives in the PRF salt and the copy version |
| Public key `pk` | The 32-byte X25519 public key of `sk` (RFC 7748) |
| Key digest | `key_digest = SHA-256(pk)`, 32 bytes. This is the value G11 puts in `recipient` |
| Suite | HPKE (RFC 9180) base mode `0x00`, KEM DHKEM(X25519, HKDF-SHA256) `0x0020`, KDF HKDF-SHA256 `0x0001`, AEAD AES-256-GCM `0x0002`. One seal at sequence 0 for each fresh ephemeral key. An all-zero shared secret is refused |
| HPKE `info` | The ASCII bytes `dmf-copy-v1` |
| Associated data | `0x01` followed by the raw credential ID bytes |
| Copy bytes | `0x01`, then `enc` (32 bytes), then the AEAD output (ciphertext and 16-byte tag). The plaintext is not empty, so a copy is 50 to 4096 bytes. The registry stores it as base64url without padding, and it must re-encode to itself |

Each choice answers a property. Base mode is enough: the sender needs no
identity, because the transaction (G1) already decides who may make a copy. The
registry version stays out of the associated data, because enrolling a passkey
changes no other copy and retained copies must stay valid. The credential ID is
in it, so a copy can't be moved to another credential. The version byte is in
the data and in the layout, so a reader that sees another version refuses before
it decrypts.

**The P-256 fallback** is approved and unused: on 2026-11-30 the X25519 import
worked on all five browsers. If it is ever needed, `sk` is RFC 9180 `DeriveKeyPair` for KEM `0x0010`,
with its `candidate` counter loop. `pk` is the 65-byte uncompressed point, and the
KEM is DHKEM(P-256, HKDF-SHA256). The copy version is `0x02` with a 65-byte
`enc`, and `key_digest` is `SHA-256` of the 65 bytes. No code in D7 or D8 selects it. Enabling it is its own pull request, with its own vectors.

**Building `sk` in a page.** For X25519, `DeriveKeyPair` is one extract and one
expand of 32 bytes, so one WebCrypto HKDF call gives it. The salt is empty. The
key material is `"HPKE-v1" || "KEM" || 0x0020 || "dkp_prk" || PRF output`. The
`info` is `0x0020 || "HPKE-v1" || "KEM" || 0x0020 || "sk"`, where the leading
`0x0020` is the output length 32 as two bytes. The output is 32 bytes. A test pins
this form against the published vector. The fallback needs one such call for each
counter value.

**The device check at `bind`.** Property: the key digest that the passkey signs
is the digest of the key the device derived. Without the check, a service puts
another key's digest in `recipient`, the administrator signs it, and the
encrypting side later accepts that signed binding for a key the device never made.
This is the device check that decision 37's open item in the unseal plan names.
The page derives `pk` from its own PRF output for this credential, and submits it
at `begin`. Which call gives the page that output before `bind`, the registration
or an earlier assertion whose result the server ignores, is the page's design
(D8), and case 35 covers a missing output. The device check gave the answer:
four browsers return the output at registration, and Samsung Internet returns
it only at the first assertion (see "The PRF output before bind"). Before it calls WebAuthn for `bind`, it rebuilds the canonical D1
message from the fields the service sent, and refuses, with no WebAuthn call,
unless all of these hold:

1. The rebuilt bytes equal the canonical encoding, and the purpose and `entry`
   are `bind`.
2. `rp_id` is the page's, and `session` is the one the page holds.
3. `registry_version` is the version the page holds for this session, and
   `request_digest` is G11's digest over this credential's ID.
4. `recipient` equals the base64url of `SHA-256(pk)` for the `pk` the page
   derived itself.
5. The challenge the service sent equals `SHA-256(message)`.

The page passes that challenge, and no other, to WebAuthn. The server can't run
this check for the device, because it can't see the PRF output.

**What makes the binding meaningful.** The server can't see a ciphertext's
recipient, so only the encrypting side can check it. That side is dmf-init at the
first enrollment, and an enrolled passkey's device at a later one. It makes a
copy only after it receives `pk`, the credential ID, and the `bind` message,
authenticator data, client data and signature from the server, and checks all of:

1. `SHA-256(pk)` equals the message's `recipient`, and `pk` is 32 bytes.
2. The message is a valid D1 message for purpose `bind` with G11's values, and its
   `request_digest` covers the SHA-256 of this credential ID.
3. The client data's challenge is `SHA-256(message)`, the user-verified flag is
   set (G6), and the signature verifies under the credential's COSE key.
4. The message's `registry_version` equals the registry version in the evidence
   that the service sends with the `bind` message, and the encrypting side sends
   that version with the copy. It makes no separate request for the current
   version. The service refuses the copy when the `bind`'s version isn't the
   current version, so no transaction starts. It refuses a sent version that
   differs from the current one too (case 24).

The check proves that the credential's key signed this key digest with user
verification. It doesn't show the encrypting side that `pk` came from the PRF output. Only
the device can show that, and the device check at `bind` does. It doesn't prove the credential belongs to the
administrator. The fingerprint comparison of decision 98 does that, at the
first enrollment and at every later one (decision 109).

**The fingerprint at a later enrollment.** Property: the enrolled device
encrypts only to the credential that the new device registered. Without the
rule, the enrolled device takes the pending credential's COSE key, `pk` and
`bind` evidence from the approval service, so a compromised service can present
a credential of its own with a valid `bind`, and all four checks pass. The
fingerprint is the one that "First enrollment (decision 98)" defines, over the
credential ID, the public key and the session ID. The new device's page computes
it from its own registration result and the session it opened, and shows it
after `bind`. The enrolled device's page computes it from the credential that
the service presents, and shows it before it asks for `enroll-approve`. The
administrator compares the two and cancels on a mismatch. The enrolled device
makes no copy and signs no `enroll-approve` until the administrator confirms
that they match. The enrolled page fetches the pending credential once: its
credential ID, COSE key, `pk` and `bind` evidence, with the session ID, and
keeps them. The fingerprint uses only the retained credential ID, COSE public
key and session ID, as decision 98 fixes it. The retained `pk` and `bind`
evidence serve the four checks and the copy: check 3 verifies the `bind`
assertion with the confirmed COSE key, so a substituted `pk` under the confirmed
credential fails there. It runs the four checks, signs `enroll-approve` and makes the copy with the same retained
values, and it refuses the enrollment if the service later presents any other
value for that credential. A wrong `pk` in a credential
that the device itself signed for can't leak the keys, because the signer chose it. It
can only leave a copy that the passkey can't decrypt. The server checks the
layout, the length and the registry version, and nothing else about a copy. The
device check at `bind` and the check of a later enrollment run in page code.
That code is static and read-only from the public tier (see "Residual risks"). A
compromised public tier that changes it can capture keys during an approval,
which the plan accepts for the sandbox lane. At the first enrollment, dmf-init
makes the copy and runs the encrypting side's checks outside the tier. The checks
stop changed copies, a changed key of a credential whose `bind` the device
checked, and, with the fingerprint comparison, a substituted credential at a
later enrollment. They don't stop a service that changes the page code.

**The approver's own copy at a later enrollment (decision 111).** Property: the
enrolled device decrypts its own copy only after a verified assertion, and it
makes the new passkey's copy from what it decrypts. `begin` releases no copy, so
`finish` of `enroll-approve` takes two requests. The first holds the verified
assertion and no copy. After the assertion verifies, the service answers with
that approver's own copy, as decision 42 requires, and a one-time secret of 32
random bytes. The page has already run the
four checks above before it signed `enroll-approve`. It decrypts the copy with
the PRF output of that assertion and makes the new copy from it. The second
request posts the new copy with no assertion and with the secret, into the
enrollment's transaction (G1). The service compares the secret in constant time
and accepts it once, so another holder of the session link can't post a copy of
its own between the two requests. The one exception is the retry of an unknown
commit, which takes the same secret and nothing new ("A definite refusal and an
unknown outcome"). The page keeps the secret and the sealed new copy in memory
only, until `done`, a refused second send or the session's 10 minutes, and it
wipes the opened keys as soon as it has sealed the new copy (decision 152). The
service still checks the registry version under the state lock
(case 24), and it checks the layout and the length of the copy and nothing else
about it. It refuses the second request unless the first released a copy to this
session. It also refuses it after the session expires, from another session, and
against a changed registry version. A replay of the first request is refused
(case 44).

**Tests.** Each expected value is a literal from the sources named under
"Vectors".

- **A missing PRF result:** a `bind` without a 32-byte result discards the
  pending credential (case 35). An approval without one makes no copy and sends
  nothing. A result of 31 or 33 bytes is refused the same way.
- **A substituted challenge:** the service puts another key's digest in
  `recipient`, or sends a challenge that isn't `SHA-256(message)`, or changes
  `rp_id`, `session`, `registry_version` or the credential digest in
  `request_digest`. The page refuses and never calls WebAuthn for `bind`.
- **A substituted key or recipient:** a `pk` that differs by one bit, a digest of
  another key, a `bind` message of another session or credential, a `bind` with
  the user-verified flag clear, and a signature from another key each make the
  encrypting side refuse, and no copy is posted (case 34).
- **A substituted credential at a later enrollment:** the service presents a
  credential of its own, with its own COSE key, `pk` and a valid `bind`. A
  substituted COSE key fails at the comparison: the enrolled device's
  fingerprint differs from the new device's. A substituted HPKE key `pk` under
  the confirmed credential fails at check 3, because the `bind` assertion is
  verified with the confirmed COSE key. In each case the enrolled device makes no copy and signs no
  `enroll-approve` until the administrator confirms a match. After a match, the
  service presents another COSE key, `pk` or `bind` for the same enrollment:
  the enrolled page refuses, and no copy is made.
- **The two-request finish:** the first request, with a verified assertion,
  gets the approver's own copy, and no earlier call returns one. A second
  request with no released copy, after expiry, from another session, or against
  a changed registry version is refused, and the registry doesn't change. A
  replay of the first request is refused (case 44).
- **The one-time secret:** a second request from another holder of the session
  link, without the secret or with a wrong one, is refused, the registry doesn't
  change, and the enrolled device's own second request still succeeds. A second
  use of the secret is refused, except the retry of an unknown commit, which takes the same secret and nothing new. A log capture over a full later enrollment never
  holds the secret (case 45).
- **Altered ciphertext:** a flipped bit in the version, `enc`, the ciphertext or
  the tag, a truncated copy, an extended copy and a copy under another
  credential ID each fail to decrypt. A version other than `0x01` and a length
  outside 50 to 4096 are refused before decryption. The server refuses both.
- **Replay:** a copy of one credential stored for another fails to decrypt. A
  `bind` message used in a second session is refused, because the message holds
  the session and nonce.
- **A stale registry version:** a `bind` at version 3, then another enrollment
  that raises the registry to 4. The service refuses the copy, because the
  `bind`'s version, 3, isn't the current version, and no transaction starts
  (case 24). A copy that sends version 2 while the `bind` and the registry are
  at 3 is refused too. The encrypting side's check 4 compares the message with
  the evidence and the version it will send, and makes no request.
- **Races:** two enrollments against one version store at most one copy, and
  every other stored copy stays byte-identical (G1).
- **Vectors:** one test for each row of the table, plus the published HPKE
  vector.

**Vectors.** A second implementation computed each expected value, and none comes
from code in this repository or in dmf-init. The salt matches `openssl dgst`.
The suite matches the first vector of the published HPKE test set (CFRG
`test-vectors.json`: mode 0, KEM 32, KDF 1, AEAD 2), which a Node
implementation written from RFC 9180 reproduces byte for byte. The same set pins
the derivation. For KEM `0x0020`, `ikmR` `6db9df30...5037` gives `skRm`
`4612c550263fc8ad58375df3f557aac531d26850903e55a9f23f21d8534e8ac8` and `pkRm`
`3948cfe0ad1ddb695d780e59077195da6c56506b027329794ab02bca80815c4d`, and KEM
`0x0010` is checked the same way. The key, digest and copy come from the Node
implementation, and a separate Python implementation (the `cryptography`
package, with the HPKE steps written out) gives the same bytes. The inputs are the PRF output `00..1f`, the credential ID
`40..4f`, the ephemeral key `60..7f` and the plaintext `dmf-copy-vector-plaintext`.

```
salt     e4b1e6a500302bdea76788106e6de0e29359819782b82a30404b52983f5aaa17
sk       91f7a467df4ef97053ec2a47b6e619f632df9547bb009fd0bcc747909f1b7bd4
pk       b1f1b840de7a3241b02748cf9b05b74dc8c5e8451298738817bd76aa8ebe8c2b
digest   01520b9fd72dc69a66a8124bb9126599ca40c3e65da819bbd1c6165aebbcbd6f
         (base64url AVILn9ctxppmqBJLuRJlmcpAw-ZdqBm70cYWWuu8vW8)
aad      01404142434445464748494a4b4c4d4e4f
copy     01675dd574ed7789310b3d2e7681f3790b466c773b1521fecf36577958371ea52f
         a91ae49d1fe676aba0a2cd6f981e29e1462c20cab01323ca5ddcf6790d75efb4
         52835f4dfd22522648
```

### Purpose semantics (G11)

D1 fixes the encoding of the message. This record fixes which values each purpose
accepts. The service builds every value from its own state when it handles
`begin`, and the verifier recomputes the message on `finish`. A value that the
client supplies is only compared. Without this rule, an assertion for one thing
could be presented for another. It changes neither the purpose list nor the
`recipient` rule of D1: `recipient` stays empty or 32 bytes, so D1's vectors
stand. D1's own vectors use other `entry` names. G11's rules apply to a session, and
the encoder doesn't check them.

Every purpose uses `v` 1 and the page's `rp_id`. "Current" means the registry
version when the session began, which the transaction checks again under its lock
(G1 step 1). `credential_sha256` is the lowercase hex of `SHA-256` over the raw
credential ID, and it is the only parameter of the `request_digest` of `bind`,
`enroll-approve` and `remove-approve`. "Zero
policy" is 64 `0` characters.

| Purpose | `entry` | `policy_sha256` | `request_digest` over | `registry_version` | `recipient` |
|---|---|---|---|---|---|
| `approve` | A catalogue entry (G7) | SHA-256 of its policy file (G7) | The entry and the parameters its catalogue entry accepts (D2) | Current | Never empty (case 12): `key_digest` of the executor's session key, which slice E defines. Slice D answers `409` first |
| `register` | `register` | Zero policy | `register` with no parameters | Current, 0 at a first enrollment | Empty |
| `bind` | `bind` | Zero policy | `bind` with `credential_sha256` of the pending credential | Equal to the session's `register` | `key_digest` of the `pk` that G3 derives |
| `enroll-approve` | `enroll-approve` | Zero policy | `enroll-approve` with `credential_sha256` of the pending credential | Current, and equal to that credential's `bind` | The pending credential's `bind` `recipient`, byte for byte |
| `remove-approve` | `remove-approve` | Zero policy | `remove-approve` with `credential_sha256` of the credential removed, which must be registered | Current | Empty |

**The removal's listing step (decision 113).** A removal session's first `begin`
names no credential and carries no message, so it builds none and asks for no
assertion. Its answer is the list of enrolled passkeys, each with its label and
date, and the session keeps the registry version of that moment. The second
`begin` builds the `remove-approve` message from the table above, over the
credential that it names, which must be registered. A removal session answers
the listing step once, and no other kind of session answers it (case 46). A later
enrollment's excluded list (decision 134) isn't this step. It holds IDs only and
is in the answer of the register step's `begin` (case 73).

**How `bind` binds a key.** The page submits the 32 bytes `pk` at `begin` of
`bind`, after it derives `pk` (G3). The service computes
`key_digest` itself and puts it in `recipient` (43 characters of base64url). It
stores `pk` with the pending credential and never accepts a second one. At
`finish` it compares the key digest of the stored `pk` with the signed message's
`recipient`. The
encrypting side then runs G3's four checks. `enroll-approve` repeats the digest,
so the enrolled device signs for the key that it encrypts to. The assertion goes in
the first request of `finish`, and the second request carries the new copy and
no assertion (decision 111). Any 32 bytes are
a valid X25519 `pk`. The encrypting side refuses a low-order `pk` through G3's
all-zero check, which the service doesn't repeat.

**If the P-256 fallback applies.** `recipient` is still `key_digest`, now over
65 bytes, and it still fits D1's 32 bytes. So the fallback needs no D1 change.
The service accepts a `pk` only as `0x04` followed by two 32-byte coordinates,
each below the field prime, on the curve. Compressed, hybrid and infinity
encodings are refused.

**Tests.** The expected bytes come from the sources under G3's "Vectors". D4
and D6 use them for the verifier and the service, and D7 and D8 use them for the
copy.

- Positive, `bind`: the message below, with the `key_digest` of G3's `pk`.
- Positive, `enroll-approve`: the message below, with the same `recipient`.
- Positive, the rest: `register` has a `request_digest` of
  `4f2140ee499ca9b03d7d7914cb59524d57682bd09c8dc568780b68b4cdd87f3a`.
  `remove-approve` over the credential `40..4f` has
  `9363fea39c87c3086c84317aea57de98c8bdb7e67555065307eeb94df4869d9d`. `approve`
  has D1's vector.
- Negative, `bind`: an empty `recipient`, the raw `pk` in place of its digest,
  the digest of another key, a `credential_sha256` of another credential, and a
  `pk` of 31 or 33 bytes.
- Negative, `enroll-approve`: a `recipient` that differs from the pending
  `bind`, a `registry_version` that differs from the `bind`'s or from the
  current one, a non-zero policy, and a pending credential that was never bound.
- Negative, the rest: `approve` with an empty `recipient` (case 12).
  `register` and `remove-approve` with a `recipient`. `remove-approve` naming an
  unregistered credential. Every other purpose's `entry` or policy value.
- Crossing purposes: an assertion signed on one purpose's message, sent in a
  session of another, is refused, because the challenge differs (case 5).
- Agreement with G3: `recipient` in the `bind` vector equals G3's digest in
  base64url, and a test decrypts G3's copy with the key that the vector's PRF
  output derives.

```
bind     {"entry":"bind","epoch":"EBESExQVFhcYGRobHB0eHw","expires_at":1790000000,
         "nonce":"QEFCQ0RFRkdISUpLTE1OTw","policy_sha256":"0000000000000000000000000000000000000000000000000000000000000000",
         "purpose":"bind","recipient":"AVILn9ctxppmqBJLuRJlmcpAw-ZdqBm70cYWWuu8vW8",
         "registry_version":3,
         "request_digest":"3da40cdeda2a775e166b859feef65a79c29916685a883feb0a367a1d34d4d070",
         "rp_id":"approve.dmf.example.com","session":"AAECAwQFBgcICQoLDA0ODw","v":1}
challenge b1dad9a5b19bc72af7002c9bc64c10beda6882f3a405b4dc31f1c1d0ffcdf88c
enroll   the bind fields, with "entry":"enroll-approve","purpose":"enroll-approve" and
         "request_digest":"a23a920e2853a8a7eadd53034a739856faa443a63070e0d75c0a2595d2f62ff3"
challenge 488c3068f2a7021623f8772ff1b43629d9d8b7b20cd858217d5777c323e8524c
```

The credential for these digests is `40..4f`, whose `credential_sha256` is
`ba22b7dc95f6cc8765757be4bccf37cd92ece6d4987dc26a31e274c9be236921`. A Node
script and a Python script each built the messages and hashes from the table's
rules and agree.

### Design records

Each record holds the properties and tests below, written before the pull
request that needs it starts. This page designs these records, each in the
section of the same name: G1 (Transaction protocol), G3 (Copy design), G4
(Limits and the uniform refusal), G5 (Service-to-owner channel), G6
(Registration and PRF evidence) and G7 (Catalogue reader). It also designs G8
(Launcher capability signal), G9 (Bootstrap confidentiality), G10 (Release
smoke check), G11 (Purpose semantics) and G12 (Exposure record). The page
doesn't design the others.

| # | Record | Required properties | Tests | Gates |
|---|---|---|---|---|
| G1 | Audit and state transaction protocol | Separates a definite rejection from an unknown outcome. Fences in-flight work across restarts. Serializes query and append. Appends once per request ID and refuses the same ID with a changed payload. Survives retention. Publishes the registry and copies atomically, or recovers at start before serving. The last passkey is never removed. Fixed in [Transaction protocol (G1)](#transaction-protocol-g1) | A delayed append, a lost reply, owner and service crashes at each boundary, a duplicate ID with another payload, two simultaneous enrollments, two simultaneous removals, an enrollment that adds exactly one copy and leaves the others byte-identical | D3, D5, D7, D7a |
| G2 | The `install` entry | Moved to slice E (decision 97) | Slice E's | None in slice D |
| G3 | WP6 copy design (decision 37) | Freezes the PRF salt and its version, the derivation labels, X25519 with the approved P-256 fallback, the HKDF and cipher suite, the associated data, the copy serialization, and cross-language vectors. It also says what makes the binding check meaningful, because the server can't see a ciphertext's recipient. G11 must agree with it. Fixed in [Copy design (G3)](#copy-design-g3) | Vectors for each item. A missing PRF result, a substituted key or recipient, altered ciphertext, replay, a stale registry version, races | D7, D7a, D8 |
| G4 | Limits and the uniform refusal | Which responses may differ from the uniform `404`, with the precedence. Which endpoints a limit may affect. A bound on the harm to a shared or translated address, and the session lifetime. Fixed in [Limits and the uniform refusal (G4)](#limits-and-the-uniform-refusal-g4) | A flood that shares the administrator's source, and a flood from another source | D3, D6 |
| G5 | Service-to-owner channel | Named identities and audiences, a route-by-route authorization, no caller-supplied actor or event type, token review with rotation, and no Role for the installer. One in-process mutex and one volume lock, and a rollout that never runs two writers. Fixed in [Service-to-owner channel (G5)](#service-to-owner-channel-g5) | Calls from an unauthorized pod; selectors checked against the workloads that actually exist | D5, D10 |
| G6 | Registration and PRF evidence | The server refuses an assertion whose user-verified flag is 0 (decision 105). No authenticator is relied on to withhold the PRF output without user verification: on 2026-11-30, Chrome on the Mac returned it. `topOrigin` absent, `crossOrigin` handled alike in both ceremonies, the allowed backup-flag combinations, and the rules for attested and extension data. Fixed in [Registration and PRF evidence (G6)](#registration-and-prf-evidence-g6) | An assertion with the user-verified flag 0 that the verifier refuses, and a negative test for each rule | D4, D8 |
| G7 | Catalogue reader | The mapping from a role-relative `policy_file` to the ConfigMap's basename, with collision and traversal refusal. The YAML parser and its dependency. Duplicate keys, defaults, schema fields and types, malformed names. Which bytes the page displays (the parsed text) and which bytes the digest covers (the file). Fixed in [Catalogue reader (G7)](#catalogue-reader-g7) | Missing, default and unknown values, and the real ConfigMap layout | D2 |
| G8 | Launcher capability signal | How a launcher tells the install role that it can enroll, and that the role stops before it deploys without it. Fixed in [Launcher capability signal (G8)](#launcher-capability-signal-g8), which records the shared contract of decisions 121 and 122. The token's spelling and the variable's name are fixed as one shared value in one file (decision 154) | Signal present, absent and malformed | D11, D12 |
| G9 | Bootstrap confidentiality | The code never reaches a log, a URL, a referrer, a third-party resource or shared terminal output, and has its own rate limit and expiry. Fixed in [Bootstrap confidentiality (G9)](#bootstrap-confidentiality-g9) | Log and request capture during a full enrollment | D7, D11 |
| G10 | Release smoke check | Each deployed entry point starts with a test configuration and its dependencies. `--help` and a capability report alone don't count. Fixed in [Release smoke check (G10)](#release-smoke-check-g10) | The check runs in R1's job | R1 |
| G11 | Purpose semantics | Which `recipient`, `entry`, `policy_sha256`, `registry_version` and `request_digest` values are valid for each purpose, how `bind` binds a public key, and point validity if the P-256 fallback applies. It must agree with G3. Fixed in [Purpose semantics (G11)](#purpose-semantics-g11) | Purpose-specific positive and negative vectors, checked against G3's | D4, D6, D7, D7a, D8 |
| G12 | Exposure record | The page's port and mechanism (the mDNS name carries no port), the client address the service sees, which [G4](#limits-and-the-uniform-refusal-g4)'s per-source limit takes as the source, and how the installer reaches the internal listener. Fixed in [Exposure record (G12)](#exposure-record-g12), which records what the plan fixes and what decisions 129 to 132, 137 and 138 fix. Its precondition is unchecked: D10's second part first checks that the cluster's ingress controller can route by the name in the TLS hello and pass the stream through | Render the objects and read the address from a LAN client (cases 60 to 65) | D10, D10a |

### First enrollment (decision 98)

1. dmf-init asks the internal listener for a bootstrap record. The service
   returns a session ID and a one-time code of 8 characters from a 32-symbol
   alphabet. The link carries the session ID and a screen name that only the
   page reads and no call carries (decision 123). The name isn't the code.
   dmf-init shows the code and a QR code of the link on its enrollment screen
   in the installer's web interface only (decision 128, G9).
2. The page asks for the code, runs registration and `bind`, and the service
   holds the pending credential outside the registry. The first valid
   registration wins and later attempts are ignored.
3. The fingerprint is the first 10 bytes of SHA-256 over the credential ID, the
   public key and the session ID, as four groups of four base32 characters (decision 110). The
   page and dmf-init both show it. The administrator compares them. No
   fingerprint on the device, or a different one, means someone else
   registered, and the administrator cancels.
4. On confirmation, dmf-init makes the first copy and posts it with the
   confirmation in one call. The service runs one transaction (G1): state and
   fingerprint check, the audit entry, the registry and copy, and burn. G3
   decides what the copy check proves.

The record moves `open`, `pending-confirm`, then `done` or `burned`, each step
under the state lock. Ten wrong codes burn it. An attacker with only the link
can burn an enrollment, which costs a rerun, and can't register without the
code. The residual risk is someone who sees the installer's screen and persuades the
administrator to confirm anyway.

**CA guidance.** A page can't run behind a failed TLS navigation, because the
browser shows its own warning. The guidance sits in dmf-init's enrollment screen,
which already serves the CA download and its fingerprint, before the link opens.

### Bootstrap confidentiality (G9)

This record fixes where the one-time code of a first enrollment may appear,
how long it works, how many wrong tries it takes, and the bytes of the
fingerprint that decision 98 has the administrator compare. The code and the
fingerprint come from "First enrollment (decision 98)". The numbers come from
decision 98 and from "Limits and the uniform refusal (G4)". The fingerprint at a
later enrollment is the same fingerprint, compared as "Copy design (G3)" and
decision 109 say.

**The code.** In this section, "the code" is the bootstrap code of step 1 of
"First enrollment": 8 characters from a 32-symbol alphabet. The alphabet is the
base32 alphabet of RFC 4648, the uppercase letters `A` to `Z` and the digits `2`
to `7`. The service draws each character from the operating system's secure
random source, so the code holds 40 bits. With ten wrong tries allowed, a guess
succeeds with a chance of 10 in 2⁴⁰, about 1 in 10¹¹.

**Where the code may appear.** It moves along one path, and each step names
the only places it may be:

1. **The service makes it** when the internal listener creates a bootstrap
   record. The service holds it in the record, in memory only, like the record
   itself ("Transaction protocol (G1)"). It never writes the code to the state
   volume, the journal, the audit record or the failed-attempt counter.
2. **The internal listener returns it once,** in the body of the answer that
   creates the record, to the installer's token-reviewed call ("Service-to-owner
   channel (G5)"). It's never in a header, a URL or a redirect.
3. **dmf-init shows it** on its enrollment screen in the installer's web
   interface on the workstation (decision 128), until the record ends. That
   screen is the only output that holds it. dmf-init never writes the code to its standard output
   or standard error, to shared terminal output, or to any output that it
   stores or streams: its log files, the playbook and job output it records,
   its data root and backups, and the URLs of its own user interface.
4. **The administrator types it** into one field of the page. The page holds it
   in that field and in memory only. It never puts the code in a URL, a cookie
   or browser storage.
5. **The page sends it once,** in the body of a `POST` session call to the
   public listener, over the page's TLS connection. The link carries the
   session ID (decision 98) and a screen name that only the page reads
   (decision 123), and the name isn't the code. No other URL carries more than
   the session ID, so no URL, history entry or referrer can carry the code.
6. **The service compares it** with the code it holds and keeps no copy of what
   the page sent.

So the code never reaches a log, an error text, an audit entry, the counter's
ring, a URL, a referrer or page text other than the field. The page loads
nothing from another origin: its files are static and built into the image (see
"Design properties from the reviews"), so no third-party resource receives the
code or the page that holds it. A refusal is the uniform `404` of G4, whose
bytes are fixed and can't echo the code. The `enroll` entry holds only the
fields that G5 lists, and none of them is the code.

**Its own limit.** Ten wrong codes burn the record, from any mix of sources
(decision 98). A wrong code on a live record is a step 5 failure of G4: it gets
the uniform refusal, counts toward the ten, goes to the failed-attempt counter
without the code, and leaves G4's per-source and global pauses unchanged. G4's
pauses touch only calls that name no live session, so they can't stop the
administrator's right code, and the ten-code limit can't pause any other
session.

**Its expiry.** A bootstrap record lives 10 minutes from its creation, and
nothing extends it (decision 98 and G4). It ends when it expires, when the
service restarts, when it is burned, or when the confirmation moves it to
`done`. An ended record is an unknown session ID: the right code then gets the
uniform refusal. A record in `done` stays known for the result call until its
retained time (decisions 124 and 135: until the original expiry, and no
longer), and the right code still gets the uniform refusal. The capability
answer's field `first_passkey` reads the registry, so it answers after the
expiry too (decision 162). A record is refused when the registry isn't empty (case 33), except
that the result call reads the registry itself.

**A used code.** The code admits one registration: the first valid one moves the
record to `pending-confirm` (step 2 of "First enrollment"). A call that sends
the code again, in that state or after the record ends, gets the uniform
refusal and registers nothing (case 29).

**The fingerprint.** The service and the page compute it with the same rule.
The input is these bytes, in this order, with nothing between them:

1. The credential ID's length in bytes, as two bytes, big-endian.
2. The credential ID, its raw bytes.
3. The credential's public key as an uncompressed P-256 point: the byte `0x04`,
   then the 32-byte `x` and the 32-byte `y` of the COSE key (labels `-2` and
   `-3`). The verifier admits ES256 keys only (decision 106), so every key has
   this form, and two encodings of one COSE key give the same 65 bytes.
4. The session ID, as the 16 bytes that its 22 base64url characters decode to.
   At a first enrollment that is the bootstrap record's session ID. At a later
   enrollment it is the enrollment session's ID.

The fingerprint is the first 10 bytes of the SHA-256 digest of the input
(decision 110). Its text form is the RFC 4648 base32 encoding of those 10 bytes, which is 16
characters with no padding, shown as four groups of four characters separated
by single spaces. The administrator compares all 16 characters.

Ten bytes are enough here. To pass the comparison with a credential of its own,
an attacker needs a credential whose fingerprint equals the one that the
administrator's device shows for a key that the device made. That is a second
preimage on 80 bits, found within the 10-minute life of the session.

At a later enrollment G3 decides which values go in: the new device's page uses
its own registration result and the session it opened, and the enrolled device's
page uses the credential ID, COSE key and session ID that it fetched once and
kept. This section only fixes the bytes, so both pages and dmf-init compute
one value from one credential.

**The fingerprint vector.** The credential ID is the 16 bytes `40..4f`, as in
G3's vectors. The public key is the P-256 base point that SEC 1 and FIPS 186
publish. The session ID is `AAECAwQFBgcICQoLDA0ODw`, the bytes `00..0f`, as in
the session message vector. The COSE key, as the registration result carries it:

```
cose     a5010203262001215820
         6b17d1f2e12c4247f8bce6e563a440f277037d812deb33a0f4a13945d898c296
         225820
         4fe342e2fe1a7f9b8ee7eb4a7c0f9e162bce33576b315ececbb6406837bf51f5
input    0010404142434445464748494a4b4c4d4e4f04
         6b17d1f2e12c4247f8bce6e563a440f277037d812deb33a0f4a13945d898c296
         4fe342e2fe1a7f9b8ee7eb4a7c0f9e162bce33576b315ececbb6406837bf51f5
         000102030405060708090a0b0c0d0e0f
         (99 bytes)
sha256   7eb8e660fd2db848cf8f4a675dccf7c961d5d454df103eb96d9a639e999b2413
first10  7eb8e660fd2db848cf8f
text     P24O MYH5 FW4E RT4P
```

The expected values come from implementations outside this repository and
dmf-init: `openssl dgst -sha256` and the `base32` tool of GNU coreutils over the
input bytes, a short Python script on the standard library's `hashlib` and
`base64`, and a short Node script on its `crypto` module. All three give these
bytes. The service's test (D7) starts from the COSE key, the credential ID and
the session ID, and so does the page's test (D8). Each checks `input`, `first10`
and `text` against these literals.

**Tests.** Each expected value is a literal from this section, from decision 98
or from G4.

- **Capture during a full enrollment:** a first enrollment from the record's
  creation to `done`, with the service's log, dmf-init's log and stored output,
  dmf-init's standard output and standard error, the page's requests and the
  internal listener's answers captured. The code appears only in the internal
  listener's answer that creates the record, in the body of the page's one
  session call, and on dmf-init's enrollment screen. Without the rule for a
  terminal, a store or a stream, the code appears there and the test fails.
- **URLs and resources:** every request the page makes during the enrollment
  goes to the page's own origin, and no URL, header or stored browser value
  holds the code. A page that puts the code in a query string or loads a
  resource from another origin fails.
- **Wrong, used and expired codes:** a wrong code, the right code sent a second
  time after a registration, and the right code 600 seconds after the record's
  creation each get the uniform refusal, and nothing registers. The right code
  at 599 seconds is accepted. Without the state or expiry check, a registration
  happens and the test fails.
- **Burn after ten:** 9 wrong codes leave the record `open`. The tenth burns it,
  from one source and from ten sources, and the right code then gets the
  uniform refusal. Without the count, the record stays open.
- **The code's limit and G4's limits:** 9 wrong codes from the administrator's
  address leave G4's per-source and global pauses unchanged, and the
  administrator's right code then succeeds with no added wait. A flood of calls
  with unknown session IDs from that address pauses it, and a wrong code on the
  live record during the pause still counts toward the ten. Without the
  separation, either the right code waits or the burn never comes.
- **No code in a refusal or an entry:** the refused calls above get the literal
  bytes of the uniform refusal, and the `enroll` entry and the counter's ring
  hold no copy of a code that was sent.
- **The fingerprint vector:** the service's rule and the page's rule each give
  `input`, `first10` and `text` above. A credential ID one byte longer, the
  inputs in another order, a compressed or COSE-encoded key, or the session ID
  as its 22 characters each give another `first10`, so a rule that differs in
  any of these fails.

### Release smoke check (G10)

This record says what the release of dmf-init (R1) checks before it records an
image digest: that each deployed entry point really starts. It answers one
earlier failure. The slim image was built without `cryptography`, which the
approval service's verifier needs (decision 96), and the image's default command,
the audit owner, imports neither `cryptography` nor PyYAML, so a check of that
command alone would have passed.

**The entry points.** The check covers every entry point that either image
declares at the tag, and these three on `main` today:

| Entry point | Image | Started with |
|---|---|---|
| The launcher, `python -m dmf_init.main` | The launcher image, the Dockerfile's last stage | Its default command |
| The audit owner, `dmf-audit-owner` | The slim image, the stage `approval` | Its default command |
| The approval service, `dmf-approval-service` | The slim image | Its command, with the test configuration (row D6a) |

The approval service has the command `dmf-approval-service` on `main` (row D6a),
and nothing deploys it before row D12. The check runs that command in the slim
image.

**What "starts" means.** An entry point starts when all three hold:

1. Its process runs in the published image, with the image's own installed
   packages and nothing added by the check.
2. It reads a test configuration that the check writes: empty directories for
   its volumes, and files with test values for anything else it reads. For the
   audit owner that is its record directory, token file and CA file. For the
   approval service it is the flags that the check passes to its command (row
   D6a). They are the state, counter, catalogue and page directories, with a
   catalogue file that the check writes, test values for the relying party,
   origin and console account, and the ports, the token and CA files and the
   owner's address. For the launcher it is a new, empty data root. The configuration
   holds no secret and no value that this plan doesn't name.
3. It reaches its serving state: each of its listeners answers one request from
   the check with an answer of its own. The launcher answers on its web port.
   The audit owner answers a call without a token with its `401`. The approval
   service's public listener answers with the uniform refusal, and its internal
   listener answers a call without a token with its `401`.

A process that only prints its help text, reports its version or capability
list, or imports its modules doesn't count as started. A process that is still
running but whose listener doesn't answer doesn't count either.

**What fails the check.** Each of these fails it:

- A dependency missing from the image, so the entry point can't import or
  construct what it needs.
- An entry point that can't read its test configuration.
- An entry point that exits, with any status, before each of its listeners has
  answered.
- A listener that refuses the connection or doesn't answer before the job
  step's own time limit.

**Where it runs and what it blocks.** The check runs in R1's run of the
workflow that builds the images for a tag, and it keeps the job graph that "The
publish job" fixes. Each image is checked in its own build job, after that
image is built and before its digest leaves the job:

- **The launcher image,** in its build job. A failure fails that job, so the
  `launcher` job, which needs only that job, attaches no launcher asset.
- **The slim image,** in its own job. A failure fails only that job, so no slim
  digest from that run is recorded, and D10 pins only a slim digest from a
  passing job. The launcher's jobs don't wait for it and aren't held back by it.

The check uses no secret, no registry sign-in beyond the job's own, and no
cluster: the audit owner and the internal listener answer a call without a token
before any token review.

**Who delivers it.** A small pull request in dmf-init adds the step to the
image workflow before R1, the tag that also serves as R2 (decision 166). D5 delivered the slim image and its job
graph, which a test pins, and R1 is the operator's tag, so neither holds the
step.

**Tests.** Each test runs the check against an image that breaks one rule, and
each expected result comes from this section.

- **Missing dependency:** a slim image built without its `cryptography` install
  fails at the approval service. A check that starts only the image's default
  command passes this image, so the test fails without the approval service's
  row.
- **No configuration:** an entry point started without its test configuration
  fails the check. Without the rule that a process reads the configuration
  before it counts, a process that exits after printing an error passes.
- **Help text only:** a check that runs an entry point with `--help`, or reads
  only its capability list, fails this test, because no listener answers.
- **Early exit:** an entry point replaced by a command that exits with status 0
  fails the check. Without the rule that each listener answers, the exit status
  alone passes it.
- **Digest after the check, graph unchanged:** a job-graph test, like the one
  D5 added, pins that in each build job the check runs before the job's digest
  output, and that `launcher` still needs only the launcher image's job. A graph
  that records a digest before the check, or makes `launcher` wait for the slim
  job, fails this test.

### Launcher capability signal (G8)

This record says how the install role that deploys the approval page learns
that the launcher running it can enroll the first passkey, and what the role
does when it can't tell. The launcher is dmf-init. D11 gives it the first
enrollment, and R2 is the tag whose launcher asset holds D11 ("Gates, sizes and
callers", row D11; "Releases and launchers", row R2). The role is the role in
dmf-infra that row D12a prepares and row D12 includes, which deploys the page
("Pull requests", rows D12a and D12). It answers one
risk: an older launcher runs a checkout from D12 onward, deploys the page, and
can't enroll a passkey, so the install would finish with the page deployed and
no passkey enrolled ("Releases and launchers", "Older launchers"; case 41).

**Two declarations that point in opposite directions.** Two separate
declarations decide whether the first enrollment runs:

- **The checkout's declaration to the launcher.** dmf-infra lists what its
  install provides in `k3s-lab-bootstrap/install-capabilities.txt`. dmf-init
  reads that file and refuses a cached checkout that doesn't list a capability
  it needs ("The marker pull request, and no earlier environments"). D12 adds
  the line `approval-page`, and D11's step skips with a notice while the
  checkout lacks that line ("Pull requests", rows D11 and D12; "Releases and
  launchers", "Installer before activation").
- **The launcher's declaration to the role.** The G8 signal runs the other way:
  the launcher tells the role that it can enroll. The role in a checkout from
  D12 onward checks for it before it deploys the page ("Design records", row
  G8; "Releases and launchers", "Older launchers").

Neither declaration replaces the other. The capability file can't tell the role
anything about the launcher, and the signal can't tell the launcher anything
about the checkout.

**Properties.**

1. **What the signal tells.** The signal says that the launcher can enroll the
   first passkey ("Design records", row G8). It says nothing about the approval
   service, the console or the checkout.
2. **Who sends it and who checks it.** The launcher that D11 ships sends it, and
   that launcher reaches administrators only in R2 ("Gates, sizes and callers",
   row D11; "Releases and launchers", row R2). The role checks it: row D12a
   adds the check, and row D12 includes the role ("Gates, sizes and callers",
   row D12, "a D12 checkout stops an older launcher"; decision 167). D12
   doesn't merge before R2 is published ("Releases and
   launchers", "Older launchers").
3. **Without the signal, the role stops before it deploys the page.** It stops
   with a message that tells the administrator to update the launcher ("Design
   records", row G8; "Releases and launchers", "Older launchers"; case 41). The
   message names only what the role can check: that the signal is missing or
   can't be read. The role can't see the launcher's version, so the message
   doesn't name one. Working text: "The launcher didn't send the signal that it
   can enroll an approval passkey, or the signal couldn't be read. The install
   stopped before it deployed the approval page. Update the launcher, then
   install again."
4. **With the signal, the service's capability is a separate check.** When the
   signal is present and the approval service doesn't report the capability,
   the install pauses until a resume asks again, and doesn't stop for
   good (case 41; "Releases and launchers", "Installer before activation"). The
   capability is the service's own report on its internal listener. D11's
   step reads that report and D12's live check asserts it, and D12's install step
   asserts that the deployed console's image tag equals the tag that the install set ("Releases and launchers", "Activation gates on
   what runs"). The signal check never reads the service's report, and the
   service's report never stands in for the signal. So a launcher without the
   signal stops, whatever the service reports, and a launcher with the signal
   pauses, and doesn't stop, when the service's report is missing.
5. **Older launchers and older checkouts keep the plan's limits.** A checkout
   from before D12 has no role that checks the signal. Such a checkout is out of
   support, an install made with it has no approval passkey and is rebuilt, and
   no case row claims that it stops (case 41; decisions 93 and 95; "Releases
   and launchers", "Non-goal").
6. **Both sides read one contract.** D11 ships in R2,
   and D12 doesn't merge before R2 is published ("Releases and launchers",
   "Installer before activation" and "Older launchers"), so the launcher's
   sending side is released before the role's check merges.
   If the two sides chose the transport or the form apart, a supported launcher
   could send a signal that D12's role can't read, and the install would stop.
   So this section records the shared contract: how the signal travels, its
   form, and what counts as malformed (decisions 121 and 122, below). D11 and
   D12 both use one shared value for each, and decision 154 fixes the token's
   spelling and the variable's name.

**The shared contract.** The plan names the signal and its three tests. The
operator decided the contract on 2026-12-01T12:50Z (decisions 121 and 122;
open points 13 to 15):

- **How the signal reaches the role** (open point 13). The launcher passes it
  as a variable on the command that runs the playbook. The options were that
  variable, a file that the launcher writes in its data root and the role reads,
  or a value in the environment of that command (decision 121).
- **The form the signal takes** (open point 14). It is one fixed token that
  means "can enroll". The other option was a list of tokens with the grammar of
  `install-capabilities.txt` (decision 121).
- **What a malformed signal does** (open point 15). A malformed signal counts
  as absent, so the role stops with the message of property 3. The other option
  was a separate message for a signal that is present and malformed (decision
  122). With one fixed token, a signal that is present and isn't that token is
  malformed.

The token is `can-enroll` and the variable is `dmf_launcher_signal`. They sit as
one line, `dmf_launcher_signal=can-enroll`, in
`k3s-lab-bootstrap/launcher-signal.txt` of the checkout, which row D12 adds. The
launcher reads that file and passes the line as an extra variable on every
playbook command. It sends nothing when the file is missing or reads wrong. The
role reads the same file (decisions 152 and 154).

**Tests.** The plan names three: signal present, absent and malformed ("Design
records", row G8). Cases 55 to 59 hold them, with the pull request that proves
each. Each test fails without the rule it proves:

- **Present:** a role run with the signal and a service that reports the
  capability deploys the page and goes on (case 55). A role that ignores the
  signal passes this test, so case 56 is needed with it.
- **Absent:** a role run with no signal stops before any object of the page is
  applied, and shows the message of property 3 (case 56). Without the check,
  the page deploys and the test fails.
- **Malformed:** a role run with a signal that the role can't read stops as in
  case 56 (case 57). A check that tests only whether a signal exists deploys
  the page and fails.
- **The two checks stay apart:** a run with the signal and no capability report
  pauses and doesn't stop (case 58), and a run without the signal stops even
  when the service reports the capability (case 56). A role that takes the
  service's report as the signal fails case 56, and a role that takes a missing
  report as a missing signal fails case 58.
- **Before D12:** a launcher with the signal and a checkout without
  `approval-page` skips D11's step with its notice, and the signal changes
  nothing in that install (case 59). Without the skip, D11's step runs against
  a checkout that has no page.

### Exposure record (G12)

This record says how a device reaches the approval service's page, which client
address the service sees there, and how the console and the installer reach the
internal listener. The plan named these four things and left them open
("Design records", row G12). The record states what the plan already fixes, with
the source of each point. It asked what the plan left open as four questions
with options (open points 16 to 19). The operator answered them, and decisions
129 to 132 hold the answers. Each question below names its decision and keeps
the options that the operator didn't choose only as the record of what was
considered.

**The precondition, which nobody has checked.** Option 4, which decision 129
chooses, needs the cluster's ingress controller to route a connection by the
name in the TLS hello and to pass the stream through to the service. Nobody has
checked this on the cluster. It is the first check of D10's second part, and
that part builds nothing before it. If the controller can't, the part reports
before it builds. What follows a failed check isn't decided here.
Under option 4 the announcement must carry the address where the controller
listens. Decision 138 takes the mode's address from the ingress controller's
Service in the running cluster, when the installer runs and after a wait for it
(decisions 149 and 151), and the render
refuses the mode that publishes only node ports in the LAN lane. Nothing renews
the announcement later. Case 60
(D10 and D10a) and case 61 (D12) check that address, and the plan doesn't assume it.

**What exists today.** Both parts of D10 are merged in dmf-infra. The first part holds
the Services for the internal listener and for the audit owner, and the
NetworkPolicy that admits the service to the owner. The second part holds the
objects that "Deployment objects (D10)" lists for the exposure: the page's Service,
the policies for the console and the page, and what routes the page's name
through the ingress controller.
Decision 131 gives the
installer no policy. Each case row below says which part it needs.

**What the plan fixes.**

1. **The page's name carries no port, and a passkey binds to the name.** In LAN
   mode the name is `dmf-<install-id>.local`, announced through DNS-SD and mDNS.
   An announcement gives a name and an address and carries no port. In public mode the
   name is `unlock.<ip>.<wildcard-DNS-domain>`. A passkey binds to the name as
   its relying party ID (decision 50; "Design records", row G12).
2. **The verifier checks each assertion's origin exactly, with the port if it
   isn't 443** ("Verifier checks (D4)", "Assertion"). A different port changes
   the origin that the verifier expects. It doesn't change the name that the
   passkey binds to. The device test of 2026-11-17 ran a page on port 18443 and
   enrolled passkeys on it ("Device test, 2026-11-17").
3. **The service terminates its own TLS,** so no other component sees the
   session traffic ("Design properties from the reviews", last item).
4. **The public and internal listeners are separate.** The console asks for a
   session over the cluster-internal address only, and the public address never
   creates a session ("How an administrator approves an operation", step 1;
   "Limits and the uniform refusal (G4)"; "Public mode").
5. **The per-source limit takes the client address that the service sees,** and
   G4's bound covers no capacity ("Limits and the uniform refusal (G4)", "The
   limits" and "The bound on a shared or translated address"). G4 says of a
   valid call, which is step 5 of its order, "no limit applies", so no limit
   delays a valid call on a live session. A wrong method or an oversize body
   is in step 3 even when the call names a live session, and a limit can touch
   it.
6. **The installer's route is partly fixed.** The installer mints a token on
   the node for `approval-installer` with the audience `approval-service`,
   port-forwards to the service's internal port on the node's loopback address,
   and sends the token on that call. It holds no
   Role, because it runs with the install's administrator credential
   ("Service-to-owner channel (G5)", "The installer's mint and port-forward").
7. **The objects D10 lists** are Services for the internal listener, the page
   and the audit owner, and NetworkPolicies for the console, the page, and
   service to audit owner ("Deployment objects (D10)"). Decision 131 gives the
   installer no NetworkPolicy.

**How the installer reaches the internal listener: what G5 fixes and what it
leaves.** G5 fixes the identity (`approval-installer`), the audience, the
10-minute lifetime, the port-forward to the internal port, the token on each
call, the absence of a Role, and the routes that the token may call (the
first-enrollment routes of D7). G5 leaves the NetworkPolicy for the installer.
Decision 131 settles it: the installer has no policy. "Deployment objects (D10)"
lists NetworkPolicies for the console, the page, and service to audit owner.

**Two routes, one listener.** The console's route is the cluster-internal
address of the Service for the internal listener, with the console's service
account token. A policy admits the console's pods. The installer's route is a
port-forward on the node's loopback address, with the token that the installer
mints on the node (decision 154). The
two routes differ in where the traffic comes from and how it is admitted. Both
target the same internal listener and port. A call to a protected route that
reaches the listener is accepted only when token review passes (case 17). Whether the installer's port-forward reaches it
under the console's policy isn't established until case 63 runs at D12.

**The CA file (decision 117).** The approval service's own listener offers the
CA file to a later device ("Trusting the certificate authority"). So the
mechanism of decision 129 must also carry that download, to a device that
doesn't trust the CA yet. This record doesn't choose where the file sits among
the answers that G4 lists for the public listener.

#### Question 1, the page's port and mechanism (open point 16, decision 129)

**Decision 129 chooses option 4.** The page uses the existing ingress
controller with TCP passthrough. It keeps port 443, links carry no port, and
the service keeps its own TLS. The answer decides what the administrator types
or scans, what the console shows as "the address where the approval happens",
what origin the verifier expects, how the installer's first-enrollment screen
gives the address, and what the service sees in question 2. The options below
stay as the record of what was considered.

| Option | Port a device uses | What the name and the origin check need | The service's own TLS |
|---|---|---|---|
| 1. Host port 443 on the node | 443 | The name resolves to the node's address, as announced today. No port in the link, and the origin has none. The node's port 443 may already serve the ingress controller that serves the console. The plan doesn't say, and D10 must check it | Kept |
| 2. A Service of type `LoadBalancer` on 443 | 443 | The announcement must carry the address that the load balancer gives, which may differ from the node's address. No port in the link | Kept |
| 3. A node port | A port in the node-port range, never 443 | The link, the address that the console shows and the origin all carry the port. The name alone doesn't open the page. The service needs its public port as configuration, and a wrong value fails every assertion on the origin check (case 10) | Kept |
| 4. The existing ingress controller, with TCP passthrough (chosen, decision 129) | 443 | Needs the cluster's ingress controller to route by the name in the TLS hello and pass the stream on. Nobody has checked this, and D10's second part checks it first. The announcement must carry the address where the controller listens, and case 60 (D10 and D10a) and case 61 (D12) check that address. No port in the link | Kept. The controller sees no request content |
| 5. TLS terminated in front of the service | 443 | As option 4 | **Changed.** See below |

With options 1 to 3 no component in front of the service routes by name, so each
needs the page to own the port or the address it uses. Option 4 needs the page
to share port 443 with the console, and the controller to route by name.

**Option 5 changes a property of the plan.** It is not a free option. The plan's property
is that the service terminates its own TLS, so no other component sees the
session traffic ("Design properties from the reviews", last item). Under option
5 the component that terminates TLS sees the session link, the one-time secret,
the bootstrap code and the assertions. It also needs the page certificate's
Secret, which today only the service needs. Choosing option 5 needs a decision
that amends that property. Decision 129 chooses option 4, so the property
stands and the change is not in scope. The record keeps option 5 only as the
record of what was considered.

**When the port isn't 443** (option 3, or any option that moves the page off
443). The name carries no port, so the port has to travel in every address that
a person or a device uses: the console's text, the QR link, and the installer's
screen. Enrolled passkeys keep working, because they bind to the name. The
verifier's expected origin carries the port.

#### Question 2, the client address the service sees (open point 17, decision 130)

**Decision 130 chooses the peer address only, under option 4** (decision 129).
The service reads the address of the connection's peer and never a header or a
PROXY protocol field. All clients behind the ingress controller share one
per-source limit. Reading the client's address from a listed proxy is left for
the managed mode. The table stays as the record of what was considered.

Which address the service sees depends on the mechanism of question 1. The
per-source limit of G4 takes that address as its source.

| Option | What the service sees | What G4's per-source limit then does |
|---|---|---|
| 1. Host port | The client's address if the network plugin's host-port mapping keeps it. Some plugins translate it to the node's address | Separates clients if the address is kept. Treats all clients as one source if it is translated |
| 2. `LoadBalancer`, 3. Node port | The source of the last hop that translated the traffic. That can be the client, a node, or a device in front of the node. It depends on the traffic policy (`Local` or the default `Cluster`) and on what sits in front of the node | Separates clients only where each client reaches the service with its own source. Otherwise clients share one source or several, and one client's source can change |
| 4. Passthrough (chosen, decision 130) | The controller's address. The client's address reaches the service only through a header that the service reads, such as the PROXY protocol, and the service doesn't read one today | Treats all clients as one source |
| 5. Termination | The proxy's address. The client's address arrives only in a header that the service would have to trust | Treats all clients as one source, unless the service trusts the header |

When all clients share one source, one client's counted failures pause every
client's counted failures. The shared sources can also be several addresses, for
example one for each node, and then a pause reaches only the clients that share
that address. A paused source's calls get the uniform refusal and
aren't counted, which saves the service work. A source that never separates
clients makes the per-source limit act like the global limit. An attacker who
changes addresses reaches only the global pause already ("Limits and the
uniform refusal (G4)", "The limits").

**G4's property holds under every option.** A valid call on a live session is
step 5 of G4's order, where "no limit applies", so no option lets a limit delay
the administrator's valid assertion, from a shared address or from a separated one.
What the choice changes is which sources the limit can tell apart, and so whose
counted failures pause whose. G4's tests inject the source address, so they keep
their meaning under every option. The environment test (case 61) shows which
address the real mechanism gives.

**The stricter reading, which decision 130 adopts.** The service reads the
address of the connection's peer and never a header or a PROXY protocol field,
because a client can send a header. The option that decision 130 leaves for the
managed mode is to read the client's address from a header or field that a
listed proxy adds. It needs the proxy's address in the service's configuration,
and it applies only to options 4 and 5.

#### Question 3, how the installer reaches the internal listener (open point 18, decision 131)

**Decision 131 chooses option B.** The installer has no NetworkPolicy, and
token review alone refuses other callers on a protected route (case 17). The plan still doesn't establish
whether the network plugin admits the port-forward's traffic once the console's
policy selects the service's pods. Case 63 at D12 tests it.

The plan fixes the mint, the port-forward and the audience. The question was
whether a NetworkPolicy for the installer admits the port-forward's traffic,
and which source the port-forward presents. A port-forward reaches the pod
through the node's kubelet. Once a policy selects the service's pods for
ingress, traffic that no policy admits is dropped, and whether the plugin
counts the port-forward as admitted depends on the plugin. The plan doesn't say,
and this record claims neither.

- **Option A: a policy for the installer** that admits the source the
  port-forward presents. It narrows who can try, as G5 says of the owner's
  policy. It also admits any local process that presents the same source on that
  node, which the lane accepts as the local-root risk ("Service-to-owner channel
  (G5)", "Residual risk"; decision 108). Not chosen.
- **Option B: no policy for the installer** (chosen, decision 131), so token
  review alone refuses an unauthorized call to a protected route where it
  reaches the listener, before the body is parsed (case 17). The console's policy then has to leave the installer's
  route open, which depends on the plugin.
- **A route other than the port-forward** changes G5. It isn't an option of this
  question.

Either option leaves an unauthorized call from another pod to a protected
route refused by token review where it reaches the listener (case 17). What the choice
changes is whether a policy also stops them from reaching the port.

#### Question 4, where the bound on simultaneous connections sits (open point 19, decisions 132 and 137)

**Decision 132 confirms the reading of the operator's answer of 2026-11-30.**
Simultaneous connections to the approval service are bounded in the ingress at
the deployment step (D10 and D10a), and the service itself gets no limit.
Decision 132 read the bound as one total, and decision 137 amends that to a
limit per client address on the page's route. G4 says only that no limit there
bounds capacity.

**What the bound needs from the mechanism.** An ingress that counts connections
has to see them. With TLS passthrough (option 4), the controller sees each TCP
connection and the name in the hello, and it sees no request. The bound needs
the rendered object to ask the controller for a limit on connections for each
client address. The controller's documentation for its TCP connection limit
says it counts by remote address. Nobody has checked on the cluster what the
controller does with it. Case 64 checks the rendered limit at D10a, and
case 65 checks a full limit for one address at D12. With TLS terminated in front of the service (option
5), the same component sees requests as well, and it can bound either, at the
cost of the change to the property above. With options 1 to 3 no ingress is in
the path, so a bound "in the ingress" needs a component to be added in front of
the service, or the reading means something else. Decision 129 puts the ingress
controller in the path. Decision 166 sets a starting value of 20 connections
per client address, and the live check (D12) can change it. This amends item 6
of decision 149.

**G4's property holds.** A bound refuses a new connection when it is full. It
doesn't delay a call on a connection that is already open. Under decision 132,
it isn't one of G4's limits, which act inside the service on counted
failures. Which clients a flood that fills the limit affects depends on which addresses
the controller records for them (case 61). For example, if LAN clients share
one address there, the limit per address acts as a total for them, and the
administrator's new connections may be among those it covers. If a client has
its own address there, its full count doesn't stop the others, and nothing
bounds the total (decision 137). Groups of clients may also share different
addresses. G4 already says that capacity is what
no limit bounds ("The bound on a shared or translated address"), and under the
reading this bound moves the point where capacity runs out from the service to
the ingress. The session's lifetime limits how long a flood can hold one session
back, and the administrator starts a new session from the console afterwards.

**The stricter reading, which decision 132 adopted and decision 137 amends.**
Decision 132 read the bound as one total on simultaneous connections to the
page's listener, with no connection limit in the service. The option that the
operator didn't choose then was a bound for each source, which needs the
ingress to see the client's address (question 2), and which would act as a
total if all clients shared one source. Decision 137 takes the per-source form:
a limit per client address on the page's route, set at D10a. The service still
holds no connection limit, and "Residual risks" records the missing single
total as a known limit.

**Tests.** The plan's test for G12 is "Render the objects and read the address
from a LAN client" ("Design records", row G12). Cases 60 to 65 hold it, each with
the pull request that proves it. Each case states only what holds, and
decisions 129 to 132 give it its checks. Cases 13, 15 and 17 and G4's tests
stay as they are. The rows below add checks and replace none. Each fails without the
rule it proves:

- **No object reaches the internal listener, and the page has one port** (case 60).
  A render that exposes the page on a second port, or adds a rendered object (a
  Service of type NodePort or LoadBalancer, a host port, or an ingress route)
  that reaches the internal listener or the audit owner from outside the
  cluster, fails it. Decision 129 adds the check that the exposure uses the
  existing ingress controller with TCP passthrough on port 443, and that the
  render shows the page's name announced with the address where the controller
  listens, and fails on any other address. Decision 138 takes the mode's
  address from the ingress controller's Service in the running cluster, when
  the installer runs and after a wait for it (decisions 149 and 151), and the
  render fails for the mode that publishes only
  node ports in the LAN lane. D10's second part holds the first checks, after
  its first check of the precondition, and D10a holds decision 138's.
- **The service sees a recorded address, and G4's limit takes it** (case 61).
  The test sends from a LAN client over the deployed path, records the address
  that the service sees, and checks that G4's per-source limit takes that
  address. Decision 130 adds the check that the service takes its source from
  the connection's peer address and from no header, so a header that names
  another address changes nothing. The recorded address must be an address of
  the ingress controller and not the LAN client's own address, and the case
  fails on the client's address. The case also checks the announced address
  that case 60 renders. D12 also records the address that the controller records
  for a LAN client, as a record apart from the service's, and claims it only
  for the clients it observed. It needs an environment, so only D12 can run it.
- **The render shows the policies, and the installer reaches a protected route**
  (cases 62 and 63). The render case checks which policies exist and what their
  selectors match, and that the console's policy selects only the service's pods
  and admits the console. It can't show whether the plugin admits a
  port-forward's traffic. The environment case requires that the installer gets a
  success on a protected route, and fails if the installer's call doesn't reach
  the listener or doesn't succeed. It also checks that a caller without a valid token gets
  `401` or `403` on a protected route where it reaches the port. `/healthz` may
  answer without a token. Decision 131 adds to case 62 the check that no policy
  for the installer exists. Case 63 claims no refusal by a policy, because
  decision 131 promises none. Case 63 needs an environment, so only D12 can run
  it.
- **The render holds a limit per client address, and the test checks a full
  limit** (cases 64 and 65). The render case fails if no rendered object of the
  ingress holds a limit on simultaneous connections on the page's route. The
  environment case fails if a new connection that the full limit covers gets
  through, or if a call on a connection that is already open and that passes
  the service's own checks fails. The connection that the limit covers is one
  from the address that is full. Decision 137 amends decision 132: the limit is
  per client address and sits in the ingress (case 64), the refusal is the
  ingress's (case 65), and the service holds no connection limit (case 64).
  Case 65 doesn't claim what happens to a connection from another address,
  because that depends on which addresses the controller sees (case 61). It
  needs an environment, so only D12 can run it.


### Cross-device flow (O1)

Decision 104 amends decisions 29 and 41 for the sandbox lane. The page asks
for a passkey on this device and refuses a result that doesn't report
`platform`. A browser can still offer the cross-device QR option for an
approval. If the person takes it, a laptop can see the PRF output for one
approval, and the lane accepts that as a residual risk. The session link's QR
code is different: it only opens the page on the phone.

- The browser decides which transports it offers. The page can only steer
  (`authenticatorAttachment` set to `platform` at registration, the `hints`
  option, and `transports` set to `internal` at assertion), and all of it is
  advisory at assertion. A synced platform passkey can still be used from
  another device through the QR option.
- `authenticatorAttachment` in the result is client-reported and can be null. No
  signed data proves it, and authenticator data doesn't name the transport.
- The PRF output is in the same result, so on a cross-device flow it reaches the
  page's code on the laptop before any check. A second assertion to read the
  attachment doesn't bind its transport to the first.
- A hardware key reports `cross-platform`, and the page can't tell a local
  roaming key from a phone over hybrid. The page's refusal excludes both.

**Options.** (1) Accept the residual risk: amend decisions 29 and 41 to say the
page refuses a result that doesn't report `platform`, and that a laptop can see
the PRF output for one approval if the person picks the QR option; add what the
device tests show. (2) A design that keeps the PRF output on the passkey device.
None is known. **D8's page and copy design can't be written, and D8 can't merge,
until O1 is recorded as a decision or an amendment of decisions 29 and 41.** The
device tests that inform it: whether the QR option still appears with the
steering options set, what attachment the result reports when taken, and whether
it is present at all.

**Decided on 2026-11-30: option 1 (decision 104).** With the steering options
set, no tested browser showed the QR option, and every result reported
`platform` (see "Device test, 2026-11-30"). Hardware keys aren't admitted, so
the refusal of a `cross-platform` result stands. D8 can now be designed against
it. Option 2 stays open as an investigation (open point 7).

### Deployment objects (D10)

The public tier runs in `dmf-approval`, which holds the page certificate's Secret.
The audit owner runs in `openbao`, with the record volume. The catalogue
ConfigMap lives in `dmf-setup-requests`, so D10 renders a copy into
`dmf-approval` from the same template, and a test compares the two byte for byte.

| Object | Why it is safe before D12 |
|---|---|
| Deployments `approval-service` and `approval-audit-owner`, replicas 0, strategy `Recreate` | No pod runs |
| Services for the internal listener, the page and the audit owner | No endpoints exist |
| ServiceAccounts `approval-service`, `approval-audit-owner` and `approval-installer`, none with an OpenBao role | No pod uses them. The audit owner's label differs from the executor's, so slice B's OpenBao rule doesn't admit it |
| RBAC for token review (G5) | Dormant until a pod runs. The test lists the subjects that can create pods in both namespaces. The installer's token and port-forward need no Role (G5) |
| NetworkPolicies for the console, the page, and service to audit owner. None for the installer (decision 131) | They select pods that don't exist yet. The test checks every selector against actual workloads |
| PVCs `approval-state` and `approval-counter`, and the audit owner's read-write mount of the record volume | Empty. The revoker keeps its read-only mount, and both pods are pinned to one node. Losing the state volume means a rebuild (decisions 64 and 79) |
| The catalogue copy | Data only |

**G12, exposure record**, before D10: see [Exposure record (G12)](#exposure-record-g12).
It records what the plan fixes about the page's exposure and what decisions
129 to 132 fix. D10's second part builds nothing before its first check: that
the cluster's ingress controller can route a connection by the name in the TLS
hello and pass the stream through. Nobody has run that check on the cluster.
What follows if it fails isn't decided here.

### Case table

Each row names the pull request whose tests prove it. A refusal on the public
listener returns the uniform refusal unless G4 says otherwise.

| # | Case and expected result | PR |
|---|---|---|
| 1 | Valid approval: copy released once, state `asserted` | D6 |
| 2 | A replay of `finish`, or of an assertion on a new session: refused, also on a retained session (case 68) | D3, D4, D6 |
| 3 | Expired session, unknown or used ID, or a session from another start: the same refusal. A completed enrollment's session, retained after its commit, answers the result call only (case 68) | D3, D6 |
| 4 | A credential not in the registry, or removed after `begin`: refused, copy gone | D3, D7 |
| 5 | An assertion signed for entry X sent on a session for entry Y: refused | D4, D6 |
| 6 | The session URL alone, or an empty assertion: no copy | D6 |
| 7 | A registered credential with no stored copy: refused, session `failed` | D3, D6 |
| 8 | User-present set, user-verified clear: refused | D4 |
| 9 | User-verified set, user-present clear: refused | D4 |
| 10 | Wrong RP ID hash, origin or challenge, a bad signature, or changed client data: each refused | D4 |
| 11 | Counter: a stored zero is skipped. Both non-zero and not rising is refused (decision 103) | D4 |
| 12 | `approve` with an empty `recipient`: refused, by G11's rule. The console's request gets `409` | D6 |
| 13 | A flood of bad assertions never fails the session. The administrator's valid assertion succeeds, from another source and from a shared one, within G4's bound | D3, D6 |
| 14 | A failure flood: the record doesn't grow, the counter's ring stays at 1,000 | D3, D6 |
| 15 | Nothing pending and nothing retained: every public path and method gets the uniform `404`. No health route | D6 |
| 16 | `create` on the public listener: `404` | D6 |
| 17 | The internal listener with no token, a bad token or another identity: `401` or `403`, before the body is parsed. `/healthz` returns a fixed `200` | D6 |
| 18 | `create` with free text, an unknown field or an out-of-bounds parameter: `400` | D2, D6 |
| 19 | An oversize or malformed body: refused before the parse | D6 |
| 20 | A console session adds or removes a passkey with no enrolled assertion: no change | D7 |
| 21 | A passkey approves its own removal: refused | D7 |
| 22 | Removing the last passkey, alone or in a race: refused | D3, D7 |
| 23 | Removal approved by another passkey: credential and copy gone, other copies unchanged, the entry states the limit | D3, D5, D7 |
| 24 | Enrollment adds exactly one copy and changes no other. A copy made against an older registry version is refused | D3, D7 |
| 25 | Registration with a wrong `type`, challenge, origin or RP ID hash, a missing flag, `fmt` other than `none`, a bad key, a duplicate ID, `topOrigin` present or trailing bytes: each refused | D4 |
| 26 | `bind` by the pending credential with a good nonce, UV and key: accepted once. A reused nonce, no UV, another session or another key: refused | D4 |
| 27 | A pending credential tries `approve`, `enroll-approve`, `remove-approve` or another session's `bind`: refused | D4, D7 |
| 28 | Later enrollment: the new passkey passes `bind`, an enrolled passkey approves in two requests (row 44), one copy is added | D7, D7a, D8 |
| 29 | First enrollment with no code, a wrong code or a used code: refused. Ten wrong codes burn the record | D7 |
| 30 | A second device registers while the first is pending: ignored | D7 |
| 31 | Another device holds the link and the valid code and registers first: no fingerprint on the administrator's device, the administrator cancels, nothing is stored | D7, D11 |
| 32 | Confirmation with another fingerprint: refused. The copy check is as G3 defines | D7 |
| 33 | A bootstrap record expires after ten minutes, and is refused when the registry isn't empty | D7 |
| 34 | A binding that doesn't match the pending credential's key: the enrolled device refuses to make the copy | D8 |
| 35 | PRF absent at the `bind` step: the pending credential is discarded and a message shows | D8 |
| 36 | A result that reports `cross-platform` or no attachment: the page discards it and doesn't call `finish` | D8 |
| 37 | A full approval and a refused one leave no session ID, response, copy or PRF value in a log | D6, D8 |
| 38 | `install`: result present, missing, false and late, and a restart | Slice E (decision 97) |
| 39 | The audit owner can't write. A failed write to disk or a broken record is an unknown outcome: the enrollment doesn't complete, the registry doesn't change, `pending.json` stays, the same entry is sent again, and no other transaction starts. Only the owner's answer `refused` refuses the enrollment and deletes `pending.json` (G1, "A definite refusal and an unknown outcome"; decision 120) | D5, D7 |
| 40 | A crash at each journal boundary | D3, D7 |
| 41 | A launcher without the signal and a D12 checkout: the install stops before the page deploys, with a message. A launcher with the signal and a service that doesn't report the capability: the install pauses, and a resume asks the service again. A pre-D12 checkout is out of support, and no row claims it stops | D11, D12 |
| 42 | The warning shows for one passkey, for unknowns only, and for two passkeys in one claimed group. It clears for two explicitly claimed groups. The install still completes | D8, D11 |
| 43 | The console shows nothing while its value is off. Session start sends an entry name only. After D12, a second enrollment and a removal work through the deployed console | D9, D12 |
| 44 | A later enrollment's `finish` takes two requests. The first, with a verified assertion and no copy, gets the approver's own copy, and no earlier call returns one. The second posts the new copy with no assertion and commits. A second request with no released copy, after expiry, from another session, or against a changed registry version is refused, and a replay of the first request is refused | D7a |
| 45 | Between the two requests, another holder of the session link sends the second request without the one-time secret or with a wrong one: refused, the registry doesn't change, and the enrolled device's own second request still succeeds. A second use of the secret is refused, except the retry of an unknown commit, which takes the same secret and nothing new and sends the same entry again. The secret never reaches a URL, a log or storage | D7a |
| 46 | The removal's list, with label and date, goes only to a live removal session. A later enrollment's excluded list (case 73) isn't this list. A first enrollment, a later enrollment, an operation session and a bootstrap record that ask for it get the uniform refusal and no list. So does an unknown, expired or used session (cases 3 and 15) | D7b |
| 47 | A list read at one registry version, and a registry that changes before the removal commits: the removal is refused and the registry doesn't change (G1 step 1, case 24) | D7b |
| 48 | Two removals started from the same list of two passkeys: one commits, the other is refused, and one passkey remains (G1, "Two simultaneous removals") | D7b |
| 49 | A removal that names a passkey no longer enrolled, removed after the list was read: refused, no entry, the registry unchanged (case 4) | D7b |
| 50 | The approving passkey's own entry is in the list. A removal of that entry, approved by the same passkey, is refused (case 21) | D7b |
| 51 | With one passkey the list holds one entry, and its removal is refused with no entry (case 22) | D7b |
| 52 | No label, date or credential ID reaches a log of the service or of dmf-init in a full enrollment or removal. The audit entry holds no label or date, and holds the credential ID as G5 fixes (case 37). The IDs of a later enrollment's excluded list (decision 134) reach no log either, and no field of the audit record | D7b, D7d, D8 |
| 53 | A label over the size limit or outside the allowed characters: refused, and nothing stored. A stored label is escaped or limited to the allowed set when the page shows it | D7b, D8 |
| 54 | The date is the server's time, taken when the service builds the change (decision 119), and a date sent by the client is refused. An unchanged proposal is stored as sent, and a changed label as changed | D7b |
| 55 | The launcher sends the signal (the fixed token, as a variable on the command that runs the playbook) and the service reports its capability: the role deploys the page and the install goes on (G8) | D11, D12 |
| 56 | A D12 checkout and no signal: the role stops before it deploys the page, with G8's message, which names only a missing or unreadable signal. It stops even when the service would report its capability | D12 |
| 57 | A D12 checkout and a malformed signal, which is a value that isn't the fixed token: the role stops as in row 56 (decision 122) | D12 |
| 58 | The signal is present and the service doesn't report its capability: the install pauses, a resume asks the service again, and the install doesn't stop for good. The signal check doesn't read the service's report (G8, row 41) | D11, D12 |
| 59 | A launcher with the signal and a checkout without `approval-page`: D11's step skips with its notice, and the signal changes nothing in that install (G8) | D11 |
| 60 | In every option of "Exposure record (G12)", no rendered object (a Service of type NodePort or LoadBalancer, a host port, or an ingress route) reaches the internal listener or the audit owner from outside the cluster, and the page's public listener is exposed on one port (G12). Decision 129 adds the check that the exposure uses the existing ingress controller with TCP passthrough, and the page is exposed on port 443 only. It also adds that the render shows the page's name announced with the address where the ingress controller listens, and the case fails on any other address. Decision 138 takes the mode's address from the ingress controller's Service in the running cluster, when the installer runs and after a wait for it (decisions 149 and 151), and the render fails for the mode that publishes only node ports in the LAN lane. D10's second part builds nothing before its first check, that the controller can route by the name in the TLS hello and pass the stream through. What follows a failed check isn't decided here | D10, second part (the page's Service, policy and ingress) for the part that is built, and D10a for decision 138's address and refusal |
| 61 | From a LAN client over the deployed path, the test records the address that the service sees, and G4's per-source limit takes that address as the source (G12). Decision 130 adds the check that the service takes its source from the connection's peer address and from no header or PROXY protocol field, so a request that carries a header naming another address leaves the source unchanged. The recorded address must be an address of the ingress controller and not the LAN client's own address, and the case fails on the client's address. The case also checks, on the deployed path, that the address the announcement carries is the address where the ingress controller listens (case 60 renders it). The case keeps two records apart: the address that the service records, and the address that the controller records for a LAN client. D12 records the addresses it observes, with the clients and the path each came from, and claims nothing for clients it didn't observe. For example, if LAN clients share one address at the controller, the limit per address of decision 137 acts as a total for them. If a client has its own address there, its full count doesn't stop clients with other addresses. Groups of clients may also share different addresses. It needs an environment, so only D12 can run it | D12 |
| 62 | The render shows which policies exist and what their selectors match. The console's policy selects only the service's pods and admits the console. The render doesn't show whether a port-forward's traffic is admitted (G5, G12). Decision 131 adds the check that no policy for the installer exists | D10, second part (the page's Service, policy and ingress) |
| 63 | The test requires that the installer, through its port-forward on the node with its token, gets a success on a protected route of the internal listener, and the case fails if the installer's call doesn't reach the listener or doesn't succeed. A protected route is every route of the internal listener except `/healthz`. A caller without a valid token (no token, a bad token or another identity) gets `401` or `403` on a protected route where it reaches the port (case 17). `/healthz` may answer without a token, and that doesn't fail the case. Decision 131 gives the installer no policy, so this case claims no refusal by a policy: token review alone refuses the callers above where they reach the port (case 17). Whether the network plugin admits the port-forward's traffic is not established until this case runs, and the installer's success on a protected route would show it. Decision 154 adds what the same run shows. The call on the node gets its success with a token of 600 seconds, and a wrong audience or identity gets `401`. The port-forward to the Service accepts a port that `kubectl` picks and prints it first. If it doesn't, the fallback is a pod found through the Service's selector. The console's policy doesn't stop the port-forward. If it does, the installer needs a policy, which changes G5 and decision 131. Python 3 and the node's administrator access work for the SSH user in the sandbox and in the LAN lane. The node's process list during a call shows no token and no body, and its authentication log shows the commands without a token. About 120 calls in 10 minutes don't make the node's SSH daemon or its ban rules refuse a connection. If one call takes more than about 4 seconds, a wait on the node (one token, one forward, a loop) is the fallback. A dropped SSH link leaves no port-forward after 60 seconds. After a lost answer of `confirm`, the result question shows `done`, and it shows `pending` before `confirm`. A result question after the record's original expiry gets `404`, and the step then ends and says that it doesn't know the result. When the record's 10 minutes pass on the installer's own clock while the outcome is unknown, the step ends the same way, without another ask (decision 154 item 12). When the registry holds a passkey, the capability answer's field `first_passkey` shows `enrolled`. With no passkey in the registry, it shows `pending` when the first enrollment's change is still unanswered after one more ask of the audit owner, and `none` when no change is pending. The step reads the field before it starts a session and once more after the service refuses the start or the first confirmation (decision 162). The service started by its command with D12's flags listens on `0.0.0.0`, reports `first-enrollment` and refuses an operation session. The skip before D12, the pause when the report is missing and the resume that asks again hold (cases 58 and 59). After the step, the install's logs, the event stream and the node's logs hold no code and no token. It needs an environment, so only D12 can run it (G5, G12) | D12 |
| 64 | The render holds a limit per client address in a rendered object of the ingress, on the page's route, and the service's own rendered configuration sets no connection limit (G12). Decision 137 amends decision 132: the limit is per client address, and the case doesn't ask for a single total | D10, second part (the page's Service, policy and ingress) for the part that is built, and D10a for the limit |
| 65 | The test requires that, with the limit reached for one address, a new connection from that address is refused by the ingress and not by the service. A call on a connection that is already open and that passes the service's own checks still succeeds. The case fails otherwise (G4, G12). Decision 137 makes the limit per client address. Whether a new connection from another address passes isn't claimed here: it depends on which addresses the controller sees (case 61), and D12 records them. It needs an environment, so only D12 can run it | D12 |
| 66 | A screen name in a link reaches no request, header or server log, because no call carries it and the server never sees it (decision 123). A link with a readable session ID and no readable name opens the start screen (decision 123). Decision 133 adds the check that each of the names `first`, `new`, `approve` and `remove` opens the screen that the table of "The link names the screen" gives for it | D8 for the page, D9a for the link builder |
| 67 | A named screen on a session of another kind: a step that the kind check rejects (`enroll-approve` on a `bootstrap` session, `remove-approve` on an `enroll` session, `register` or `bind` on a `remove` session; the four checked steps are `register`, `bind`, `enroll-approve` and `remove-approve`) gets the uniform refusal, and the page shows its general text. A name never makes the server accept a step that the session's kind refuses (decision 123, case 46). Separately, `credential` has no kind check, so the kind check doesn't refuse it from an `approve` screen on a bound `bootstrap` session. Its other checks apply unchanged (case 33 and the request's form), and a call that passes them returns that session's own values and nothing of another session | D8 |
| 68 | The result call (decision 124): `done` only if the registry holds the credential at the moment of the call. "Not yet" for a call that passes its checks, while the session is live in stage `bound`, `released` or `committing` and the registry doesn't hold the credential. The call's other checks apply unchanged. The uniform refusal for a result call that names another credential, for a credential that the registry no longer holds, for any call other than the result call on a retained session, and for any call after the retained time ends, which is the original expiry (decision 135). While a later enrollment is live in `bound`, its `credential` and `enroll-approve` calls stay available and succeed when their checks pass (decision 111). The result call's answer holds no copy, no secret and no count of passkeys. Decision 135 adds two checks. A result call that passes its checks gets its answer until the session's original expiry and the uniform refusal from then on. The page's static files get `200` until the original expiry while a retained session is the only thing live, and the uniform refusal after it. Decision 136 adds the check that a requester who names the session's credential ID, and holds no key, gets `done` or "not yet" when the call passes its checks, with no secret and no count of passkeys, and that the answer is the same bytes whatever key the requester holds. | D7c |
| 69 | Each screen-lock prompt comes only after a tap on its own screen (decision 126) | D8 |
| 70 | The card's second QR code, for an approving device, carries the same session ID as the first code and a different screen name, and shows only after a tap on "Use another device to approve" (decisions 123 and 127) | D9a |
| 71 | A link that D9a's console builder or D11's installer builds opens, on the page, the screen whose name it carries. The names are those of decision 133 (decision 123) | D8 with D9a, and D8 with D11 |
| 72 | The approving screen's repeated first call (`credential`) on a live `enroll` session whose new device hasn't passed its confirm step. Each call gets the uniform refusal and is counted for that session only. Each adds a line to the failed-attempt counter and none to the audit record, and none ends the session (G4, step 5 and "The counter"; case 14) | D8 |
| 73 | At a later enrollment, the register step's `begin` on a live `enroll` session that passes its checks answers with registration options whose excluded list holds exactly the credential IDs that the registry holds at the moment of the call, and nothing else from the registry: no label and no date. After the registry changes, the next call that passes its checks lists the new set. A first enrollment's `begin` that passes its checks answers with no excluded list. A `begin` that fails its checks gets the uniform refusal and no list, except a label in use (decision 147), which gets a `200` `in-use` and no list. A removal's listing step (case 46) is another step and isn't changed (decision 134) | D7d |
| 74 | When the browser's create call is rejected with the error that the browser's specification gives for an excluded credential, simulated, the page shows W17's text. The text doesn't tell the person to try again, and it doesn't say which device or store holds the passkey. A rejection with any other error, simulated, doesn't show W17's text. The page passes the options' excluded list to the browser's create call unchanged and shows none of it (decision 134) | D8 |
| 75 | No text of the page says which device or store holds a passkey. N1's line and W17 name the password manager only inside a condition, and no text promises that a device can't get a second passkey or tells the person to make a passkey in another password manager (decision 134) | D8 |
| 76 | Through the second ingress controller's node port, a connection for the page's name doesn't reach the service, and the case fails if it reaches the service. The page's network policy admits only the main controller's pods. The case records the result and doesn't name its cause: a connection that doesn't arrive may stop at the policy, at a missing route or elsewhere. D12 also looks at the second controller's own class for the TCP route kind and records what it finds (decision 139). It needs an environment, so only D12 can run it | D12 |
| 77 | The registration options that the page passes to the browser carry the label as the name to show for the passkey, and the case fails if they carry another string. Case 53's limits apply to the label unchanged, and nobody verifies the label (decisions 114 and 143). What a password manager or an authenticator shows is a device test, which records the name it shows and claims nothing for other devices | D8 |
| 78 | At R2 the warning shows when the page's list held exactly two entries, never for one entry (W13 shows), never for three or more, and never after a removal. The sentence is the one of decision 145 | D8 |
| 80 | A failed check of the message at R2 shows W18 ("This page didn't remove the passkey.") and nothing more, sends no `finish` and makes no credential call | D8 |
| 82 | At the register `begin` of a later enrollment, a label that equals an enrolled label under decision 147's rule gets `200` with `in-use`, no message and no list, counts as no failure, and leaves the session as it was. A valid label that differs from every enrolled label, also only in punctuation, passes. A first enrollment's `begin` never answers `in-use`. At the register `finish`, a label in use gets the uniform refusal and nothing is stored. Two later enrollments that start from the same registry version with the same label: one commits and the other is refused (case 24) | D7b |
| 83 | At N1, an `in-use` answer shows W19, sends no `finish` and makes no create call, and the name field and "Make passkey" work again. A changed name that is valid and differs from every enrolled label then passes | D8 |
| 84 | A listing entry without a label or without a date draws nothing, and the page shows W12 | D8 |

Rows 79 and 81 are withdrawn (decision 147).

Drift, injected-failure, scoped-token and executor-identity tests are slice E's.
D leaves the `recipient` field, the empty executor-key field, the internal
submission route and the `executor_unavailable` switch. A running service in
slice D answers `409` on every operation session, so no operation can be
approved. D6's tests still prove rows 1, 2 and 5: they drive the approve flow in
process, with the fixture credential and with test code that turns the switch
off. No setting, flag or environment variable turns it off in a running
service. Slice E repeats rows 1, 2 and 5 against the real executor.

### The second-passkey warning

Enrollment asks where the passkey lives. The answer picks an existing group or
starts a new one, and the registry stores a random group ID per credential. Only
explicitly claimed groups count toward clearing the warning. A credential with
no answer is shown as unknown and never counts, and an administrator who starts
a new group for the same account can still split a group, so the page says the
count is self-reported and unverified. The warning appears on the page during an
enrollment, an approval result and a removal's confirm step, and on dmf-init's finish step. At the confirm step it shows when the removal's list held exactly two passkeys, because the removal would leave one. It shows nothing after a removal. The console shows no recommendation
(decision 112). It has an icon and the word "Recommended", or "Warning" in
public mode, never color alone. It never blocks an install, an approval or a
removal, and never relaxes the last-passkey rule.

### Decisions for the operator

| # | Decision | Options and proposal | Gates |
|---|---|---|---|
| O1 | Cross-device exclusion and hardware keys | Decided: the page steers to this device and refuses a result that doesn't report `platform`; hardware keys aren't admitted (decision 104). Open point 7 investigates alternatives | D8, D12 |
| O2 | First-enrollment takeover design | Decided: the design above (decision 98) | D7, D11 |
| O3 | Limits and lifetimes | Decided: as proposed, subject to G4 (decision 100) | D3 |
| O4 | WebAuthn dependency | Decided: our own verifier on `cryptography` (decision 96) | D4 |
| O5 | Audit owner identity | Decided: a separate service account with no OpenBao role (decision 99) | D5, D10 |
| O6 | The `install` entry | Decided: moved to slice E, decision 90 amended (decision 97) | None in slice D |
| O7 | The 404 rule in LAN mode | Decided: both modes (decision 101) | D6 |
| O8 | Algorithms and platforms | Decided: ES256 and `none` only, a clear refusal for any other algorithm and for a device without PRF, and the platforms of the device session (decision 106) | D4, D12 |
| O9 | Session ownership and lifetime | Decided: the public tier (decision 102) | D6 |
| O10 | Counter policy | Decided: refuse (decision 103) | D4 |
| O11 | Older launchers and older checkouts | Decided: the non-goal above (decision 95) | D12 |

The signed executor key's trust anchor is slice E's decision.

**Device results that exist.** The device results of 2026-11-09 and 2026-11-12
([comment on #864](https://github.com/dmfdeploy/dmfdeploy/issues/864#issuecomment-6825130858))
and the two sections "Device test" above already show these, and they aren't
repeated:

- PRF output of 32 bytes with user verification on an iPad, an iPhone, a Mac and
  an Android phone. The same output on repeated assertions on the iPad, the
  iPhone and the Android phone. The Mac ran one assertion with its own stored
  passkey. Its stability repeat (decision 44) is done: on 2026-11-30, Safari
  and Chrome on the Mac each gave two matching key-pair runs, and the operator
  counted them as the repeat (decision 107).
- The same output on a second device through a synced passkey.
- A copy encrypted on one device decrypts on another with the same passkey, and
  a different passkey fails to decrypt it.
- At registration, the iPad returned the PRF output. The Android phone reported
  PRF as enabled and returned the output at the first assertion. The page
  handles both.
- On the QR option, a Mac in Chrome received the Android passkey's full PRF
  output, and the result reported `cross-platform`. No steering options were
  set.

**Device session.** One session with an iPad, a Mac and an Android phone runs
only what is new:

1. The key-pair test (G3) on WebKit (iPadOS, and Safari on macOS) and on
   Chromium (Android, with the CA installed, through a completed enrollment on
   the owner's account), with the P-256 fallback if the X25519 import fails.
   Before D8.
2. G6's experiment: an assertion without user verification. It was planned to
   show that the authenticator gives no PRF output (decision 44). Decision 105
   replaces that expectation: before D4 merges, the verifier must refuse an
   assertion whose user-verified flag is 0, and no device result gates D4.
3. With the steering options set: whether the QR option still appears, and what
   attachment the result reports, in Chrome and in Safari on macOS. Before O1 is
   decided, and so before D8.
4. A hardware key with a PIN, only if O1 is to admit hardware keys.
5. At the next sitting, the test that decision 125 named and decision 134
   records, on Android Chrome: a later enrollment's registration options name
   the enrolled passkeys' IDs as the list that the browser excludes. It runs on
   a device whose password manager holds a passkey for the address. For it, what
   the browser says, in its words, and whether a passkey was created. A device
   can offer another password manager, so the list alone doesn't promise that
   the device refuses. The iPad and Mac part ran on 2026-12-01, and its result is in
   "Device test, 2026-12-01". The Android part ran in part on 2026-12-02 (Chrome
   on one phone: the create call wasn't rejected, "Device test, 2026-12-02"). It
   is stopped for now, and the system browser on Android has no test.
6. At the same sitting, what each screen-lock prompt on Android Chrome says, in
   its words, and how many there are (decision 126).
7. At the same sitting, a full later enrollment with an approving device that
   holds several passkeys for the address: the choices that the device shows,
   which one it uses, and whether the approval finishes.

Items 1 to 3 ran on 2026-11-30, and item 4 didn't, because decision 104 doesn't
admit hardware keys. The results are in "Device test, 2026-11-30". The iPad and Mac
part of item 5 ran on 2026-12-01. Items 5 to 7 are for the next sitting.

Before D12, from the D11 and D12 branches together: the cross-device check on
the final page and the algorithm of each device's first enrollment (decision
106). Also a fresh install in each mode, a second enrollment, a
removal, a restart, an interrupted enrollment and a takeover race on a real LAN
(cases 29 to 33). The same sitting reads the service's record of refused steps
on the real cluster, and the docs section "When a step fails" gets the command
and the meaning of each reason word (decision 151).

## Audit record design

Slice A is dmfdeploy/dmf-init#55.

- **Format:** the record is JSON Lines in segment files named `segment-NNNNNNNN.jsonl`. Each
  entry has `seq`, `time`, `prev`, `event`, the event's fields, and `hash`. The
  hash is SHA-256 over the canonical JSON without `hash`. No key rests on the
  node.
- **Start:** a new chain begins with a `genesis` entry. A restored node starts
  a new chain whose next entry is `restore`. It links to the old `seq` and
  `hash`, or says `unlinked`.
- **Segment size:** a segment rolls when it reaches 1 MiB, so it ends slightly
  over. It also rolls when a new entry falls in a later UTC month than the
  segment's first entry. The monthly roll lets age trimming run on a quiet
  record that never reaches 1 MiB. Whole segments are the unit of trimming.
- **Retention:** trim the oldest segments while the total exceeds 64 MiB, or
  while the oldest segment's newest entry is older than 13 months (396 days).
  Trimming runs on every roll, so the total can exceed the cap by about one
  segment, and an entry can outlive 13 months by up to a month. The newest
  segment is never trimmed.
- **Anchor:** before deleting a segment, write `anchor.json`, which holds the
  `seq` and `hash` of that segment's last entry, by atomic replace. `verify`
  reports TRIMMED when the first remaining entry's `prev` matches the anchor.
- **Overflow:** a full record trims and keeps accepting writes. It never
  refuses a write for size. If trimming fails, the write still succeeds.
- **Gate:** `require_written` validates the entry, appends it under an
  exclusive file lock, and fsyncs the file (and the directory for a new
  segment). On any failure it rolls back the partial write and raises
  `AuditWriteError`. The executor aborts the root token request on a raise.
  `try_write` is for the unseal path. It never raises, and it counts what it
  drops in memory.
- **Counter:** a separate directory holds a total and a ring of the last 1,000
  attempts (time, source, reason). It has a single owner (a lock at open) and
  is best-effort, with no fsync. It never touches the chain.
- **What a gap or truncation loses:** a GAP means entries or segments are gone,
  and the record can't say what they held. Deleting entries from the end of the
  newest segment is not detectable, because nothing after them refers back. The
  anchor shows only that a trim happened. The chain protects against
  accidents. Root can defeat it.
- **Entry bounds:** a string is at most 1024 characters, including `claimed`
  keys and values and list items. `claimed` has at most 32 keys, and a list has
  at most 16 items. The canonical JSON of an entry as stored is at most 8192
  bytes. In the worst case, a segment rolls at 1 MiB plus at most one entry, so
  the overshoot past the 64 MiB cap is at most one segment. Device-reported
  input can't grow a segment without bound.
- **Interrupted trims:** a trim writes the anchor, then deletes the segment. If
  it stops between the two, the anchor names the last entry of a segment that
  still exists. `verify` accepts this when that entry carries the anchor's
  hash, and reports TAMPER otherwise. The next write, gated or unseal, deletes
  the leftover segment first, so an interrupted trim finishes on the next
  write. This happens only when the whole chain verifies. A damaged segment is
  never deleted as housekeeping, and the gated write then refuses. While the
  overlap lasts, a retained start higher than seq 1 can't be checked against an
  earlier anchor. The window closes at the next write.
- **Gate verifies the whole chain:** before each gated write, `require_written`
  runs `verify` on the retained chain inside the lock. If the result is not OK
  or TRIMMED, it raises `AuditWriteError` that names the status and the first
  bad seq, and it appends nothing until the record is restored or the sandbox
  is rebuilt (decision 66). The cost is one read of the retained record per
  gated write, bounded by the 64 MiB cap, and gated writes are rare. The unseal
  path (`try_write`) skips the check, so a broken record never blocks an
  unseal.
- **Deleted record:** if the anchor exists and every segment is gone, `verify`
  reports GAP and `require_written` refuses to write. No root token can be
  minted until the record is restored or the sandbox is rebuilt (decision 66).
  The unseal path keeps going through `try_write` and counts drops. A trim
  never removes the newest segment, so this state means deletion. An empty
  directory with no anchor is a first install and starts with `genesis`.
- **Unreadable last entry:** if the newest entry can't be parsed,
  `require_written` fails on every call. This fails closed: no root token can
  be minted, while the unseal path keeps going through `try_write` and counts
  drops. This is acceptable for the sandbox lane (decision 66: rebuild).
- **Genesis:** only the chain writes `genesis`. The schema rejects it from
  callers.
- **Not in this slice:** no service, endpoint, volume, or build target. The
  counter's unauthenticated use and the executor-only mount are deployment
  concerns for later slices.

## Changes to other plans and ADRs

- **WP6:** enrollment moves to the page, started by the console, and needs an
  enrolled passkey after the first one.
- **WP6 and decisions 17 and 26:** the operator unseal plan's WP6 gains a
  sandbox-lane design (decisions 79 to 81). Decisions 17 and 26 are amended
  for the sandbox lane.
- **Decision 18, ADR-0052 and WP5:** the private-network limit is amended for
  public mode only (decision 52).
- **Decision 2:** the CA key is on the workstation, in the recovery package, and
  on the node (decision 58, which amends decision 51). Decision 2 was written
  for the portable kit.
- **ADR-0051 rule 3:** amended for the executor and the revoker (decision 55),
  with the details of decisions 65 to 69. The amendment is accepted on #907,
  with decisions 83, 91 and 93 applied in dmfdeploy/dmfdeploy#944.
- **ADR-0040:** amendment through RFC Discussion
  [#938](https://github.com/orgs/dmfdeploy/discussions/938) (decisions 77 and
  78). It defers project-run names with their gates and corrects the
  click-through statement.

## Open points

1. **The WP5 and WP9 design records** that the operator unseal plan names: the
   session message format, the executor's role and bindings, the retention
   period, and how the page keeps the cross-device passkey flow out of
   approvals. Slices A, B, and D record them. WP9: recorded in "Audit record design" (slice A). The session message format and the cross-device flow: "Slice D build order".
2. **The package path for enrollment**: settled by decision 79 for the sandbox
   lane. The package restores only, so a lost IP, or the loss of every
   passkey, means a rebuild.
3. **The device results** listed in the device test section, before the
   sandbox rollout.
4. **The order of the device tests** (decision 61): the address-change test
   runs before slice C. It passed on 2026-11-18.
5. **Console login with the enrolled passkeys** comes later, outside WP5
   (decision 63), tracked in [#936](https://github.com/dmfdeploy/dmfdeploy/issues/936).
6. **Losses mean a rebuild:** losing every enrolled passkey, or the workstation
   with the recovery passphrase (decision 64).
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
9. **The administrator's path is a proposal** (the operator, 2026-11-30). The
   operator reads the section "The administrator's path" before the page is
   rebuilt to it, including its start screen, which has no route that names the
   session's kind, and the words of each message. Settled by the operator's
   answer of 2026-12-01T15:37Z: the point closes once the answers are in the
   plan, and "The administrator's path" now holds them.
10. **Case 39 and the transaction record disagree on a failed write by the audit
    owner** (2026-11-30). Case 39 says that when the audit owner can't write, the
    enrollment is refused and the registry doesn't change. "Transaction protocol
    (G1)" counts a failed write to disk as an unknown outcome, which keeps the
    change pending and sends it again. Settled by decision 120: case 39 changes
    to G1 and the merged code, with no code change. The screens W12 and W16 of
    "The administrator's path" cite G1 and not case 39.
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
12. **When the server takes an enrollment's date** (2026-11-30). Decision 114
    says that the server records the time when an enrollment completes.
    "Transaction protocol (G1)" writes the full new registry, date included, to
    `pending.json` before it sends the audit entry, and after an unknown outcome
    or a restart the commit can come much later. So the time the service builds
    the change and the time it commits can differ, for example across midnight.
    Settled by decision 119: the date is the time when the service builds the
    change, and the decision amends decision 114's wording. Case 54 holds it.
13. **How the launcher's signal reaches the install role** (2026-12-01).
    "Launcher capability signal (G8)" names the options: a variable on the
    command that runs the playbook, a file in the launcher's data root that the
    role reads, or a value in that command's environment. Settled by decision 121: a variable on the command that runs the
    playbook.
14. **The form of the launcher's signal** (2026-12-01). "Launcher capability
    signal (G8)" names the options: one fixed token, or a list of tokens with
    the grammar of `install-capabilities.txt`. Settled by decision 121: one fixed
    token. Decision 154 fixes its spelling and the variable's name as one shared
    value, held in one file.
15. **What a malformed launcher signal does** (2026-12-01). The working text of
    "Launcher capability signal (G8)" counts a malformed signal as absent, so
    the role stops with the same message. The other option is a separate
    message. Under either, the role doesn't deploy the page. Settled by decision
    122: a malformed signal counts as absent, and the role stops with the same
    message.
16. **The page's port and mechanism** (2026-12-01). "Exposure record (G12)"
    lists five options: a host port on the node, a Service of type
    `LoadBalancer`, a node port, the existing ingress controller with TCP
    passthrough, and TLS terminated in front of the service. The last changes
    the property that the service terminates its own TLS, so the answer also
    says whether that change is in scope. Settled by decision 129: the
    existing ingress controller with TCP passthrough, so the service keeps its
    own TLS and that change is not in scope. Row D6b builds the listener's
    TLS, and row D12a mounts the Secret and passes the certificate options
    (decisions 166 and 167). Case 60 holds the check. D10's
    second part checks first that the cluster's ingress controller can route by
    the name in the TLS hello and pass the stream through.
17. **The client address the service sees** (2026-12-01). It follows from open
    point 16, and G4's per-source limit takes it as the source. The working text
    of "Exposure record (G12)" reads the peer address only, never a header. The
    other option reads a header from a listed proxy. Settled by decision 130:
    the service reads the peer address only, and reading a header from a listed
    proxy is left for the managed mode. Case 61 holds the check.
18. **How the installer reaches the internal listener** (2026-12-01). G5 fixes
    the mint, the port-forward and the audience. The question was whether a
    NetworkPolicy for the installer admits the port-forward's traffic, and which
    source the port-forward presents. Settled by decision 131: the installer has
    no NetworkPolicy, and token review alone refuses other callers on a
    protected route (case 17). Case 62
    holds the check on the policy, and case 63 proves at D12 whether the
    plugin admits the port-forward's traffic.
19. **Where the bound on simultaneous connections sits** (2026-12-01).
    "Exposure record (G12)" reads the operator's answer of 2026-11-30 as: the
    ingress bounds connections at D10, and the service gets no limit. Settled by
    decision 132: the operator confirmed the reading, with the bound in the
    ingress and no connection limit in the service. Decision 137 amends it: the
    bound is a limit per client address on the page's route, in place of one
    total. Decision 129 puts the ingress controller in the path. Cases 64 and 65
    hold the checks.
20. **The screen names in the link** (2026-12-01). Decision 123 puts a screen
    name in the link. The page, the link builder and the installer's link share
    one spelling. Settled by decision 133: the names are `first`, `new`,
    `approve` and `remove`. D8's rebuild, D9a and D11 no longer wait for them
    ("Pull requests"). Case 66 holds the check that each name opens its screen.
21. **How long the result of decision 124 stays available, and what the public
    listener serves meanwhile** (2026-12-01). The working text kept the result
    until the session's original expiry, and served the page's static files
    until then ("Limits and the uniform refusal (G4)", "Public mode"), for a
    completed enrollment only. The other option was a shorter time, which ends
    both sooner. Settled by decision 135: the result stays available until the
    session's original expiry, and the page's static files stay served until
    then. Case 68 holds the checks, and D7c proves them.
22. **Who may ask for the result of decision 124** (2026-12-01). The working
    text let any holder of the link who has read the credential ID ask, when the call passes its checks, and
    that holder learns only whether this session's credential is enrolled. The
    other option sealed the answer to the new passkey's key. It wasn't in the
    plan and needed a design round. Synced devices share that key, so any device
    that holds the passkey through sync can open the answer too ("Registration
    and PRF evidence (G6)", "Backup flags"; "Device results that exist").
    Settled by decision 136: any holder of the link who knows the credential ID
    may ask, and when the call passes its checks the answer holds no secret and no count, and it isn't sealed to the
    key. Case 68 holds the check, and D7c proves it.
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
25. **Whether a passkey's visible name carries the device's label**
    (2026-12-01). The test page gave every passkey the same visible name
    ("Device test, 2026-12-01"). Several passkeys for the address in one
    password manager therefore show the same name and can't be told apart. The
    options, with no decision:

    1. **Keep one fixed name.** Nothing changes, and the entries stay alike.
    2. **The name carries the label of decision 114,** for example "iPad,
       Chrome", so entries in a password manager can be told apart. The label
       comes from the device and nobody verifies it (decision 114), and the
       password manager would hold it. It follows the size and character rules of
       case 53.

    Settled by decision 143: option 2, in the form that the page asks for the
    label as the name to show for the passkey. What a password manager holds
    and shows, and whether its entries can be told apart, is outside the
    page's control, and the device tests record it (decision 143). D8's rebuild
    builds it, and case 77 holds the check of the registration options.

26. **What part 2 of row D11 still needs** (2026-12-03). Decision 148 splits
    D11 into three parts. Part 2 builds the installer's step and screens, and
    the plan leaves the points below open. Each names the options that the
    plan's words allow.

    1. **What the first copy holds.** "Copy design (G3)" begins: "The copy is
       the recovery keys, encrypted to one passkey's key." What stays open is
       which bytes stand for the recovery keys, and where the installer reads
       them. Today the install holds an unseal key and a root token in a key
       file of its data folder. The options: the seal takes a caller's bytes and
       the content is decided later; the seal takes that file's content; or the
       content waits for slice E.
    2. **The signal's token and the variable's name,** and where D11 and D12
       record the one shared value. Open point 14 and "Launcher capability
       signal (G8)" say that D11 and D12 fix both as one shared value, and
       they name no place that holds it.
    3. **Which row builds the service's capability report, and its route.**
       "Releases and launchers" says that the service reports a version and a
       capability list on the internal listener, and no row builds it. The
       options for the route: a protected route on the internal listener, or
       fields on `/healthz`.
    4. **Where the step sits in the install,** and which playbook deploys the
       page. The plan doesn't name that playbook. The options: after the
       step that deploys the page, next to the pause for the first passkey, or
       at the position of the first-passkey pause that the install has today.
    5. **How the installer reaches the cluster:** where `kubectl` runs, which
       kubeconfig it uses, and who closes the port-forward. Decision 131 fixes
       that the installer has no NetworkPolicy, and none of these three.
    6. **What "No, cancel" at I2 does.** The options: the record expires and
       the step makes a new one, or the enrollment ends. D7 has no cancel
       route.
    7. **Where the installer shows the warning of case 42.** No row of I1 to
       I3 holds it.
    8. **Whether I1 to I3 get a test runner for the frontend.** The frontend
       has no test runner today. The options: part 2 adds one, or the screens
       rest on the type check and the device tests.
    9. **How the one-time code reaches I1.** "Bootstrap confidentiality (G9)",
       item 3, lets only the enrollment screen hold the code and lets no
       output that the installer stores or streams hold it. So the code doesn't
       travel in the run's event stream. What stays open is the route that
       carries it to the screen.

    Settled by decision 152: points 1, 3, 4 and 6 for now, and points 2, 5, 7, 8
    and 9 by the stricter option. The plan adds no case row here. Decision 154
    then settles points 2, 4, 5 and 9: the file for point 2, the step's place
    before the pause "Complete passkey enrollment" (decision 156) for point 4, the node for
    point 5 and the route for point 9. The playbook that deploys the page stays
    with row D12.

27. **The unknown outcome on the approving device's approval screen**
    (2026-12-03). The plan lists W16 in A2's "Wrong" cell, and the page has no
    step that shows it. Decision 149 put its build after the round for the
    page's texts. Settled by decision 152: A2 offers "Try again" after a lost
    answer of its last request, and row D8a holds the pull request.

28. **What the page offers after a refused first request at a first
    enrollment** (2026-12-03). The page stays on N1 and shows W3, and the
    typed name stays in its field. "Make passkey" sends the same code again.
    A different code needs a reload of the link, which opens P1 and proposes
    a new name. The tenth wrong code burns the record. Settled by decision 150:
    the page shows W3 with the button "Type the code again". The button opens P1,
    and the name that the person typed stays and shows again on N1.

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

32. **Whether the installer's older pause stays, and what each passkey is
    called** (2026-12-03). The installer pauses today at "Establish your first
    passkey", and shows an enrollment link that a script on the host returns.
    The plan doesn't say whether that pause stays once part 2b adds the step
    for the first approving passkey. The same question has a second half: with
    both pauses, the installer speaks of two kinds of passkey, and no row says
    what a person calls each. The operator answers both with the texts of the
    installer's screens (decision 153). Settled by decision 155: the older pause
    stays, this passkey is the "approval passkey", and a later change renames the
    older pause's texts to "sign-in passkey". The install has two older pauses for
    the sign-in passkey, and the rename covers both (decision 156).

33. **How the three paths with an unknown outcome end, what the details that
    point to log lines say, and how the installer learns the result after an
    unknown outcome** (2026-12-04). Decision 159 shows an ending's text only
    where it holds on every path to that ending. Decision 160 settles the
    first question below for three places. Decision 162 settles all three
    questions:
    1. Three paths end with an unknown outcome before the 10 minutes, and no
       word has a text that holds on them: any other error after the first
       confirmation went out, a repeated confirmation that the service
       doesn't know, and a result question that the service doesn't know.
       How does each of these paths end with the word whose text holds on
       it? Settled: they keep the ending with an unknown outcome, and its
       text no longer names the 10 minutes, so it holds on each of them
       (decision 162 item 3).
    2. The details of three endings point to log lines or say which check
       failed, and the step writes no log lines. What do those details say,
       or what does the step write? Settled: the step writes one fixed line
       for each ending, and the three details hold. The detail of the ending
       for a stopped check says that the lines show what stopped the step
       (decision 162 item 2).
    3. After an unknown outcome, the stop card's one button starts a new
       session, and the installer can't learn the result. The texts of two
       endings tell the person not to start a new session until they know the
       result, and one of them says that the 10 minutes have passed, which
       doesn't hold on every path. How does the installer learn the result,
       and what do the two texts say? Settled: the button reads the field
       `first_passkey` of the capability answer before it starts a session,
       and it starts one only when no first approval passkey exists and no
       change is waiting. Both texts tell the person to select the button to
       check (decision 162 items 1, 4 and 5).

    The answers come before row D12 lets an install reach the step, in rows
    D7g, D11a and D11b.

34. **Whether the installer's page attaches to a run that is still going**
    (2026-12-04). Before row D11c, after a reload while a run was still going,
    the page didn't attach to that run, at the approval step as at every other
    pause. The page offers a resume from the failed step only when it loads
    after the run has ended with an error. Settled by decision 166: row D11c
    attaches the page to a run that is still going, through the stream's
    replay from its first event, with no new text.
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
