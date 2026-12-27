# Changelog

All notable changes to `fkr.dev-renderer` are documented in this file.

The project predates formal version tracking. `0.1.0` is the first SemVer-tagged release; earlier repository history remains intentionally unversioned.

## [Unreleased]

## [0.2.0-rc.2] - 2026-11-14

### Added

- Added progressive project-showcase controls with category filtering, name/update sorting, durable static fallbacks, project visuals, and optional GitHub star/update enhancement.
- Added series-aware blog rendering with numbered chapter cards, article-level series context, chapter-aware document titles, and lazy Mermaid SVG rendering with inspectable source fallback.
- Added the five-part **ASUS SL101 Linux & Nura** series, including boot-chain, Grate/Mesa 25, and lightweight-desktop chapters plus integration notes and overwrite-ready in-flow photo slots.
- Added build-time regression coverage for Mermaid rendering and published-image metadata privacy.

### Changed

- Article metadata comments are now consumed before Markdoc rendering instead of appearing as body paragraphs.
- NilMSP Effects and Sample Lab Infrastructure posts now carry explicit series/chapter metadata and render grouped beneath their overview posts.
- The checked-in Badger runtime now progressively enhances Projects and Mermaid content without making either live GitHub data or JavaScript rendering a prerequisite for readable static output.
- Production and E2E static builds now prepare Mermaid chunks explicitly before bundling the small Badger entrypoint.

### Fixed

- Corrected the static local-asset reference scanner so external and relative links cannot lock the test suite in an infinite loop.
- Aligned compact-header browser geometry checks with the shared 68px layout contract and made in-document anchor checks respect the actual DOM targets.
- Narrowed the mobile article readability regression to prose font-size floors rather than incorrectly rejecting compact table typography.
- Withheld three project links to unpublished NilMSP, SL101, and Sample Lab articles until those routes are explicitly approved for export, fixing the strict local-link release gate.

### Security

- Published raster images under `build/assets/blog/**` are auto-oriented and stripped of comment, EXIF, IPTC, and XMP metadata before image optimization; source originals remain untouched.

### Verification

- Current unit coverage passes 51 CLJS tests / 233 assertions plus 8 project-registry tests / 26 assertions.
- Fast runtime coverage passes 32 Badger/image tests, 2 Mermaid tests, 21 build contracts, and Biome with no findings.
- The SL101 generated pages preserve one overview plus chapters 1–5, render their in-flow image slots, and pass focused source/rendered privacy checks.


## [0.2.0-rc.1] - 2026-09-30

### Added

- Restored the canonical local Org→Markdown prebuild (~/org/roam → ~/blog_org) ahead of deterministic content ingestion, with explicit source overrides, fixture fail-closed behavior, stable generated anchors, content-addressed source signatures, and targeted compile-time cache invalidation.
- Added renderer-owned publication copies of the NilMSP effect-contract series, the ASUS SL101 native-Debian/upstreaming series, and the Sample Lab infrastructure series, linked back to their project entries.
- Added public project-registry entries for NilMSP / NimLisp, Android Infrastructure, and Sample Lab while retaining bandwidth3 as de-emphasized archived inventory pending authoritative release-date evidence.

### Changed

- Bundled, explicitly published project articles now remain available on normal blog/search/feed/sitemap surfaces even when externally sourced project drafts are disabled.
- The image-backed hero and compact navigation share the expanded project-portfolio interaction model across responsive layouts, with exclusive accessibility ownership and reduced-motion-safe handoff behavior.
- The managed ws-bridge workflow contract is restored in-repository with transactional mutation and independent review requirements.

### Fixed

- Updated the compact-header SSR regression contract to match the shipped direct Projects disclosure instead of obsolete mobile/desktop labels from the detached-popover design.
- Production content preparation no longer relies on fixture content implicitly and no longer invalidates unrelated Shadow CLJS incremental caches.


## [0.1.2] - 2026-09-09

### Added

- Added deterministic ImageMagick-tolerant visual regression baselines for the mobile header/About states and desktop Blog/Projects/Art/About page tops, plus an explicit baseline-update command and synthetic browser-test content snapshot.
- CI now tests supported runtime behavior on Node 20 and 22, runs browser e2e tests on Node 22, and fails when measured coverage drops below the repository's current regression floor.
- Added an explicit clean static-build command, production-copy asset minification, keyboard skip navigation, and a print stylesheet.
- Added canonical URLs, matching Open Graph/Twitter URL metadata, and `BlogPosting` JSON-LD with publication/modification dates on article pages.
- Added generated `robots.txt` with an explicit sitemap pointer, plus crawler-safe `noindex` handling on the standalone 404 page.
- Added a generated-site local link/asset checker covering route targets, image/script/style references, fragments, `srcset`, and CSS assets; the local release gate now runs it.
- Added a build-time RSS 2.0 feed at `/rss.xml` with configurable newest-post limits, canonical GUIDs, publication dates, summaries, author metadata, feed discovery in page heads, and a visible subscription link on the blog landing page.
- Promoted Projects into the public site/export path with a canonical `resources/projects.edn` registry.
- Added separate mandatory `:released?` and `:public?` decisions, structured release metadata, open project tags, curated links, and project search documents.
- Added `projects:validate`, `projects:list`, `projects:release`, `projects:publish`, and `projects:hide` operator commands plus a release/collection contract in `docs/project-registry.md`.
- Seeded the registry with public `fkr.dev-renderer` and `modrelease` entries, an explicitly unreleased/private writing-notes entry, and a first hidden inventory of already-tagged fkr-0 projects for later curation.
- Added semantic project-registry hardening for route tokens, SemVer/tag coherence, real release dates, safe public URLs, unique link kinds, unambiguous article ownership, and type/source agreement.
- Added `projects:audit` for optional local Git evidence checks, including release-tag presence and declared GitHub identity versus local `origin`, without making CI depend on sibling checkouts.
- Added required project description, stack, category, lifecycle status, notable-feature metadata, and optional featured-project emphasis across the canonical registry.
- Added a durable ws-bridge inventory audit documenting workspace aliases, shared repository identities, public-curation rules, and evidence-based exceptions.

### Changed

- Normal static builds now retain Shadow CLJS compilation caches, load Prism/Vega/MathJax only on pages that need them, and use dependency-correct Vega → Vega-Lite → Vega-Embed ordering.
- Content snapshots now reuse cached project enrichment when registry/local Git/file evidence is unchanged, with bounded refresh buckets for remote-only GitHub sources and an explicit `FKR_CONTENT_FORCE_REFRESH=1` escape hatch.
- Local math fonts now use `font-display: swap` to avoid invisible text during font loading.
- RSS ordering now uses parsed publication instants rather than raw timestamp strings, and the feed declares its renderer generator explicitly.
- RSS items with no prose summary now receive a deterministic title-based description, while Open Graph, Twitter Card, and article JSON-LD metadata always include an absolute social preview image.
- Sitemap URLs now use the same canonical trailing-slash form as page metadata and honor explicit output-path overrides through the shared route resolver.
- Global site navigation now marks the current page or parent section with visible active styling and `aria-current` state while leaving external links untouched.
- Polished typography and responsive reading rhythm with a 74ch prose measure, larger small-screen text, stronger page-heading hierarchy, overflow-safe prose/tables, and consistent light/dark/deep-dark focus indicators.
- Added semantic breadcrumbs to blog, project, and art detail pages, plus lazy/async image loading and full-size zoom links for Markdown and artwork imagery.
- Public project pages, search entries, and blog project labels now include only explicitly public projects, independently of formal release state; project-linked draft suppression still considers hidden projects.
- Project landing/detail metadata now includes current version/tag/release date, tags, and curated landing/docs/deployment/changelog/blog-style links.
- GitHub Pages and Docker/static export configs enable Projects while continuing to keep project-linked blog articles opt-in.
- Project mutations now validate the complete semantic contract before replacing `resources/projects.edn`; writes use flushed temporary-file replacement and atomic rename where supported.
- The renderer release gate now validates the live project registry explicitly, and Clojure registry contract tests run in the unit lane.
- Redesigned `/projects/` as a seven-category card portfolio with lifecycle/status indicators, stack badges, featured emphasis, archived de-emphasis support, category jump links, and an active/public project summary.
- Expanded the deliberately curated public portfolio to 28 projects after reconciling 116 ws-bridge workspace entries and 25 canonical `fkr-0` repository identities.

### Fixed

- Restored the large image-backed header's scroll transition into the compact top bar after the project-navigation redesign had replaced the compact state with an unrelated dark surface; both states now share the canonical header image while retaining the newer portfolio controls and glass treatment.
- Added source and browser regression contracts that require the compact header to preserve the hero image lineage through optimized `.webp` output.
- Hardened the generated 404 document with a semantic main landmark, dark color-scheme fallback, and explicit search-engine exclusion.
- Rebased relative links and images in imported project README/CHANGELOG content onto each captured GitHub source revision, preventing repository docs from becoming broken renderer-relative URLs.
- Fixed the global PGP-key link to use the deployed `/assets/key.asc` path instead of resolving `key.asc` relative to every nested page.
- Relative README/CHANGELOG paths for sibling local project repositories are now resolved against that project repository instead of the renderer checkout.
- Deployment verification now checks the Projects landing page and the `fkr.dev-renderer` project detail route.
- Corrected the local enrichment path for `signalcd-modern-poc` to the actual `e2e-col` checkout while preserving the publicly tagged `v0.0.2` release fact.
- Made project enrichment work for nested/shared Git repositories, avoiding unnecessary GitHub API fallback for portfolio products inside a parent checkout.
- Corrected Hyperblast Shooter from an unverifiable `v0.2.0` GitHub release claim to its locally evidenced `v0.0.1` release and current deterministic five-stage PixiJS campaign metadata.

### Verification

- Project validation reports 30 registry entries with 28 public projects; the current registry has three pre-existing metadata warnings for missing public destinations/release date.
- Cache-backed CLJS tests pass 37 tests / 174 assertions, project-registry tests pass 8 tests / 26 assertions, Badger runtime tests pass 16/16, fast static contracts pass 20/20, and Biome reports no findings.
- A synthetic static build verifies both header states resolve to the optimized `/assets/header.webp`, including the compact header's image-backed gradient/crop.
- The canonical local release gate reaches `test:full-static`, but that integration file remained silent and exceeded a bounded 420-second run on this host; full release-gate/browser completion is therefore not claimed for this commit.

## [0.1.1] - 2026-08-14

### Fixed

- Completed the self-hosted MathJax TeX font set under `/assets/fonts`, preventing runtime font 404s when equations use families that were present only in the legacy resource tree.
- Added a static contract that derives MathJax `.woff` filenames from the shipped bundle and verifies every referenced font exists at the deployed asset path.

### Changed

- Added the MathJax asset-completeness check to the fast contract lane.
- Rewrote repository setup/content guidance around the deterministic `content:prepare` prebuild, project-owned Shadow wrapper, production-like static build, and release gate.
- Clarified that `resources/media/` is generated content staging while durable renderer assets belong under `resources/assets/`.
- Updated `config.example.edn` with current optional source/cache/project keys and made the live `config.edn` explicitly machine-local.
- Archived superseded architecture/problem/design documents under `docs/reviews/` so historical findings are retained without presenting them as current operating instructions.
- Classified local tool state, generated Shadow outputs, external content inputs, review screenshots, and research scratch files in `.gitignore` so normal repository status remains actionable.

### Verification

- `pnpm run verify:release:local` passes 25 CLJS tests / 93 assertions, 12 badger runtime tests, 18 fast contracts, 35 full-static integration tests, Biome, revision stamping, and 2 Playwright browser tests.

## [0.1.0] - 2026-08-13

### Added

- Deterministic content prebuild with validated cached EDN input for the renderer.
- Explicit source provenance for blog exports, including source path, source tags, and content kind.
- Shared content schemas and focused content-selection, search-index, and site-assembly modules.
- Structured GitHub project ingestion with JSON parsing, token support, response caching, offline fallback, and revision-keyed project metrics.
- Dedicated Markdown TOC/normalization and dialogue-rendering namespaces.
- Playwright browser regression coverage for 390x844, 390x500, 768x900, and 1200x800 viewports.
- Reduced-motion behavior, state-aware theme-control labels, and accessible About dialog/scroll-region semantics.
- Responsive WebP generation for local art media plus an optimized WebP header asset.
- CI and GitHub Pages release/deployment workflows, build revision stamping, deployed-version verification, and a repository-local Playwright dependency.
- Deliberate Caddy security headers including CSP, referrer, permissions, COOP, frame, object, and content-type policies.
- Java compatibility wrapper for Shadow CLJS builds across the tested Java 17 and JDK 26 environments.

### Changed

- Moved SQLite, filesystem, Git, media-copy, and remote project side effects out of CLJS compilation into the explicit content prebuild stage.
- Reduced `config.cljs` to content/category/config composition and removed unused `PageRenderer` extension methods.
- Made header/banner geometry CSS-owned from first paint instead of runtime-injected responsive heights.
- Coalesced scroll-driven header transforms through `requestAnimationFrame`.
- Reworked About expansion to preserve scroll state, restore trigger focus, prevent content-click dismissal, and remain contained on short/mobile viewports.
- Removed the unused external Google Fonts request and made critical site CSS render-blocking in the document head.
- Reworked static integration tests to share one production build fixture instead of repeatedly rebuilding the site.
- Added source-signature and content-hash caches for content ingestion, project metadata, and generated image variants.

### Fixed

- Removed the erroneously published `About (Blog)` entry and its generated `/blog/bc4cea34-4516-4f5f-add7-f5dedbf8d034` route by filtering on explicit provenance rather than title heuristics.
- Fixed mobile compact-header width/alignment with classic scrollbars and removed `100vw` drift.
- Fixed About panel clipping on desktop, mobile, and short-height viewports.
- Fixed body-width jumps when opening About by reserving a stable scrollbar gutter.
- Fixed About text clicks bubbling into backdrop dismissal.
- Fixed theme-control accessible naming so current and next modes are exposed.
- Fixed malformed responsive-image post-processing around self-closing `<img />` markup.
- Fixed the CLJS test runner so failing tests reliably produce a non-zero process exit.
- Fixed JDK native-access/legacy Unsafe warning handling in the project-owned Shadow wrapper.
- Fixed a browser E2E race by waiting for both the expanded banner height and the About panel's settled opacity/transform before asserting containment.

### Security

- Added explicit static-server hardening headers and removed an unnecessary third-party font request.

### Verification

- `pnpm run verify:release:local` passes the CLJS unit suite, badger runtime tests, static/architecture contracts, Biome checks, full static integration suite, revision stamping, and Playwright browser smoke tests.
- The About/header viewport matrix was additionally exercised in five consecutive Playwright runs after the transition-settling fix.
- Post-deployment verification checks the published build revision and public `/blog/`, `/about/`, and `/art/` routes after GitHub Pages deployment.
