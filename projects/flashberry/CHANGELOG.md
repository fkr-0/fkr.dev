# Changelog

All notable changes to Flashberry are documented here.

## [Unreleased]

### Added

- A separate non-destructive four-image authority contract so TetraSuite image planning can proceed without inventing the still-missing Flashberry removable-media target IDs.
- Native Tor in the base image with one persistent v3 SSH onion identity per image slot and automatic systemd startup forwarding the onion service to local SSH port 22.
- First-boot OpenSSH host-key generation and verification against cloned host private keys.
- Offline Tor-v3 identity generation with explicit atomic rotation, plus a bounded external SOCKS5/onion/SSH reachability acceptance probe that verifies the flashed appliance reaches an SSH-speaking endpoint without making public Tor availability a boot dependency.

### Changed

- Hardened four-target TetraSuite dispatch qualification receipts so device blockers are durably `retryable` and image/authority/policy blockers are durably `failed` instead of remaining unexplained as `planned`. Added a regression guard that identity drift immediately before execution prevents the flash runner from being invoked.
- Refreshed the machine-readable TetraSuite flash authority against the current filtered source snapshot while retaining its fail-closed blocked status because four canonical removable-media target IDs are still absent.
- Added monotonic generations to the non-destructive four-image authority: upgrades bind the immediate predecessor and preserve stable slot IDs; historical restores advance the generation and bind the exact older reviewed source/image state being restored.
- Pinned Flashberry assembler, flasher, cross-builder, WebUI, and ARM64 smoke-test container bases to immutable manifest digests; Debian tooling resolves from a reviewed dated snapshot, Alpine tooling packages and pnpm are exact-versioned, and the WebUI production Python dependency closure is locked and installed without build-time dependency resolution.

### Verification

- Focused Flashberry/WebUI, image-verifier, TetraSuite image-batch/crossover, and inherited edge integration tests pass.
- Four-target destructive planning remains refused until a reviewed four-ID authority exists; no media were flashed.

## [0.2.0] - 2026-08-27

### Added

- Local FastAPI web interface with a validated visual editor for `flashberry.yml`.
- Live YAML preview, SSH-key editing, WiFi fields, image sizing, and package selection.
- Optional APT package catalog refresh through the existing assembler container.
- Asynchronous Make-backed build pipeline with individual/full runs, SSE live logs, stage progress, cancellation, and durable build history/config snapshots.
- Private validated named configuration profiles with redacted listings, guarded activation/deletion, and traversal-safe storage.
- Image artifact management for `out/`, including raw/compressed/checksum discovery, metadata, downloads, checksum verification, and confirmation-guarded deletion.
- Safe repository-managed overlay and hook text management with explicit path policy, bounded inspection, symlink/traversal rejection, hash-guarded atomic writes, strong deletion confirmation, and no hook execution through the API.
- React/TypeScript frontend built with pnpm, Vite, Mantine, D3, and Biome, replacing the former hand-written static SPA while preserving the FastAPI contracts.
- Responsive operator overview, mobile navigation, configuration dirty-state protection, clipboard-ready validated YAML preview, improved keyboard/accessibility semantics, and labelled build/flash progress.
- Vite/Rolldown production code splitting for React, Mantine/Tabler, D3, and application chunks with strict execution ordering after browser qualification.
- Optional host-side Docker Buildx target-image bundling with repository-bounded contexts, target-platform mapping, SHA-256 manifests, and rootfs injection instead of Docker-in-chroot execution.
- Hardened the local control plane and cross-image pipeline with loopback-only publishing, Host/origin write guards, reduced WebUI container privileges, fail-closed lock/integrity-bound bundle staging, strict container-image config fields, and unsaved-configuration navigation protection.
- Optional boot Wi-Fi recovery service: retries saved NetworkManager profiles, falls back to a timestamped `lost-raspi-*` WPA access point, serves a stdlib-only HTTP/HTTPS provisioning miniapp, persists successful Wi-Fi credentials, reopens recovery on failed association or later link loss, and handles single-radio scan limitations with a pre-scan/cache strategy.
- Provider-aware rootfs acquisition with pinned Raspberry Pi OS and Debian provider manifests, Raspberry Pi 3B board metadata, provenance recording, and a fail-closed Arch Linux ARM scaffold.
- Provider-neutral first-boot networking with canonical NetworkManager station/hotspot profiles, Ethernet DHCP handling, address observation, and deterministic first-boot control.
- Exact-image verification with partition/boot-contract checks, identity/SSH/network policy inspection, source/config provenance binding, QEMU Raspberry Pi 3B boot smoke support, and a reusable verification manifest.

### Changed

- The canonical configuration model now supports provider, board, identity, multi-profile station Wi-Fi, fallback-hotspot, Wi-Fi recovery, and generic target-container settings while retaining legacy read compatibility.
- SD-card flashing now requires an explicitly selected image and preserves both release-manifest verification and the WebUI's device-identity/checksum binding; implicit newest-image selection is disabled.
- Wi-Fi recovery and normal first-boot networking are mutually exclusive controllers over one NetworkManager configuration, preventing competing station-selection loops.
- WebUI configuration writes preserve canonical provider/identity/network fields that are not directly exposed by the compatibility editor.
- Container-image examples are generic and keep project-local nested source trees outside the Flashberry release.
- `make check` retries transient assembler Docker build failures up to three times before running the test suite once.
- Shell syntax/ShellCheck release validation is scoped to tracked Flashberry scripts, so unrelated untracked nested source trees do not enter the release gate.

### Security

- WPA PSKs used for runtime NetworkManager activation are passed through mode-`0600` ephemeral `passwd-file` inputs and removed immediately after use instead of appearing in `nmcli` process arguments.
- Flashing revalidates removable-device identity, image hashes, sidecars, and verification bindings immediately before destructive writes.

### Verification

- Wi-Fi recovery unit plus real HTTP/TLS state-machine E2E coverage uses a fake NetworkManager backend and does not manipulate the development host's WLAN.
- NetworkManager CLI compatibility was checked read-only against host `nmcli` 1.58.0; the required Wi-Fi scan, connection, and `passwd-file` forms are supported.

## [0.1.0] - 2026-08-19

### Added

- A MkDocs Material documentation site covering setup, configuration, the build
  pipeline, safe flashing, hooks and overlays, troubleshooting, and releases.
- GitHub Pages deployment from `main` with the `flashberry.fkr.dev` custom
  domain embedded in the published site.
- Reproducible, pinned documentation dependencies and strict documentation
  builds in CI.

### Fixed

- `make check-host CFG=<path>` now validates binfmt requirements for the selected
  configuration instead of always deriving the architecture from
  `flashberry.yml`.

### Changed

- The README now links to the published documentation and documents the local
  documentation build command.

## [0.0.2] - 2026-07-18

### Added

- Reproducible configuration validation with explicit checks for architecture,
  users, packages, SSH keys, Wi-Fi credentials, and image settings.
- A release-quality `make check` pipeline covering shell syntax, ShellCheck,
  configuration tests, Compose validation, and whitespace errors.
- Safe support for flashing either raw `.img` or compressed `.img.zst` images.
- PARTUUID-based boot and filesystem configuration for stable device discovery.
- First-boot root partition growth that discovers the actual root block device
  and records successful completion.
- CI and a documented release checklist.

### Fixed

- `make all` now executes the complete rootfs, configuration, image, and
  compression pipeline instead of trying to assemble an absent rootfs.
- Every build stage now honors `CFG=<path>` instead of silently reading the
  repository's default YAML file.
- Wi-Fi settings are generated from the selected YAML configuration instead of
  copying unrelated checked-in credentials.
- Chroot and image mounts are reliably cleaned up after errors or interruption.
- Package names and passwords are passed without unsafe shell interpolation.
- The boot partition receives generated Raspberry Pi firmware content and a
  matching `fstab`/kernel command line.
- Debian's generic ARM64 kernel and matching initramfs are installed as
  `kernel8.img` and `initrd.img`, allowing the generated image to pass the
  Raspberry Pi firmware boot-file checks.
- Root filesystem ownership is normalized to `root:root` during bootstrap and
  image assembly, preventing an image whose `/` directory is owned by the host
  user.
- Removed an incomplete in-chroot cross-compile hook that always failed parsing.
- Completed and checksum-verified the full rootfs, configuration, image, and
  compression pipeline against a local release configuration.

### Security

- Removed deployable-looking placeholder SSH and Wi-Fi secrets from tracked
  defaults.
- Flashing rejects partitions and mounted target disks unless explicitly
  overridden.
