# fount-cloud

The Tinfoil config for Fount Cloud's production coordinator enclave, container `coordinator`
(`https://coordinator.fount.containers.tinfoil.dev`). Each release here is measured and attested
by Tinfoil, and each one at or above the Cloud vaults' `EDGE_MIN_TAG` gets the wrapping key that
opens every worker:

- Desktop's broker opens the client channel only to an enclave whose attestation names a release
  of this repository (fount-broker `internal/policy/cloud.go`, `CoordinatorRepo`);
- prod fount-infra's proxy trusts a job's credential only if a `job-signing` key such an enclave
  attested signed it;
- runner enclaves built from
  [fount-cloud-runner-prod](https://github.com/fount-labs/fount-cloud-runner-prod) take jobs only
  over a link from it (their `FOUNT_COORDINATOR_REPO`);
- the Cloud vault pair ([fount-cloud-vault](https://github.com/fount-labs/fount-cloud-vault))
  hands the keyset and the backup bucket's credentials only to it (their `EDGE_REPO`).

`fount-labs/fount-cloud-coordinator` stays the test repo for good: its releases have the test API
and the dev wrapping key, and attested releases can't be withdrawn.

**Draft.** Every value not known yet is a `TODO(G)`, and the release check refuses a tag while
any is left. The runbook is fount `docs/features/fount-fleet/g-production-runbook.md`.

The enclave runs two images, pinned by digest in `tinfoil-config.yml`:

- **coordinator**: `fount-coordinator`, from
  [fount-broker](https://github.com/fount-labs/fount-broker)'s release workflow. It queues jobs and
  sends each to a runner over a link both ends attest, signs each job's credential with its
  attested `job-signing` key, serves the client channel on its attested `fount-client` key, and
  takes the wrapping key over its attested `transfer` key.
- **forwarder**: the [fount-mail-edge](https://github.com/fount-labs/fount-mail-edge) image in
  `egress-forward` mode, a TCP relay to the backup bucket. It holds no secret and can't read what
  it relays.

## Every flag, against the test coordinator

The test coordinator is `fount-labs/fount-cloud-coordinator` at `f5bb29b` (v0.8.10, fount-broker
v0.10.8), container `coordinator-a`.

| Flag / setting | Test | Here | Why |
|---|---|---|---|
| `--dir /state` | yes | kept | The state on the encrypted disk. |
| `--runners-dial-in` | yes | kept | A coordinator's measured allowlist can't name a runner that may be stopped (one unresolvable name fails the whole list), so runners dial in on `/fount-link`. |
| `--runners 1` | yes | kept | One pool runner, `runner-pool`. Team runners come on top. |
| `--slots 8` | 16 | 8 | Matches the prod runner's `fount-supervisor --max-jobs 8` (4 cores / 16 GB, fount `m4-cloud-runners.md` §5.2). |
| `--account-jobs 4` | yes | 12 in dev | Half the pool's 8 slots, so one account can't fill the runner. |
| `--runner-min-tag v0.1.0` | no | **added** | The oldest `fount-cloud-runner-prod` release a runner may run, so rolling the runner back past it takes no jobs. |
| `--wrapping-key dev` | yes | **dropped**, `vault` | Dev makes the key at boot on the volume; vault mode holds the Cloud pair's key in memory only and refuses `--test-api`. |
| `--vaults`, `--vault-repo` | no | **added** | `cloud-vault-a`/`-b`, checked against `fount-labs/fount-cloud-vault`. |
| `--keyset-commitment` | no | **added**, `TODO(G)` | The vaults' `KEYSET_COMMITMENT`, step 4.4. |
| `--coordinator-authority-key` | no | **added**, `TODO(G)` | The vaults' `GENERATION_AUTHORITY_KEY`, step 4.7. Required for backups and for `--mail` in vault mode. |
| `--counter-states` | no | **added** | Counter version 2. Both Cloud vaults are made from a v2 image, so it's on from the first release (runbook, "Ship order" 4). |
| `--test-api` | yes | **dropped** | The bearer-token route to workers. Test data only; vault mode refuses it. |
| `--listen 127.0.0.1:8790` | yes | **dropped** | The dev API's address, used only with `--wrapping-key dev`. |
| `--client-listen 0.0.0.0:8792` | yes | kept | The one port the shim reaches. |
| `--client-audience` | `https://coordinator-a…` | `https://coordinator.fount.containers.tinfoil.dev` | Worker grants must name this origin. |
| `--cloud-credentials-only` | yes | kept | Hour-long Cloud credentials only, so a revoked device or a lapsed account is out within the hour. |
| `--team-runner-stage` | `dev` | `prod` | Team runners are `runner-prod-tm-<24 hex>`, which prod fount-infra's team-runner Lambda names and its admin key is scoped to. |
| `--mail` | yes | kept | Workers' mail from the edge, under this boot's generation. |
| `--mail-edge-host`, `--mail-edge-repo` | the dev edge, `fount-mail-edge-dev` | `edge.fount.containers.tinfoil.dev`, `fount-labs/fount-mail-edge` | The prod edge. These are the defaults; named so the measured config says so. |
| `--mail-generation-authority env:FOUNT_MAIL_GENERATION_AUTHORITY` | yes | **dropped** | The dev seed standing in for the vault pair; it works only with `--wrapping-key dev`. Here generations come from the vaults. |
| `--volume state` | yes | kept | The coordinator opens the disk itself; here the key derives from the wrapping key, not the dev seed. |
| `--mail-entitlements` | dev `v5yqocwk2b` | prod `ux3n2ri979`, `TODO(G)` | Prod fount-infra's ApiUrl (fount-infra `docs/internal/signing-key-trust-anchor.md`). Prod fount-infra is old (blocker 7); confirm after step 6. |
| `--team-billing` | dev `v5yqocwk2b` | prod `ux3n2ri979`, `TODO(G)` | As above. |
| `--backup-bucket`, `--backup-region`, `--backup-forwarder` | no | **added** | `fount-coordinator-backup-063207099341`, `us-east-1`, `forwarder:9001` (fount-broker `docs/backups.md`, "Infrastructure checklist"). Credentials from the vault; `$AWS_*` is refused in vault mode. |
| `--backup-interval`, `--backup-retention` | no | defaults | 5 minutes, 30 days. 30 + the bucket's 45 noncurrent days = 75, under `MaxRestoreAge` (80). |
| `--backup-delete-mail` | no | not set | The edge keeps mail; a restore can replay it. |
| `--job-config` | yes | kept, same | DeepSeek V4.1 Flash, `scriptsApproved: true` (confined scripts run without approval). |
| `--restore`, `--restore-dry-run` | no | not set | Only in the restore-drill releases of step 10. |
| `FOUNT_RUNNER_REPO` | `fount-labs/fount-cloud-runner` | `fount-labs/fount-cloud-runner-prod` | The test runner pins the test coordinator and the dev proxy. |
| `FOUNT_ACCOUNT_KEYS` | dev signing key | prod signing key | fount-infra `keys/fount-signing-public-key-prod.der`, base64 (checked byte for byte, 2026-11-24). Step 6 checks KMS still matches. |
| Secret `FOUNT_TEST_API_TOKEN` | yes | **dropped** | No test API. |
| Secret `FOUNT_MAIL_GENERATION_AUTHORITY` | yes | **dropped** | No dev seed. |
| Secret `FOUNT_CONTROL_TOKEN` | org secret | kept, **repository** secret | See "Secrets". |
| Attested key `transfer` (x25519) | no | **added** | The vaults seal the keyset and S3 credentials to it. |
| Networks `internal`, `storage` | no | **added** | The forwarder's path to S3 (an allowlist reaches S3 about 1 time in 30). |
| Allowlist | edge, dev fount-infra | both vaults, edge, prod fount-infra | Every name must resolve at deploy, so the vaults and the edge run first. |
| Container `forwarder` | no | **added** | Edge v0.14.0's image (prod's), `egress-forward`, `EGRESS_ROUTES` to the bucket. |
| Shim `/v0/*` | yes | **dropped** | The test API. Step 9's check: `/v0/` answers 404. |
| Shim `/control/backup` | no | **added** | fount-broker v0.8.6's `GET /control/backup`, used by step 10. Behind the control token. |
| Coordinator image | v0.10.8 `sha256:2d239c02…` | the same | `TODO(G)`: repin to the broker release carrying the prod policy pins (fount-broker `prod/cloud-origin`) so it and Desktop's broker share a tag. |
| `cvm-version`, `cpus`, `memory`, healthcheck | 0.14.19, 4, 16384 | same | |

## Secrets

One: `FOUNT_CONTROL_TOKEN`, the team-runner Lambda's bearer token for `/control/*`, from Secrets
Manager `fount/coordinator-control-token-prod`. Make it a **repository** secret of this repo
(dashboard: Containers → Repositories → this repo → Repository secrets). Tinfoil doesn't let an
organization secret and a repository secret share a name, and the test coordinator's
`FOUNT_CONTROL_TOKEN` is an organization secret today, so move that one to a repository secret of
`fount-cloud-coordinator` first (runbook step 1). Otherwise this coordinator gets the dev token.

Nothing else is a secret. The wrapping key, the bucket's credentials and the generation
certificate come from the vaults over the attested pull.

## The disk

Created by hand on the coordinator's host, attached as `state`, never in this file:
`tinfoil volume create coordinator-state --size <TODO(G)> --host <host>`. `tinfoil container
deploy --tag X --volume …` checks the mounts against the container's *saved* tag, not `X`, so
create or deploy the tag first, then stop, `tinfoil volume attach coordinator-state coordinator
--as state`, and deploy again (runbook step 9).

## Releasing

Pin the image digest on `main`, then an org admin pushes a `v*` tag; **Tinfoil Release** checks
the tag is on `main` and no `PLACEHOLDER` or `TODO(G)` is left, measures, attests and publishes,
and marks the release latest so Tinfoil witnesses it. Only org admins can create `v*` tags, and
none can be moved or deleted (`docs/RULESETS.md`). `v0.1.0` is the vaults' `EDGE_MIN_TAG`.

**The tag push is the approval:** any release here at or above `EDGE_MIN_TAG` gets the wrapping
key, which opens every worker. Review each config diff as a key release.

**Every upgrade moves the generation:** the new boot fences the old one at the vaults and the
edge. The volume is persistent, so there is no blue/green: stop, deploy the new tag, check
`/status`.
