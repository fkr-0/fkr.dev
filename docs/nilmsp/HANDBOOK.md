# nilmsp Design Handbook

**Status:** design handbook and contributor guide  
**Audience:** language users, compiler contributors, tool authors  
**Normative companion:** [`nimlisp-spec.md`](nimlisp-spec.md)

---

## 1. What nilmsp is

nilmsp is a small Lisp-family language that transpiles to Nim. It is deliberately close enough to Nim that the generated code remains inspectable and useful, while adding Lisp affordances: uniform forms, macros, code-as-data, small syntax, and an interactive-friendly compiler architecture.

The strategic bet is simple:

```text
nilmsp source
  -> nilmsp compiler
  -> readable Nim
  -> Nim C backend / Nim JS backend / native Nim tooling
```

This avoids writing independent C and JavaScript backends for the Lisp. The Nim compiler stays responsible for target-specific lowering, type checking, optimization, and platform integration.

### One call in two builds

Put this in `forty.nl`. The macro receives syntax, so the expression at its
call site appears twice. Bind an effectful argument once before passing it in.

```lisp
(file-pragma :mode :prod)
(defmacro twice (x)
  `(+ ,x ,x))
(defn step ((x :int)) :ret :int
  (+ x 1))
(echo (twice (step 19)))
```

From `release/nilmspc` with a built compiler, run

```sh
bin/nilmspc -i forty.nl -o forty.nim
nim c -d:release -r forty.nim
nim js -d:release forty.nim
node forty.js
```

Both print 40. Change the first line to `(file-pragma :mode :dev)` and
emit to `fortydev.nim` for inspection. Look for `step_cell`, the setter
`set_step_impl`, and calls through `apply(env, …)`. The host supplies that
environment. To ship this example restore `:prod`, regenerate the Nim and
check for `echo((step(19) + step(19)))`. The Nim optimization flag alone
cannot remove the dynamic semantics. Explicit bridges still matter.

The compiler-backed REPL and image snapshots are separate facilities.
Image Core v1 saves selected data and source metadata, validates links
before restoring state, and excludes native pointers and running stacks.

## 2. Design principles

### 2.1 Nim-shaped Lisp, not Common Lisp on Nim

nilmsp borrows Lisp syntax and macro power, but it should not pretend Nim is a generic assembly target. When Nim has a strong native concept, nilmsp should usually expose it rather than hide it.

Examples:

- Procedures map to Nim `proc`.
- Optional explicit types map to Nim type syntax.
- Pragmas are curated Nim pragmas.
- `: auto` is the default escape hatch for inference.
- C and JavaScript portability is inherited from Nim rather than reinvented.

### 2.2 Readable generated code

Generated Nim should be understandable to a Nim programmer. This creates a strong constraint on the emitter: prefer direct Nim syntax over opaque helper calls. Runtime helpers are allowed, but they should be deliberate and documented.

### 2.3 Small seed, richer self-hosted layer

The compiler bootstraps from a small Common Lisp seed. The seed must stay boring and stable. Language richness belongs in the self-hosted nilmsp layer through macros and compiler code written in nilmsp itself.

### 2.4 Explicit host boundaries

Compiler semantics belong in canonical NL, including source-map policy, macro evaluation, dynamic dispatch, module loading, diagnostics and Image Core. The recent host migration replaces their separately maintained semantic Nim implementations with NL-owned declarations and algorithms. Generated Nim remains the target representation.

Physical filesystem, process, standard I/O, byte ownership, native callbacks and other platform operations remain explicit boundaries. Declared primitives carry ABI identity, types, effects and exceptions; physical providers must not hide name resolution, evaluation or compiler policy. Raw Nim is an explicit interop facility, but the compiler source-completeness goal allows no semantic raw islands. See the migration and qualification rules in section 5.

### 2.5 Fixed-point stability is a language quality gate

For a self-hosting compiler, correctness includes stability of its own generated output. The current strict driver compares Stage1 and Stage2 compiler source output byte-for-byte; a bounded three-stage regression also checks Stage2 and Stage3 output for 17 selected compiler modules. Host snapshot lineage uses a separate canonical-token comparison. These checks have different coverage and must not be conflated. Section 5 describes the recommended extension to independent stage emission plus reviewed goldens; it is not yet a full-host release gate.

## 3. Mental model

The language has three layers:

```text
Surface language
  User-facing forms, macros, typed parameters, module forms.

L0 core
  Small set of forms the seed compiler understands directly.

NL-owned host/runtime spine
  Canonical NL semantics, generated Nim snapshots and explicit physical boundaries.
```

A feature is healthy when it can answer these questions:

1. What is its surface form?
2. What L0 form or emitter intrinsic does it lower to?
3. What generated Nim should it produce?
4. Which tests or fixed-point checks protect it?
5. Does it require a host/runtime boundary?

## 4. The language at a glance

```lisp
(import std/strutils)

(def greeting "hello")

(defn shout ((name :string)) :ret :string
  (toUpperAscii (str greeting ", " name)))

(defn main () :ret :void
  (echo (shout "nilmsp")))
```

The compiler emits Nim-like code. Symbols are normalized for Nim identifiers: kebab-case becomes camelCase, predicates drop `?`, exported names receive Nim `*` where applicable, and Nim reserved words are escaped or adjusted by the emitter.

## 5. Project architecture in one page

```text
release/nilmspc/
  src/                 Common Lisp seed compiler
  src-nl/              self-hosted nilmsp compiler sources
  src-nl/host/         host NL leaves and deterministic generated Nim snapshots
  src-nim/             syntax tools, LSP, support tools
  tests/               host tests, golden tests, syntax/LSP tests
  bootstrap/scripts/   stage1/stage2 fixed-point pipeline
  docs/                specification, handbook, release docs
  bin/                 local compiler artifacts (check version and origin)
```

### 5.1 Bootstrap stages and current generated-source behavior

```text
Common Lisp seed transpiles canonical NL
  -> Stage1 Nim sources -> Nim builds Stage1 compiler
Stage1 compiler transpiles the same canonical NL
  -> Stage2 Nim sources -> Nim builds Stage2 compiler
Stage2 compiler transpiles the same canonical NL
  -> Stage3 Nim sources -> Nim builds Stage3 compiler for executable qualification
```

A stage number identifies a compiler generation. Thus Stage2 source is normally
emitted by the Stage1 compiler; Stage3 source is emitted by Stage2. Comparing
**Stage2/Stage3 source trees** differs from running **Stage2/Stage3 executable
compilers** on an additional common input corpus. Record which comparison a
qualification actually performs.

The current build has two generated-source arrangements:

- Main `src-nl/*.nl` compiler modules are transpiled into isolated build output.
- `src-nl/host/*.nim` snapshots remain alongside canonical NL owners. Stage1
  checks the configured snapshot subset, copies the host directory into its
  build tree, and regenerates registered primitive-host bindings there. Nim
  imports and host tests still consume these generated compatibility paths.

The source-boundary gate separately regenerates all recognized generated
snapshots through their declared generator and checks canonical Nim-token
agreement. This tolerates specified formatting/style differences and is **not**
the strict byte-exact stage comparison. The older host-snapshot script covers
only its explicit module list; invoking it does not prove all-host coverage.

Saving generated Nim is a bootstrap/test arrangement, not a language requirement.
Ordinary NL programs may transpile directly into build output without committing
Nim. NL is authoritative; contributors edit the NL owner and regenerate its
snapshot, rather than maintain a second semantic implementation in Nim.

### 5.2 Recent removal of handwritten compiler Nim — 2026-10-06 to 2026-10-08

The historical inventory (host-semantic-inventory-20261006.md) identified 21
handwritten semantic host entries. The following table accounts for the full
set: 19 paths now have canonical NL-generated replacements, and two unreachable
legacy implementations were deleted. Names below are relative to `src-nl/host/`.
This records source ownership, not blanket independent approval of every packet.

| Former semantic Nim paths | Resulting ownership |
| --- | --- |
| `node.nim`, `types.nim` | NL AST/type models and operations, generic/compatibility operations, rendering, public generated facades; native Node UID remains an explicit physical leaf |
| `reader.nim`, `syntax.nim` | NL tokenization, parser, callback policy, syntax construction and matching; generated declarations preserve public callback/registry ABI |
| `env.nim` | NL binding/cell models, environment state, lookup/registry/metadata policy, compiler AST observations and public forwarding declarations |
| `session.nim` | NL CompilationSession ownership, initialization/reset policy and generated public re-export facade |
| `dynamic_value.nim` | NL dynamic value model/operations, collection conversion and public rendering/overload bridges |
| `module_system.nim`, `module_compile_bridge.nim` | NL import/classpath, artifact/cache/freshness policy, macro wiring, recursive compilation and callback bridge declarations |
| `call_runtime.nim`, `vm_adapter.nim` | NL call dispatch/evaluation policy, adapter behavior and generated runtime declarations |
| `compiler_runtime.nim` | NL compile/run orchestration, process cleanup/exit decisions, file selection and provider selection; physical effects retain explicit boundaries |
| `sourcemap.nim` | NL origin/lookup/serialization/path/sidecar lifecycle policy and session/environment adapters |
| `error_reporter.nim`, `nlerror.nim` | NL diagnostics, context/mapping/snippet and error/CLI handling policy, generated production facades |
| `effects.nim` | NL declarations for the shared eight effect marker identities; no replacement effect taxonomy |
| `print.nim`, `util.nim`, `terminal_ui.nim` | NL formatting/pure helper semantics and public compatibility surfaces; surviving terminal/physical seams have separate attribution |
| `indirect.nim`, `nlerror_integration.nim` | Deleted as unreferenced legacy implementations; live NL callable lowering and diagnostic modules supersede them. No source-parity promise for the removed standalone internal APIs |

Previously generated macro/VM modules remain NL-owned; they are not additional
handwritten-module removals. `image_core.nim` was already generated, but its
owner initially hid the implementation in one large raw Nim form. Replacing that
form with structured NL is a separate semantic migration, not a filename removal.

All four historical compiler-semantic raw islands were removed:

| Historical identity | NL-owned replacement |
| --- | --- |
| `RAW-001` | Structured import model, syntax parsing and import helpers in `compiler_imports.nl` |
| `RAW-002` | NL import emission/orchestration, artifact/output-directory and alias/bundle/select policy |
| `RAW-003` | NL compiler CLI argument/help/version/compile/run and exit policy |
| `RAW-004` | Structured NL Image Core snapshot/relink/thaw/persistence semantics |

Additional closure work replaces raw CLI host-effect adapters with explicit
structured declarations and lowers the backend main guard through
`(compiler-entrypoint compiler-cli-main)`, rather than arbitrary target text.
Nim retirement (sh-retired-legacy-host-modules-20261008.md),
Image Core raw removal (sh-image-core-raw004-elimination-20261008.md),
CLI boundary removal (sh-cli-host-effect-raw-elimination-20261008.md) and
backend entrypoint closure (sh-backend-entrypoint-raw-closure-20261008.md)
document those distinctions.

The 2026-10-08 progress review (stronger-selfhost-progress-review-20261008.md)
observed zero classified semantic Nim/raw, provider and backend boundary debt,
no drift or lineage failures, **93 reproducible generated Nim files**, and 12
verified providers. The count includes split model/operations/policy modules and
facades; it is not a feature count, runtime-image count or behavioral test count.
The observation comes from a changing working tree and is not qualification of
one immutable release revision. Remaining physical Nim, Nim's backend, the CL
seed and `src-nim/` tooling are not claimed to have been removed.

### 5.3 Recommended snapshot role: reviewed goldens plus independent stage parity

**Recommended next qualification behavior; not yet implemented for the full
host set.** Retain the generated Nim as reviewed reference goldens, and generate
actual stage outputs independently in fresh build directories. The eventual
build can consume those fresh outputs instead of copying committed snapshots.
Removing copied-input dependence is a separate build/test migration.

For one immutable source revision, pin the NL input set, compiler executable
hashes, Nim toolchain, options, generator version and primitive/provider manifest.
The corpus must include the main compiler modules and every canonical host NL
owner, including facade, model, operations, policy and declared-primitive modules.
An explicit manifest must reject missing, duplicate or unexpected outputs.

1. Build fresh Stage1 and Stage2; generate Stage3 sources with Stage2, compile
   Stage3, and smoke its executable. Keep each stage's host generation and caches
   isolated, with no fallback to a preexisting installed compiler or saved Nim.
2. Compare Stage2 and Stage3 compiler source trees directly, including freshly
   emitted host modules. Their copied dependencies do not count as parity proof.
3. Run the actual Stage2 and Stage3 executable compilers on the same pinned NL
   corpus into two additional fresh directories. Compare their emitted Nim
   byte-for-byte, then compare each output with its reviewed reference golden.
4. Compile and run the relevant generated consumers and differential suites;
   exercise primitive/provider substitution and injected failures. Preserve
   public nominal identities, callbacks, effect contracts and sidecar lifecycle.

```text
same canonical NL corpus
  -> Stage2 executable -> fresh output A --+
                                          +-> A = B: compiler emission stability
  -> Stage3 executable -> fresh output B --+

reviewed reference goldens G
  -> A = G and B = G: reviewed output has not changed
```

Stage parity proves stability; golden agreement proves continuity with reviewed
output. Neither proves behavior by itself: both stages and a golden can share a
bug. A golden must never be copied into the output under comparison. Generated
metadata must be deterministic; compare a consistently produced header/body
format, with any excluded metadata stated explicitly. Do not silently casefold,
trim whitespace or use permissive token normalization for this byte-exact gate.

Golden changes are explicit reviewed updates: change canonical NL/emitter inputs,
regenerate into a temporary directory, inspect the diff, run stage parity and
behavioral checks, then accept the new golden. CI only checks goldens; it must not
refresh them automatically. Until this workflow exists, describe current host
lineage, selected-module fixed point and runtime evidence separately.

### 5.4 Source-complete qualification remains a separate release decision

Zero source-boundary debt is a prerequisite. Promotion still needs a stable
revision, green boundary regression tests, fresh complete stage/bootstrap and
installed-artifact provenance, primitive ABI/effects/provider conformance,
runtime differential evidence and an independent final audit with CI enforcement.
The earlier progress review found an obsolete assertion requiring semantic debt
to stay above zero. Commit `fa9e170` replaces it and the retired handwritten-facade
assertions with zero-debt and generated-lineage checks; the focused suite passes
6/6 with its negative mutation checks retained. Other integration/review gates
remain separately required.
Use the current roadmap (ROADMAP.md) for acceptance order and updated evidence.

## 6. What counts as public API

The stable public surface is intentionally small:

- nilmsp source syntax described in `LANGUAGE_REFERENCE.md` (LANGUAGE_REFERENCE.md)
- compiler command usage described in `API_REFERENCE.md` (API_REFERENCE.md)
- release gate described in `RELEASE.md` (RELEASE.md)
- normative forms and semantics in `nimlisp-spec.md` (nimlisp-spec.md)

The internal compiler modules are usable by contributors, but not yet a compatibility-stable library API. Treat internal APIs as semistable unless explicitly marked stable.

## 7. Documentation map

Use this handbook as the top-level design story. For exact details:

- Reader grammar: `EBNF-L0.md` (EBNF-L0.md)
- Language reference: `LANGUAGE_REFERENCE.md` (LANGUAGE_REFERENCE.md)
- Normative spec: `nimlisp-spec.md` (nimlisp-spec.md)
- Raw Nim policy: `NIM_RAW.md` (NIM_RAW.md) and `RAW_NIM_POLICY.md` (RAW_NIM_POLICY.md)
- Bootstrap contract: `BOOTSTRAP_CONTRACT.md` (BOOTSTRAP_CONTRACT.md)
- Implementation guide: `IMPLEMENTATION.md` (IMPLEMENTATION.md)
- API reference: `API_REFERENCE.md` (API_REFERENCE.md)
- Release verification: `RELEASE.md` (RELEASE.md)

## 8. Contributor rule of thumb

When changing the language or compiler, update all four things together:

1. Source implementation.
2. Golden or host test.
3. Normative/manual documentation.
4. Fixed-point verification, if compiler output changes.

A change that passes unit tests but breaks fixed-point is not release-ready. A change that changes syntax or semantics without documentation is not complete.


## 9. Standard library release surface

The stdlib is part of the usability promise, but not every module in `release/nilmsp-stdlib/` should be treated as equally stable. First-release support should be curated by tier:

```yaml
supported_core:
  - unittest
  - strings
  - path_fileio
  - envfile
  - logging
  - os_shell
  - os_ext
  - cli/basic
  - nilmprint/basic
  - types/basic
candidate_if_tests_added:
  - combinators
  - functional
  - project
  - json
  - doc
experimental:
  - nilmui
  - threading
  - generics
  - internals_interaction
  - nrepl
  - extension modules
```

The supported core should be small enough that users can build real scripts and tools immediately:

- parse strings and paths,
- read configuration,
- print useful CLI output,
- write tests,
- define simple enums/structs/variants,
- run shell-ish workflows carefully.

The stdlib audit and promotion plan lives in `STDLIB.md` (STDLIB.md).

## 10. Practical first-release user story

A good first release should let a user do this without understanding the compiler internals:

```text
1. write a .nl file
2. import small stdlib helpers
3. compile it to Nim
4. compile/run through Nim C backend
5. explore forms in the C/JS TUI REPL
6. add a small unittest file
7. use the formatter/linter/LSP for basic editor feedback
8. connect an editor to the nil-kit nREPL when interactive evaluation is useful
```

That user story drives the release priorities:

- compiler fixed-point stability first,
- syntax-tool/LSP smoke reliability second,
- small tested stdlib third,
- a narrow verified TUI/nREPL tooling layer fourth,
- larger UI/runtime-image systems after the core path is stable.

## 11. Design checklist for release candidates

A component is first-release ready when all of these are true:

- It has a stable import or command name.
- It has a documented purpose and one minimal example.
- It has smoke tests that can be run by the current release tooling.
- It does not depend on old paths outside `release/`.
- It does not require users to understand `nim-raw` or bootstrap internals.
- It has explicit side-effect and error behavior if it touches files, shells, network, or processes.

This applies to stdlib modules as much as compiler features.
