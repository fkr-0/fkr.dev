# nilmsp Release Assembly

**40C3 preview, 29 December 2026.** [Read the article](https://fkr.dev/blog/nilmsp-at-40c3/) or [open the manual (PDF)](https://fkr.dev/assets/writing/nilmsp-40c3.pdf) or open the [handbook, draft specification and test record](https://github.com/fkr-0/fkr.dev/tree/main/docs/nilmsp). Stage 3 ran, but the clean example suite failed. No binary release is available here. Paths below describe the source tree.

**Current target: 0.2.1 (release candidate; qualification pending).** References to the 0.1.x-era tests and scripts are historical or compatibility names, not the current release version.

`release/` contains the canonical, copy-based release layout extracted from the nilmsp monorepo. This is the source of truth for all published packages.

## 📦 Packages

| Package | Purpose | Status |
|---------|---------|--------|
| **nilmspc/** | Compiler, bootstrap, specifications, and golden tests | 🔄 Active |
| **nilmsp-stdlib/** | Standard library sources and test suite | 🟡 Curated core stable; broader modules experimental |
| **nilmsp-integrations/** | Emacs, nREPL, and editor integrations | 🟢 Stable |
| **nil-toolkit/** | User-facing `nil` CLI and tools | 🔄 Active |
| **nilmsp-tools/** | Internal/shared scripts only; not part of the installed runtime archive | 🟡 Scripts-only |

The [0.2.1 release-scope reconciliation](docs/RELEASE_SCOPE_0_2_0.md) distinguishes the four shipping package families from scripts-only helpers and the separately developed experimental Tea/TUI/Lip Gloss/Bubbles packages. This is a **candidate scope**, not a freeze or an assertion that the current checkout has passed all gates.

## 📋 Release Architecture

```
release/                           ← Canonical release assembly (copy-based)
├── .github/
│   ├── instructions/
│   │   └── nilmsp.instructions.md ← Development guidelines
│   ├── prompts/                   ← Structured workflows (code review, golden test debugging, performance profiling)
│   ├── hooks/                     ← Auto-format on save
│   └── AGENTS.md                  ← Agent registry and task recommendations
├── nilmspc/                       ← Compiler + bootstrap + tests
│   ├── compiler/
│   ├── src/                       ← Compatibility root (src-cl, src-nl, src-nim-host)
│   ├── docs/
│   ├── bootstrap/
│   ├── tests/
│   └── README.md
├── nilmsp-stdlib/                 ← Standard library
│   ├── *.nl                       ← NL source modules
│   ├── tests/
│   └── README.md
├── nilmsp-integrations/           ← Editor integrations
│   ├── emacs/
│   ├── nrepl/
│   └── README.md
├── nil-toolkit/                   ← User toolkit
│   ├── bin/
│   ├── src/
│   └── README.md
└── nilmsp-tools/                  ← Shared tooling
    └── scripts/
```

## 🔄 Migration & Refresh Policy

- **Copy-based**: All packages are extracted copies, not symlinks or references
- **No external dependencies**: `release/` must not reference files outside `release/`
- **Refresh workflow**: Run `release/migrate.sh` to synchronize packages from monorepo
- **Legacy paths deprecated**: Symlink-based assembly (`release/nimlisp`, `release/stdlib`, `release/integrations`) no longer used
- **Source of truth**: `release/` is the canonical 0.2.1 candidate source tree; the freeze/tag still require full release qualification

## 📊 Release Readiness Checklist

### Phase 1: Foundation ✅
- [x] Package structure organized and documented
- [x] Development instructions created (`.github/instructions/nilmsp.instructions.md`)
- [x] Agent system set up (nilmsp Specialist agent + seniordev + Explore)
- [x] Code review workflow added (`nilmsp-code-review.prompt.md`)
- [x] Auto-format hook configured (`.github/hooks/format-on-save.json`)
- [x] AGENTS.md registry created

### Phase 2: Tooling & Diagnostics 🔄
- [x] Golden test debugger workflow (`nilmsp-golden-test-debugger.prompt.md`)
- [x] Performance profiler workflow (`nilmsp-performance-profiler.prompt.md`)
- [ ] Compiler diagnostics integrated (error-reporter, sourcemap)
- [x] LSP first-release lifecycle/diagnostic/symbol/hover/definition/formatting contracts passing
- [x] Linter first-release delimiter/trailing-whitespace rules and JSON/stdin interface passing
- [x] Formatter first-release fixture/idempotence/CLI baseline passing
- [x] Raw-mode TUI REPL and framed-bencode nREPL baseline passing

### Phase 3: Testing & Verification 🔄
- [x] Golden test runner stable
- [x] Bootstrap verification (stage1 → stage2 → fixed-point)
- [x] Syntax-tools release smoke tests passing
- [x] LSP integration and persistent stdio wrapper tests passing
- [x] Curated `cli/basic` argument helpers covered in tier0
- [x] Typed CLI DSL registration/parsing/validation covered on C and JavaScript
- [ ] Cross-platform testing (Linux, macOS, Windows)

### Phase 4: Documentation 🟡
- [x] README.md (this file) comprehensive
- [x] Development guidelines (`nilmsp.instructions.md`)
- [x] Language handbook/reference set added (`nilmspc/docs/`)
- [x] Architecture documentation (`nilmspc/docs/ARCHITECTURE.md`)
- [x] Bootstrap contract documented (`nilmspc/docs/BOOTSTRAP_CONTRACT.md`)
- [x] API/reference docs for compiler commands and boundaries (`nilmspc/docs/API_REFERENCE.md`)
- [x] Tooling/TUI/nREPL baseline documented (`nilmspc/docs/TOOLING.md`)

### Phase 5: Release Preparation 🟡
- [ ] Version pinning complete (Nim version, dependency lockfiles)
- [ ] Release notes generator working (`scripts/changelog.sh` or similar)
- [x] Binary tarball staging target and checksum generation ready
- [x] Download & install instructions documented (`INSTALL.md`)
- [ ] Docker/package-manager recipes published
- [ ] Platform-specific builds verified
- [ ] Security audit completed

### Phase 6: Launch 🟡
- [ ] Beta release published
- [ ] Community feedback integrated
- [ ] Known issues documented
- [ ] Stable v1.0 released
- [ ] Long-term support plan established

## 🚀 Quick Start

### For Compiler Development
```bash
cd release/nilmspc/
make test                           # Run golden tests
make bootstrap-verify               # Verify fixed-point
make tooling                        # Build lint/fmt/LSP executables
make examples-test                  # Run C + JavaScript examples
make -C ../nil-toolkit integration-test # TUI, nREPL, lint, LSP wrapper tests
make install-check                  # Verify staged installed layout
```

### For Stdlib Development
```bash
cd release/nilmsp-stdlib/
./tests/run_v0_1_tier0.sh          # curated tier0 stdlib suite
```

First-release stdlib support should be treated as a curated core plus experimental modules. The covered CLI surfaces now include both `cli/basic` and the typed `cli/{dsl,core,parser,types,validation,help}` framework; `nilmprint/basic`, `types/basic`, portable classes/generics, and Result/Option are also curated. Rich-output/UI and platform-specific extension stacks remain experimental. See `nilmspc/docs/STDLIB.md`.

### For Tooling Integration
```bash
cd release/nil-toolkit/
make integration-test
./bin/nilm tooling
./bin/nilm repl
./bin/nilm nrepl --port 7888
./bin/nilm lsp
```

The installed command is `nil`; `nilm` remains a compatibility alias. Emacs uses `nilmsp-integrations/emacs/nilmsp-nrepl.el` with the nil-kit nREPL server.

### Refresh from Monorepo
```bash
cd release/
./migrate.sh                        # Extract packages from monorepo
git status                          # Review changes
git add -A && git commit -m "[release] Refresh packages from monorepo"
```

## 📌 Key Files

| File | Purpose |
|------|---------|
| `.github/instructions/nilmsp.instructions.md` | Development conventions and patterns |
| `.github/AGENTS.md` | Agent recommendations and task workflows |
| `.github/prompts/` | Structured workflows (code review, debugging, profiling) |
| `.github/hooks/format-on-save.json` | Auto-format configuration |
| `REPO_MAP.md` | Package dependency and organization map |
| `manifest.yml` | Package metadata and versioning |
| `migrate.sh` | Sync script to refresh from monorepo |
| `smoke-release-only.sh` | Quick smoke test for release build |
| `INSTALL.md` | Installation, staged packaging, C target, and JavaScript target guide |
| `CHANGELOG.md` | User-facing history for tagged releases |

## 🔗 Related Documentation

- **Install and package guide**: `INSTALL.md`
- **C/JavaScript examples**: `nilmspc/examples/README.md`
- **Language Spec**: `nilmspc/docs/nimlisp-spec.md`
- **Bootstrap Contract**: `nilmspc/docs/BOOTSTRAP_CONTRACT.md`
- **Release history**: `CHANGELOG.md`
- **Compiler Architecture**: `nilmspc/docs/module_design.md`
- **Testing Guide**: `.github/instructions/nilmsp.instructions.md` (Testing & Golden Verification section)

## 🛠 Maintenance

### Regular Tasks

| Frequency | Task | Command |
|-----------|------|---------|
| Weekly | Refresh from monorepo | `./migrate.sh` |
| Per commit | Auto-format | (automatic via hook) |
| Pre-release | Run smoke test | `./smoke-release-only.sh` |
| Per PR | Code review | Type `/nilmsp-code-review` in VS Code |

### Troubleshooting

**"Golden test diffs seem wrong"**
→ Use `/nilmsp-golden-test-debugger` prompt for analysis

**"Compiler is slow"**
→ Use `/nilmsp-performance-profiler` prompt for profiling

**"Not sure if code is idiomatic"**
→ Use `/nilmsp-code-review` prompt or invoke `/nilmsp` (nilmsp Specialist agent)

## 📞 Support & Contribution

See `.github/instructions/nilmsp.instructions.md` for development guidelines, code review checklists, and common tasks.
