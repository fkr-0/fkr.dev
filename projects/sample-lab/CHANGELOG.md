# Changelog

## 0.2.0 - 2026-12-16 (local candidate)

Coordinate Sample Lib 0.3.0 and updated local Python distributions; include interval preview, PCM chop ingestion, Android sync and relational retrieval contracts. Optional heavy providers and packaged desktop are excluded. Migrate and qualify using disposable fixture data only.

## 0.1.0 - 2026-09-30

### Added

- Initial source-control baseline for Sample Lab: the canonical Sample Lib backend/frontend integration, local orchestration, provider workers, documentation, production tooling, tests, and operator runbooks.
- Overtone/SuperCollider integration for deterministic render plans, exact-tone NRT production evidence, Ardour handoff tooling, and bounded audio transformation workflows.
- Native ACE tooling for generation, repaint/Retake/Flow-Edit, audio understanding, resumable receipts, and fail-closed quality evidence.
- Sample Intelligence integration, metadata enumeration, waveform/audition workflows, desktop workspace support, and maintained product-convergence evidence.
- A mutation-free `studio_transform.py plan` stage and Sample Lib `POST /v1/overtone/validate-graph` contract that qualify and normalize the concrete Overtone effect graph before editgraph mutation.
- Release qualification for current beat-forge artifacts and the ACE perceptual gate via `scripts/release_audio_evidence.py`.

### Changed

- Root Sample Lab release authority is normalized to `0.1.0` for the first repository release.
- Generated Sample Lib OpenAPI and TypeScript declarations include the graph-qualification endpoint; staged convergence remains adapter-based with no shared database/package migration.
- The packaged Library workspace receives the native supervisor's Sample Lib endpoint rather than assuming its own web origin is the API server.

### Quality / release boundary

- Root `uv` tests, system-doctor checks, documentation/contracts, Sample Lib backend checks, frontend checks, and the project release gate are the software release authority.
- Beat-forge render evidence must point to readable non-silent audio with matching SHA-256 hashes and successful Overtone/SuperCollider render receipts.
- ACE perceptual quality remains fail-closed: technical metrics do not become a listening verdict. If neither ACE understanding nor documented human audition is available, candidates remain blocked from audio delivery even when deterministic audio QA passes.
- Generated WAV/MP3/render trees remain reproducible local artifacts and are intentionally excluded from Git.

### Known limitations

- Optional heavy-provider execution still depends on local model/runtime availability and is not part of the default non-heavy release gate.
- Music-library real-remote execution remains intentionally unstarted without a repository-documented allowlisted SSH alias/root pair.
- TubeTape and other reference checkouts remain evidence/reference inputs rather than Sample Lab runtime dependencies.

## Pre-release integration snapshot (internal 0.2.0 metadata) - 2026-09-08

Before this repository received an initial Git release, the imported working snapshot carried internal Sample Lab/Sample Lib `0.2.0` labels and references to historical integration commits. Those records are retained in documentation and evidence for provenance; they are not the root repository's public release numbering.

### Added

- A fail-closed `scripts/studio_transform.py` operator workflow for Sample Lab discovery → authoritative interval/editgraph creation → Overtone `effect-graph/v1` rendering through the existing trusted reverse bridge, with deterministic cross-repository contract fixtures and path-redaction tests.
- A read-only, allow-listed `/v1/overtone/compatibility` preflight plus `studio_transform.py preflight`; render workflows reject installed Library/Studio contract drift before creating an editgraph while retaining mandatory render-time bridge negotiation.
- Reverse-bridge negotiation requires serial root/group graph capability before `fx.renderFile`, so graph-topology drift fails before stateful render RPC is sent.
- Architecture, migration, roadmap, and operator-runbook documentation for staged Sample Lab / Overtone convergence while keeping both products independently runnable.
- Tauri desktop runtime bootstrap for the embedded Sample Lib workspace.
- The Sample Intelligence 0.2.0 local-first assistance slice: deterministic features, durable vector indexing, similarity graphs, corpus-bound retrieval evaluation, path-redacted provider evidence, ADRs, fixtures, and integration contracts.
- Safe, resumable music-library metadata enumeration with explicit host/root allowlists, fixed read-only SSH metadata commands, deterministic checkpoints, and identity-bound Sample Lib WhoSampled graph projection.
- Product-convergence, desktop workspace, offline-cache, waveform/audition, Overtone-task, TubeTape-reference, and migration evidence.
- Agent-workflow governance for bounded transactional implementation packets with independent review and fail-closed recovery policy.

### Changed

- Sample Lib owns asset/editgraph/render/provenance authority, Overtone owns effect-graph and Studio rendering semantics, and Tauri remains lifecycle-only rather than becoming a parallel domain API.
- The embedded Sample Lib integration snapshot advanced to its own 0.2.0 line with typed operation progress, browser audition and waveform LOD/snap editing, Overtone edit tasks, offline read caching, asset curation, maintained WhoSampled knowledge, and closed generated OpenAPI/TypeScript contracts.

### Safety / evidence

- No remote music-library host was contacted by the pre-release snapshot without an allowlisted target.
- TubeTape remained reference-only evidence and was not promoted into the runtime dependency graph.
