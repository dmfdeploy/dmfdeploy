---
name: dmf-init-manage-playbook
description: Use dmf-init to restore a DMF sandbox env from a /tmp backup and iterate on ONE playbook via the Manage API (restore → rerun-playbook → stream), without a full from-scratch bootstrap. For agents working on a single playbook/role (e.g. an Authentik blueprint, a vertical-security play) who need to re-apply and verify against the live env. Covers launch, restore, the repo-checkout-advance gotcha, streaming, source-of-truth verification, and teardown. Env slug rotates; current sandbox id under /tmp/dmf-init-montest.
type: operational-procedure
scope: live-env
owner: operator
review_by: '2027-01-14'
---

# DMF-init: restore-from-backup + manage playbook runs

**Scope:** the **local sandbox** lifecycle, where `dmf-init` runs as a localhost
process (not a container) and an env was bootstrapped by the e2e harness under a
tmpfs-style data root in `/tmp`. This is the path an agent uses to **re-apply and
verify ONE playbook** against an existing env without paying for a full
`reset → bootstrap` (~55 min). Two transports exist:

- **Mode A — dmf-init Manage API (this skill's focus).** When the env's on-disk
  state is gone/stale, or you specifically want the sanctioned `dmf-init` path:
  launch dmf-init, **restore from the dual-remote `/tmp` backup**, **fetch the
  repositories**, then drive `rerun-playbook` over HTTP.
- **Mode B — direct `run-playbook.sh`.** When the env was *just* bootstrapped and
  its state is live on disk under `/tmp/dmf-init-montest` (e.g. straight after an e2e run),
  you can skip the restore and call the wrapper directly (see §7). Same repo
  rules and verification apply.

The canonical reference is `dmf-init/test/e2e/` (the harness drives the very same
`/api/...` endpoints) and `dmf-init/src/dmf_init/main.py` (route definitions).

---

## 🛑 §0 Secrets discipline (read first)

Same hard rules as `dmf-cluster-access` / `dmf-openbao-unseal`. Specific to this flow:

1. **The restore passphrase is a secret.** Put it in a **payload file**, never in
   `curl` argv (`ps`-readable). For the fixed sandbox operator the passphrase is the
   known test fixture `montest-test-pass` (already tracked in
   `dmf-init/test/e2e/profile.montest.env`) — for any non-sandbox env treat it as a
   real secret and source it out-of-band.
2. **Never `cat` the env's secret material** — `…/envs/<env>/openbao-keys.json`,
   `…/runs/<env>/age/keys.txt`, the decrypted bundle. Reference the *paths*; let the
   tooling read them.
3. The dmf-init **launch token** is printed to the app log; it's loopback + single-use
   and fine to use within the session, but don't paste it anywhere persistent.
4. Treat any session that restored an env as holding live credentials for that env;
   rotate per the cluster-access rules if it was a real (non-sandbox) env.

---

## 1. Orientation — the moving parts

| Thing | Sandbox default | Notes |
|---|---|---|
| Data root | `/tmp/dmf-init-montest` | `DMF_DATA_ROOT`. Holds `envs/<env>/`, `runs/<env>/`, `repos/`. |
| Repo source | `/tmp/dmf-init-reposrc` | `DMF_REPO_BASE_URL=file://…`. **Symlinks to your working clones** (`…/dmf-infra.git -> ~/repos/dmfdeploy/dmf-infra/.git`). |
| Backups | `/tmp/backups/a`, `/tmp/backups/b` | Dual-remote. Artifacts: `backups/dmf-backup-<env>-<UTCstamp>.tar.age`. |
| Bind port | `8091` | `DMF_BIND_PORT`. Loopback only. |
| Operator | `montest-op` / `montest@dmf.test` | Passphrase `montest-test-pass`. |
| Env id | rotates (`xxxx-xxxx`) | Discover with `ls /tmp/dmf-init-montest/envs/` and `limactl list` (VM `dmf-sandbox`). |
| Age key | `…/runs/<env>/age/keys.txt` | NOT the sops default — for any `SOPS_AGE_KEY_FILE` use this. |
| Cluster SSH | `"$USER"@<vm-ip>` | guest user = your `$USER`; key `…/envs/<env>/ssh/sandbox-node.key`; `sudo k3s kubectl …`. |

These sandbox paths come from `dmf-init/test/e2e/profile.montest.env`. Don't hard-code
the env id — read it.

> **Commit before you run.** Fetched repos clone from **committed** `.git` only, and
> the reposrc symlinks point at your working clone. An uncommitted fix is invisible
> to every fetch/bootstrap. Commit on `main` first (push is the operator's call).

---

## 2. Find the backup and discover the env

```bash
ls /tmp/dmf-init-montest/envs/                       # the env id(s)
ls -lt /tmp/backups/a/backups/                       # newest dmf-backup-<env>-*.tar.age
limactl list | grep dmf-sandbox                      # VM up? note nothing else
```

Pick the **newest** `dmf-backup-<env>-<stamp>.tar.age`. It exists in both
`/tmp/backups/a` and `/tmp/backups/b` (dual-remote).

---

## 3. Launch dmf-init (loopback :8091)

```bash
cd ~/repos/dmfdeploy/dmf-init
DMF_DATA_ROOT=/tmp/dmf-init-montest \
DMF_REPO_BASE_URL=file:///tmp/dmf-init-reposrc \
DMF_BIND_PORT=8091 \
DMF_SESSION_TTL_SECONDS=14400 \
uv run python -m dmf_init.main >/tmp/dmf-init-manage.log 2>&1 &
```

Wait for health and grab the **launch token**:

```bash
until curl -fsS -m2 http://127.0.0.1:8091/healthz >/dev/null 2>&1; do sleep 1; done
TOKEN=$(sed -n 's/^launch token: //p' /tmp/dmf-init-manage.log | head -1); echo "$TOKEN"
```

Establish a session cookie:

```bash
COOKIE=/tmp/dmf-init-manage.cookies; rm -f "$COOKIE"
curl -fsS -L -c "$COOKIE" "http://127.0.0.1:8091/?token=${TOKEN}" >/dev/null
```

If the session expires, send the running process `SIGHUP` (`pkill -HUP -f dmf_init.main`).
It prints a new launch token to the log without a restart. Take the last
`launch token:` line from the log and repeat the cookie step.

---

## 4. Restore the env from the /tmp backup

Restore is a multipart upload of the backup artifact. The `file` field carries the
artifact and the `passphrase` field carries the passphrase. Put the passphrase in a
**private temporary file** (keeps it out of argv), read it into the field with `<`,
and remove the file after the upload:

```bash
ENV=<env-id>                          # from STATUS.local.md; never hard-code one
ARTIFACT=dmf-backup-${ENV}-<stamp>.tar.age
PASSFILE=$(mktemp)                    # mode 0600, unpredictable name
printf '%s' 'montest-test-pass' > "$PASSFILE"

curl -sS -b "$COOKIE" \
  -F "file=@/tmp/backups/a/backups/${ARTIFACT}" \
  -F "passphrase=<${PASSFILE}" \
  http://127.0.0.1:8091/api/manage/restore | tee /tmp/restore.json
rm -f "$PASSFILE"
```

Success looks like `{"session_id":"…","env_id":"<env>","profile":"…","schema_version":…,
"checkpoint":N,"repos":[…],"age_key_path":"…","answers_file_path":"…","render_dir":"…",
"verified":true}`. **Capture the session id**:

```bash
SID=$(python3 -c 'import json;print(json.load(open("/tmp/restore.json"))["session_id"])')
```

> The restore deletes and re-creates `envs/<env>/` and `runs/<env>/`, and writes
> `runs/<env>/age/keys.txt` and the answers file. It does **not** clone or check
> out any repository. The `repos` array in the response lists the repositories and
> SHAs that the backup recorded; it is information only. Fetch the repositories
> (§5) before you run `doctor` or an action.

(Optional, after the repository fetch in §5) prove the env is healthy without changing
anything. `doctor` streams like any run:

```bash
RID=$(curl -sS -b "$COOKIE" -H 'content-type: application/json' -d "{\"session_id\":\"$SID\"}" \
  http://127.0.0.1:8091/api/manage/doctor | python3 -c 'import json,sys;print(json.load(sys.stdin)["run_id"])')
curl -sS -N -b "$COOKIE" "http://127.0.0.1:8091/api/bootstrap/stream/$RID"
```

---

## 5. Fetch the repositories

Restore leaves `/tmp/dmf-init-montest/repos` as it was. `doctor` stops with "repos must be
fetched first" when `repos/dmf-env` is missing, and `rerun-playbook` and
`upgrade-in-place` return `409` when the `dmf-infra` checkout lacks a capability that
dmf-init needs. Fetch the repositories with the session cookie:

```bash
curl -sS -b "$COOKIE" -H 'content-type: application/json' \
  -d '{"refs":{"dmf-infra":"main"}}' \
  http://127.0.0.1:8091/api/repos/fetch
```

- The body fields `base_url`, `username`, `password` and `refs` are all optional.
  Without `base_url`, dmf-init uses `DMF_REPO_BASE_URL`.
- dmf-init clones `dmf-env`, `dmf-infra`, `dmf-runbooks`, `dmf-cms`, `dmf-media` and
  `dmf-promsd` with `git clone --depth 1 --branch <ref>`. A ref is a branch or tag
  name, `main` by default. A commit SHA does not work as a ref.
- When all six checkouts already exist, dmf-init reuses them as they are and does
  not clone again, so a ref in the request is not applied. §6 covers moving them to
  your commit.
- When any of the six is missing, dmf-init removes and clones them again at the
  requested refs, one repo at a time. A failed clone can leave a partial set. These
  checkouts are shared by every env.
- The fetch returns `409` while any run or Manage action is active. It also returns
  `409` when the `dmf-infra` checkout, reused or newly cloned, lacks a capability
  that dmf-init needs.

### Concurrent runs

There is no lock step. `POST /api/manage/action/start` (and `doctor`) returns `409`
with "an operation is already in progress for this env" while another run is active
for the env. Wait for that run to finish, then start yours.

`POST /api/manage/restore` does **not** check for an active run. It deletes and
replaces `envs/<env>/` and `runs/<env>/`, so a restore during a run for the same
env can break that run. Before you restore, confirm that no run is active, and
serialize restores and runs yourself.

---

## 6. ⚠️ Advance the repo checkout to YOUR commit (the #1 gotcha)

Restore doesn't touch the repositories, and §5 reuses checkouts that already exist, so
the checkout can lag behind *your* work. `rerun-playbook` uses the checkout **as-is**,
so point it at your commit. The reposrc symlinks to your working clone, so a committed
change is fetchable. To start from a clean checkout, stop any active run, delete
`/tmp/dmf-init-montest/repos`, and repeat §5. Otherwise advance the checkout by hand:

```bash
REPO=dmf-infra                                   # the repo your playbook lives in
WORK_SHA=$(git -C ~/repos/dmfdeploy/$REPO rev-parse HEAD)   # your committed fix on main
git -C /tmp/dmf-init-montest/repos/$REPO fetch origin
git -C /tmp/dmf-init-montest/repos/$REPO checkout "$WORK_SHA"
# sanity: confirm your change is in the checked-out file
grep -n '<something unique to your change>' \
  /tmp/dmf-init-montest/repos/$REPO/k3s-lab-bootstrap/.../your-file
```

The checkouts are shallow (`--depth 1`). If the commit is not in the fetched history,
use the delete-and-fetch route above. If the checkout refuses due to a dirty tracked file, inspect the diff first; if it's a
redundant edit already present in your target commit, `git checkout -- <file>` then retry.

---

## 7. Run the playbook

`params.playbook` is **relative to `/tmp/dmf-init-montest/repos`**. Allowed actions:
`rerun-playbook | upgrade-in-place | teardown`.

```bash
PB="dmf-infra/k3s-lab-bootstrap/playbooks/vertical-security/110-authentik.yml"
RID=$(curl -sS -b "$COOKIE" -H 'content-type: application/json' \
  -d "{\"session_id\":\"$SID\",\"action\":\"rerun-playbook\",\"params\":{\"playbook\":\"$PB\"}}" \
  http://127.0.0.1:8091/api/manage/action/start | python3 -c 'import json,sys;print(json.load(sys.stdin)["run_id"])')

# stream NDJSON to a file and watch the recap
curl -sS -N -b "$COOKIE" "http://127.0.0.1:8091/api/bootstrap/stream/$RID" > /tmp/run.ndjson
grep -E 'PLAY RECAP|ok=[0-9]+.*changed|failed=[1-9]|step_complete|"event":"(complete|error)"' /tmp/run.ndjson | tail
```

**Mode B (no restore, live on-disk env)** — same playbook, direct wrapper:

```bash
cd ~/repos/dmfdeploy/dmf-env
DMF_DATA_ROOT=/tmp/dmf-init-montest \
SOPS_AGE_KEY_FILE=/tmp/dmf-init-montest/runs/$ENV/age/keys.txt \
RUNBOOK_TIMEOUT=5400 \
bin/run-playbook.sh "$ENV" /tmp/dmf-init-montest/repos/$PB
```

---

## 8. Verify at the source of truth (NOT the playbook recap)

A green `PLAY RECAP` only means Ansible's tasks ran — it does **not** prove the app
reconciled (see Authentik gotchas below). Check the actual cluster state. Example for
an Authentik blueprint change via `ak shell`:

```bash
KEY=/tmp/dmf-init-montest/envs/$ENV/ssh/sandbox-node.key
cat > /tmp/q.py <<'PY'
from authentik.flows.models import FlowStageBinding, Flow
f = Flow.objects.get(slug="dmf-bootstrap-passkey-enrollment")
for b in FlowStageBinding.objects.filter(target=f).order_by("order"):
    print(b.order, type(b.stage).__name__, b.stage.name)
PY
cat /tmp/q.py | ssh -i "$KEY" -o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null \
  "$USER"@<vm-ip> "sudo k3s kubectl -n authentik exec -i deploy/authentik-server -- ak shell" \
  | grep -vE 'Warning: Permanently'
```

For a passkey-flow change you can also drive Authentik's flow-executor API to see the
first stage component (`*.dmf.test` resolves to the VM via the LAN wildcard, no
`/etc/hosts` edit): seed the session at `/if/flow/<slug>/?itoken=…`, then
`GET /api/v3/flows/executor/<slug>/?query=itoken%3D<itoken>` with `-L` and a cookie jar.

---

## 9. Teardown

```bash
curl -sS -X DELETE -b "$COOKIE" \
  http://127.0.0.1:8091/api/manage/sessions/$SID      # ends the manage session and wipes its secrets
pkill -f 'dmf_init.main'                            # stop the loopback server
limactl list | grep dmf-sandbox                     # leave the VM RUNNING (it's the live env)
```

Leave the Lima env VM up; only stop the dmf-init process.

---

## Gotchas (all observed live)

- **Commit-on-`main` or it's invisible.** Reposrc clones committed state only.
- **Restore does not check out repositories** → fetch them (§5), then do §6 so the
  checkout holds your change.
- **Authentik blueprints don't prune.** Removing a stage/binding from the YAML leaves
  the object in the DB; add `state: absent` tombstones to delete on existing envs
  (no-op on fresh).
- **Authentik ConfigMap propagation race (~60s).** The blueprint mounts via the
  `authentik-blueprints` ConfigMap; the playbook updates the CM then triggers an
  apply *before* kubelet refreshes the pod's mounted file, so the **first** post-change
  run reconciles stale content. Run the playbook **twice** (or wait ~60s). The 2nd run
  typically shows fewer `changed=` (the delta landed).
- **Setting `pending_user` from a policy** needs `request.context["flow_plan"].context[...]`,
  not `request.context[...]` (the policy context is a copy). Same memory note.
- **Don't `--keep`-leak processes.** The e2e cleanup trap kills helper PIDs (dmf-init,
  ssh-agent, tunnels) but never the VM; if you launched dmf-init yourself, `pkill` it (§9).
- **env id rotates** — re-read it every session; never hard-code last session's slug.
