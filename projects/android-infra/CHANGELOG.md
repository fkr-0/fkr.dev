# Changelog

## Unreleased

- Recorded the SL101 Tegra20 Grate/EGL hardware boundary: constant-fragment and varying-only split stages pass on real GR3D, the sampler-only B8G8R8A8 layout correction is independently reviewed, and raw TEX sampling remains the promotion blocker with non-zero but incorrect pixels and no new GPU fault delta; pixman remains the desktop default and wlroots/direct-DRM qualification stays gated behind correct TEX and texture+ALU/alpha readback.
- Hardened CI/CD with pip and Gradle dependency caches, cancellation of superseded runs, machine-readable JUnit/coverage evidence, explicit APK/AAB/lint target manifests, a gated staging/production artifact-promotion workflow, and Dependabot coverage for Actions, Python, and Gradle dependencies. Promotion verifies hashes and signed-AAB evidence from a successful CI run; production additionally requires evidence from the repository default branch and the `production` GitHub environment gate.
- Hardened Phase 2 CI/E2E verification with coverage-gated integration tests, signed APK/AAB smoke artifacts, deterministic wheel/AAB and APK-payload reproducibility checks, simulated fleet registration/update/telemetry/instrumentation coverage, a local Ruff security gate plus CodeQL workflow enforcement, and immutable commit pinning for every external GitHub Action. The AAB gate now rejects `jarsigner`'s zero-exit unsigned-archive case, and deployment rollback verifies the captured pre-update `versionCode` instead of accepting package presence alone.
- Added WLAN-aware ADB discovery: `scan` now reports paired `_adb-tls-connect._tcp` services using native ADB mDNS when available and an Avahi fallback otherwise, with explicit `scan --connect-wireless` connection attempts. Wireless identity matching now uses the device's physical `ro.serialno`, so exact bindings continue to work when the ADB transport serial is an IP:port endpoint.
- Bound the production Redmi source handset from live wireless ADB as physical serial `JB9LCQPNSKKJSGJB`, model `2201117SY`, device `fleur`, product `fleur_eea` (Redmi Note 11S family), and updated the S22 migration plan around Signal, Telegram, C24, DHL, pCloud/ProperPCloud, saved-passwords, and Radicale/DAVx5 contacts/calendar cutover.
- Added a host-only Redmi→S22 migration-readiness summary that turns saved read-only preflight evidence into per-app preparation requirements, low-storage warnings, transport-rediscovery rules, a non-secret credential/recovery checklist, and explicit C24/Signal cutover blockers without contacting either device.
- Recorded the live Radicale PIM migration and conservative S22 pre-use cleanup: Samsung Calendar now receives the migrated `Redmi Primary`/yearly `Birthdays` collections through DAVx5, a Radicale VTODO `Tasks` collection and Tasks.org integration are staged, the Estate workstation uses vdirsyncer+khal+todoman, and only reviewed non-critical Samsung/Facebook/Link-to-Windows packages were disabled for user 0 while preserving stock verified boot/Knox state.
- Completed the isolated host-only SL101 artifact build: pinned Linux `v6.18.45` kernel/DTB/modules and Debian Trixie armhf rootfs now have real SHA-256 provenance, build-environment/package evidence, verified merged-/usr module binding, and signed-snapshot recovery evidence; no SL101 transport was attached and the boot wrapper remains blocked/null.
- Added a host-only SL101 RootBind build/provenance contract pinned to Linux `v6.18.45` and a dated Debian 13 armhf snapshot, with matching-module/config/hash gates and an explicitly blocked boot wrapper; Phase-3 live discovery still found no SL101 transport, so no device identity or boot-layout facts changed.
- Added fleet-role metadata and onboarding entries for both ASUS SL101 tablets and the Redmi Note 11, with deliberately ambiguous SL101 family matching until exact serial bindings are observed.
- Documented the 2026-08-22 live discovery pass: Android tooling is healthy but no target device is currently visible over ADB, fastboot, or USB, so new hardware inspection snapshots remain pending connection.
- Hardened the SL101 Linux feasibility plan with Linux 6.18+ DTS evidence, current SL101-specific U-Boot/Fusée findings, explicit TF101-only negative evidence, a Debian 13 armhf RootBind strategy, and reversible recovery gates; added a no-root-escalation read-only SL101 ADB preflight tool with focused safety tests.
- Added a layered Redmi Note 11 → Galaxy S22 migration plan plus a read-only package/inventory preflight helper that writes host-side evidence under `state/`.
- Added a read-only SecurePhone audit workflow and Home Assistant integration design/ADB PoC, with MQTT bridge architecture and explicit live-ADB/package-identity blockers.
- Fixed `bridge.yml` changelog quoting so ws-bridge collaboration metadata parses correctly.

## 0.1.1 - 2026-08-19

- Bound the physically attached Galaxy S22 to ADB serial `R5CWA1D0L3M`, model `SM-S901B`, codename `r0s`, and product `r0sxeea`.
- Added a reusable read-only tethering/thermal/radio diagnostic script with an opt-in capped-load reproduction mode.
- Documented the S22 hotspot investigation, including severe-to-critical thermal escalation, LTE quality, 2.4 GHz SoftAP details, latency isolation, and follow-up A/B experiments.

## 0.1.0 - 2026-08-19

- Initialized `android-infra` as the canonical Android fleet workspace.
- Added managed entries for S3 mini, S4 mini, Sony Xperia D5803/z3c material, and Samsung Galaxy S22 onboarding.
- Added inventory-configured ADB identity matching with serial/model/manufacturer/product/device/fingerprint globs.
- Added ADB/Fastboot discovery, read-only inspection, and timestamped snapshots.
- Added dry-run-first APK deployment.
- Moved the three inspectable staged legacy trees into `devices/`; the original `~/trunk` locations remain outside bridge policy and therefore cannot yet be verified as removed.
- Kept migrated binary/secret-bearing legacy trees out of Git while tracking normalized inventory and provenance metadata.
