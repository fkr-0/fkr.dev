# Sample Lab

**A local, provenance-aware sample library, audio-analysis and music-production workbench.** Sample Lab integrates [Sample Lib](third_party/sample-lib) as the canonical collector and asset store, optional analysis/generation providers, reproducible DSP/arrangement tools, and bridges into Overtone and Ardour. It is **not** one monolithic DAW or one interchangeable inference engine.

> **Repository truth snapshot — 2026-10-19.** This page distinguishes *implemented code*, *locally exercised contracts* and *runtime- or listening-qualified production*. The five-lane independent review begun on 2026-10-19 has **two available evidence reports (analysis and DSP), two pending reports (core and production), and this documentation integration in progress**. Reports are not independent release approvals; statuses are limited to the commands actually exercised. As of this edit, the focused docs/scratch/separation test selection passed **61/61**. This does **not** qualify every provider, frontend, track, DAW integration or release. The working tree contains substantial in-progress production reorganization; preserve it and inspect current paths before running older recipes.

## Choose a workflow

| Goal | Starting point | Runtime / gate |
| --- | --- | --- |
| Ingest, browse, tag and audition samples | [Quickstart](docs/getting-started/quickstart.md), [Collector runbook](docs/runbooks/collector-ui.md) | Sample Lib API + canonical frontend |
| Annotate intervals and make persistent library edits | [First session](docs/user-guide/first-session.md), [Editor](docs/user-guide/sample-editor.md) | Sample Lib; some marker/ADSR state still session-only |
| Call the library from an agent | [saMpleCP setup](docs/agents/setup.md), [Collection workflows](docs/agents/collection-workflows.md) | Sample Lib HTTP and MCP contracts |
| Probe, extract, fade, render or edit audio | [Audio/MCP operations](docs/agents/audio-and-analysis-workflows.md) | Allow-listed operations; no raw FFmpeg argv through MCP |
| Analyze tempo/key/notes/chop candidates | [Analysis tools](docs/user-guide/analysis-tools.md), [Heavy tools](docs/runbooks/heavy-tools.md) | Sample Intelligence and optional MIR/transcription providers |
| Separate aligned stems | [Heavy tools](docs/runbooks/heavy-tools.md), [ACE routing](docs/architecture/ace-runtime.md) | Demucs/ACE capability, source hashes and alignment evidence |
| Generate, reinterpret or repaint with ACE | [Native ACE](docs/runbooks/ace-native-scripting.md), [ACE runtime](docs/runbooks/ace-runtime.md) | External model/runtime; provider and output-format qualification |
| Assemble a sample-based beat or extend a phrase | [Sampler mutation](docs/runbooks/sampler-groove-phase2.md), [Studio transform](docs/runbooks/studio-transform.md) | Deterministic recipe + source/provenance + audio QA |
| Program baby/chirp/transformer/crab scratches | [Scratch engine](docs/architecture/scratch-engine.md) | Offline renderer, vocal source, explicit score and audition |
| Build grooves or an EP in Overtone | [Slick Grooves](docs/runbooks/slick-grooves-ep.md), [Overtone guide](docs/guides/overtone-sampler-quick-start.md) | Overtone/SuperCollider; sampled materials need clearance |
| Import/bounce audio in Ardour | [Ardour bridge](docs/guides/sample-lab-ardour-bridge.md), [Interop](docs/architecture/ardour-interoperability.md) | Ardour 8/9 Lua + loopback companion + staging/receipts |
| Review existing productions and stems | [Production tree](#production-and-track-catalog) | Artifact and QA manifest; not all campaigns are release-ready |
| Build docs / test / prepare release | [Development/testing](docs/development-testing.md), [Release and CI](docs/operations/release-and-ci.md) | uv, provider-aware contracts and optional heavy gates |

## Architecture and ownership

| Component | Authority | Location | Important boundary |
| --- | --- | --- | --- |
| Canonical asset database, CAS/storage, metadata, library provenance | Sample Lib | `third_party/sample-lib/src/sample_lib` | Preserve asset IDs and hashes |
| HTTP API | Sample Lib / FastAPI | `third_party/sample-lib/src/sample_lib/api.py` | API owns exposed application semantics |
| MCP agent interface (saMpleCP) | Sample Lib | `third_party/sample-lib/src/sample_lib/samplecp` | Structured library and audio tools; not a raw shell |
| Collector, waveform editor and annotation UI | Sample Lib frontend | `third_party/sample-lib/frontend` | **Canonical** editing UI |
| Compose/runtime orchestration and provider workers | Sample Lab | `docker-compose.yml`, `docker/`, `services/` | Heavy tools are optional and health-discovered |
| Musical-feature and chop analysis | Sample Intelligence | `third_party/sample-intelligence` | Candidate evidence, not a release-quality oracle |
| Chord, BPM and melody CLI (Rust, standalone crate) | Sample Lab | `packages/chordspm` | Not wired into the uv environment or providers; no tests yet |
| ACE/native/Comfy scripts and routing | Sample Lab | `scripts/ace_*.py`, `scripts/ace_native_cli.sh`, ACE runbooks | Runtime-specific capability/format contracts |
| Scratching, DSP, QA and production recipes | Sample Lab | `tools/scratch_engine/`, `scripts/`, `production/` | Read-only sources; evidence in render traces/QA |
| Ardour bridge and Lua companion | Ardour integration | `integrations/ardour` | Manifest, local OSC/MCP and explicit allowed roots |
| Overtone studio and effect-graph execution | Overtone/SuperCollider | Overtone checkout + `scripts/studio_transform.py` | Sample Lib remains library/provenance authority |
| Desktop/workspace product convergence | Sample Lab orchestration | `apps/desktop/`, `tools/desktop-workspace/` | Architecture/packaging still gated |
| Documentation and release validation | Sample Lab | `docs/`, `scripts/docs_pipeline.py`, `tests/`, `bridge.yml` | Strict docs parity and release checks |
| Transitional operator/review UI | Sample Lab | `services/webui` | Do **not** add new collector/editor behavior here |

See [component architecture](docs/architecture/overview.md), [storage model](docs/architecture/data-model.md), [Studio/Library convergence](docs/architecture/studio-library-convergence.md) and [limitations](docs/limitations.md).

## Subproject progress: evidence-based snapshot

**Legend:** **Contract-verified** = implementation plus a documented or selected passing test; **Implemented / runtime-dependent** = callable path present but its current external runtime/audio quality is not proven; **Partial** = known incomplete behavior; **Designed** = spec or scaffold rather than an accepted workflow. A passing contract test does not upgrade a composition to a listening-approved master.

| Subproject | Stage on 2026-10-19 | Evidence and next qualification |
| --- | --- | --- |
| Sample Lib ingest, asset/interval persistence, collection API | Implemented; integration contract | API, store and canonical test suites in submodule. Re-run backend acceptance against current submodule SHA; [collection workflow](docs/agents/collection-workflows.md). |
| Collector/editor frontend | Implemented, **partially persistent** | [UI runbook](docs/runbooks/collector-ui.md) and Playwright spec; some marker/ADSR/editor state cannot yet be round-tripped: [limitations](docs/limitations.md). |
| saMpleCP tools/resources/stdio | Contract-defined, callable with running API | Live `--describe`, stdio and collection tests; verify against deployed API, not static examples. |
| Provider workers: Demucs, Basic Pitch, Essentia | Optional provider adapters; runtime-dependent | Compose profiles and provider contracts exist; running containers or GPU models are **not** implied. [Heavy runbook](docs/runbooks/heavy-tools.md). |
| Sample Intelligence / MIR / chopping | Implemented analysis subproject; integration dependent | Submodule and root tests; review algorithmic estimates and source registration before use in a track. |
| ACE C++ / native / ComfyUI generation/repaint and understanding | Multiple implemented provider paths; runtime-dependent | `scripts/ace_native_cli.sh`, [ACE router](docs/architecture/ace-runtime.md), [native scripting](docs/runbooks/ace-native-scripting.md). Upstream model, weights, GPU and output formatting require preflight. |
| Source separation: ACE extract or Demucs six-stem fallback | Implemented routing; output quality/provider-dependent | ACE auto extract fallback keeps hash-bearing aligned-stem receipts; estimates are **not** source-exact stems. [Runtime semantics](docs/architecture/ace-runtime.md). |
| Scratch engine | **Contract-verified offline v1**, not audition-approved | `tools/scratch_engine/engine.py`, `scripts/render_scratch.py`, tests and A/B documentation. Baby/chirp/transformer/crab, physical acceleration and opt-in fader curves; **not** real-time DVS. |
| Sampler mutation and groove/beat recipes | Implemented research/production tooling; per-render qualification | [Sampler/Groove runbook](docs/runbooks/sampler-groove-phase2.md), `scripts/adaptive_sampler_mutation.py`, `production/grooves/`. |
| Harmonic QA, reference grammar, plasticism | Working scripts, fixtures and campaign artifacts; release status varies | `scripts/harmonic_qa.py`, `scripts/reference_grammar_*.py`, `production/plasticism-release/`. Do not infer accepted albums from candidate counts. |
| Sample Lib ↔ Overtone Studio transform | Planned/validated contract + implemented CLI bridge; requires both runtimes | Discover, compatibility preflight, nonmutating plan, render with editgraph provenance: [runbook](docs/runbooks/studio-transform.md). |
| Ardour 8/9 bridge | R6-qualified bridge contract; installed-session capability-dependent | `integrations/ardour`, [bridge guide](docs/guides/sample-lab-ardour-bridge.md). Validate live Ardour session before claiming import/export success. |
| Song campaigns, EPs and Ardour handoffs | Material and manifests present; **individual candidate** stages | See [production catalog](#production-and-track-catalog); inspect per-track manifests, QA, independent listening and rights before publishing. |
| Combined desktop shell and distribution | Architecture and partial shell work; **not a confirmed product release** | [desktop architecture](docs/architecture/desktop-workspace-shell.md), [convergence plan](docs/plans/sample-lab-product-convergence.md). |
| Docs/contracts/release gate | Implemented test infrastructure; full gate not passing this snapshot | Focused tests **61 passed**, but `docs_pipeline.py --check --skip-build` **failed** on stale generated `docs/reference/openapi.md` (2026-10-19); see [release gate](docs/operations/release-and-ci.md). |

The [existing compatibility matrix](docs/compatibility-matrix.md), [product plan](docs/plans/sample-lab-product-convergence.md) and [known limitations](docs/limitations.md) remain authoritative for their scoped claims. Exact ongoing subproject audits are catalogued below and must not be mistaken for already completed independent reviews.

## Installation and basic operational paths

Requirements: Git/submodules, **Python ≥3.13**, [uv](https://docs.astral.sh/uv/), Docker Compose v2 for containers, pnpm for the canonical frontend, and optional FFmpeg, external inference runtimes, Ardour and Overtone. Prefer the locked uv environment; never pip-manage a second Sample Lab environment.

```bash
git submodule update --init --recursive
uv sync --locked
uv run python scripts/system_doctor.py
docker compose config
docker compose up -d --build sample-lib
curl --fail http://127.0.0.1:8017/healthz
curl --fail http://127.0.0.1:8017/v1/tools/status
```

The canonical UI is **not** the Vite operator review shell. Start it separately:

```bash
cd third_party/sample-lib/frontend
pnpm install --frozen-lockfile
pnpm dev:lab
# visit http://127.0.0.1:4173
```

For an orchestrated development session, inspect [Compose profiles](docs/operations/compose-profiles.md) then run `scripts/full-stack-up.sh`; this helper starts Compose services and holds the canonical frontend in the foreground. `scripts/full-stack-down.sh` shuts down Compose services (without deleting host library data). Beware: development Compose ports are not necessarily bound to loopback; [security](docs/operations/security.md).

### Ingest a local file with durable Sample Lib authority

```bash
mkdir -p data/import
cp /path/to/owned-or-authorized.wav data/import/example.wav
curl --fail-with-body -X POST http://127.0.0.1:8017/v1/assets/ingest \
  -H 'content-type: application/json' \
  -d '{"file_path":"/data/import/example.wav","copy_mode":"copy","metadata":{"title":"Example","artist":"Local source"}}'
```

The container sees `/data/import/example.wav`, not the host's arbitrary media path. Use the returned stable asset identity for subsequent intervals, tags, render requests and Ardour/Overtone handoffs; do not substitute an untracked temporary file. See [sources and ingest](docs/user-guide/sources-and-ingest.md).

### MCP / saMpleCP for an agent

```bash
cd third_party/sample-lib
uv run python -m sample_lib.samplecp.server \
  --base-url http://127.0.0.1:8017 --describe
```

Use the live resources and tool inventory, especially `samplecp://audio/spec`, rather than guessing supported FFmpeg operations. Read [agent/MCP setup](docs/agents/setup.md), [safe audio and analysis](docs/agents/audio-and-analysis-workflows.md), [resource/provenance](docs/agents/resources-and-provenance.md) and [automation boundaries](docs/agents/automation-boundaries.md). The API/agent contract intentionally does not expose arbitrary shell execution.

### MIR, pitch transcription, and stem separation

Start only the services needed:

```bash
docker compose --profile stems up -d sample-lib samplecp demucs-worker
docker compose --profile transcription up -d sample-lib samplecp basic-pitch-worker
docker compose --profile mir up -d sample-lib samplecp essentia-worker
curl --fail http://127.0.0.1:8017/v1/tools/status
```

Choose one profile at a time unless the extra load is intentional. Health/capability output is the actual readiness gate; container startup alone does not prove a model loaded. `demucs-worker` estimates aligned tracks, Basic Pitch notes/MIDI, Essentia MIR descriptors; provider absence should degrade gracefully. See [provider reference](docs/reference/providers.md), [heavy operator runbook](docs/runbooks/heavy-tools.md) and [heavy smoke](docs/operations/heavy-smoke-results.md). The standalone ensemble separator is `scripts/separate_ensemble.py`; validate its current CLI help/config before using it with media.

### ACE generation, repaint, source-distance and comprehension

```bash
bash scripts/ace_native_cli.sh --help
bash scripts/ace_native_cli.sh generate \
  --prompt 'Warm broken beat with electric piano' --dry-run
```

Use the [native scripting examples](docs/runbooks/ace-native-scripting.md) for **text→WAV, WAV→WAV, Retake, Flow-Edit, regional repaint, captions and source description→revised audio**. `--dry-run` should require neither model loading nor a new render artifact; real executions require a **new output directory** and functioning ACE environment. The provider-routed [ACE runtime](docs/architecture/ace-runtime.md) selects `cpp` / `native` / `auto` by actual capability and preserves format/task provenance; the Comfy semantic-code path is separate. An inferred stem or repaint is not the original isolated instrument.

### Scratch hook: explicit beat-addressed vinyl gesture score

```bash
uv run --group production python scripts/render_scratch.py \
  --spec docs/examples/scratch-hook.json \
  --source /path/to/isolated-vocal.wav \
  --output target/tmp/example-scratch.wav \
  --trace target/tmp/example-scratch.trace.json
```

Read the [engine/score specification](docs/architecture/scratch-engine.md) **before** substitution: `source_start_s` / `source_span_s` refer to the input audio, while `at_beats` / `duration_beats` refer to the musical grid. The example shipped with the repository may point to an untracked local source; always override with an authorized existing vocal and reaudition offsets. Score gestures cover baby, chirp, transformer, crab and custom platter/fader motion. Physical record acceleration, adaptive bandlimited playback and optional fader response/crossfader contact are modeled; no claim of a live scratch controller, tape authenticity or approved mix. The trace hashes the output and records speed/peak/fader evidence. See [A/B comparisons](docs/architecture/scratch-engine.md).

### Groove, sampler and studio-transform path

Start from authenticated Sample Lib identities, not arbitrary filesystem paths:

```bash
uv run python scripts/studio_transform.py discover --query "dusty break"
uv run python scripts/studio_transform.py preflight
uv run python scripts/studio_transform.py plan \
  --asset-id <asset-id> \
  --workflow tests/fixtures/convergence/overtone_fx_workflow.json
# Only after review, run the state-changing render:
uv run python scripts/studio_transform.py render \
  --asset-id <asset-id> \
  --workflow tests/fixtures/convergence/overtone_fx_workflow.json
```

The plan uses Overtone capability discovery and graph validation **without** rendering; render creates a Sample Lib editgraph, invokes the authorized Overtone service and registers hashed outputs. Overtone runs independently with SuperCollider; the Sample Lab CLI does not take ownership of that process. For beat patterns, sampler parameters, phrase chops and EP arrangement read [groove/sampler](docs/runbooks/sampler-groove-phase2.md), [Slick Grooves EP](docs/runbooks/slick-grooves-ep.md) and the [Overtone live bridge](docs/guides/ardour-overtone-live-bridge.md).

### Ardour import, session composition and bounce/ingest

```bash
cd integrations/ardour
uv sync
uv run python -m pytest -q
uv run samplelab-ardour-bridge \
  --host 127.0.0.1 --port 8028 \
  --samplelib-url http://127.0.0.1:8017 \
  --staging-root ~/.cache/sample-lab/ardour-staging \
  --export-action-path /access_action/LuaAction/script-4 \
  --allow-export-root /path/to/your/ardour-session/interchange
```

The bridge registers a bounded Lua import action and requires a separately installed/assigned Ardour export LuaAction. Confirm **the actual** `script-N` on this machine; `script-4` is an example, not a universal value. To avoid mutation, submit bridge import/export requests with `execute:false`; only then execute a reviewed action, correlate its receipt and ingest a bounce from the explicit allow-listed root. This is **not** generic remote scripting. See [bridge R6 guide](docs/guides/sample-lab-ardour-bridge.md) and [live/MCP/OSC caveats](docs/architecture/ardour-interoperability.md).

## Production and track catalog

`production/` holds **multiple campaigns with different acceptance states**, not one release. Manifests and QA evidence are per candidate; absence of a verified master, stem provenance or independent listening means **work in progress** even if playable renders exist.

| Family / area | Current tree | Usage and progress interpretation |
| --- | --- | --- |
| Duschi3000, Chromstadt, scratch/rap cuts | `production/duschi3000/`, `production/chromstadt/` | R3–R7 groove repairs, 94 BPM phrasing/cuts, acapella and Ardour handoffs; verify current selected variant, tempo grid and vocal/beat separation before reuse. |
| Broken Cities EP | `production/broken-cities/` | Gehweg / Robot Graveyard / Alien Quarantine / Glass Citadel and related takes; **candidate** songs with individual build/QA states. |
| Grime and dubstep crossovers | `production/grime/` | Restructured from older flat campaign paths; inspect current manifests/rewrite-stage test before running previous relative-path recipes. |
| Plasticism suites and experimental extensions | `production/plasticism-release/` | Extensive candidate generations, baselines, separated stems, QA, Ardour projects and rejected takes; a directory named 'release' is **not** a blanket approval. |
| ACE-generated/repainted previews | `production/previews/`, `production/renders/` | Preview and source-specific output collections; require exact source/license, stem lineage and render evidence. |
| Groove/EP and Overtone output | `production/grooves/`, `production/ep/`, `production/overtone/`, `production/phase2/` | Presets, episode/EP recipes, NRT artifacts and qualification gates; use the designated runbooks. |
| Ardour sessions / exports | `production/ardour/` | DAW-facing projects and imported stems; verify session media portability and rendering provenance. |
| Other campaigns and delivery ledgers | `production/promrec/`, `production/catalog/`, `production/qa/`, `production/releases/`, `production/listening/`, `production/mix/` | Check each manifest, QA and approval independently; not all folders are source-controlled or cleared for distribution. |

Production work normally follows **source/asset identity → analysis and stem candidates → generation/repaint/repair → beat- and phrase-addressed arrangement → stems/DAW handoff → loudness/phase/tempo/content QA → independent listening → promotion**. Later stages never make earlier source authenticity, lyric completeness or rights problems disappear. Treat original source + provider parameters + dry/mix hashes as part of the deliverable. Existing track-specific documents, manifests and their QA records outrank any summary written here.

## Test, documentation and release workflows

From the root, use the locked uv environment and **review output, not just an exit status**:

```bash
uv run --group production python -m pytest -q tests/test_scratch_engine.py tests/test_scratch_comparison.py
uv run --group production python -m pytest -q tests/test_separate_ensemble.py
uv run --group production python -m pytest -q tests/test_docs_truth_contract.py tests/test_runbooks_contract.py
uv run python -m pytest tests
uv run python scripts/docs_pipeline.py --check --skip-build
uv run python scripts/docs_pipeline.py
```

**Observed documentation blocker (2026-10-19):** `uv run python scripts/docs_pipeline.py --check --skip-build` fails the generated-reference parity check: `docs/reference/openapi.md` is stale relative to the installed API. Regeneration and API review must happen as a coordinated docs/backend change; this README pass intentionally did not overwrite generated files or concurrent submodule work.

Release qualification is **broader** than those focused tests:

```bash
scripts/release_gate.sh
# Optional only; requires actual heavy tools and models:
SAMPLE_LAB_HEAVY_E2E=1 scripts/smoke_heavy.sh
```

For the canonical submodule use `uv run python -m pytest -q`, `ruff check` and `mypy` from `third_party/sample-lib`; for its frontend use `pnpm check:api-types`, `pnpm lint`, `pnpm test`, `pnpm build` and the targeted Playwright collector test. Detailed commands, exact gate roles and open deficiencies live in [release/CI](docs/operations/release-and-ci.md), [development testing](docs/development-testing.md), [operations](docs/operations/installation.md) and [docs runbook](docs/runbooks/docs-site.md).

### Review program (2026-10-19)

The five canonical OCP tasks have distinct identities. **Analysis and DSP have written reports; core and production are still pending as of this integration; documentation reconciliation is this lane.** An available report is not equivalent to independent approval:

| Audit lane | Canonical task | Intended output |
| --- | --- | --- |
| 1 — Core library, API, collector, MCP | `SAMPLE-LAB-REVIEW-01-CORE-20261019` | `docs/reviews/subprojects-core-20261019.md` |
| 2 — MIR, ACE, separation, heavy providers | `SAMPLE-LAB-REVIEW-02-ANALYSIS-20261019` | `docs/reviews/subprojects-analysis-20261019.md` |
| 3 — Scratch, sampler, harmonic QA, Overtone | `SAMPLE-LAB-REVIEW-03-DSP-20261019` | `docs/reviews/subprojects-dsp-20261019.md` |
| 4 — Production inventory, arrangements, Ardour | `SAMPLE-LAB-REVIEW-04-PRODUCTION-20261019` | `docs/reviews/subprojects-production-20261019.md` |
| 5 — Documentation consistency and README synthesis | `SAMPLE-LAB-REVIEW-05-DOCS-README-20261019` | Updated `README.md` plus documentation review |

**Report evidence:** [Analysis](docs/reviews/subprojects-analysis-20261019.md) recorded **78 passed** Sample Intelligence tests and **5 passed** heavy-provider contract tests; ACE native preflight was **BLOCKED** by missing `acestep`. [DSP](docs/reviews/subprojects-dsp-20261019.md) recorded **96 passed** fixture/contract tests, explicitly excluding physical calibration, real SuperCollider and listening acceptance. Core and production reports are **PENDING** and must not be inferred from their task dispatch or active claims. This integration separately ran **9 passing** docs/runbook/roadmap tests; generated docs validation still **FAILS** because `docs/reference/openapi.md` is stale. Source-reviewed workflows remain **FUNCTIONAL-UNQUALIFIED** unless the cited tests and runtime conditions justify narrower VERIFIED claims. A follow-up cross-lane reconciliation and independent review are required once core and production publish evidence.

## Safety, provenance and operating rules

- Trusted-local development only. Development Compose ports may bind beyond localhost; do not expose them unprotected. Follow [security](docs/operations/security.md).
- Do not point inference providers, arbitrary audio paths, media import or script-generated code at untrusted sources. Keep Sample Lib ownership of library storage and API access.
- Keep `data/db` and `data/library` in the same backup snapshot: [storage/backups](docs/operations/storage-and-backups.md).
- Preserve source rights, source hashes, derivative parameters and render receipts; estimated stems and AI outputs are **not** source-exact isolated recordings.
- Do not blindly retry uncertain state-changing requests: some mutations still lack durable idempotency keys. Follow [agent errors/safety](docs/agents/safety-and-errors.md).
- Do not mistake live waveform edits, labels or ADSR edits for durable persisted state until read-back confirms them.
- `audio-mcp-legacy` and legacy duplicate operator editor code are compatibility/transition surfaces; new workflows belong to Sample Lib and documented bridges.
- This checkout is shared and currently dirty. Do **not** `git reset`, `git clean`, blanket-format or mass-rename concurrent production material while qualifying a lane.

For what is known to be incomplete, read [limitations](docs/limitations.md); for exact runtime configuration see [configuration](docs/operations/configuration.md); for diagnosis see [troubleshooting](docs/troubleshooting.md).
