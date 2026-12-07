# PsiTransfer for TerraMaster TOS

Offline-prepared dual-architecture materials for `linux/amd64` and `linux/arm64`.

- Upstream: https://github.com/psi-4ward/psitransfer
- Image: `niniyas/psitransfer:commit-04420c1`
- Container port: 8080
- Persistent data: `./app-data:/data`
- Security: set `PSITRANSFER_UPLOAD_PASS` through the platform secret/environment mechanism before exposing uploads outside a trusted network; no privileged mode, host network, or Docker Socket is used.
- Real NAS evidence: `publish/extra100-psitransfer-runtime-20261203.json`
- Submission status: offline_only_not_submitted
- App IDs: `psitransfer-extra-tnas`, `psitransfer-extra-tnas-arm64`
- Package version: `1.0.1`
