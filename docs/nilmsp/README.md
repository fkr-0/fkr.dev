# NilMSP at 40C3

**29 December 2026 · Development preview · 0.2.1 release on hold**

[Read the article](https://fkr.dev/blog/nilmsp-at-40c3/) · [Manual (PDF)](https://fkr.dev/assets/writing/nilmsp-40c3.pdf) · [Design handbook](HANDBOOK.md) · [Language specification](nimlisp-spec.md)

The manual follows a source checkout. The handbook explains implementation choices. The specification is draft 0.3, a document revision independent of the package version. Source paths and development reports mentioned throughout refer to the compiler repository. This preview distributes documentation and small examples only.

## What was tested

Linux x86-64, Nim 2.4.4, Node 26.15.1. The clean source revision was `1134d28f1a19efa56fae7fbcf777a5be5e8c352b`. The working directory contained additional edits. A result from one tree cannot qualify the other.

| Input | Observation |
| --- | --- |
| Clean revision | 19 release tests passed. The Common Lisp seed produced Stage 1. Stage 1 built Stage 2, which built Stage 3. Each adjacent pair matched byte for byte on the 17 selected generated Nim modules. Both later executables reported 0.2.1. |
| Clean Stage 3 | The macro golden ran on C and Node. The full examples gate stopped at an undefined lowercase `score` in the generated portable report. |
| Clean Stage 3 with working-tree examples and library | The corrected report uses `(call (type-ident Score) …)`. The native and Node reports matched. The CLI, target probes and browser bundle built successfully. |
| Working tree | 20 focused release metadata and guard tests passed. A fresh bootstrap stopped at the pinned source hash for `node_runtime_primitives.nl`. The bundled compiler reports 0.2.0. |
| Both trees | The Image Core test passed, including round-trip, missing link rejection and rollback after malformed input. |
| Working tree with bundled compiler | The browser greeting updated the DOM in headless Chromium. Both compiler-backed REPL probes returned 5. The tutorial printed `answer=8` and `result=8`. |

## Repeat the compiler check

From a clean source checkout with SBCL, the seed dependencies, a C toolchain, Nim and Node available, start in `release/nilmspc` with an empty build directory. Use a fresh second output root for the third generation. The script always names its input stage1 and output stage2. In the second invocation these paths represent generations two and three.

```sh
set -eu
bash bootstrap/scripts/make-stage1.sh
bash bootstrap/scripts/verify-fixed-point.sh --publish-stage2
mkdir build/third
ln -s ../stage2 build/third/stage1
ln -s ../primitive-hosts build/third/primitive-hosts
NILMSP_BUILD_ROOT="$PWD/build/third" bash bootstrap/scripts/verify-fixed-point.sh --publish-stage2
export NILMSPC="$PWD/build/third/stage2/nilmspc"
"$NILMSPC" --version
"$NILMSPC" -i tests/golden-l0/macros.pass.001-defmacro.nl -o build/twice.nim
nim c -r --hints:off build/twice.nim
nim js --hints:off build/twice.nim
node build/twice.js
python3 tests/host/test_image_core.py
NODE="$(command -v node)" make examples-test
```

The last command exposes the example failure on the clean revision. The comparison reuses native provider objects. Generated-source equality alone says nothing about binary identity, provider independence or performance.

| Local executable | SHA-256 |
| --- | --- |
| Stage 1 | `fdf7a75ad8c99347ce6d590c611c22268f72d56f7007a09342790a2809856d90` |
| Stage 2 | `bc5b4a825f90ecf26eccd75fc43bf6f4d793be91290ffc9926090c7e871ae173` |
| Stage 3 | `915bbbc9bd2dec6fa4b84975743c7464a7080d1429e44b54b0e6154ce8ffc09c` |

## The historical Onionmine comparison

The archived summary in `release/nilmspc/examples/onionmine-benchmark/RESULTS.md` records Linux x86-64, Rust 1.94.1, Nim 2.2.10, libsodium 1.0.22 and OpenSSL 3.6.3. On 29 August 2026 the single-core median was 69,535.42 complete addresses/s for NimLisp via Nim/C and 33,258.75 for Rust. Different crypto and randomness providers make this a comparison of two complete implementations. The raw sample files were build artifacts. No fresh timing or compiler speedup is claimed.

## Before tagging

Reconcile the example and provider changes, review the changed provider against its pinned provenance, and rebuild from a clean revision. Run the full release checks, including standard library, browser, editor and installed tools. Validate the reproducible archive, checksum and extracted installation. Confirm redistribution notices, version and package scope before tagging.
