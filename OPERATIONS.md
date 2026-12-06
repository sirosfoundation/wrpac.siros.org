# Operating wrpac.siros.org

How this registrar is set up and run, as of 2026-12-05. The generic runbooks
are in [wrpac-ca-workflows](https://github.com/sirosfoundation/wrpac-ca-workflows/tree/main/docs);
this file records the choices made for this instance.

## Components

| Part | Where | Notes |
|---|---|---|
| Registry (this repo) | `sirosfoundation/wrpac.siros.org` | one `clients/<id>.yaml` + `<id>.csr` per relying party; merging a PR is the registration decision |
| State | [`sirosfoundation/wrpac.siros.org-state`](https://github.com/sirosfoundation/wrpac.siros.org-state) | written only by the CA through its deploy key; serves the site via GitHub Pages |
| Workflows | `sirosfoundation/wrpac-ca-workflows` `@main` | `plan` (GitHub-hosted), `bootstrap`, `apply`, `revoke`, `publish`, `trust-lists` (self-hosted signer) |
| Tools | `siros-wrpac-tool` v0.4.2, `tsl-tool` (g119612) | pinned by version and SHA-256 in wrpac-ca-workflows |
| Signer | host `alice`, runner `alice-wrpac-siros-org` (labels `signer`, `wrpac-siros-org`) | instance user, udev rule and runner set up by `scripts/host-setup.sh`; PKCS#11 config at `/etc/signers/wrpac-siros-org/yubihsm_pkcs11.conf`, USB direct |
| HSM | YubiHSM 2, serial 0036799649, firmware 2.4.1 | assignment recorded in `trust-lists` |
| Approvals | Environment `ca`, required reviewers `@sirosfoundation/wrpac-siros-org-registrars`, protected branches only | every signing job waits for a registrar |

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

All in domain 1.

| ID | Label | Type | Capabilities |
|---|---|---|---|
| 0x0002 | admin | auth key | ceremony only; the factory key 0x0001 is deleted |
| 0x0300 | `wrpac-wrap` | wrap key (AES-256) | export/import wrapped; loaded from known material so a standby can hold the same key |
| 0x0301 | `wrpac-ca` | EC P-256 | `sign-ecdsa`, `exportable-under-wrap`: signs WRPACs and the CRL |
| 0x0302 | `wrpac-registrar` | EC P-256 | `sign-ecdsa`, `exportable-under-wrap`: signs WRPRCs and the status list |
| 0x0303 | `wrpac-lists` | EC P-256 | `sign-ecdsa`, `exportable-under-wrap`: signs the trust lists; certificate `trust-lists/signer.pem` |
| 0x0310 | ops | auth key | `sign-ecdsa`, `get-log-entries`: the only key the workflows use |

Options: `force-audit` on, `command-audit` on for `sign-ecdsa` (0x56). The
device stops once its 62-entry audit log is full and unread.
`scripts/hsm-audit-drain.sh` reads the log before each tool command and
appends it to the instance's audit directory on the signer host. One tool
command can therefore sign at most 62 times.

## Secrets

| Secret | Kept |
|---|---|
| ops PIN (auth key ID + password) | Environment `ca` secret `YUBIHSM_PIN` only |
| state deploy key | Environment `ca` secret |
| admin password, wrap key material | offline, held by the registrar team |
| wrapped key backups (`wrpac-ca.wrapped`, `wrpac-registrar.wrapped`, `wrpac-lists.wrapped`) and public keys | offline, with the wrap key material |

No PIN or key is ever written to either repository.

## Running it

- **Registration.** Pull request to `clients/`; `plan` comments what would be
  issued; a registrar reviews and merges; `apply` runs after a registrar
  approves the `ca` deployment and comments with the certificate links.
  A spec change reissues both certificates and revokes the old ones;
  `revoked: true` withdraws.
- **Revocation outside a spec change.** Run `revoke` by hand with the client
  id and an RFC 5280 reason.
- **Revocation data.** The CRL and the status list are valid for 168 h.
  `publish` re-signs them every second day (03:17 UTC), and each run needs a
  registrar to approve the `ca` deployment. Missing approvals for a week lets
  them expire; relying parties that check revocation then refuse every
  certificate.
- **Trust lists.** `trust-lists` signs both lists on a push to
  `trust-lists/`, and every Monday (03:41 UTC); each run needs a registrar to
  approve the `ca` deployment. The lists are valid for 180 days. The run
  refuses to sign when an entity's `cert.pem` is not the deployment's
  `ca.pem` or `registrar.pem`, or when `signer.pem` is not the certificate of
  key 0x0303.
- **Tool upgrades.** Bump the version and both SHA-256 sums in
  wrpac-ca-workflows; this repo follows `@main`.

## Recovery

The standby is a second YubiHSM 2 set up as in
[hsm-ceremony.md](https://github.com/sirosfoundation/wrpac-ca-workflows/blob/main/docs/hsm-ceremony.md#on-the-standby):
`put wrapkey` with the offline wrap key material, then `put wrapped` for both
keys. Then repeat the host setup for the new serial and record the assignment
in `trust-lists`. The certificates and register stay valid: the key material
is the same.
