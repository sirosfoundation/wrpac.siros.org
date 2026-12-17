# Operating wrpac.siros.org

How this registrar is set up and run, as of 2026-12-05. The generic runbooks
are in [wrpac-ca-workflows](https://github.com/sirosfoundation/wrpac-ca-workflows/tree/main/docs);
this file records the choices made for this instance.

## Components

| Part | Where | Notes |
|---|---|---|
| Registry (this repo) | `sirosfoundation/wrpac.siros.org` | one `clients/<id>.yaml` + `<id>.csr` per relying party; merging a PR is the registration decision |
| State | [`sirosfoundation/wrpac.siros.org-state`](https://github.com/sirosfoundation/wrpac.siros.org-state) | written only by the CA through its deploy key; serves the site via GitHub Pages |
| Workflows | `sirosfoundation/wrpac-ca-workflows` `@main` | `plan` (GitHub-hosted), `apply`, `publish`, `trust-lists` (self-hosted signer); `bootstrap` and `revoke` have no caller here, so nothing signs without a merged change |
| Tools | `siros-wrpac-tool` v0.4.3, `tsl-tool` (g119612) v0.8.7 | pinned by version and SHA-256 in wrpac-ca-workflows; trust lists signed by g119612's shared `trust-lists` workflow |
| Signer | host `alice`, runner `alice-wrpac-siros-org` (labels `signer`, `wrpac-siros-org`) | instance user, udev rule and runner set up by `scripts/host-setup.sh`; PKCS#11 config at `/etc/signers/wrpac-siros-org/yubihsm_pkcs11.conf`, USB direct |
| HSM | YubiHSM 2, serial 0036799649, firmware 2.4.1 | assignment recorded in `trust-lists` |
| Approvals | Ruleset on `main`: one approving review, approval of the last push, review by the code owners (`@sirosfoundation/wrpac-siros-org-registrars`). Environment `ca`: no reviewers, protected branches only | the merged pull request is the only gate; signing jobs start without a further approval |
| Trust lists | Environment `trust-lists`, protected branches only, no reviewers | signs unattended: its auth key reaches only the trust-list key |

Published at <https://wrpac.siros.org/>: `crl.der`, `status-list.jwt`,
`register.json`, and under `/trust-lists/` the TS 119 602 lists built by
tsl-tool from this repository's `trust-lists/`: `siros-wrpac-providers`
(Annex F, names `ca.pem`) and `siros-wrprc-providers` (Annex G, names
`registrar.pem`), each as `.json`, `.json.jws` and `.xml`, with the signer
certificate `signer.pem`.
The state repository's `scripts/build-site.py` builds the site from the
register on every push, in the layout of trust.siros.org. The per-party URLs
are listed in the [README](README.md). The build fails if a party's
`wrpac.pem` is not the certificate the register records as current.

## Keys on the HSM

EC P-384. The CA and registrar keys are in domain 1, the trust-list key in
domain 2; each auth key reaches one domain.

| ID | Label | Type | Capabilities |
|---|---|---|---|
| 0x0002 | admin | auth key | ceremony only; the factory key 0x0001 is deleted |
| 0x0400 | `wrpac-siros-org-wrap` | wrap key (AES-256), domains 1 and 2 | export/import wrapped; loaded from known material so a standby can hold the same key |
| 0x0301 | `wrpac-ca` | EC P-384, domain 1 | `sign-ecdsa`, `exportable-under-wrap`: signs WRPACs and the CRL |
| 0x0302 | `wrpac-registrar` | EC P-384, domain 1 | `sign-ecdsa`, `exportable-under-wrap`: signs WRPRCs and the status list |
| 0x0303 | `wrpac-lists` | EC P-384, domain 2 | `sign-ecdsa`, `exportable-under-wrap`: signs the trust lists; certificate `trust-lists/signer.pem` |
| 0x0310 | ops | auth key, domain 1 | `sign-ecdsa`, `get-log-entries`: the CA workflows' key (environment `ca`) |
| 0x0320 | lists | auth key, domain 2 | `sign-ecdsa`, `get-log-entries`: the trust-lists workflow's key (environment `trust-lists`) |

Options: `force-audit` on, `command-audit` on for `sign-ecdsa` (0x56). The
device stops once its 62-entry audit log is full and unread.
`scripts/hsm-audit-drain.sh` reads the log before each tool command and
appends it to the instance's audit directory on the signer host. One tool
command can therefore sign at most 62 times.

## Secrets

| Secret | Kept |
|---|---|
| ops PIN (auth key ID + password) | Environment `ca` secret `YUBIHSM_PIN` only |
| lists PIN (auth key ID + password) | Environment `trust-lists` secret `PKCS11_PIN` only |
| state deploy keys | one per environment (`ca`, `trust-lists`), each its own deploy key on the state repository |
| admin password, wrap key material | offline, held by the registrar team |
| wrapped key backups (`wrpac-ca.wrapped`, `wrpac-registrar.wrapped`, `wrpac-lists.wrapped`) and public keys | offline, with the wrap key material |

No PIN or key is ever written to either repository.

## Running it

- **Registration.** Pull request to `clients/`; `plan` comments what would be
  issued; a registrar reviews and merges; `apply` runs on the merge and
  comments with the certificate links.
  A spec change reissues both certificates and revokes the old ones;
  `revoked: true` withdraws.
- **Revocation.** Set `revoked: true` and `revocation_reason` in the spec by
  pull request; `apply` revokes and republishes on the merge. To add an
  out-of-band path again, add a `revoke` caller by pull request.
- **Revocation data.** The CRL and the status list are valid for 168 h.
  `publish` re-signs them every second day (03:17 UTC) without approval. A
  week of failed runs lets them expire; relying parties that check revocation
  then refuse every certificate, which is what the heartbeat monitor is for.
- **Trust lists.** `trust-lists` signs both lists on a push to
  `trust-lists/`, and every Monday (03:41 UTC), without approval. The lists
  are valid for 180 days and their sequence numbers continue from the
  published ones. The run refuses to sign when a list names anything but the
  site's `ca.pem` or `registrar.pem`, or when `signer.pem` is not the
  certificate of key 0x0303. A GitHub-hosted job then commits the lists to
  the state repository.
- **Tool upgrades.** Bump the version and both SHA-256 sums in
  wrpac-ca-workflows; this repo follows `@main`.

## Recovery

The standby is a second YubiHSM 2 set up as in
[hsm-ceremony.md](https://github.com/sirosfoundation/wrpac-ca-workflows/blob/main/docs/hsm-ceremony.md#on-the-standby):
`put wrapkey` with the offline wrap key material, then `put wrapped` for both
keys. Then repeat the host setup for the new serial and record the assignment
in `trust-lists`. The certificates and register stay valid: the key material
is the same.
