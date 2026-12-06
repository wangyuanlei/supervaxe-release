# Supervaxe — Release Mirror (GitHub)

This repository hosts **build artifacts only** (no source code) for Supervaxe, the self-hosted AI customer
service system. Installation and upgrade packages are published as **Release assets**, downloadable at
`releases/download/<tag>/<file-name>`.

- Primary channel (mainland China): Gitee mirror `wangyuanlei2/supervexa-release`
- Mirror channel (international / backup): this repository's Releases

## Licensing

- Supervaxe is licensed per machine: each deployment generates a unique machine code on first start,
  and a matching `license.key` must be issued for that machine code.
- Without a valid license the software runs in free mode (H5 channel only, single administrator).
  This is expected behavior, not a fault.
- Binary artifacts are public for convenient download. Commercial use requires a purchased license.
  Do not redistribute license files.

## Verification

Every package ships with a matching `.sha256` file:

```bash
sha256sum -c supervaxe-v<version>-linux-x86_64.tar.gz.sha256
```

The built-in upgrade client also verifies the official signature-protected checksum before installing, so a
tampered mirror copy is rejected.

## Install and upgrade

See the documentation center on the official website: installation guide (extract, `./supervaxe init`,
claim a license, `./supervaxe.sh start`) and containerized deployment (Docker Compose for the full stack).
