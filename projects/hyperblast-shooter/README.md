# Hyperblast Shooter

Hyperblast Shooter is a deterministic five-stage browser shoot-em-up built with TypeScript, PixiJS 8 and the local `@arcade/runtime` package.

## Play loop

1. Choose one of the five authored stages from the title overlay.
2. Move with WASD or arrow keys, hold Shift to focus, fire with Space, bomb with X and pause with Escape. On touch devices, drag in the playfield to move, hold the fire zone to shoot, and tap the special zone to bomb; optional mobile auto-fire reduces multi-touch load.
3. Clear the stage's wave schedule, mid-boss and multi-phase final boss.
4. Review the stage result and local stage best, then restart or advance to the next stage.

High scores/results use a versioned `@arcade/runtime/storage` seam. Corrupt or older local records fail soft and migrate without entering deterministic simulation/replay state.

## Content and assets

- Stages 1–5: Neon Drift Expanse, Orbital Furnace, Chrome Meridian, Verdant Hive and Hyperglass Corridor.
- Production ship and VFX sprite banks are runtime-loaded and bounded through pooled Pixi frames.
- Stage 4/5 bosses use a dedicated late-boss sprite atlas with distinct four-frame animations for Brood Lens, Queen Recursor, Echo Composite and the Hyperblast Engine.
- Music uses the complete 21-track v3 Hyperblast score: each stage advances through combat A, mid-boss, combat B and boss cues, with Residual Light closing Stage 5. The pack carries Sample Lab and Overtone Sampler reference lineage metadata; the deterministic procedural Web Audio engine remains as a fail-safe when a score asset cannot be loaded.
- Narrative presentation is deliberately outside deterministic simulation state: every run opens with an in-universe exchange, early enemy contact receives live dialogue, and mid-boss/boss/result states continue the stage story without changing replay behavior.
- The 2:3 playfield is constrained by both viewport width and dynamic viewport height so portrait/desktop layouts scale vertically rather than assuming a fixed 720px field.

## Development

Run the release-development gate with:

    pnpm check

The game owns a fixed 60 Hz simulation. Gameplay code must not depend on wall-clock time, ambient randomness, audio timing or browser storage side effects.
