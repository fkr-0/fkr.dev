# Changelog

All notable changes to this project are documented here. The project follows Semantic Versioning.

## Unreleased

### Added

- Rolling connection-quality telemetry exposes heartbeat latency, jitter, probe loss, acknowledged-payload bandwidth estimates, and conservative adaptive-quality hints without changing send semantics.
- `createTurnFallbackPeerFactories()` builds a direct-first ICE configuration with candidate pooling and an explicit forced-TURN relay fallback while keeping relay credentials application-owned.
- Opt-in browser network-change migration and injectable `NetworkChangeSource` support re-elect/reconnect after WiFi/cellular transitions; `notifyNetworkChange()` is also available for native shells.
- Reliability stress coverage now exercises 52 concurrent fake clients with payload fan-out and simultaneous migration/rejoin churn.
- Opt-in real-browser qualification drives Chromium against a self-hosted PeerServer and coturn, verifies end-to-end payload delivery, and asserts the selected WebRTC candidate is actually relay-backed.

### Changed

- A primary data-channel/ICE failure before the welcome handshake can switch immediately to `fallbackPeerFactory`, allowing the TURN helper to retry the same room through relay transport.
- `LobbyHealth` gains additive quality/adaptive/migration fields; protocol v2 and the existing v0.4.0 constructor/method surface remain compatible.
- Transport teardown drops unresolved probes, and network/direct-to-relay path changes re-baseline quality and throughput telemetry so stale paths cannot poison adaptive hints.

## [0.4.0] - 2026-09-30

### Added

- `subscribeError()` exposes recoverable transport/reconnect/fallback failures and terminal retry exhaustion without exposing mutable PeerJS internals.
- Optional `fallbackPeerFactory` support permits a second PeerServer/signalling route or another application-provided `PeerFactory`-compatible transport without adding a runtime dependency.
- `onBytes()` and `onStateChange()` aliases preserve the requested listener surface while retaining the existing `subscribe()` and `subscribeState()` API.
- Dedicated internal `HubRole` and `ClientRole` modules separate membership/replay/fan-out concerns from the single client-to-hub connection lifecycle.
- Built-in `examples/lobby-chat-file-share` browser sample with capability-derived room links, bounded group chat, binary chunk file sharing, CSP, and static Vite output.
- `peerjslib/multi` adds versioned bounded binary application frames, logical participants/topics, best-effort presence, broadcast/logical targeting, duplicate suppression, and transport delivery/recovery observability without changing `PeerJsLobby` wire semantics.
- Reusable multi-client file helpers add exact byte/chunk bounds and SHA-256 verification before received bytes become ready for application use.
- `peerjslib/multi/labs` provides explicitly educational ephemeral P-256 ECDH/AES-GCM, N-of-N XOR sharing, and commit-reveal dice primitives with machine-readable non-production security caveats.

### Fixed

- Reconnect failures now continue through the configured retry budget instead of stopping after the first failed retry.
- Exponential backoff is computed from a 1-based attempt number and the final jittered delay is hard-capped by `reconnectMaxDelayMs`.
- Deliberate reconnect teardown no longer allows stale data-channel `close` events to schedule a second timer that can later tear down a healthy replacement connection.
- PeerJS/data-channel/ICE errors now produce observable failure state and recovery; synchronous peer factory and `connect()` failures are handled as transport failures rather than escaping the lobby state machine.
- In-flight submissions awaiting acknowledgement are re-queued with their original message IDs after channel loss, preserving hub-side deduplication and preventing acknowledgement-timeout message loss.
- Exhausting the retry limit now produces a terminal error and rejects queued/pending sends rather than leaving their promises unresolved.
- Hub-side failed data channels are closed/removed, and failed `unavailable-id` election peers are destroyed before retrying the race.
- Throwing state, byte, delivery, or error observers are isolated so application callbacks cannot suppress acknowledgements, fan-out, later listeners, or transport-state progress.

### Qualification

- Added deterministic forced-failure hooks to `FakePeerNetwork` without removing or changing its existing API.
- Regression coverage includes handshake failure, transfer-time ICE failure, hub crash, concurrent sends during reconnect, simultaneous multi-client disconnect, max-peer admission, malformed frames, retry limits/reset/jitter, replay catch-up, and a hub + three-client lifecycle.
- Package, declaration, static sample, and self-consumption smoke checks are part of the release gate.

### Compatibility notes

- The existing `PeerJsLobby` listener names remain supported; `onBytes()` and `onStateChange()` are additive aliases.
- The wire protocol remains protocol v2, so 0.4.0 does not introduce a new lobby-frame version relative to 0.3.x.
- `fallbackPeerFactory` is opt-in and does not add another bundled signalling/runtime dependency.

## [0.3.2] - 2026-08-27

### Fixed

- Normalize real PeerJS BinaryPack data-bearing protocol frames at ingress. Browsers may deserialize a transmitted `Uint8Array` payload as an `ArrayBuffer` or another `ArrayBufferView`; protocol validation now canonicalizes those shapes back to `Uint8Array` before validating `submit` and `deliver` frames.
- Keep `isProtocolFrame()` strict for the public canonical model while using the new `decodeProtocolFrame()` normalization boundary inside `PeerJsLobby`.

### Qualification

- Strict TypeScript, 23 deterministic tests, declaration build, and package smoke pass.
- Added direct ArrayBuffer/DataView regression coverage for the browser serialization boundary discovered by the downstream `e2e-col` Chromium + self-hosted PeerServer test.

## [0.3.1] - 2026-08-27

### Fixed

- Fixed `DefaultPeerFactory` PeerJS constructor resolution under browser bundlers such as Vite/Rolldown. `0.3.0` passed Node/package smoke tests but could receive the PeerJS constructor itself as the bundler default import, causing `peerjs package does not expose a Peer constructor` before any browser connection attempt.
- Constructor resolution now accepts PeerJS's named `Peer` export, a direct default constructor, or a CommonJS-style default object containing `Peer`, preserving Node and browser interoperability.

### Qualification

- Existing strict TypeScript, 22 deterministic tests, declaration build, and package smoke remain green.
- The defect was discovered by the downstream `e2e-col` real Chromium + self-hosted PeerServer qualification and this patch is intended to be consumed there as the browser-interop fix.

## [0.3.0] - 2026-08-27

### Added

- Protocol v2 connection epochs and explicit client connection IDs; stale frames from superseded hub/connection generations are rejected.
- `welcome`, `replay-gap`, heartbeat, and heartbeat-ack control frames with bounded control identifiers.
- Replay-gap events that tell consumers when a reconnect cursor predates the retained browser mailbox window.
- Heartbeat-based stale-link detection with bounded reconnect attempts and injectable reconnect jitter.
- Data-channel backpressure protection using PeerJS `bufferSize`; overloaded links are closed so reconnect/replay can recover rather than growing buffers without bound.
- Deterministic duplicate-connection resolution and simultaneous hub-election race coverage.
- Bounded offline outbound queue depth in addition to the existing payload/replay limits.
- `subscribeDelivery()` lifecycle events for queued, submitted, hub-accepted, received/replayed, replay-gap, and backpressure observations.
- Richer immutable health telemetry for epochs, connection IDs, pending work, stale/malformed frames, duplicate connections, backpressure, stale disconnects, reconnect delay, and replay floor.
- `deriveRendezvousRoomId()` for domain-separated SHA-256 room IDs derived from high-entropy invitation/capability material rather than public document IDs.
- Compiled-package smoke coverage and Git-dependency `prepare` support so consumers can adopt tagged GitHub releases without committed build output.

### Changed

- `PEERJSLIB_PROTOCOL_VERSION` is now `2`; v1 lobby control frames are intentionally rejected.
- `DeliveryReceipt` now includes the accepted hub epoch.
- `SIGNAL_LIKE_DEMO_CAPABILITIES` now advertises epoch, replay-gap, heartbeat, and backpressure guarantees explicitly.
- The browser-resident replay window is carried by every observing participant, allowing a promoted survivor to retain the bounded history it actually observed.

### Compatibility notes

- This is a wire-protocol break from 0.2.x. All participants in one room must run the same protocol generation.
- `deriveRendezvousRoomId()` does not add entropy to weak secrets; its default minimum is 16 bytes and applications should use invitation-grade random capability material.
- PeerJS Cloud remains rendezvous/signalling only. 0.3.0 still does not claim persistence across a period where every browser participant is offline.

## [0.2.0] - 2026-08-27

### Added

- Standalone TypeScript package extracted from the Artifacts `peernetjs` implementation.
- `PeerJsLobby`, a bounded hub-and-spoke PeerJS data-channel lobby for opaque `Uint8Array` payloads.
- Signal-like demo semantics: hub acceptance acknowledgements, sender echo suppression, fan-out, bounded replay for late/reconnecting peers, observed replay-history continuity across browser-hub failover, and observable health/state.
- Explicit capability metadata distinguishing emulated asynchronous delivery from real Signal store-and-forward durability.
- Configurable peer count, message size, replay window, acknowledgement timeout, and reconnect bounds.
- Injectable Peer factory plus deterministic in-memory `FakePeerNetwork` testing API.
- Protocol versioning and malformed-frame rejection.
- Preserved extraction provenance and PeerJS MIT attribution under `provenance/artifacts/`.

### Changed

- Replaced the generated CommonJS/Jest scaffold with standards-compliant ESM, TypeScript, Vitest, and `pnpm`, including built-entrypoint smoke coverage.
- PeerJS is now a normal package dependency instead of a vendored browser bundle.
- Added GitHub Actions CI for frozen install, typecheck/tests/build, package dry-run, and compiled-ESM smoke checks.

### Compatibility notes

- `0.2.0` is the first functional public API. The generated `0.1.0` scaffold exposed no reusable networking contract.
- The built-in replay/mailbox window is browser-resident and bounded. It can survive hub loss when another participant that observed the history remains online, but it does **not** claim Signal-equivalent server durability across a period where every peer is offline.

## [0.1.0] - 2026-08-27

### Added

- Initial Workspace Bridge project scaffold.
