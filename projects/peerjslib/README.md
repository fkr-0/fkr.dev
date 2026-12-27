# peerjslib

Typed PeerJS lobby and **Signal-like demo mailbox** primitives for browser-to-browser collaboration.

`peerjslib` was extracted from the reusable Peernet runtime in the Artifacts workspace and promoted into its own package so consumers no longer need synchronized vendor copies. It uses the regular `peerjs` dependency and exposes an injectable transport boundary for deterministic tests.

## What it is

`PeerJsLobby` builds a tiny versioned protocol on top of PeerJS data channels:

```text
browser A ─┐
browser B ─┼── PeerJS signalling ──> PeerServer / PeerJS Cloud
browser C ─┘

            elected browser hub
                   │
          ┌────────┼────────┐
          ▼        ▼        ▼
       client   client   client

hub behavior:
  submit -> accept/sequence -> bounded replay buffer -> fan-out -> ack
```

The result is convenient for applications that want a **client-side demo backend retaining the user-visible “Signal does this” behavior**: opaque messages, group fan-out, sender echo suppression, acknowledgement, reconnect replay, and bounded queued delivery while at least one participant carrying the observed replay window remains online.

It does **not** pretend PeerJS Cloud is Signal. If every browser leaves, there is no durable remote mailbox. See [`docs/SEMANTICS.md`](docs/SEMANTICS.md).

## Status

Current release: **0.4.0** (lobby protocol v2; reconnect/fallback hardening and the multi-client framework).

The package is suitable for demos, prototypes, deterministic integration tests, and as a transport building block. It is not yet presented as a production replacement for a durable messaging service.

## Install

From the GitHub repository today:

```sh
pnpm add github:fkr-0/peerjslib#v0.4.0
```

After a future registry publication, the intended install becomes:

```sh
pnpm add peerjslib
```

`peerjs` is a normal runtime dependency of this package; consumers no longer need to copy or vendor `peerjs.min.js`.

## Basic usage

```ts
import { PeerJsLobby, deriveRendezvousRoomId } from 'peerjslib'

// Start from invitation-grade random capability material. The helper keeps the
// raw capability out of the PeerJS peer ID and domain-separates consumers.
const roomId = await deriveRendezvousRoomId(invitationSecret, {
  namespace: 'my-app'
})
const lobby = new PeerJsLobby(roomId)

lobby.subscribe((bytes) => {
  // bytes remain application-owned and opaque to peerjslib
  console.log('received', bytes)
})

await lobby.connect()

const receipt = await lobby.send(new Uint8Array([1, 2, 3]))
console.log(receipt.sequence, receipt.acceptedByHub)

console.log(lobby.getHealth())
await lobby.close()
```

## Multi-client application framework

For lobby/chat/file/game-style applications that do not already own a stronger application envelope, `peerjslib/multi` adds a bounded layer over the raw lobby:

```ts
import { PeerJsLobby } from 'peerjslib'
import { MultiClientSession, sendMultiClientFile } from 'peerjslib/multi'

const room = new MultiClientSession({
  nodeId: crypto.randomUUID(),
  displayName: 'Alice',
  capabilities: ['chat.v1', 'files.v1'],
  transport: new PeerJsLobby(roomId)
})

room.subscribeMessage((message) => {
  console.log(message.from, message.topic, message.body)
})

await room.connect()
await room.broadcast('chat.v1', new TextEncoder().encode('hello'))
```

It provides versioned binary application frames, logical participants/topics, best-effort presence, broadcast/logical-target messages, bounded duplicate suppression, transport evidence passthrough, and SHA-256-gated chunked file helpers. Logical participant IDs and targets are not authentication or confidentiality boundaries.

Experimental composable examples for ephemeral public-key encryption, N-of-N XOR sharing and commit-reveal dice live under `peerjslib/multi/labs`. They are deliberately marked as unauthenticated / non-production primitives rather than security guarantees.

See [`docs/MULTI_CLIENT_FRAMEWORK.md`](docs/MULTI_CLIENT_FRAMEWORK.md) and the built-in [Lobby Share sample](examples/lobby-chat-file-share/).

## Signal-like semantics

The exported `SIGNAL_LIKE_DEMO_CAPABILITIES` object is intentionally machine-readable:

```ts
import { SIGNAL_LIKE_DEMO_CAPABILITIES } from 'peerjslib'

SIGNAL_LIKE_DEMO_CAPABILITIES.asynchronousStoreAndForward
// => 'while-participant-online'

SIGNAL_LIKE_DEMO_CAPABILITIES.survivesAllPeersOffline
// => false
```

This means bounded store-and-forward can continue while at least one participant retaining the observed replay window remains online; it does not imply persistence across a period where every peer is gone. This lets a consumer show Signal-style UX without silently upgrading a PeerJS demo into a false durability claim.

## Configuration

```ts
const lobby = new PeerJsLobby(roomId, {
  maxPeers: 32,
  maxMessageBytes: 256 * 1024,
  maxQueuedOutbound: 256,
  maxBufferedBytes: 512 * 1024,
  replayWindow: 256,
  ackTimeoutMs: 5_000,
  handshakeTimeoutMs: 5_000,
  heartbeatIntervalMs: 10_000,
  staleAfterMs: 30_000,
  reconnectBaseDelayMs: 250,
  reconnectMaxDelayMs: 4_000,
  reconnectMaxAttempts: 8,
  reconnectJitterRatio: 0.2,
  qualityProbeTimeoutMs: 20_000,
  qualitySampleWindow: 64,
  // Opt in to browser online/Network Information migration events.
  migrateOnNetworkChange: true,
  // Optional alternate signalling/PeerJS transport. This can point at a
  // second PeerServer or any application-provided PeerFactory-compatible transport.
  fallbackPeerFactory
})
```

Reconnect attempts use `baseDelayMs * 2^(attempt - 1)`, capped by
`reconnectMaxDelayMs` after bounded jitter is applied. A successful handshake
resets the attempt counter. Once `reconnectMaxAttempts` is exhausted the lobby
transitions to `offline`, reports a terminal error, and rejects queued/pending
sends rather than leaving them unresolved. Set `reconnectMaxAttempts: 0` for an
unbounded retry budget.

## Delivery and recovery observations

Protocol v2 makes transport-level facts observable without exposing mutable
PeerJS connections:

```ts
lobby.subscribeError((event) => {
  console.log(event.kind, event.message, event.reconnectAttempt, event.delayMs)
})

lobby.subscribeDelivery((event) => {
  switch (event.type) {
    case 'hub-accepted':
      console.log('mailbox accepted', event.messageId, event.epoch)
      break
    case 'received':
      console.log(event.replayed ? 'replayed' : 'live', event.sequence)
      break
    case 'replay-gap':
      // The requested cursor is older than the bounded browser mailbox.
      // Applications with checkpoints/snapshots should repair from one here.
      console.log('history gap', event.oldestAvailable, event.latestAvailable)
      break
    case 'backpressure':
      console.log('reconnecting overloaded data channel', event.bufferedBytes)
      break
  }
})
```

Every established client connection is bound to the current hub **epoch** and a
per-connection identifier. Frames from an old hub generation or superseded
connection are rejected. Heartbeats detect a silent/stale data channel even when
PeerJS signalling itself does not immediately emit a useful close event. Peer and
data-channel errors are surfaced through `subscribeError()` and recovery state
changes. Submissions that had been sent but not yet acknowledged are re-queued
with the same message ID on channel loss, so hub-side deduplication keeps retries
idempotent.

`onBytes()` and `onStateChange()` are aliases for the original `subscribe()` and
`subscribeState()` methods. The original names remain supported.

For a custom PeerServer, pass a `DefaultPeerFactory` configured with normal PeerJS `PeerOptions`:

```ts
import { DefaultPeerFactory, PeerJsLobby } from 'peerjslib'

const peerFactory = new DefaultPeerFactory({
  host: 'peer.example.test',
  port: 443,
  path: '/peerjs',
  secure: true
})

const fallbackPeerFactory = new DefaultPeerFactory({
  host: 'backup-peer.example.test',
  port: 443,
  path: '/peerjs',
  secure: true
})

const lobby = new PeerJsLobby(roomId, { peerFactory, fallbackPeerFactory })
```

The fallback is deliberately injectable instead of bundling another runtime
dependency. It is selected when the primary transport cannot open or when a
data-channel/ICE failure occurs before the lobby welcome handshake;
`getHealth().transport` reports whether the primary or fallback factory is active.

## Production ICE/TURN and quality telemetry

`createTurnFallbackPeerFactories()` creates a direct-first PeerJS factory plus a
forced-relay fallback. The primary configuration uses normal browser ICE with
STUN/TURN candidates and a small candidate pool; the fallback uses
`iceTransportPolicy: 'relay'`. TURN credentials remain application-owned, so
production deployments can supply short-lived credentials rather than shipping
secrets in peerjslib:

```ts
import {
  PeerJsLobby,
  createTurnFallbackPeerFactories
} from 'peerjslib'

const transports = createTurnFallbackPeerFactories({
  stunServers: [{ urls: 'stun:stun.example.test:3478' }],
  turnServers: [{
    urls: ['turn:relay.example.test:3478?transport=udp', 'turns:relay.example.test:5349'],
    username: turnUsername,
    credential: turnCredential
  }],
  iceCandidatePoolSize: 4
})

const lobby = new PeerJsLobby(roomId, {
  peerFactory: transports.peerFactory,
  fallbackPeerFactory: transports.fallbackPeerFactory,
  migrateOnNetworkChange: true
})
await lobby.connect()

console.log(lobby.getConnectionQuality())
console.log(lobby.getAdaptiveQualityHint())
```

The quality monitor derives rolling heartbeat RTT, jitter and probe loss, plus
an acknowledged-payload throughput estimate. `getAdaptiveQualityHint()` turns
those observations into conservative payload/rate hints; it never silently
changes application quality or the v0.4.0 send semantics. Intentional transport
teardown discards unresolved probes, while direct/relay or network-path migration
re-baselines RTT/loss history and throughput so stale-path observations do not
penalize the replacement path. Browser network migration is opt-in and best-effort
because Network Information API support varies. Native shells/tests can inject a
`NetworkChangeSource`, and applications can call `notifyNetworkChange()` explicitly.

Browser WebRTC remains authoritative for candidate-pair selection and NAT
traversal. The TURN helper improves candidate preparation and provides an
explicit relay retry; it does not claim to override the browser ICE agent.

## Deterministic tests

The testing entrypoint contains an in-memory PeerJS-compatible network:

```ts
import { PeerJsLobby } from 'peerjslib'
import { FakePeerNetwork } from 'peerjslib/testing'

const network = new FakePeerNetwork()
const alice = new PeerJsLobby('room', { peerFactory: network })
const bob = new PeerJsLobby('room', { peerFactory: network })

await alice.connect()
await bob.connect()
```

The original browser fake and canonical Peernet source are retained under `provenance/artifacts/` for extraction traceability; they are **not** runtime dependencies.

Current deterministic coverage exercises:

- protocol-v2 epoch handshake and ordinary client joining;
- simultaneous first-peer hub races;
- three-participant fan-out with sender echo suppression;
- hub-originated fan-out;
- bounded late-join replay plus explicit replay-gap signalling;
- bounded pre-connect outbound queueing;
- empty/oversized payload rejection;
- stale-epoch rejection and deterministic duplicate-connection resolution;
- hub loss, surviving-client re-election, and replay-history continuity;
- data-channel backpressure recovery;
- heartbeat detection of muted/stale links;
- exponential reconnect backoff, hard delay caps, bounded jitter, reset-on-success, and terminal retry exhaustion;
- forced peer-open, signalling, data-channel/ICE, handshake, and simultaneous multi-client failures;
- in-flight and concurrent-send recovery across reconnect without duplicate hub acceptance;
- optional alternate-transport fallback and user-observable transport/reconnect errors;
- heartbeat-derived latency/jitter/loss telemetry and acknowledged-payload bandwidth estimation;
- direct ICE failure to forced-relay fallback plus explicit network-change migration;
- a 52-client fan-out scenario with simultaneous network-migration churn and recovery;
- explicit hub-role admission/replay/fan-out and client-role epoch/connection unit tests;
- a hub + three-client disconnect/replay/rejoin/clean-close integration lifecycle;
- protocol-version/control-bound guards;
- private capability-derived rendezvous IDs;
- the explicit Signal-like capability/durability contract.

## Design boundaries

- Payloads are opaque `Uint8Array`; authorization, encryption, CRDTs, and identity belong to the application.
- PeerJS peer IDs are routing identifiers, **not authenticated identities**.
- Room IDs should be capability-derived/private.
- Protocol v2 room members must run the same wire generation; v1 frames are rejected.
- Hub replay is bounded and browser-resident. Participating clients retain their observed bounded window so a surviving participant promoted to hub can continue that replay history.
- Sender acknowledgements mean “accepted by the elected hub”, not “merged by every recipient” or “durably stored by a third-party service”.
- A `replay-gap` event means the local application needs a higher-level repair path (for example a durable snapshot); the library does not synthesize missing application data.
- Backpressure closes the overloaded data channel and relies on bounded reconnect/replay rather than accepting unlimited buffering.
- Applications requiring offline durability across all clients need an external mailbox/service or their own durable relay.

## Development

```sh
pnpm install
pnpm check
```

`pnpm check` runs strict TypeScript checking, deterministic Vitest coverage, the declaration-producing build, and a compiled-package data-channel smoke. CI also performs a package dry-run and checks supported Node generations.

For deployment-facing WebRTC qualification, `pnpm test:browser-reliability`
drives the system Chromium against temporary self-hosted PeerServer and coturn
containers and verifies both payload delivery and a selected `relay` ICE
candidate from browser stats. It is intentionally opt-in because it requires
Docker, Chromium and a matching chromedriver; see
`docs/BROWSER_RELIABILITY_QUALIFICATION.md`.

## Provenance and license

The initial implementation was derived from `~/work/code/artifacts/peernetjs/peernet-lib.js`. The source snapshot and deterministic browser fake used during extraction are retained in `provenance/artifacts/`.

This repository is MIT licensed. PeerJS is also MIT licensed; the copied attribution text is retained at `provenance/artifacts/hyperblast-shooter/vendor/PEERJS-LICENSE.txt`.

## Project docs

- [`CHANGELOG.md`](CHANGELOG.md) — released behavior and compatibility notes.
- [`docs/SEMANTICS.md`](docs/SEMANTICS.md) — exact Signal-like delivery claims and non-claims.
- [`docs/ROADMAP.md`](docs/ROADMAP.md) — hardening, browser E2E, and `e2e-col` adapter phases.
- [`provenance/README.md`](provenance/README.md) — extraction source hashes and licensing provenance.
