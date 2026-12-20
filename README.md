# libreoffice-assets

[![ShadowClaw](https://img.shields.io/badge/Github-xt--ml%2Fshadow--claw-red.svg)](https://github.com/xt-ml/shadow-claw)
[![libreoffice-assets](https://img.shields.io/badge/Github-xt--ml%2Flibreoffice--assets-green.svg)](https://github.com/xt-ml/libreoffice-assets)
[![Ask DeepWiki](https://img.shields.io/badge/DeepWiki-xt--ml%2Flibreoffice--assets-blue.svg)](https://deepwiki.com/xt-ml/libreoffice-assets)

Pinned Alpine APK assets for the ShadowClaw [LibreOffice](https://xt-ml.github.io/libreoffice/) kiosk. The initial target is Alpine `v3.25`, `aarch64`, from `main` and `community`.

[![libreoffice](https://xt-ml.github.io/libreoffice/pages/resources/assets/screenshots/libreoffice-screenshot.png)](https://xt-ml.github.io/libreoffice/)

## Generate the Pages site

Requires Node.js 24 or newer. From this repository, run:

```sh
npm test
npm run build
```

## Immutable Pages snapshots

The publishing workflow stores a verified Alpine asset bundle as a GitHub Release asset tagged from the SHA-256 of `assets.config.json`. After the snapshot is created, later Pages deployments reuse that bundle instead of fetching mutable Alpine indexes and APKs again. Changing the asset lock creates a new snapshot; the workflow verifies its package and index checksums before publishing it to Pages.

When `baseSnapshotTag` is present, the first build restores that earlier release's pinned indexes and APKs and downloads only missing pinned APKs from Alpine. It verifies all checksums before creating the new release. Those new APKs must still be available upstream for the first build.

## Generate an asset config for any package

Use the reusable Node script to resolve one or more root packages and write
their exact dependency closure into `assets.config.json`:

```sh
npm run build:config -- \
  --package libreoffice \
  --package font-noto \
  --package python3 \
  --package py3-pip
```

Repeat `--package` for every direct package in the kiosk recipe. Unversioned
names select versions from the current Alpine indexes; the generated config
pins those versions and their full dependency closure. To request specific root
versions and customize the Alpine inputs:

```sh
npm run build:config -- \
  --package libreoffice=25.8.7.3-r5 \
  --package font-noto=2026.12.01-r0 \
  --package python3=3.14.11-r0 \
  --package py3-pip=26.2.1-r1 \
  --alpine v3.25 \
  --arch aarch64 \
  --repositories main,community \
  --preinstalled musl
```

The script downloads the selected repositories' `APKINDEX.tar.gz` files,
resolves package and virtual-library dependencies, and downloads the resolved
APK archives to calculate their SHA-256 pins. It uses only Node.js built-ins,
supports Alpine `aarch64`, and does not use a container or `apk`. Use
`--preinstalled none` when the kiosk base has no packages to exclude, and
`--output <path>` to write somewhere other than `assets.config.json`.
Review the result and keep its root package versions aligned with the kiosk
recipe before publishing.

The build is plain JavaScript: it downloads and parses Alpine's
`APKINDEX.tar.gz` files, resolves the configured root packages' dependency
closure, verifies the pinned repository index hashes and APK metadata,
downloads the pinned APKs, checks their SHA-256 hashes, and writes the site to
`dist/`. It does not use a container, `apk`, `abuild`, or third-party
JavaScript dependencies.

`assets.config.json` is the lock file. It records the target release and
architecture, the preinstalled base package (`musl`), root package pins,
repository index SHA-256 pins, and each required APK's exact version,
repository, APKINDEX identity, and archive SHA-256. Refresh the lock and the
libreoffice recipe together when intentionally updating the package set. The build
fails if the resolved closure differs from the pins or an upstream index has
changed.

The cache resolver includes matching Alpine `install_if` packages and their
dependencies recursively, in addition to ordinary dependencies. These extra
cached packages are not necessarily mandatory kiosk recipe pins. The
`includeInstallIf` lock field enables this check; older locks without the field
retain their original behavior. Conditional packages triggered by additional
preinstalled packages require those packages to be listed with `--preinstalled`.

The resolver reads package names, dependencies, provided capabilities, and
provider priorities from the Alpine indexes, including dependencies crossing
from `community` into `main`. It checks dependency version constraints and
selects virtual providers by APKINDEX priority and version, rejecting
unresolved provider ties and conflict dependencies. It is intentionally not a
general replacement for apk's full solver.

The original signed indexes and APK bytes are copied without modification to:

```text
dist/alpine/v3.25/main/aarch64/
dist/alpine/v3.25/community/aarch64/
```

GitHub Actions publishes the contents of `dist/` at:

```text
https://xt-ml.github.io/libreoffice-assets/
```

This is a partial cache, not a complete Alpine mirror. ShadowClaw tries it
first for the configured Alpine/aarch64 libreoffice provisioning flow and falls
back to the existing Alpine mirrors for cache misses or service failures.

Keep Alpine's package metadata and licensing notices intact. The original
`APKINDEX` files retain upstream license fields; package sources are available
from the corresponding Alpine aports repositories.
