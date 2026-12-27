# Android Infrastructure

`android-infra` is the canonical workspace for managing a heterogeneous set of Android clients and their software: ROMs, stock firmware, recoveries/TWRP, APKs, boot/vendor images, inspection snapshots, deployment procedures, device health, instrumentation tests, and local telemetry.

## Current fleet

| Device ID | Canonical path | Evidence/state |
|---|---|---|
| `s3mini` | `devices/s3mini` | migrated staged legacy tree; mixed golden / GT-I8190 / GT-I8200-era material requires exact-device audit |
| `s4mini` | `devices/s4mini` | migrated staged legacy tree; serrano3gxx material present, exact variant still to verify |
| `xperia-sony` | `devices/xperia-sony` | migrated staged D5803 / z3c tree with Sony flashing toolchains |
| `s22` | `devices/s22` | Samsung Galaxy S22 onboarding; exact regional model/codename/serial learned from attached handset |

The bridge still rejects direct access to `~/trunk`, so although an inspectable `devices-trunks/` staging tree was available and has now been moved into `devices/`, this project cannot yet verify that the original three `~/trunk/...` paths were removed. That verification remains explicit rather than assumed.

## Layout

```text
android-infra/
├── devices/                    # canonical per-device local trees
├── inventory/
│   ├── devices.toml            # stable device identities/lifecycle
│   ├── adb-identities.toml     # declarative ADB recognition rules
│   └── artifacts.toml          # ROM/firmware/recovery/app provenance
├── artifacts/                  # local binary cache; ignored by Git
├── state/                      # generated inspections; ignored by Git
├── src/android_infra/          # fleet CLI
├── tests/
└── docs/
```

## Setup

```sh
python -m venv .venv
. .venv/bin/activate
pip install -e .
```

For the complete Phase 2 verification path, install the pinned developer tools and provide the Android build prerequisites (JDK 17, Android SDK platform 35, build-tools 34.0.0, and platform-tools):

```sh
pip install -e ".[dev]"
bash scripts/ci-verify.sh lint
bash scripts/ci-verify.sh security
bash scripts/ci-verify.sh test
ANDROID_INFRA_REPRO_CHECK=1 bash scripts/ci-verify.sh build
```

The Android smoke application under `tests/fixtures/android-smoke-app/` pins Gradle 8.9 with a wrapper checksum and Android Gradle Plugin 8.7.3. It is deliberately tiny: its purpose is to prove that a clean checkout can compile, lint, sign, package, and verify both APK and AAB outputs without coupling this infrastructure repository to a product application. The fixture's release variant uses the disposable Android debug signing key **only for CI integration proof**; production application signing remains explicit through `android-infra deploy --keystore ...` and environment-backed passwords.

`GRADLE_USER_HOME` defaults to ignored repository state during CI verification. This avoids inheriting broken or root-owned entries from a developer's global Gradle cache.

The Python wheel is installable tooling, while `inventory/` and device trees remain workspace-owned operational data. An installed `android-infra` command locates the checkout from the current directory (including nested paths) or from an explicit `ANDROID_INFRA_ROOT=/path/to/android-infra`. CI installs the built wheel into a fresh virtual environment and exercises `inventory` plus `fleet-plan`, so a reproducible-but-unusable wheel now fails the build gate.

## Device recognition through ADB

`inventory/adb-identities.toml` is the source of truth. A rule can match any combination of serial, manufacturer, model, product, Android device name, and build fingerprint using case-insensitive shell globs. All configured fields in a rule must match; more specific rules score higher.

```toml
[[identities]]
id = "s22-primary"
device_id = "s22"
serial_glob = "R3..."
priority = 1000
```

Use a model/family rule for initial discovery and add a serial rule once a physical handset has been attached:

```sh
# Read-only: report active ADB/Fastboot transports plus paired Wireless Debugging
# services. Native ADB mDNS is preferred; Avahi is used as a fallback.
android-infra scan

# Explicitly connect to already-paired _adb-tls-connect services before scanning.
# This does not perform the phone-side pairing step.
android-infra scan --connect-wireless

android-infra identify
android-infra identify --serial SERIAL
```

`scan` annotates each ADB client with its managed device ID when a rule resolves unambiguously. Wireless ADB endpoints are ephemeral IP:port transport serials, so identity matching reads `ro.serialno` and applies exact physical-serial rules where available. `wireless_adb.active_transports` shows currently authorized WLAN transports, while `connect_attempts[].connected` reflects the actual ADB response rather than trusting `adb connect`'s exit code alone.

## Inspection and deployment

```sh
android-infra doctor
android-infra inventory
android-infra fleet-plan
android-infra scan
android-infra discover
android-infra identify
android-infra inspect --serial SERIAL
android-infra inspect --serial SERIAL --packages
android-infra snapshot s22 --serial SERIAL

# Legacy single-APK installer: dry-run first
android-infra deploy-apk s22 ./app.apk --serial SERIAL
android-infra deploy-apk s22 ./app.apk --serial SERIAL --execute
```

## End-to-end physical-device tooling

The fleet control path is local-only and ADB-native:

```text
USB / paired Wireless ADB
          |
          v
  discover + health
          |
          v
 build -> sign/verify -> rollback capture -> install -> pm verify
          |
          v
 Android instrumentation -> JUnit XML + failure screenshot/logcat
          |
          v
 health/logcat monitor -> devices.json + JSONL + Prometheus textfile
```

`discover` produces structured inventory/health for both USB and network ADB transports, including battery, thermal state, Wi-Fi, `/data` utilization, bounded probe status, and the managed device ID resolved through `inventory/adb-identities.toml`.

```sh
# Read-only. Wireless Debugging connections are attempted only when explicitly requested.
android-infra discover
android-infra discover --connect-wireless
```

The new deployment command is dry-run-first and supports an existing APK or a Gradle application project. Debug and release are ordinary variant names; an existing Gradle signature is verified, or `apksigner` can apply an explicit keystore without placing passwords on the command line.

```sh
# Plan a debug build and rollout to the one live transport identified as s22.
android-infra deploy --project /path/to/android-app --variant debug --device-id s22

# Execute only after reviewing the plan.
android-infra deploy --project /path/to/android-app --variant debug --device-id s22 --execute

# Release signing: passwords are read by apksigner from environment variables.
export ANDROID_KEYSTORE_PASSWORD='...'
android-infra deploy \
  --project /path/to/android-app \
  --variant release \
  --keystore /secure/path/release.jks \
  --key-alias release \
  --device-id s22 \
  --execute
```

Before the first install, the deployment captures the currently installed package APK set (including split APKs) under ignored `state/deployments/`. After install it verifies the package with `pm path`/`dumpsys package`. A failed partial rollout restores the captured APK set by default, and when a prior `versionCode` was captured the rollback is accepted only if that version is restored. The emitted rollback manifest can also be replayed explicitly:

```sh
android-infra rollback state/deployments/20260911T000000Z/rollback.json
android-infra rollback state/deployments/20260911T000000Z/rollback.json --execute
```

Instrumentation runs directly against selected physical devices and emits one JUnit XML file per transport. A failing run additionally captures a PNG screenshot and a bounded logcat tail.

```sh
android-infra test \
  --test-package dev.example.app.test \
  --device-id s22

android-infra test \
  --test-package dev.example.app.test \
  --test-class 'dev.example.SmokeTest#opensHome' \
  --device-id s22 \
  --execute
```

Monitoring writes an atomic latest-state JSON document for dashboards, append-only JSONL history, and Prometheus textfile metrics. Point `--prometheus` at a local node-exporter textfile collector directory when that collector is in use; no network/cloud service is required.

```sh
# One sample for a local dashboard/feed consumer.
android-infra monitor --iterations 1

# Continuous local feed until interrupted.
android-infra monitor --iterations 0 --interval 5
```

Generated deployment/test/telemetry state remains under ignored `state/`. See [docs/e2e-tooling.md](docs/e2e-tooling.md) for the full operational contract, prerequisites, artifact layout, thresholds, and rollback behavior.

Host-side acceptance (including a real read-only health/telemetry probe when an authorized device is available) is available as:

```sh
bash scripts/e2e-smoke.sh
bash scripts/e2e-smoke.sh --require-device   # fail if no authorized device is present
```

CI uses the same repository gates exposed by `bridge.yml`: `lint`, `test`, and `build`. The build gate honors `ANDROID_SDK_ROOT`/`ANDROID_HOME` and also discovers the standard `$HOME/Android/Sdk`, `/opt/android-sdk`, and `/usr/lib/android-sdk` layouts for local Linux verification. The test gate enforces at least 60% branch-aware package coverage. The build gate emits a Python wheel plus signed smoke APK/AAB evidence under ignored `state/ci-dist/`, installs the wheel into a clean virtual environment and exercises the installed CLI against the workspace inventory, verifies the APK with `apksigner`, requires positive signed-AAB evidence from `jarsigner` (rather than trusting its zero exit status for an unsigned archive), and runs Android lint with warnings-as-errors. Builds normalize Python archive timestamps with `SOURCE_DATE_EPOCH` (defaulting to the checkout HEAD timestamp). With `ANDROID_INFRA_REPRO_CHECK=1`, CI rebuilds the wheel and Android fixture and requires a byte-for-byte wheel/AAB match plus an identical APK ZIP-payload fingerprint. The canonical local gate also runs Ruff security rules over production Python and scripts with narrowly documented exclusions for the argv-based transport model, PATH-resolved host tools, and the keystore-password environment-variable-name false positive. GitHub Actions additionally runs CodeQL security analysis, uploads the build/coverage evidence, and pins every external action to a full immutable commit SHA with a human-readable release comment. CI caches pip downloads and the runner Gradle cache, cancels superseded branch runs, and emits `state/ci-dist/test-results/junit.xml`, `coverage.xml`, `coverage.json`, and a text coverage summary alongside the signed build artifacts. `state/ci-dist/android/targets.json` records the release APK, release AAB, and Android lint tasks that constitute the repository's complete Android build target set.

Artifact promotion is deliberately separate from build verification. Run the **Deploy promotion** workflow with a successful CI run ID and choose `staging` or `production`. The workflow downloads that run's immutable evidence, revalidates SHA-256 manifests and signed-AAB evidence, and creates a self-describing promotion bundle. The `staging` and `production` jobs bind to GitHub Environments of the same names; configure required reviewers or other protection rules in repository settings. Production promotion also fails unless the source CI run came from the repository default branch. This repository does not contain a Play Store/distribution credential or endpoint, so the deployment boundary is the verified promotion bundle rather than an implicit external publish.

Dependabot checks GitHub Actions, Python build/dev dependencies, and the Gradle smoke fixture weekly. External Actions remain commit-SHA pinned even when Dependabot proposes upgrades.

`android-deck` is currently a Termux/Ansible workstation-provisioning companion rather than a Gradle APK application. It can use this repository's fleet discovery/monitoring and ADB targeting, while APK build/deploy commands target an actual Gradle Android application or an existing APK.

Flashing is deliberately not generalized yet. The existing clients span old Samsung and Sony workflows with different bootloader protocols and packaging. Per-device flash backends should be added only after exact hardware identity, partition layout, unlock state, and legacy scripts are audited.

## SL101 Linux project

SL101 kernel, Nura userspace, Grate/Mesa, browser and hardware qualification work now lives in [sl101_linux](../sl101_linux/README.md), the existing [GitHub project](https://github.com/fkr-0/sl101_linux). This repository retains Android fleet identity and infrastructure integration. Existing local SL101 paths are compatibility links; new development belongs in that project. NuraLoumi remains a separate repository.

## Prepared legacy/edge fleet gates

`inventory/fleet-profiles.toml` groups the three legacy phones, the two SL101 tablets, and the Eee PC 901 without pretending their physical capabilities have already been observed. `android-infra fleet-plan` resolves those profiles against the canonical device/host inventory and shows the activation gate for each group.

For an attached legacy phone, `scripts/legacy-phone-preflight.py --serial SERIAL` captures only read-only ADB properties/services needed to judge Home Assistant/stereo, SecurePhone, and LAN-camera roles. For an SL101, continue to use `scripts/sl101-preflight.py`; a generic `Eee Pad Transformer` model string is accepted as cosmetic only when lower-level device/product/fingerprint evidence independently contains SL101 identity.

The non-Android Eee PC is kept in `inventory/hosts.toml`. `eeepc901-pxe/` is a checksum-pinned Debian 12 Bookworm i386 PXE bootstrap and `scripts/eeepc901-boot-prep.py plan|verify` exposes its safety contract. The tooling never changes DHCP/TFTP configuration or an Eee PC disk automatically.

## Legacy payload policy

Migrated device trees can contain multi-gigabyte ROM/firmware images, nested historical repositories, backups, or secrets. Those raw trees are local and ignored by Git. Normalize useful facts and hashes into `inventory/`, and promote reusable deployment/inspection code into `src/` or tracked project scripts rather than committing opaque device dumps.
