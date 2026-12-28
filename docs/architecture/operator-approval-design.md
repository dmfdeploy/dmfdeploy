# Operator approval design

This page describes the operator approval feature as the code on `main` has it. It is for an engineer who has not seen the feature before. When the code and this page disagree, the code is right, and this page needs a fix.

In short: an operator proves a decision with a passkey, and the passkey also opens a stored, sealed copy that holds the install's unseal key, sealed a second time to the service's key. The gate that checks the passkey is built, and it gates unsealing the secret store. The part that performs a root operation, the executor, is not built, and its build is paused. An install runs the service only when it uses the sandbox profile and sets an approval page name. The service gates no root operation yet. See [Not built](#not-built).

For a plain explanation for readers who don't read the code, see [A plain explanation of secrets, sealing and approvals](secrets-sealing-and-approvals-explained.md).

## What it protects and from whom

The feature protects the install's unseal key. With it, anyone can unseal the secret store. The scope is the sandbox lane: a short-lived demonstrator.

It stands between the keys and these parties:

- A compromised console. The console can ask for a session, but it cannot approve one.
- Someone on the network who has no enrolled passkey.
- A stolen device without the passkey's user verification.

It does not protect against root on the cluster node, a compromised workstation of the operator, or a compromised page. The next section covers the page.

## Trust assumptions

**The approval page's code receives the passkey's output and the sealed package that the copy holds. Only the service's key opens the package.** The feature is only as trustworthy as the page the service serves. Whoever controls what the approval service serves can take the output and the package, and can submit a package inside an administrator's session. The maintainers accepted this on 2026-12-08 for the sandbox, a short-lived demonstrator. It is not decided for an install that lives longer.

The page loads one same-origin module and carries no integrity attribute, so nothing in the browser pins the code to a trusted build. A strict content security policy limits where the page can load code and send data, but the same server sets that policy, so it does not authenticate the code.

Passkeys that sync:

- A passkey can sync through a person's account, so two enrolled passkeys can live in one account. The WebAuthn "backup eligibility" and "backup state" flags report this ([W3C WebAuthn Level 3, authenticator data flags](https://www.w3.org/TR/webauthn-3/#sctn-authenticator-data)). The service reads the flags ([`webauthn_data.py` line 17](https://github.com/dmfdeploy/dmf-init/blob/v0.5.1/src/dmf_init/approval/webauthn_data.py#L17)) only to refuse the impossible pair, backup state without backup eligibility ([line 40](https://github.com/dmfdeploy/dmf-init/blob/v0.5.1/src/dmf_init/approval/webauthn_data.py#L40)). It does not store them, so it does not know whether a passkey syncs.
- The advice to keep two passkeys then gives less of a spare than it looks. Losing the one account loses both. The page gives that advice ([`text.js` line 56](https://github.com/dmfdeploy/dmf-init/blob/v0.5.1/src/dmf_init/approval/page/text.js#L56)), and it warns only when fewer than two accounts are reported ([`warning.js` lines 12-16](https://github.com/dmfdeploy/dmf-init/blob/v0.5.1/src/dmf_init/approval/page/warning.js#L12-L16)).
- The page can't tell which device or account holds a passkey. The stored record has an id, a public key, a counter, a sealed copy, a label and a date, and a `claimed` group only when the person reported one ([`enroll_flow.py` lines 407-410](https://github.com/dmfdeploy/dmf-init/blob/v0.5.1/src/dmf_init/approval/enroll_flow.py#L407-L410)). The group is what the person reports ([`enroll_flow.py` line 405](https://github.com/dmfdeploy/dmf-init/blob/v0.5.1/src/dmf_init/approval/enroll_flow.py#L405)), and the page says it doesn't verify it ([`text.js` line 57](https://github.com/dmfdeploy/dmf-init/blob/v0.5.1/src/dmf_init/approval/page/text.js#L57)).
- Nothing enforces two passkeys. The service stops the removal of the last one ([`state.py` lines 159-160](https://github.com/dmfdeploy/dmf-init/blob/v0.5.1/src/dmf_init/approval/state.py#L159-L160)), and it also refuses a passkey that approves its own removal ([lines 153-154](https://github.com/dmfdeploy/dmf-init/blob/v0.5.1/src/dmf_init/approval/state.py#L153-L154)).
- Whether this is acceptable for an install that lives longer than a demonstrator is not decided. It is part of an [open point](#open-points).

Other assumptions:

- Root on the node is accepted as a risk for the sandbox lane. The page, the keys and the service meet on that node.
- The device trusts the certificate of the page's host name. A device that accepts a certificate warning trusts whoever answers on that name.
- A network policy admits the console to the internal listener, and callers also prove who they are with a token (see [Trust boundaries](#trust-boundaries)).

## What it does promise

- Stored copies are sealed. The service stores one copy for each enrolled passkey. A copy holds the sealed package. A copy is encrypted to a key pair that only the passkey's output can derive (HPKE, see [Standard parts and own code](#standard-parts-and-own-code)). The service holds the copies and the public keys, and a private key of its own that opens the inner package.
- Nothing opens without the passkey. A copy opens only with the output of the passkey that it was sealed to. The output stays with the authenticator and the page, and the page does not send it to the service. A copy that leaks without the passkey, for example from the state volume, does not give the keys.
- The service decides what was approved. The challenge that the passkey signs is the SHA-256 of a message that the service builds from its own state. The console names the catalogue entry and its parameters, and the service checks them against the catalogue. The service then builds every field itself, including the entry name, a digest of the parameters, and its own values. The verifier recomputes the message when it checks the assertion.
- A copy is released only after a verified assertion. The assertion must carry user presence and user verification, and it must match the origin and the relying party.

These promises hold while the served page is honest. They do not hold against the assumption earlier.

## The parts and how they talk

| Part | What it does | Address |
|---|---|---|
| Approval service, public listener | Serves the page's static files and nine session calls. Ends TLS 1.3 itself. Answers every refused HTTP request with the same `404`. A failed TLS handshake or a missed connection deadline ends the connection with no HTTP answer. | `https://<page host name>`, port 8443 in the pod |
| Approval service, internal listener | Takes session requests from the console and the installer. Checks a Kubernetes service-account token with a token review. | `http://approval-service-internal.dmf-approval`, port 8080 |
| Audit owner | The one writer of the hash-chained audit record. Runs in the OpenBao namespace, because it mounts the record volume. | `http://approval-audit-owner.<OpenBao namespace>.svc.cluster.local:8081` |
| Console | Starts a later enrollment, a removal, or an unseal. The answer holds a session ID, a short code, and an expiry. | Calls the internal listener over plain HTTP in the cluster |
| Approval page | Static JavaScript, no build step. Runs the passkey calls, derives the key pair, and opens and seals copies. | Calls the public listener over HTTPS, with the session ID in the request body |
| Revoker | Scans OpenBao for tokens that the executor minted and revokes the ones that have outlived their request. | Reads the audit record from a read-only mount; calls OpenBao |
| Installer | Starts the first enrollment during an install and confirms it. | Sends a small program to the node over SSH; the program calls the internal listener through a port forward |

The route to the page is a TCP route that passes the TLS stream through for the page's exact host name, so the service keeps its own certificate and key. cert-manager issues the page's certificate from the install's own certificate authority, which dmf-init creates. It does so only when that authority is imported and a page name is set. The certificate lands in a Kubernetes Secret that the service mounts, and it lasts 730 days, as long as the authority. The service reads the certificate once at start.

The service and the audit owner run on the same node, because the state volume and the record volume are node-local. The service pod runs as a non-root user with a read-only root file system and all capabilities dropped.

## The main flow

Every session is short-lived. A session lasts 600 seconds, lives in memory and is named by a random 128-bit ID. A restart of the service ends all sessions.

### First enrollment

1. The installer asks the internal listener for a first enrollment. The answer holds a link and a code.
2. The operator opens the link on a device and enters the code. The page registers a new passkey, derives a key pair from the passkey's output, and asks the service for a bind challenge.
3. The device signs the bind challenge. The page shows a fingerprint of the new key, and the person at the installer compares it.
4. The installer seals a copy to the new passkey and sends the confirmation. The service writes the audit entry first, and then updates its registry.

The installer reads the install's one unseal key, seals it to the service's key, and seals that package to the new passkey.

### Later enrollment

1. The console starts an enrollment session. The answer holds the session ID and the short code.
2. The new device runs the same register and bind steps as earlier.
3. An enrolled device opens the same link, proves itself with its passkey and gets its own copy back from the service. The page opens the copy, seals what the copy holds to the new passkey's public key, clears it, and posts the new copy.
4. The service writes the audit entry. Once the owner confirms it, the service stores the new copy in the registry. The new device asks for the result.

### Removal

The console starts a removal session. The enrolled device sees the list of enrolled passkeys and names the one to remove. Then its passkey signs, and the service verifies that assertion.

### An unseal session

The console starts an unseal session for a signed-in administrator. The administrator's passkey signs, and the page opens its copy and posts the package unread. The audit owner writes the record, and then the service opens the package and calls the secret store once. Without a record, nothing opens.

### An operation session

The service side exists. The console would ask for a session for an entry of the catalogue, the service would build the message, check the assertion and release the copy, and the page would open it and hand the keys to the executor. This flow is not complete on `main`: a request with an unknown entry or bad parameters is refused with `400`, and a valid request answers `409 executor_unavailable`. The page has no operation approval role. See [Not built](#not-built).

## Where keys and secrets live

| Item | Where | Who can read it |
|---|---|---|
| Unseal key, plain | The launcher and the env bundle; the service's memory during an unseal | The operator; the service, while it calls the store |
| Inner package | In each sealed copy; in the page's memory during a session | The page forwards it unread; only the service's key opens it |
| Service's unseal key pair | The private half in a Kubernetes Secret in the approval namespace | The service; cluster administrators |
| Copy of the keys, sealed | `registry.json` on the state volume, one per passkey | The service; root on the node. The ciphertext alone opens nothing. |
| Passkey output | Produced by the authenticator, received by the page | The page, in memory, while it works |
| Passkey private key | In the authenticator | No one |
| Page TLS key | A Kubernetes Secret, mounted read-only with mode 0440 | The service pod; cluster administrators |
| Service-account tokens | Projected into the pod with a fixed audience and a bounded lifetime | The pod that holds them |
| Audit record | The record volume, written by the audit owner | The revoker, read-only |

## Trust boundaries

1. **Browser to service.** TLS 1.3, ended in the service. The device must trust the certificate for the page's host name.
2. **Page code to the keys.** The page code is inside the passkey's origin and sees the output and the sealed package. This is the trust assumption earlier.
3. **Console to the internal listener.** A service-account token, checked by a token review for one exact user name and the audience `approval-service`, before the body is read. The transport is plain HTTP inside the cluster.
4. **Installer to the internal listener.** A second identity, `approval-installer`. The listener refuses the console's token on the installer's calls, and the installer's token on the console's.
5. **Service to the audit owner.** A token projected for the audience `approval-audit-owner`, over plain HTTP inside the cluster. The owner is the one writer of the record.
6. **Installer to the node.** SSH, with passwordless `sudo kubectl` on the node. The token for the call is created on the node and does not leave the program.
7. **The gate and the action.** The service decides which operation was approved. The executor must act on that and nothing more. This boundary cannot be checked until the executor exists.
8. **Page name and the ingress.** In the local-CA lane, no certificate and no route other than the approval service's own covers the page's name. The default certificate lists each service name and has no wildcard ([names](https://github.com/dmfdeploy/dmf-infra/blob/9576bcc/k3s-lab-bootstrap/roles/base/cert-manager/defaults/main.yml#L130)). An assert refuses a wildcard or the page's name in that list ([assert](https://github.com/dmfdeploy/dmf-infra/blob/9576bcc/k3s-lab-bootstrap/roles/base/cert-manager/tasks/main.yml#L397-L407)). The landing route matches the apex host ([route](https://github.com/dmfdeploy/dmf-infra/blob/9576bcc/k3s-lab-bootstrap/roles/stack/operator/landing-page/tasks/main.yml#L281)).

## Standard parts and own code

| Need | Standard part | Own code, and why |
|---|---|---|
| Passkeys | The WebAuthn specification and the `cryptography` package for ES256 signatures | The verifier and its CBOR reader are own code. They stay after a comparison with two maintained libraries ([details below](#why-the-passkey-verifier-stays-own-code)). |
| Sealed copies | HPKE base mode (RFC 9180) with DHKEM(X25519, HKDF-SHA256), HKDF-SHA256, AES-256-GCM. The key derives from the output by RFC 9180 `DeriveKeyPair`. | Own implementation of the standard in two places: `hpke.js` on WebCrypto, and `copy_seal.py` on `cryptography`. The inner package uses the library's HPKE (`inner_seal.py`). The page is plain JavaScript modules with no build step. For the same inputs, the Python code gives the same bytes as the page. |
| Transport | TLS 1.3 from the Python standard library; a pass-through route in the ingress | None |
| Caller identity | The Kubernetes TokenReview API with a projected, audience-bound token | None |
| Servers | `http.server` from the Python standard library | Three small servers (public, internal, audit owner). The image installs only `cryptography` and PyYAML, so it has no web framework. |
| Rate limits | None | Own limits on calls that name no live session, and the uniform `404` for every refused HTTP request |
| Audit record | SHA-256 | Own hash chain with segments and a retention anchor |
| Catalogue | YAML, read with PyYAML | Own reader, which refuses the whole catalogue on any error |
| Token revoker | The OpenBao HTTP API | Own script, standard library only, that reads the audit record |

### Why the passkey verifier stays own code

On 2026-12-10 the project compared the verifier with two maintained libraries, py_webauthn 3.0.1 and fido2 2.3.0.

- Probes. The verifier refuses a set of malformed inputs. py_webauthn accepted 20 of 26 of them, and fido2 accepted 17 of 29. Both accepted reserved flag bits, attested data on an assertion, and a key off the curve. py_webauthn ignores `crossOrigin` and `topOrigin`.
- Trial swap. The project swapped the verifier for fido2 behind the same interface and left the tests unchanged. Of the 310 tests that passed then, 28 failed and 33 no longer ran, because the reader they test was gone. 13 of the failures accepted input that the verifier refuses, among them a `crossOrigin` of `0` or `null` and a `topOrigin` of `null`. The swap removed 167 source lines net. An estimate that adds the missing checks puts the saving at about 145 of 500 lines. Nearly every own check would stay, beside a second parser of the same bytes.
- Fair to the libraries. The gaps are stricter checks, and no exploit was shown. An own parser also has no outside maintainers.
- Look again when a maintained library covers most of these checks itself.

## Accepted risks

- Certificate renewal needs a restart. The service reads the page certificate and key once at start. After a renewal, an operator restarts the service. This is accepted until certificate pick-up without a restart is built.
- A served page that is not honest can take the passkey's output and the sealed package, and can submit a package inside an administrator's session. See [Trust assumptions](#trust-assumptions).
- Root on the node. Accepted for the sandbox lane.

## Known limits

- The audit record has no checkpoint outside its volume. The retention anchor sits in the same directory as the record, and the verifier trusts it. A party who can rewrite the record volume can rewrite the chain and the anchor together, and the verifier does not notice. The check covers this repository's code and the deployment role. A control outside them is not ruled out.
- The page performs no operation approval yet. The page's roles are first enrollment, enrollment on a new device, approval of an enrollment, removal, and unsealing the store.
- The signature counter does not protect most credentials. The service stores a new credential with counter 0, and the verifier skips the counter check for a stored 0. A cloned authenticator would not trip it.
- Plain HTTP inside the cluster. The console and the service send bearer tokens over plain HTTP. Network policies limit who can reach the listeners. They do not hide traffic from a party on the path.
- Lanes with a public certificate keep a wildcard (`cert_manager_dns_names` in the init wizard of dmf-env, `bin/init-wizard.sh` lines 1489-1491). They don't deploy the page. Before the page is offered there, the same rule must hold: no certificate and no route other than the service's own covers its name.
- A lost registry can't take a new first passkey while the record's newest transaction survives intact, because the audit owner refuses version 0 after any transaction ([`decide`](https://github.com/dmfdeploy/dmf-init/blob/v0.5.1/src/dmf_init/audit/once.py#L42-L58)). The service then offers a first enrollment that can never commit, until the registry is restored. The record has no checkpoint outside its volume ([the first limit](#known-limits)), and the verifier accepts an intact prefix of the chain ([`verify`](https://github.com/dmfdeploy/dmf-init/blob/v0.5.1/src/dmf_init/audit/verify.py#L54-L91)), so a record cut back to before its first transaction, or the loss of both volumes, gives a fresh install. Anyone who can write both volumes can do this, such as root on the node or a cluster administrator, and storage loss can do it with no attacker.
- The service does not check that the key a new passkey binds comes from the passkey's PRF output, because that output isn't signed ([verifier](https://github.com/dmfdeploy/dmf-init/blob/v0.5.1/src/dmf_init/approval/webauthn_verify.py#L10-L11)). The page refuses to go on without it ([page](https://github.com/dmfdeploy/dmf-init/blob/v0.5.1/src/dmf_init/approval/page/newdevice.js#L54)), so only a client other than the page can bind a key it holds itself. A later approval still needs a signed assertion by an enrolled passkey.
- The page's connection limit counts per client address as the proxy sees it ([limit](https://github.com/dmfdeploy/dmf-infra/blob/9576bccdc8f94e88bea3d7e12caaca53f4ca1db1/k3s-lab-bootstrap/roles/stack/operator/approval-service/templates/exposure.yml.j2#L41-L48)). Whether the real path keeps the client's address isn't checked.
- The approval service's copy of the secret store's CA is a ConfigMap that is written only when the approval-service play runs, and the service loads the CA once, when it starts. When the store's CA changes and its serving certificate is reissued, the unseal can answer "unknown" until the approval-service play runs again, the mounted copy has updated (this can take about a minute), and the service then restarts. Nothing does either on its own. An unchanged serving certificate keeps working.
- The store's certificate names only the default store namespace, so the unseal works with an overridden store namespace only when the certificate's names are overridden to match.

## Not built

**The executor build is paused.** On 2026-12-10 the operator paused it. A design check showed that approved root operations would place a usable unseal key in the cluster. Nothing of the executor is built until the operator says so. Where this page calls the executor planned or next, read it as paused.

- The executor. It generates the root token, makes a scoped token, performs the catalogue entry, and revokes the root token. The service has no setting that starts an operation session. A request with an unknown entry or bad parameters is refused with `400` first. A valid operation request answers `409 executor_unavailable`. In dmf-infra, the executor is an OpenBao role and a policy with no workload.
- Certificate pick-up without a restart.
- Operation approval in the page.

Since dmfdeploy/dmf-infra#246, an install deploys the service in its last stage only when it uses the sandbox profile and sets an approval page name. Other installs don't deploy it.

## Open points

These points are questions the code does not settle.

- A device must trust the install's certificate authority before it trusts the page. The code does not show how a device gets that authority. How does it?
- Which control, if any, should keep a second copy of the audit record's latest hash outside the record volume?
- How should an approved root operation run without placing a usable unseal key in the cluster? The executor stays paused until this is answered.
- What decides that the sandbox trust assumption holds for an install that lives longer than a demonstrator, including passkeys that sync through one account (see [Trust assumptions](#trust-assumptions))?

## History

The build plan that produced this feature, at its last commit before it was cut down, is [the operator approval build plan](https://github.com/dmfdeploy/dmfdeploy/blob/8697e863ca19a4b68bde6465a2e53cc08f55c2b1/docs/plans/operator-unlock-wp5-wp9-build-plan.md).
