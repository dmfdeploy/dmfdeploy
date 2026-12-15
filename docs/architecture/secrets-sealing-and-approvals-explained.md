# A plain explanation of secrets, sealing and approvals

This page describes the design direction as of 2026-12-10. It explains how the secret store is
locked and unlocked, what can go wrong, which protections exist, and what was decided. It's meant
to be read from top to bottom by a person who doesn't read the code.

It isn't a status report, and it ages. For the current state, see the
[operator approval design](operator-approval-design.md), which describes what the code on `main`
does, the [operator unseal plan](https://github.com/dmfdeploy/dmfdeploy/blob/main/docs/plans/operator-unlock-tier2-plan.md),
and the issues in [Where the details are](#16-where-the-details-are).

Two marks appear throughout:

<!-- vale Voice.Contrast = NO -->
- **Read, not seen** means the fact comes from reading the code. It waits for a live
  test.
<!-- vale Voice.Contrast = YES -->
- **From general knowledge** means it describes common practice or products, and nobody has
  checked it against this platform yet.

## 1. The short version

- The platform keeps its passwords and keys in a **secret store**. After every restart the store
  is **sealed**: it runs, but it can't read its own data until it gets the **unseal key**.
- A sealed sandbox **keeps running** on the secrets its services already have. What stops is
  every change that needs the store.
- Today the unseal key lives **with the person**. Without the approval service, it isn't in the
  cluster. That's good against a break-in, and it means the cluster can't unlock itself. Such an
  install offers no proper way to unlock. With the service, a sealed copy also rests in the
  cluster. In the first reboot test the console pages looked normal and the alarm view wasn't
  captured.
- The direction the operator favoured on 2026-12-10: **a clear warning** in the console, then
  **one tap with an approval passkey** by an admin to unlock. Launcher v0.6.0 ships it for the
  sandbox profile with an approval page name. The recorded decision is an automatic unseal at
  boot. See section 5.
- On its way to the store, the key must pass through software for a moment. The **double seal**,
  which v0.6.0 ships for that install, keeps it out of the browser.
- For a production install, the standard answer is different: **take the key out of software**
  with a hardware device or a key service.
- The **executor**, which would run root-level operations after an approval, is **paused**.

## 2. The basics

**The secret store** holds most of the credentials the platform uses: database passwords,
service tokens, signing keys. Services don't ask the store directly. A sync component copies
those secrets into the cluster and refreshes them every hour, and services read the copies. A few
credentials, such as the console's own, are written into the cluster by the installer and don't
come through the sync.

**How the store is locked.** There are three layers:

1. Your secrets are encrypted with a data key.
2. The data key is encrypted with the store's main key.
3. The main key is what "sealed" is about. Until the store has it in memory, it can read nothing.

**The unseal key** is what gives the store its main key back. A large install splits it into
several pieces held by different people, and needs a minimum number of them. A sandbox has **one
piece, and one is enough**. That one key never changes for the life of the install.

**Sealed doesn't mean read-only.** A sealed store serves no secrets at all. Reading fails as well
as writing. It still answers a health check, which reports that it is sealed.

## 3. What a sealed sandbox does

<!-- vale Voice.Contrast = NO -->
*Seen once on 2026-12-10 on a sandbox, except the rows marked "read, not seen" and the conclusions marked "from the code." Rows marked 2026-12-15 were seen on a second sandbox on that date. That test used one sandbox node, installed by launcher v0.6.0 with the sandbox profile and an approval page name, and console dmf-cms 0.45.0. It had one restart and one unseal. Replaying a package, a user without the `admin` role starting an unseal, and a record failure were not tried.*

| Keeps working | Stops |
|---|---|
| Signing in to the console with a passkey | Rerunning playbooks that read the store, from the launcher. Seen: the identity provider's rerun failed. Read, not seen: the other store-reading reruns. A rerun that doesn't read the store worked |
| The console and its pages | An upgrade, which stops at its first stage |
| Deploying a media function (seen); adding a facility (read, not seen) | Password and credential rotation (read, not seen) |
| Cluster alerts (seen: the sealed-store alert fired). The person at the console saw the alarm view on 2026-12-15. Other monitoring: read, not seen | The token revoker's scan |
| Certificates, which last a year (read, not seen) | The store's own health job (read, not seen) |
| The approval service and its record, where the install deploys it: today, an install with the sandbox profile and an approval page name. Seen: its pods stayed ready while sealed. Seen on 2026-12-15: the service opened the store after one passkey tap, and its record gained the unseal entry and still verified | |
| Backups through the launcher | |

From the code, not from this test: the services this install deploys don't read the store when they start, and they run on the copies they already have. A service added later might differ.

**It isn't timeless.** The sync component's own login credential lives 30 days, and renewing it
needs the open store. After about a month sealed, the sync can't log in again without manual
work (read, not seen). The test saw the synced secrets show a sync error at their hourly refresh
while the workloads kept the secrets they had.
<!-- vale Voice.Contrast = YES -->

**The real problem is silence, though less than it was.** A cluster alert for a sealed store now
exists. It fired about 4.5 minutes after the restart in the test. What the console's alarm view
shows was not seen in the first test; on 2026-12-15 the person at the console saw it. The console pages looked normal. Things fail one at a time, with errors that
don't mention the cause. The identity provider's rerun error, for example, doesn't say "sealed".
The upgrade's message is the first one that names the seal in plain words. The cluster alert came earlier, and the console's alarm view was not seen in the first test.

## 4. Where the unseal key lives today

The answer depends on whether the install has the approval service. A sandbox install has it
where the install's profile is the sandbox profile and an approval page name is set. Any other
install doesn't.

**With the approval service:**

- In the launcher's container on the operator's machine, in memory-backed storage that's gone
  when the container is removed.
- Encrypted inside the install bundle, protected by its passphrase.
- In the cluster, sealed twice. The installer seals the key to a public key whose private half
  the approval service holds as a Kubernetes Secret. It then seals that package to the approval passkey. The
  sealed copy rests on the service's state volume. Opening the copy takes the passkey, and
  reading the package inside takes the service's key. This works for a store with one key share.

**Without the approval service:**

- In the launcher's container, and in the install bundle, as in the preceding list.
- Nowhere in the cluster. The playbooks that unseal the store read the key from the machine that
  runs them.

**After a restart today, with the approval service:** the console shows that the secret store is
locked. A signed-in user with the `admin` role selects **Unlock with passkey**, which starts an
approval session. The session lasts 10 minutes and gives a link to the approval page. The
administrator opens the page and taps an enrolled approval passkey, and the service opens the store.

**After a restart today, without the approval service:** nothing unseals the store, and the
console has no button to unseal it. The path tested is to restore the bundle in the launcher with its
passphrase and rerun the store playbook. The unseal-script path was not tested. Someone tried
this once on a sealed sandbox, on 2026-12-10, and it worked. That rerun is the whole store
playbook, and it rewrites the store's policies as well as unsealing. Keep the install's own
package: a package built after a restore lacked the node address in the test.

Two decision records describe the sandbox as unlocking itself at every start. The code doesn't
do that. The records and the code disagree, and
[dmfdeploy/dmfdeploy#1130](https://github.com/dmfdeploy/dmfdeploy/issues/1130) tracks the conflict.

## 5. Three ways to unlock after a restart

| | After a restart | Where the key rests | What it demonstrates |
|---|---|---|---|
| **By itself, at boot** | Nothing to do | In the cluster, usable by the cluster | Nothing. Whoever controls the cluster controls the secrets |
| **By device approval** | One tap with a passkey (seen once on 2026-12-15) | In the cluster, but sealed by the passkey, so a copy alone opens nothing | The idea: at rest, the cluster can't open its own secrets, and a person's device does |
| **Today, without the approval service** | The bundle, the passphrase, a launcher and unwritten knowledge | With the person only | Strict, and not usable |

**The direction favoured for the sandbox: device approval.** The operator favoured it on
2026-12-10. Launcher v0.6.0 ships it for the sandbox profile with an approval page name: the
console's **Unlock with passkey** and one tap open the store. The recorded decision is still
automatic unseal at boot. The code doesn't do that, and [dmfdeploy/dmfdeploy#1130](https://github.com/dmfdeploy/dmfdeploy/issues/1130)
tracks the conflict. Device approval is practical and it still shows the security
idea. The cost is that an unattended restart leaves the install degraded until someone taps,
which is acceptable for a demonstrator if the console says so clearly.

Building both, with a switch, was ruled out: it would double the code for the part with the
highest stakes.

## 6. The one-tap unlock, step by step

*Seen once on 2026-12-15, as outcomes only: the store restarted sealed and the cluster alert fired, the person at the console saw the warning, one passkey tap opened the store, and the record gained the unseal entry. Not seen: the probe, the role check, and what happens in the browser at the tap.*

1. The store restarts sealed. A probe notices, and the console shows a warning.
2. An admin signs in to the console and starts the unlock. The console checks the admin role.
3. The approval page opens, and the admin taps an enrolled approval passkey.
4. The passkey opens its sealed copy in the browser.
5. The approval service writes a record, hands the key to the store, and drops it.

**Two things work together.** The signed-in user's role decides who may start. The approval
passkey is what releases the key. The record names both.

**No record, no action.** If the record can't be written, the service refuses before it forwards
anything.

**The warning text, in console 0.45.0:** "The secret store is locked." The detail behind the info
symbol: "After a restart the secret store stays locked. Running services keep working. Upgrades,
playbook reruns and password changes wait until it is unlocked. Unlock it with a passkey on a
device that is already enrolled." Its priority is *warning*. It isn't
*critical*, because running services keep working.

## 7. "The key in the clear"

"In the clear" doesn't mean an unprotected connection. Every hop is encrypted. It means a program
along the way holds the **readable key in its memory**, instead of a sealed package it can't
open.

The key's journey in the simplest form of the design, without the double seal in section 8.
Launcher v0.6.0 ships the double seal, so its browser holds only a sealed package:

| Step | Where the key is | Its form |
|---|---|---|
| At rest | A copy on the approval service's storage | Sealed. Only the passkey opens it |
| The tap | The browser tab | **Readable** |
| On the way | An encrypted connection | Protected |
| Arrival | The approval service's memory | **Readable** |
| On the way | An encrypted connection inside the cluster | Protected |
| Arrival | The secret store | Readable, as it must be |

**Why a second in memory matters here.** A sandbox has one key, and the key never changes. So
whoever copies it once can unlock the store after every later restart, without a passkey and
without a record.

**Why some stop is unavoidable.** The store's unlock call takes the plain key. It can't accept a
sealed package. The store isn't reachable from the internet, and shouldn't be. So something
inside the cluster has to hold the readable key and hand it over.

**Compared with the bundle path:** the key crosses the node in the clear at every unseal. In the
double seal it no longer does, and it passes through the approval service instead, which faces the
internet. It's a trade. It isn't a pure loss.

**What stays true, with one condition:** while nobody is unlocking, nothing at rest in the
cluster can produce the key. The condition is an honest approval service. A service that was
compromised during an earlier unlock, and kept the key then, has it from that moment on.

## 8. Who could be compromised, and the double seal

Three different things can go wrong, and they aren't the same risk.

| What is compromised | What it means | Position |
|---|---|---|
| **The approval service** | An attacker runs their own code inside it | Accepted for the sandbox for now. Hardening it is future work |
| **The page** | The page is code that the service serves, so a compromised service can serve a bad page | The same risk as the line above. It isn't a separate one |
| **The browser or the device** | A malicious extension, or malware, reads what an honest page holds in memory | The browser sees only a sealed package, so it never reads the key. A compromised browser can still submit a package inside a session an administrator opened |

The passkey's own secret is out of reach of these three cases when the authenticator keeps it in
secure hardware and the device itself isn't compromised. A passkey that syncs through an account
can have copies on other devices.

Someone with enough rights in the cluster could also put a different, already unsealed store in
place of the real one. Sealing protects the real store's data, but it doesn't prove to the
platform which store it's talking to, so the unlock design must check the store's identity
before it hands over the key.

### The double seal (favoured)

Launcher v0.6.0 builds this unlock for the sandbox profile with an approval page name.

At install time, the key is sealed **twice**: first to a key that only the approval service
holds, then into the passkey's copy.

- The tap opens the outer seal in the browser.
- Inside is a second sealed package, which the browser can't open.
- The browser hands that package to the approval service, which opens it and unlocks the store.

| Who is compromised | What they get |
|---|---|
| The browser, an extension, malware on the device | A sealed package. Only the service's key opens it, though in an asserted session the service opens any package sealed to its key, once the record is written |
| The approval service | The key at the next tap. Unchanged, and accepted |
| Someone who reads the service's stored key | Nothing without a package, and a package appears only at a tap |

**Apart from a compromised approval service,** which sees the key at the first unlock and is
accepted for the sandbox, the worst case needs two things together: the service's stored key, and
a package captured by a compromised browser. Without the service's key, a package opens nothing.

**Each package is to be bound to one session and one approval.** This is part of the proposed
design and isn't built. It stops a compromised browser from resending a captured package later.
It doesn't stop that browser from submitting the package at once, inside the session the admin
opened. The admin meant to unlock at that moment, so little is gained by it.

It's still one tap, with no new component.

### What doesn't help

- **A second sign-in factor.** Two factors prove *who is approving*. This risk is about *what the
  browser gets to see*. Malware uses the signed-in session after any number of factors. A
  passkey with a fingerprint is already two factors: the device and the person.
- **A stricter page policy.** The page already forbids outside scripts. That stops other
  websites, and doesn't stop an extension or malware on the device.

### The split key, and why it wasn't chosen

The store can split the key in two so that both halves are needed, with one half in each of two
passkeys. In principle that's the real "two-factor". In the adversarial read it **failed worst**:
if both taps happen in one browser, malware gets both halves, and the service can't tell two
devices from one. Passkeys that sync into one account make that easy to do by accident. It also
costs two devices at every restart. It may suit an install with several people and several
devices.

## 9. Protecting a service against tampering

*From general knowledge.*

**Make sure the right code is running**

- *Signed images, checked at admission:* the cluster refuses to start an image that isn't signed
  by the project. Planned for this platform. Not built.
- *Pinning by digest:* the deployment names the exact image content. In place.
- *A minimal, locked-down container:* no shell, a read-only filesystem, no root. Mostly in place.

**Limit who can change it**

- Few identities may change the namespace, its deployment or its secrets.
- Changes go through reviewed commits, applied by automation, never by hand.
- A log of every change, kept where an attacker in the cluster can't rewrite it.

**Prove what's running before giving it a secret**

- *Confidential computing with attestation:* the service runs in a hardware-protected area of
  the processor. The hardware signs a statement of exactly which code is loaded, and a secret is
  released only if it matches. A tampered service gets no secret, as long as the check is sound and the hardware is
  trusted. Powerful, and heavy.
- *Measured boot with a security chip:* proves the machine started untampered software.

**The web page problem.** A phone or laptop can't check that the page it was served is the
genuine one. Every visit runs whatever the server sends. The known answers are partial: a native
app with signed releases, a browser extension that checks the page's code against a published
fingerprint, and signed web bundles, which aren't widely usable yet. This is why the double seal
matters: it makes the page's honesty count for less.

## 10. Taking the key out of software

*From general knowledge. Which options the secret store supports must be verified from its
source before anyone plans with it.*

**The idea.** The store's main key is encrypted by a key that was created inside a protected
device and can't leave it. At start, the store sends its encrypted main key to the device and
gets it back decrypted. Nobody types or carries anything, and no program holds a copyable
unseal key, as long as the device keeps its key inside.

| | Today | With a device |
|---|---|---|
| The unseal key exists as | A string that people and programs pass along | Nothing that leaves the device, if the device works as built |
| Can it be copied? | Yes, by anything that sees it once | Not from a device that's built to keep keys inside. How strong that is depends on the device |
| A stolen disk or backup | Useless without the key | Useless without the device, if the device isn't stolen with it |
| After a restart | A person acts | The store opens by itself |

**The catch.** The risk changes shape. Before: whoever copies the key owns the store forever,
from anywhere. After: whoever can use the device *as the store would* can open the store, but
only through the device and its access controls, and only while they have that access. A
remote device, such as a cloud key service, can be used from wherever its controls allow. A break-in that's discovered and closed stops
giving access to the store, though whatever was read in the meantime stays read. A copied key
keeps working until the key is replaced.

**What the device can be**

| Kind | Rough cost |
|---|---|
| Hardware security module, data-centre appliance | Tens of thousands of dollars |
| Hardware security module, small USB module | About 100 to 700 dollars |
| Hardware security module, rented from a cloud provider | About a thousand dollars a month and up |
| Security chip (TPM) on the server's mainboard or in its firmware, or a virtual one on a cloud machine | Usually already there |
| A cloud provider's key service | A few dollars a month |
| A second secret store that you run or rent | No hardware. It needs unsealing itself |

**A first mapping to install types**

| Install | A natural fit |
|---|---|
| Sandbox, with an approval page name | None. The passkey carries a sealed key, so it runs anywhere |
| Production on a cloud | That cloud's key service |
| Production on own servers | A small USB module, or the server's TPM |
| The portable offline kit | The TPM or a USB module |
| Many sites under one operator | A central second store |

With a device, an approval changes its meaning. The passkey no longer carries a key. It
authorises an action. Some hardware modules can also require a person's presence, or several
people's, before they work at all.

## 11. Three kinds of approval, three tools

| Need | Fitting tool | State |
|---|---|---|
| Unlock the store after a restart | An approval passkey, one tap | Built in v0.6.0, for the sandbox profile with an approval page name |
| A user confirms a sensitive action within their own role | The identity provider's fresh passkey sign-in, with the bookkeeping in the console | An idea, written into the plan |
| Install-level operations that need root authority | The executor | Paused |

**What the identity provider can do,** read from its source at the deployed version and not
tested live. It asks a signed-in user for their passkey again on request, the platform's passkey
step is configured to require a fingerprint or PIN every time, it limits a flow by group, and it
records sign-ins.

**What it can't do:** bind a specific action to the confirmation. It proves "this user was
present a moment ago". It doesn't prove "this user approved exactly this operation". So the console would have to
hold the pending action, show it, match the confirmation to it, refuse a different user, act
once, and write its own record. The action is then bound by the console's bookkeeping. A
signature doesn't bind it.

It also can't unlock the store: a fresh sign-in releases no key.

A precondition was found on the way: the console doesn't verify the sign-in token it receives
today. That's filed as an issue.

## 12. The executor, and why it's paused

The approval feature has a working gate: a passkey approval that's verified and recorded. What
it lacks is the part that acts afterwards. For root-level operations, that part is the executor.

A design check showed that nine parts would have to exist. More
important, the executor needs the unseal key to create a short-lived root token. For that, the
key would have to rest **inside the cluster**, sealed twice but recoverable by someone who reads
the right stored key and captures one hand-over. That would be the first usable form of the key
in the cluster, for a first operation that only writes a test value.

It was paused for that reason. The question behind it, where the unseal key may live, belongs to
the production mode, where a device can answer it.

**The difference from the unlock,** which also uses a double seal: the unlock needs no root
token, no token issuing and no extra component. It gives the key to the store once, at a moment
a person chose, and nothing else.

## 13. Sandbox and production

| | Sandbox | Production, "high security, compliance" mode |
|---|---|---|
| Purpose | A demonstrator that one person can run anywhere | An install that must stand up to an audit |
| Unseal key | One key. The person carries it. With the approval service, also inside a copy that a passkey seals | Out of software: a hardware module, a security chip or a key service |
| Unlock after a restart | With the approval service: one tap by an admin, after a clear warning. Without it: the bundle path | By the device, possibly with a person or several present |
| Accepted risks | Root on the node, a compromised approval service, a thin spare when passkeys sync | To be decided there, one by one |

The production mode needs more than a setting on the first page of the installer. It also needs
**checks**: the install's verification must test that each requirement holds, and the console
must show whether it still does. Otherwise the label says one thing and the system does another.

## 14. Open questions

1. Should the warning rise to *critical* after about 20 days sealed, before the sync's 30-day
   limit?
2. Which devices does the secret store support for unsealing? To be read from its source.
3. How should the approval service be hardened? Signed images with an admission check is the
   obvious first step.
4. For production: does one device suffice, or must people be present?
5. Which unlock does the sandbox take: the recorded automatic unseal at boot, or the device
   approval favoured on 2026-12-10? See
   [dmfdeploy/dmfdeploy#1130](https://github.com/dmfdeploy/dmfdeploy/issues/1130).

## 15. Words used

| Word | Meaning |
|---|---|
| Secret store | The service that holds most credentials. Here: OpenBao |
| Sealed, locked | The store runs but can't read its data |
| Unseal key | What lets the store read its data again |
| Quorum | The number of key pieces needed. On a sandbox: one |
| Bundle | The encrypted backup of the install, downloaded at the end of the install |
| Launcher | The installer program on the operator's machine |
| Approval passkey | A passkey enrolled with the approval service, separate from sign-in passkeys |
| Approval service | The small service that verifies approvals and keeps their record |
| In the clear | Readable in a program's memory |
| Double seal | The key is sealed to the service's key, then into the passkey's copy |
| Executor | The part that would act with root authority after an approval. Paused |
| Identity provider | The service that signs users in. Here: Authentik |
| Hardware security module | A device that holds keys and is built not to release them |
| TPM | A security chip on the server's mainboard |

## 16. Where the details are

- [Operator approval design](operator-approval-design.md): what the code on `main` does today.
- [Operator unseal plan](https://github.com/dmfdeploy/dmfdeploy/blob/main/docs/plans/operator-unlock-tier2-plan.md)
- [RFC for the high-security mode (Discussion 1128)](https://github.com/dmfdeploy/dmfdeploy/discussions/1128)
- [A sandbox install stays sealed after a restart (issue 1130)](https://github.com/dmfdeploy/dmfdeploy/issues/1130)
- [The console doesn't verify the ID token at sign-in (issue 1131)](https://github.com/dmfdeploy/dmfdeploy/issues/1131)
- [One walk-through for a sandbox test on a cloud node (issue 1122)](https://github.com/dmfdeploy/dmfdeploy/issues/1122)
