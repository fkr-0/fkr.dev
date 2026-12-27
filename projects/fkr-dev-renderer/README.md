# fkr.dev-renderer

Static renderer and browser-runtime layer for `fkr.dev`, built with ClojureScript/Reagent, Shadow CLJS, Node.js, and a small esbuild browser runtime (`badger`).

The build is intentionally split into a **side-effectful content prebuild** and a **deterministic renderer compile**. SQLite, Git, GitHub, exported Markdown, and media ingestion happen before ClojureScript compilation; the compiler consumes a validated cached snapshot.

## What this repo does

- Ingests blog, art, media, and the curated project registry into a deterministic content cache.
- Server-renders static HTML pages from CLJS page renderers.
- Builds and ships the browser enhancement bundle at `resources/assets/js/badger.js`.
- Self-hosts static assets, including MathJax fonts.
- Optimizes content images into responsive WebP variants.
- Validates static output, runtime contracts, browser geometry/focus behavior, and deployment revision metadata.

## Requirements

- Java 21 recommended (the Shadow wrapper also handles supported newer JDK warning flags)
- Node.js 20+
- pnpm 10+; CI/release workflows pin pnpm `10.28.0`
- ImageMagick for production/static image optimization
- Chromium installed through Playwright for the full local release gate

## Setup

```bash
pnpm install
cp config.example.edn config.edn
```

Edit `config.edn` for the local content sources. At minimum configure:

- `:blog-path` — Markdown/export source directory
- `:art-db-path` — SQLite art metadata source

Optional keys cover canonical blog Git history, org/media exports, and Instagram media. Projects are first-class content; `resources/projects.edn` records formal release state and fkr.dev publication state separately. See `config.example.edn`, `docs/TUTORIAL.md`, and `docs/project-registry.md`.

`config.edn` is machine-local and intentionally ignored.

## Core commands

```bash
pnpm run content:prepare       # acquire/validate content into target/fkr-content.edn
pnpm run projects:validate     # structural + semantic publication/release contract
pnpm run projects:list         # show release state, project URL, tag, tags, and links
pnpm run projects:audit        # optional local Git/tag evidence check
pnpm run projects:release -- <id> <version> <tag> <date> [kind=url ...]
pnpm run projects:publish -- <id>  # expose a curated project on fkr.dev
pnpm run projects:hide -- <id>     # keep it in inventory but remove public surfaces
pnpm run dev:web               # prepare content + watch badger + Shadow web build
pnpm run dev:devcards          # prepare content + watch badger + devcards
pnpm run build:badger          # rebuild checked-in browser runtime bundle
pnpm run build:static          # complete production-like local static build
pnpm run test:unit             # CLJS tests using deterministic fixture content
pnpm run test:fast             # badger tests + architecture/static contracts + Biome
pnpm run test:full-static      # expensive static generation integration suite
pnpm run coverage              # CLJS/V8 coverage report
pnpm run verify:release:local  # complete release gate including Playwright
```

Use `pnpm run shadow -- ...` rather than calling `shadow-cljs` directly in new automation; `scripts/shadow-cljs.cjs` keeps JDK behavior consistent across local, CI, and Docker builds.

## Build flow

```text
configured content sources
        |
        v
src/fkr/content_ingest.clj
        |
        +--> target/fkr-content.edn
        +--> target/fkr-content.signature.edn
        |
        v
Shadow CLJS / static renderer
        |
        v
build/
        |
        +--> responsive image optimization
        +--> build/build-revision.json
        +--> Playwright release smoke
```

Compiler-facing macros/readers load the validated cache through `src/fkr/content_cache.clj`; they should not regain direct database, Git, network, or source-filesystem side effects.

## Architecture boundaries

- `src/fkr/content_ingest.clj` — side-effectful acquisition/prebuild boundary
- `src/fkr/content_schema.cljc` — shared content contracts
- `src/fkr/content_selection.cljs` — pure publication/selection rules
- `src/fkr/search_index.cljs` — search document construction
- `src/fkr/site_assembly.cljs` — categories/pages/routes
- `src/fkr/config.cljs` — small application composition layer
- `src/fkr/pages/**` — static page renderers
- `src/fkr/markdown*.cljs` — generic Markdown, dialogue, and TOC rendering boundaries
- `src/js/badger/**` — browser-only runtime behavior
- `resources/assets/**` — durable versioned static assets
- `resources/media/` — generated/staged content media, not a source-of-truth asset directory

CLJS and browser JS communicate through rendered HTML hooks and generated artifacts. Do not directly import badger modules into CLJS namespaces.

## Validation and release

The authoritative local release gate is:

```bash
pnpm run verify:release:local
```

It covers CLJS tests, badger runtime tests, source/static contracts, Biome, the full static build suite, build revision metadata, and Playwright browser smoke across the viewport matrix.

SemVer is stored in `package.json`; release notes are in `CHANGELOG.md`; machine-readable release evidence lives in `docs/releases/`. Release tags are annotated `vX.Y.Z` tags and should only be created after the exact release commit passes the gate.

The fkr.dev project inventory is `resources/projects.edn`. Every project has explicit `:released?` and `:public?` decisions; entries may also record current version/tag/date, landing/docs/deployment/changelog/blog/media links, and discoverability tags. After a project's own release completes, use `pnpm run projects:release -- ...` to advance release metadata; publication is controlled separately with `projects:publish` / `projects:hide`. See `docs/project-registry.md`.

## Troubleshooting

- Missing content: run `pnpm run content:prepare` first and inspect the generated cache/signature.
- Missing media: verify the configured external content source can supply the referenced file; do not hand-maintain generated `resources/media/` as the canonical source.
- Browser/runtime regressions: run `pnpm run test:fast`, then the relevant Playwright E2E test.
- Static asset regressions: run `pnpm run test:contracts` or `pnpm run test:full-static`.
- JDK native/Unsafe warnings: use the repository Shadow wrapper instead of invoking Shadow directly.

## Documentation

- `AGENTS.md` — architecture, repository invariants, and development/release discipline
- `docs/TUTORIAL.md` — content and About onboarding
- `docs/project-registry.md` — project collection, publication state, metadata, and release updates
- `docs/contracts/` — runtime/layout contracts
- `docs/releases/` — release evidence
- `docs/reviews/` — historical audits, explicitly non-current

## Blog Project Type Codes

Use short `@project-type` codes in blog article metadata/content to mark implementation lineage and enable filtering/grouping in future renderer features.

Initial code set:

- `@modrelease-2`: posts centered on the Rust/X11 modifier-release preview navigation project (`modrelease-2`).
