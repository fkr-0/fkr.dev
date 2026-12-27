# V11 Peer DAW

Local-first modular audio workstation with collaborative sessions and explicit recovery, peer, and asset boundaries.

V11 is in a post-1.5 architecture evolution: proven collaboration, module, routing, sample, and workspace behavior is being retained while browser/platform and peer integrations are extracted behind testable application seams. See [Product Brief](docs/PRODUCT_BRIEF.md), [Architecture](docs/ARCHITECTURE.md), [Integration Contracts](docs/INTEGRATIONS.md), and [Validation Evidence](docs/VALIDATION.md).

## Features

- **Modular Architecture**: Plug-and-play audio modules
- **Peer-to-Peer Collaboration**: Real-time sessions via WebRTC
- **ORCA Integration**: Full ORCA sequencer as modular component
- **Field Recording**: Built-in audio capture and playback
- **Visual Patching**: Canvas-based routing interface
- **Storage Snapshots**: Save and restore rig configurations
- **Flexible Workspace**: Persistent focus mode, independent panels, and collapsible production surfaces
- **Keyboard Workflow**: Command center, direct workspace shortcuts, and accessible arrow-key tab navigation

## Quick Start

```bash
# Install dependencies
pnpm install

# Start development server
pnpm dev

# Build for production
pnpm build

# Run the local unit/build verification gate
pnpm verify:build

# Run the deploy-facing gate used by the app hub contract tests
pnpm verify:deploy

# Preview production build
pnpm preview
```

## Project Structure

```
v11-peer-daw/
├── src/
│   ├── application/   # Application-owned ports/facades and extracted use cases
│   ├── core/          # Domain/runtime rules, reducers, project/audio models
│   ├── integrations/  # Browser, legacy peer, and future external adapters
│   ├── modules/       # Audio modules & processors
│   ├── ui/            # User interface components
│   ├── examples/      # Example projects
│   └── app.js         # Composition root + still-large UI/controller shell
├── vendor/            # Legacy Peernet assets pending canonical peerjslib migration
├── docs/              # Product, architecture, integration, protocol, and UX docs
├── assets/            # Static assets
├── tests/             # Unit and browser-facing verification
├── index.html         # Browser entry point
├── style.css          # Global styles
├── vite.config.js     # Vite configuration
├── biome.json         # Biome configuration
└── package.json       # Project metadata
```

## Module System

The DAW uses a modular architecture where each audio component is a self-contained module:

- **Inputs**: Clock, MIDI, Control, Audio
- **Outputs**: MIDI, Audio, Control
- **State**: Serializable configuration
- **UI**: Self-contained rendering

### Executable Module Catalog

The executable registry contains **35 registered keys**: **31 canonical module types** plus four compatible aliases. The **Add Module** selector and its command-center entries intentionally expose **33 keys**: 30 canonical types plus the user-facing alias/preset labels `metronome`, `wiring`, and `effects`.

`basicseq` remains a compatibility-only alias for `sequencer`, while the canonical `mixer` registration is retained for generic mixer reconstruction and is not a separate Add Module choice. Serialized projects use canonical module types.

#### Timing & Control
- `clock` - Transport clock
- `metronome` - User-facing clock preset/alias (`metronome` → `clock`)

#### Sequencers
- `ocra` - ORCA V11 grid sequencer
- `pianoroll` - MIDI piano roll
- `sequencer` - Step sequencer
- `arp` - Arpeggiator
- `basicseq` - Compatibility-only alias for `sequencer`; accepted on import but not advertised as a separate module

#### Instruments & Samplers
- `synth` - Basic synthesizer
- `cleansynth` - Polished synth voice
- `polysynth` - Polyphonic synth
- `drumsynth` - Synthesized drum voice
- `analogsynth` - Subtractive analog-style synth
- `fmsynth` - FM/phase synth
- `wavetablesynth` - Wavetable synth
- `drumsampler` - Pad-oriented drum sampler
- `sampler` - Clean sample playback
- `multisampler` - Slice/zone-based multisampler

#### Effects
- `reverb` - Spatial ambience
- `dubecho` - Feedback dub echo
- `delay` - Delay
- `tapeecho` - Wow & flutter tape echo
- `flanger` - Jet sweep modulation
- `phaser` - Allpass sweep
- `beatlooper` - BPM-aware beat looper
- `beatrepeat` - Beat repeat
- `graindelay` - Grain delay
- `pitchshift` - Pitch shift
- `effects` - User-facing Effects Rack preset/alias (`effects` → `dubecho`)

#### Mixing & Utilities
- `master` - Master mixer preset used for the project output
- `channel` - Gain/pan/mute channel strip
- `mixerdesk` - Dedicated mixer desk module
- `field` - Field recorder
- `mixer` - Canonical generic mixer registration used for reconstruction; intentionally not a separate Add Module choice

#### Networking
- `peer` - Peer bridge for collaboration
- `wiring` - User-facing wiring preset/alias (`wiring` → `peer`)

## Example Sets

The Project I/O panel includes an **Example Sets** section with original tutorial rigs:

- **Detroit Pocket Study — Conant Gardens cover workflow**: demonstrates a dusty swung clock, drum roll, filtered bass, electric-key stabs, echo routing, peer notes, and master output.
- **Fall in Love Remix Sketch — original swing demo**: demonstrates longer-form remix sketching with shuffled drums, floating chords, FM counter-lines, filter automation, tape echo, and import/export.

These examples are educational and royalty-free. They do not include Slum Village samples, recordings, lyrics, or note-for-note melody transcriptions. Use **STAGE JSON** to inspect the example in the Project I/O text area, or **LOAD EXAMPLE** to rebuild the rack directly.

## Development

### Code Quality

```bash
# Check code (lint + format)
pnpm check

# Auto-fix issues
pnpm check:fix

# Format code
pnpm format

# Lint only
pnpm lint
```

### Building

The build process has two useful composite gates:

```bash
# DAW-local gate: unit tests, Vite build, browser smoke, sample loading/replacement E2E
pnpm verify:build

# Deploy-facing gate: DAW gate plus regenerated hub catalog and DAW deploy asset contracts
pnpm verify:deploy
```

The repository-wide `pnpm check` gate currently has inherited tracked-file formatting/style debt. New and touched boundary files are kept Biome-clean while that baseline is retired incrementally; see `docs/VALIDATION.md` for the dated count rather than assuming the static gate is green.

The hub deploy path builds `v11-peer-daw/dist`, includes that dist folder as the `v11-peer-daw` artifact target, then validates import paths and deploy assets from the root `tests/v11-peer-daw-*.test.mjs` contracts.

The build process creates optimized bundles with code splitting:

```
dist/
├── index.html
└── assets/
    ├── main-[hash].js
    ├── vendor-peerjs-[hash].js
    ├── vendor-peernet-[hash].js
    ├── core-audio-[hash].js
    └── ui-patch-[hash].js
```

## Architecture

### Core Systems

1. **Audio Runtime** - master graph, analyser, and runtime diagnostics with browser context acquisition injected at composition time.
2. **Patch Bay** - MIDI/control/clock packet routing independent from Web Audio graph edges.
3. **Collaboration Engine** - typed operations, capability exchange, persisted queued/submitted/transport-accepted/application-ack stages, bounded retry, and recovery semantics.
4. **Project Message Transport** - application-owned remote messaging seam; currently backed by a legacy Peernet adapter.
5. **Routing Graph / Audio Graph Sync** - logical audio edges and their runtime Web Audio application.
6. **Project / Sample State** - project schema/state plus local sample-library and peer-materialization behavior.

`src/app.js` is still a large orchestration/controller shell. The architecture target is incremental controller extraction, not a one-shot framework rewrite.

### Module Contract

Every module implements:

```javascript
import { ModuleBase, PortType } from './src/core/contracts.js';

class ExampleModule extends ModuleBase {
  constructor(config = {}) {
    super({
      id: 'unique-id',
      title: 'Module Name',
      kind: 'midi-generator', // midi-generator, instrument, effect, etc.
      inputs: [{ id: 'clock', type: PortType.CLOCK }],
      outputs: [{ id: 'midi', type: PortType.MIDI }]
    });
  }

  async start(context) { /* Initialize audio nodes */ }
  receive(packet) { /* Handle incoming packets */ }
  connectAudio(destination) { /* Connect to output */ }
  disconnectAudio() { /* Disconnect */ }
  render() { /* Render UI */ }
  serialize() { /* Save state */ }
}
```

## ORCA V11 Module

The redesigned ORCA module includes:

- Full 32×14 grid with ORCA operators
- Tutorial presets with explanations
- Per-row synth selection and mixer
- Real-time collaboration
- Visual feedback with cursor tracking

### Operators

- `D` - Delay (triggers every N frames)
- `O` - Oscillator (plays note)
- `C` - Clock (counter modulo E)
- `R` - Random (random 0..E)
- `A` - Add (E + W mod 16)
- `M` - Multiply (E * W mod 16)
- `V` - Variable (read/write storage)
- `E/W/N/S` - Direction triggers
- `*` - Bang (one-shot trigger)
- `#` - Wall (blocks propagation)

## Field Recorder

The field recorder module provides:

- Audio file loading and playback
- Real-time recording capability
- Sample library management
- Integration with modular routing

## Collaboration

V11 Peer DAW supports local-first collaboration:

1. Create or join a room using its current human-readable room code.
2. Share the generated invite URL with collaborators when the room's trust model permits it.
3. Late joiners request the current project snapshot automatically.
4. Project updates travel through the application project-message seam to the current PeerJS/Peernet implementation, with a same-origin fallback.
5. Duplicate cross-transport messages are ignored deterministically.
6. Remote Promise receipts are preserved end-to-end; hub acceptance remains pending until protocol-v2 application acknowledgement, and the journal drives recovery state.
7. Audio/control packets continue to use their existing P2P path.
8. Storage snapshots remain available for persistence and recovery.

Readable room codes are locators, not strong private capabilities. Asynchronous hub acceptance is modeled separately from peer/application convergence, and the canonical `peerjslib` project adapter plus recovery/snapshot controllers are locally qualified with its fake network for replay gaps, backpressure/reconnect, complete request→snapshot→async-apply recovery, stale-epoch rejection, and duplicate-connection isolation. The default runtime is intentionally still legacy until capability invitations, dependency pinning/upgrade policy, and session/storage/sub-lobby ownership are resolved. See `docs/INTEGRATIONS.md`.

For an explicit local contract check against a built canonical checkout:

```sh
pnpm verify:peerjslib
# Optional override on another checkout/machine:
PEERJSLIB_PATH=/path/to/peerjslib pnpm verify:peerjslib
```

This exercises local deterministic `FakePeerNetwork` behavior only. It is not a
PeerServer, TURN, internet, or multi-machine qualification.

Use `?localSync=false` to disable the BroadcastChannel fallback while testing
or diagnosing the remote Peernet path. The Session panel shows project revision,
last transport activity, delivery counts, and acknowledgement state.

### Collaboration Confidence in 1.4

Frequent edits now travel as typed protocol-v2 operations instead of complete
project replacements. Mixer controls, tempo, module parameters, clip actions,
notes, sequencer steps, arrangement placements, loops, and multisampler zones
are applied incrementally and acknowledged by compatible peers.

The transport bar exposes a compact collaboration state. Open **Sync Center**
to inspect:

- Pending, partially acknowledged, retrying, rejected, and completed edits.
- Queued, submitted, hub/transport-accepted, application-acknowledged, application-rejected, and failed delivery stages without overstating convergence.
- Human-readable local and remote activity.
- Protocol compatibility and connected operation-capable peers.
- Conflicts requiring manual recovery.
- Snapshot recovery, immediate retry, journal export, and acknowledged-history cleanup.

Pending operations are persisted per room and browser-tab actor, replay after a
reload or reconnect, and compact after checkpoints. Duplicate local/Peernet
delivery is idempotent. Complete snapshots remain available for late joining,
older clients, structural module/routing changes, project imports, sample
binary assignment, and recovery.

Protocol details and operation-domain boundaries are documented in
`docs/COLLABORATION_PROTOCOL.md`.

## Workspace and Keyboard UX

The central DAW workspace can be adapted without losing project state:

- **Focus mode** hides both side panels and gives the editor the full width.
- **LEFT** and **RIGHT** independently toggle the setup and monitor panels.
- Patch Canvas and Module Rack can be collapsed when a focused editor needs more vertical space.
- Mixer, Routes, and Packet Monitor are independent persistent drawers.
- `Ctrl+1` through `Ctrl+7` open Session, Signal Flow, Clips, Samples, Arrangement, Mixer, and Module views.
- `Ctrl+Shift+L`, `Ctrl+Shift+R`, and `Ctrl+Shift+F` toggle the setup panel, monitor panel, and focus mode.
- Arrow keys, Home, and End move between workspace tabs when a tab has focus.
- Every layout action is also searchable from the `Ctrl+K` command center.

## App Hub V11 Integration

The repository retains App Hub artifact/deploy contracts for its existing deployment path. The architectural direction is to make the DAW itself a regular project whose core project/audio/collaboration behavior does not depend on App Hub ownership.

Deploy-facing compatibility is still verified through `pnpm verify:deploy`; removing legacy hub/vendor behavior is outside the current boundary slice.

## License

MIT

## Credits

Built with:
- Vite.js (build tooling)
- Biome (code quality)
- PeerJS (WebRTC networking)
- WebAudio API (audio processing)
