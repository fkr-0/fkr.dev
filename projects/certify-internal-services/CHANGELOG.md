# Changelog

All notable changes to this project are documented here.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and the project follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.6.2] - 2026-08-02

### Added

- One canonical `scripts/release-gate.sh` used by the operator wrapper,
  Makefile, Workspace Bridge, CI, and the tag-triggered release workflow.
- `scripts/package-smoke.sh`, which inspects wheel and source-distribution
  contents, forces application imports from the built wheel outside the source
  checkout, and exercises schema migration and expected CLI failure paths.
- Release-contract regression tests covering workflow drift, lockfile-version
  disagreement, direct version-source preparation, and strict release SemVer.

### Changed

- Tagged releases now run the same formatting, linting, typing, test, security,
  package, provider-template, image, and hardened-container checks as local and
  branch CI before a GitHub release can be created.
- Release preparation now updates the installed-version regression test before
  regenerating `uv.lock`.
- Package builds clear the generated `dist/` directory first so stale artifacts
  cannot be uploaded beside the active release.

### Fixed

- CI and tagged releases can no longer silently omit newly added release gates
  such as provider-template validation or built-artifact smoke tests.
- Release metadata validation now detects disagreement in `uv.lock`,
  `tests/test_package.py`, gate executability, and all local/CI/release entrypoint
  wiring.

### Compatibility

- Runtime behavior and configuration schema remain unchanged at schema `2`;
  upgrading from `0.6.1` requires no configuration migration.
- Existing `./scripts/certify check` and `make check` commands retain their
  interfaces and now delegate to the canonical gate.

### Known limitations

- The package smoke test installs application code from the wheel while reusing
  the already frozen project dependency environment; dependency integrity is
  enforced separately by `uv sync --frozen` and the security audit.
- The tag workflow publishes Python distributions and a GitHub release, but it
  does not publish the locally verified container image to a registry.
- Real ACME DNS-01, disposable SSH transport, and real TLS-consumer integration
  remain part of the later stability contract.

## [0.6.1] - 2026-08-02

### Added

- Source and resulting SHA-256 receipts for configuration migration previews
  and writes.
- A cross-process advisory lock for project-owned configuration writes and
  fault-injection coverage across backup, replacement, and directory-sync
  publication boundaries.
- Executable release validation for every known provider template using Docker
  Compose and `systemd-analyze`, with sentinel credentials proving that values
  are never rendered.

### Changed

- Health JSON, validation output, and the TUI now distinguish the schema
  persisted on disk from the effective in-memory schema and explicitly report
  whether migration is required.
- Expected configuration and provider-template CLI failures now exit with a
  concise operator message instead of an uncaught Python traceback.

### Fixed

- `config-migrate --write` now reports whether a write actually occurred rather
  than deriving its receipt from a potentially stale preview.
- A migration refuses to overwrite a configuration changed after planning,
  including changes made while the pre-migration backup is being created.
- A failure after active-file replacement but before directory synchronization
  restores the exact previous configuration bytes and mode.

### Compatibility

- Configuration schema remains version `2`; upgrading from `0.6.0` requires no
  configuration migration.
- Existing health and schema JSON fields remain available; persisted/effective
  schema and digest fields are additive.

### Known limitations

- The advisory write lock coordinates project-owned TUI, CLI, import, restore,
  and migration writes. External editors remain outside that lock, but digest
  comparison prevents a planned migration from silently overwriting their edits.
- Real ACME DNS-01, disposable SSH transport, and real TLS-consumer integration
  remain part of the later stability contract.

## [0.6.0] - 2026-08-02

### Added

- Explicit configuration schema version `2` with a deterministic migration
  registry, idempotent migration plans, and fail-closed rejection of future
  schemas.
- `config-schema` and preview-first `config-migrate` CLI/wrapper operations;
  `--write` creates a backup and atomically persists the migrated document.
- Secret-free provider credential templates for environment files, Docker
  Compose overrides, and systemd drop-ins.

### Changed

- Unversioned and explicit schema-1 configurations load as the backward-compatible
  legacy model in memory, while new and migrated documents serialize schema `2`.
- Health, doctor, validation output, and the TUI expose the active configuration
  schema and warn when a legacy document should be migrated.
- The provider-template command accepts `env`, `compose`, and `systemd` formats.

### Security

- Provider deployment templates contain variable names and required-value
  interpolation only; they never read or render credential values.
- Configuration loading rejects non-integer, invalid, and newer-than-supported
  schema markers before model validation or runtime reconciliation.

### Compatibility

- Unversioned and explicit schema-1 configurations remain readable and retain
  the legacy implicit `default` profile behavior.
- Configuration loading never rewrites a file implicitly; migration remains an
  explicit preview-first operator action.
- Existing `provider-template` calls retain the environment-file format as the
  default when `--template-format` is omitted.

### Known limitations

- Schema 2 currently formalizes the additive 0.5 configuration model; it does
  not remove the legacy top-level `domain_root` and `acme` compatibility fields.
- Generated systemd output is a credential-wiring drop-in, not a complete native
  service unit or secret materialization backend.
- Real ACME DNS-01, disposable SSH transport, and real TLS consumer integration
  remain required for the later 1.0 stability contract.

## [0.5.0] - 2026-08-02

### Added

- Transactional whole-bundle deployment for local copy, SCP, and rsync targets.
  Every artifact is staged before one publication step; rollback material is
  retained until optional consumer reload and health commands succeed.
- Validated shell-free reload and health hooks with bounded timeouts and
  automatic restoration of the previous certificate generation on failure.
- Backward-compatible certificate profiles supporting multiple domain roots,
  apex/wildcard selection, explicit SANs, and per-target profile routing.
- Target aliases, validated upstream DNS resolvers, split-zone forwarding, and
  optional dnsmasq DNSSEC mode.
- Per-target TLS connect host, port, SNI, warning window, expected DNS names,
  optional CA roots, and trust verification.
- Bounded structured reconciliation, issuance, DNS, deployment, rollback, and
  completion events with shared correlation IDs.
- Prometheus text metrics for local health, dnsmasq, reconciliation timing,
  retained event states, and local/remote certificate lifetime.
- TUI event history and target editing for profiles, aliases, TLS probes,
  consumer reload commands, and consumer health commands.
- Count, age, and total-size configuration-backup retention with protected
  snapshots exempt from automatic deletion.
- Protected backup labels, unified active-versus-backup diffs, and a TUI/CLI
  rollback browser for protecting, inspecting, unprotecting, and restoring snapshots.
- Read-only discovery of installed `acme.sh` DNS hooks, provider/profile mapping,
  known credential contracts, and secret-free environment templates.
- An opt-in cached HTTP endpoint for `/metrics` and `/healthz`; it binds only to
  loopback by default and opens no socket unless a port is configured.
- Automatic image rollback in `scripts/certify update` when the rebuilt service
  fails health or doctor verification.

### Changed

- Certificate issuance and diagnostics operate per effective certificate
  profile while legacy `domain_root` and `acme` configuration remains the
  implicit `default` profile.
- Remote deployment artifacts for one target must use one SSH host so a complete
  target generation can be switched and rolled back transactionally.
- Health and doctor output now include certificate profiles, retained events,
  profile-specific ACME state, trust roots, and consumer-hook readiness.
- Image updates retain the previously healthy image under a stable rollback tag
  and verify a restored service after a failed update.

### Fixed

- Deployment publication failures can no longer leave a consumer with mixed
  certificate generations.
- Consumer health failures restore and reload the previous generation before
  the reconciliation is reported as failed.
- Commit-cleanup residue no longer misreports an already active and verified
  generation as a failed deployment.
- Profile-specific ACME home directories are created before service startup.
- Protected backup metadata is cleaned when referenced snapshots disappear.

### Security

- Consumer commands are represented as validated argv arrays and never passed
  through a local shell.
- Remote transaction scripts quote every validated path and execute through one
  bounded SSH operation after all artifacts have been staged.
- Metrics HTTP parsing bounds request lines, header sizes/counts, and read time;
  provider discovery inspects hook filenames without executing provider scripts.

### Compatibility

- Existing `domain_root`, `acme`, and single-target configurations remain valid;
  they map to the implicit `default` certificate profile.
- The metrics HTTP endpoint remains disabled unless an operator configures a
  listen port, and it binds to loopback by default.
- Remote transactional deployment now requires all artifact destinations for a
  target to resolve to the same SSH host.

### Known limitations

- The release matrix uses deterministic transport fault injection but does not
  include a disposable real SSH server or a real nginx/HAProxy reload container.
- Configuration profiles are additive and backward compatible, but an explicit
  persisted schema-version and migration framework is planned for a later release.
- OpenTelemetry export, alert examples, and cancellable/retryable TUI job control
  remain roadmap items.

## [0.4.1] - 2026-07-26

### Added

- A prioritized roadmap covering transactional deployment, consumer reload and
  health hooks, richer certificate/DNS models, observability, secret backends,
  platform packaging, integration testing, and the `1.0.0` stability contract.
- Cryptographic certificate-bundle validation before publication, including
  private-key matching, full-chain ordering, CA parsing, and required apex and
  wildcard subject alternative names.

### Changed

- SSH configuration is restricted to canonical `Name=value` entries from a
  conservative operational allowlist instead of relying on a bypassable denylist.
- Synchronous configuration callbacks run in worker threads so a blocking
  extension cannot stall the supervisor event loop.
- Release gates now consistently include shell syntax, the release script, and
  SemVer metadata validation across local wrappers, Make, CI, and tag workflows.

### Fixed

- TUI refresh, backup, and reconciliation actions no longer discard validated
  but unsaved structured-configuration drafts.
- Restore can recover when the active configuration is missing or malformed and
  preserves the broken file in the fallback backup directory first.
- Configuration saves retain the active configuration's backup destination when
  a candidate changes `backup_dir`.
- Configuration watching survives transient filesystem `stat` failures.
- Health checks reject zombie dnsmasq PIDs instead of treating them as live.
- Host configuration export and persistent secret import now publish atomically,
  preventing failed operations from truncating an existing file.

### Security

- Closed SSH option and option-like host injection paths, including space-form
  `ProxyCommand`, prefixed `-o` arguments, arbitrary config includes, and command
  hooks such as `KnownHostsCommand`.
- Malformed, mismatched, or wrong-domain ACME output is rejected before it can
  replace a previously valid certificate generation.

## [0.4.0] - 2026-07-26

### Added

- Persistent Docker named-volume topology for runtime data, active configuration,
  and imported operator secrets, plus an isolated administrative Compose profile.
- Host-side configuration export/import and secret import/list commands in the
  operator wrapper, with automatic validation and backup before publication.
- Complete TUI inspection and customization for runtime state, certificates,
  targets, deployment methods, provider settings, raw YAML, diagnostics, and logs.
- Strict SemVer preparation and consistency checks, Keep a Changelog history,
  release CI, tag-triggered artifacts, and reproducible package/container gates.

### Changed

- First deployment now seeds a safe ACME-disabled configuration inside the image;
  no host directory ownership preparation is required.
- Configuration and secret imports stream directly into a short-lived non-root
  administrative container instead of creating world-readable host staging files.
- Operator setup, initialization, update, backup, rollback, health, and release
  validation are consolidated under `scripts/certify`.
- Runtime reconciliation state and configuration backups are persisted under
  `/data`, while the long-running service mounts its secret volume read-only.

### Fixed

- Named-volume startup and administrative write paths now work consistently as
  UID/GID 10001 with a read-only container root filesystem.
- Initialization respects an operator-selected data root instead of assuming the
  process can write to `/data` during local tests or tooling runs.
- TUI actions, target editing, confirmation flows, and rendered state inspection
  gained direct regression coverage.

### Security

- Removed temporary world-readable copies from configuration and secret imports.
- The service and admin profile drop all capabilities by default, use
  `no-new-privileges`, bound process counts, and keep only the runtime network
  capabilities required by the DNS service.

## [0.3.0] - 2026-07-26

### Added

- Full Textual operator control plane with system, target, certificate, runtime,
  doctor, log, structured-configuration, target-editing, and advanced-YAML views.
- Validated atomic configuration saves, persistent timestamped backups, restore
  support, and persisted reconciliation state.
- `init`, `validate`, `doctor`, `backup`, and `restore` CLI actions.
- One-command `scripts/certify` deployment and operations wrapper.
- Reproducible security, release, package, Compose, and container-smoke gates.
- GitHub Actions CI and tag-driven release artifact publication.

### Changed

- Configuration is mounted writable while the container root remains read-only;
  this enables safe TUI edits without broadening filesystem access.
- Remote deployments require conservative absolute destinations and use atomic
  SCP publication or delayed rsync updates.
- Runtime dependencies and base images are locked to verified, current versions.
- Docker logging is bounded and the service has a PID limit.

### Fixed

- Python 3.13 startup failure caused by the removed `asyncore` dependency.
- ACME renewal code 2 is treated as a normal not-yet-due result.
- Missing `openssl` and `acme.sh` DNS provider hooks in the container image.
- Partial certificate publication, stale PID reloads, subprocess shutdown races,
  misleading reload-success logs, and overlapping reconciliation paths.

### Security

- Upgraded vulnerable `cryptography` and `pygments` releases.
- Added locked `pip-audit` and Bandit checks.
- Restricted SSH options capable of local command execution and validated remote
  destination syntax before invoking SSH tooling.
