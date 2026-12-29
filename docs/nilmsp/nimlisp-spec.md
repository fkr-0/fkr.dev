# NimLisp Language Specification

**Version:** 0.3-draft  
**Status:** Normative — supersedes `nimlisp-spec.yml` for prose descriptions;
the YAML remains a machine-readable summary.

---

## Table of Contents

§1 Meta & Design Principles  
§2 Reader & Syntax  
§3 Core Forms (L0) — §3.1–§3.17  
§4 Parameter Conventions  
§5 Typing  
§6 Macros  
§7 Pragmas  
§8 Emission Rules  
§9 Runtime Semantics: Layers & Bridges  
§10 Module System  
§11 Primitives  
§12 Interop  
§13 Exceptions  
§14 Host Spine  
§15 Source Maps  
§16 CLI  
§17 Testing Requirements  
§18 Goldens Index  

---

## §1 Meta & Design Principles

### §1.1 Goals

1. A tiny Lisp that **transpiles to readable Nim**.
2. Piggyback Nim backends to target **C and JavaScript** without new code generators.
3. Static types via opt-in annotations, defaulting to Nim's `: auto` where safe.
4. Readable output (Fennel-style): prefer direct Nim syntax over helper runtime.
5. Pragmas first-class but constrained to a curated, portable subset.
6. Small portable prelude; platform seams behind compile-time gates.
7. Simple hygienic macros (host: Common Lisp seed) with predictable, single-phase expansion.

### §1.2 Targets

- Default Nim version: `>= 2.0` (relies on `: auto` and proc literals)
- Supported backends: `c`, `js`

### §1.3 Seed vs NL (L0 vs Ln)

- **Seed (CL, L0):** Reader + expander + small core semantics used to compile the NL
  compiler. Kept tiny, stable, and boring.
- **NL (Ln):** Everything else — sugar, features — implemented as macros lowering to L0
  + emitter intrinsics.
- **Host spine (Nim):** A few Nim helpers that are NOT generated from NL (Env, Cell,
  fcall, optional dynlib loader). Part of the bootstrap contract.

### §1.4 Compiler phase boundary

Both seed and self-host compilers use the same semantic ordering:

```text
read / macroexpand
      │
      ▼
collectRequirements(AST)
      │
      ▼
lower each runtime form exactly once
      │
      ▼
assemble explicit + inferred imports, metadata, and lowered body
```

Target-library dependency discovery is an **analysis phase**, not a trial render.
The compiler must never dry-emit a form and suppress an emitter exception merely
to discover imports. After `collectRequirements`, lowering is forbidden from
introducing a previously unknown requirement; doing so is a compiler error. This
keeps emitter-side requirement hooks, while they exist, as redundant assertions
rather than hidden semantic discovery.

`TypeRec.imports` carries the intrinsic dependencies of structured type forms
such as `Option`, table variants, `HashSet`, and `Future`. Raw `(:nim "...")`
type escapes are opaque and therefore never imply imports by inspecting target
text.

Lowering position is likewise explicit. Runtime forms are lowered under one of
seven contexts:

| Context | Contract |
|---|---|
| `Expression` | produce one target expression |
| `Statement` | emit statement syntax without an implicit result |
| `Effect` | consume a known value with `discard`; preserve statement/control/unknown-call forms |
| `BlockValue` | non-final forms are `Effect`; final form supplies the block value |
| `TailValue` | concrete-return callable tail; implicitly return a value unless result control is already structural |
| `TailAuto` | inferred-return tail; ordinary values/calls return, contextual statement forms remain bare |
| `TailVoid` | void callable body; never synthesize a return value |

The form classifier is also semantic and pre-render: `KnownValue`, `Statement`,
`Control`, `Contextual`, or `UnknownCall`. It is forbidden to classify a form by
matching its generated Nim text.

Before runtime lowering, both compilers parse every top-level function definition
exactly once into a canonical `DefnSpec`. The same object supplies callable-result
metadata, forward-declaration planning, indirection/export decisions, and final
procedure emission. Each declared procedure has one result state:

| Result state | Meaning in `Effect` |
|---|---|
| `KnownValue(type)` | emit `discard(call(...))` |
| `KnownVoid` | emit the call as a bare statement |
| `Unknown` | preserve as `UnknownCall`; emit bare because it may be void |

Result kind is derived from the normalized declared return type, so equivalent
spellings such as `:void` and `(:nim "void")` agree. `:auto` remains `Unknown`;
the compiler does not guess from the body or from generated Nim. Because all
`DefnSpec` objects are collected before body lowering, source-order/forward
references receive the same classification.

When an NL module is imported, exported procedure signatures are propagated into
the importing compile environment. Non-exported module procedures remain hidden.

For current-unit target ordering, a concrete procedure that is called before its
source definition receives an extra guarded forward declaration immediately before
the earliest such call. The declaration is rendered from the same `DefnSpec` used
for the final definition. Existing guarded forwards at the definition remain, so
unrelated target layout is not globally rewritten. This supports ordinary forward
calls and mutual recursion. `auto` signatures are not automatically forwardable;
`quote` and `nim-raw` do not count as runtime calls; and an explicit
`forward-proc` disables automatic planning for its name.

The structured public type forms are independently parsed into canonical
`TypeDeclSpec` records. Each record contains the declared target type identity and
the normalized type texts referenced by its base, fields, discriminator, or proc
signature. Before final assembly, the compiler constructs a local declaration
dependency graph. When a procedure forward requires a later structured type, or a
structured type requires another later structured type, the dependency is emitted
immediately before the earliest dependent declaration. Dependencies are resolved
transitively, and the moved source form is suppressed at its old position. The
same already-rendered code is reused; declaration planning must not cause a second
lowering pass.

The graph treats a type's reference to itself as legal self-reference rather than
a cycle. A genuine cycle between distinct structured declarations is rejected with
a compiler diagnostic. `nim-raw` and other arbitrary target declarations remain
opaque and are never introspected or reordered. Qualified external type names do
not bind to same-named current-unit declarations. Executable top-level forms retain
source order.

For `TailValue`, `(do ...)` is a value block. With no structural child return it
lowers to `return block: ...`; when a child already returns from the callable the
outer `block:` is emitted without a second return.

---

## §2 Reader & Syntax

### §2.1 L0 Grammar (EBNF)

The minimal reader grammar required by the CL seed:

```ebnf
WS          = {" " | "\t" | "\r" | "\n"} ;
COMMENT     = ";" { ? any char except newline ? } ("\n" | EOF) ;
IGNORED     = { WS | COMMENT } ;

DIGIT       = "0"…"9" ;
INT         = ["-"] DIGIT { DIGIT } ;
FLOAT       = ["-"] DIGIT { DIGIT } "." DIGIT { DIGIT } ;

ESC         = "\\" ( "\"" | "\\" | "n" | "r" | "t" | "0" ) ;
STRING      = "\"" { ? any char except " and \ ? | ESC } "\"" ;

LETTER      = "A"…"Z" | "a"…"z" ;
SYMBOL_HEAD = LETTER | "+" | "-" | "*" | "/" | "<" | ">" | "=" | "?" | "!" | "_" | "%" | ":" ;
SYMBOL_TAIL = SYMBOL_HEAD | DIGIT | "." ;
SYMBOL      = SYMBOL_HEAD { SYMBOL_TAIL } ;

KEYWORD     = ":" SYMBOL ;

FORM        = IGNORED ( LIST | VECTOR | STRING | FLOAT | INT | KEYWORD | SYMBOL
                       | QUOTE | QQUASI | QUNQ | QUNQS ) IGNORED ;
LIST        = "(" { FORM } ")" ;
VECTOR      = "[" { FORM } "]" ;

QUOTE       = "'"  FORM ;      ;; => (quote FORM)
QQUASI      = "`"  FORM ;      ;; => (quasiquote FORM)
QUNQ        = ","  FORM ;      ;; => (unquote FORM)
QUNQS       = ",@" FORM ;      ;; => (unquote-splicing FORM)

PROGRAM     = { FORM } ;
```

Naming/emission policy is NOT the reader's job; `%emit-ident` handles Nim identifier
mapping in the emitter.

### §2.2 Atoms

#### §2.2.1 Symbols — identifier mapping
- **kebab-case → camelCase:** `my-func` → `myFunc`
- **Trailing `?` predicate:** stripped in emitted Nim — `empty?` → `empty`
- **PascalCase types preserved:** `TypeRec` stays `TypeRec`
- **Nim reserved words:** escaped or suffixed with `_`
- **Export naming:** module-level exported identifiers emit camelCase;
  emitter normalizes via `%emit-ident`
- `dash_to_underscore`: false (dashes become camel, not underscore)

#### §2.2.2 Booleans
- `t` → Nim `true`; `nil` → Nim `false` or `nil` depending on type context
- `nil` is falsey at the language level but **only Nim-bool expressions** may appear
  in `if`/`while`/etc. NL does not auto-coerce truthy values.
- Macros like `when`/`unless`/`and`/`or` must operate on bools or insert explicit comparisons.

#### §2.2.3 Numbers
- Integers and decimal floats emitted as-is
- No underscores in L0 literals

#### §2.2.4 Strings
- Double-quoted; escape sequences follow Nim conventions

#### §2.2.5 Keywords
- `:foo` — a keyword atom; used as identifiers-as-values, map keys, and call-site
  keyword argument markers (see §4.5)

#### §2.2.6 Characters
- `#\X` → Nim char literal for ASCII; `chr(int)` for others
- Helper: `(char 65)` → `chr(65)`

### §2.3 Quote Sugar

| NL form  | Expands to               |
|----------|--------------------------|
| `'x`     | `(quote x)`              |
| `'(a b)` | `(quote (a b))`          |
| `` `x `` | `(quasiquote x)`         |
| `,x`     | `(unquote x)`            |
| `,@xs`   | `(unquote-splicing xs)`  |

#### §2.3.1 Reader symbols are language names, not Common Lisp package identities

The Common Lisp seed necessarily represents an NL symbol temporarily as a CL
symbol while crossing the reader/macro boundary. **The CL package of that host
symbol is not part of NL semantics.** A reader invoked while `*package*` is
`CL-USER`, `NIMLISP.COMPILER`, a test package, or another host package must
produce the same macro expansion and target program.

Consequences for seed/compiler code:

- compare reader-produced syntax names (`quote`, `quasiquote`, `unquote`,
  `unquote-splicing`, `&rest`, macro names, etc.) by normalized symbol spelling,
  never by `eq` against a symbol interned in the implementation package;
- macro registries use normalized textual keys with `equal` semantics; they must
  not use CL symbol identity or `eq`-keyed freshly allocated strings;
- user-macro metadata and audited seed/host macro functions are distinct phases:
  finding “a macro with this name” does not imply a user `macro-def` exists;
- conversion from reader `Node` → host S-expression → expanded S-expression →
  `Node` is an explicit representation boundary. Host package membership must
  not leak across that boundary into emitted Nim.

This rule matters most for quasiquote: `` `(+ ,x ,x) `` must be recognized as
`quasiquote`/`unquote` syntax independent of whichever Common Lisp package owned
the temporary symbols. `compiler-reader-invariance` executes this contract from
a deliberately unrelated host package.

### §2.4 Collection Literals

#### §2.4.1 Sequence literal
```lisp
(seq [:T] e1 e2 ...)   →   @[e1, e2, ...]
```
Result type is `seq[T]`. If `:T` omitted, Nim infers from elements or context.

#### §2.4.2 Table literal
```lisp
(table :K :V (k1 v1) (k2 v2) ...)
→  var tbl0 = initTable[K,V](); tbl0[k1]=v1; tbl0[k2]=v2; tbl0
```
Inline literal lowers to init + inserts; imports `std/tables` as needed.

#### §2.4.3 Config map (string-only table)
```lisp
(config k1 v1 k2 v2 ...)   →   Table[string,string]
```
- Keys: strings/keywords/symbols lowercased to string; others via `$(expr)`
- Values: strings as-is; numbers/bools stringified; keywords as strings; others via `$(expr)`
- Imports `std/tables`

#### §2.4.4 Dynamic record value

`record` is the explicit heterogeneous data boundary. It does **not** change brace
syntax: `{...}` still enters `%braces` and therefore still requires the typed-table
shape whose first two elements are key/value type specifications.

```lisp
(import host/dynamic_value)

(def result
  (record :status :ready
          :count 2
          :ok true
          :items [1 2]
          :nested (record :name "child")))

(record-string result :status)            ; "ready"
(record-int result :count)                 ; 2
(record-bool result :ok)                   ; true
(record-seq result :items)                 ; seq[DynValue]
(record-string (record-get result :nested) :name)
(record-has-key? result :nested)           ; true
```

The runtime representation is the closed `DynValue` variant in
`host/dynamic_value`: nil, bool, int, float, string, sequence of `DynValue`, or a
record `Table[string,DynValue]`. Record keys must be keyword or string literals;
keyword keys and keyword literal values use their colon-stripped lowercase string
spelling. Sequences and nested records are boxed recursively. Arbitrary Nim objects,
procedures, pointers, refs, and opaque host values are not implicitly stringified or
boxed; unsupported values fail at the native `dyn(value)` type boundary.

Reads are explicit and checked: `record-get`, `record-string`, `record-int`,
`record-float`, `record-bool`, `record-seq`, `record-record`, and
`record-has-key?`. Missing keys and wrong-kind reads raise `ValueError`. This keeps
static `table` semantics and string-only `config` semantics independent from dynamic
record data.

**Golden:** `golden-l0/core.pass.032-dynamic-record`; diagnostic/negative evidence is
also covered by `tests/host/test_dynamic_record_values.py`.

---

## §3 Core Forms (L0)

These are provided by the CL seed and are the lowering target for all NL macros.
Each entry carries: NL surface, Nim emission, and the associated goldens.

### §3.1 `def` — top-level immutable binding

```lisp
(def name expr)   →   let name = expr
```

**Goldens:** `golden-l0/core.pass.005-def-set`

### §3.2 `var` — top-level mutable binding

```lisp
(var name expr)   →   var name = expr
```

When `name` appears in the module's export set, emits `var name* = expr`.

**Goldens:** `golden-l0/core.pass.005-def-set`

### §3.2a `thread-var` — typed thread-local binding

```lisp
(thread-var name Type)
→
var name {.threadvar.}: Type
```

The name is mapped as a normal NL identifier. A type is mandatory. This form is
seed-stable and replaces raw Nim declarations for thread-local registries.

**Golden:** `golden-l0/core.pass.025-deref-thread-var`

### §3.2b Structured host values and lvalues

```lisp
(construct Type (field value) ...) → Type(field: value, ...)
(new-ref Type)                     → new Type
(default-of Type)                  → default(Type)
(type-ident Type)                  → Type
(field object name)                → object.name
(addr-of place)                    → addr place
(set! place value)                 → place = value
```

`construct` is a structured object constructor, not a source escape. Field names
must be symbols and every field entry must contain exactly one value. `new-ref` and
`default-of` require explicit types. `type-ident` accepts exactly one ordinary NL
type specification and emits its target type identity as an expression suitable for
typedesc-taking APIs such as `newException` and `default`. Intrinsic imports from the
type grammar are preserved; for example `(type-ident (option :int))` emits
`Option[int]` and requires `std/options`. `field` is a structural value accessor; its
field name is emitted as a member identifier rather than as a function call. `set!`
accepts symbols and emitted lvalue forms such as `deref`, indexed access, and object
fields.

**Goldens:** `golden-l0/core.pass.026-structured-host-forms`,
`golden-l0/core.pass.030-type-ident`

### §3.2c Public declarations and recursive procedure plumbing

```lisp
(public-enum "Name" member ...)
(public-object "Name" (field Type) ...)
(public-ref-object "Name" (field Type) ...)
(public-exception "Name" BaseType (field Type) ...)
(public-variant-object "Name" discriminator DiscriminatorType
  (case-tag (field Type) ...) ...)
(public-proc-type "Name" (params...) ReturnType)
(export-modules module ...)
(forward-proc name (params...) ReturnType [:export])
(proc-alias name target (params...) ReturnType [:export])
```

These are constrained declaration forms, not arbitrary Nim fragments. Exact-case
string names must match `[A-Za-z_][A-Za-z0-9_]*`; all fields, parameters, types, cases,
and call arguments remain structured nodes.

**Golden:** `golden-l0/core.pass.027-public-boundary-declarations`

### §3.3 `set!` — mutation

```lisp
(set! name expr)   →   name = expr
```

**Goldens:** `golden-l0/core.pass.005-def-set`

### §3.4 `defn` — named procedure

```lisp
(defn name (params...) [options?] body...)
```

Options (all optional):
- `:ret :Type` — explicit return type; default is `: auto`
- `:attrs (pragma ...)` — pragma list (see §7.2)
- docstring — string literal before body; emitted as Nim doc-comment

**Prod-mode emission:**
```nim
## docstring?
proc name(params): RetType =
  body_block
```

**Dev-mode emission** (indirect pattern — see §9.6.2):
```nim
proc name_impl(params): RetType =
  body_block
var name_cell*: proc(params): RetType {.nimcall.} = name_impl
proc name*(params): RetType {.inline.} = name_cell(params)
proc set_name_impl*(p: proc(params): RetType {.nimcall.}) = name_cell = p
```

**Goldens:**
- `golden-l0/core.pass.002-defn-indirect` — indirect expansion
- `golden-l0/macro.pass.002-dev-mode-defn` — dev mode emission
- `golden-l0/macro.pass.003-macro-defn-indirect` — macro + indirect

### §3.5 `fn` — anonymous procedure

```lisp
(fn (params...) body...)
(fn (params...) :ret Type body...)
(fn (params...) (:ret Type) body...)
(fn (params...) ((:ret Type) ...) body...)
→
proc (params): RetType = body_block
```

`fn` emits a Nim procedure literal. The three explicit return-annotation spellings
are bootstrap-stable and equivalent; without one, the return type is `auto`.
Typed `fn` values can be stored directly with `put!`, including in a
`Table[string, proc (...): T]` registry. A terminal statement such as `raise`,
`put!`, `discard`, or `return` is emitted as a statement rather than prefixed with
another `return`.

**Goldens:**
- `golden-l0/core.pass.004-fn-lambda`
- `golden-l0/core.pass.024-typed-fn-put`

### §3.6 `let` — lexical immutable bindings

```lisp
(let ((x e1) (y e2) ...) body...)
→
block:
  let x = e1
  let y = e2
  body_block
```

Bindings are **immutable** Nim `let`. Evaluated in order; `body` may be multiple
expressions (last is result). Nested `let` produces nested `block:` scopes.

#### §3.6.1 Tuple destructuring in `let`

A binding whose name is a **vector pattern** `[a b ...]` destructures a tuple:

```lisp
(let (([a b] my-pair)
      (c     3))
  (+ a b c))
→
block:
  let (a, b) = myPair
  let c = 3
  (a + b + c)
```

Rules:
- `[a b c ...]` → `let (a, b, c, ...) = expr` — maps directly to Nim's native tuple destructure.
- `_` is a valid slot name and is passed through as `_` (Nim ignores it).
- All names in the pattern become `let` bindings (immutable).
- Only **shallow** patterns in L0 v0.1 — `[a [b c]]` is post-v0.1.
- Pattern and value must be type-compatible with a Nim tuple; the emitter does not validate types.

```lisp
;; Ignore first element
(let (([_ b] pair)) b)
→ block:
    let (_, b) = pair
    b
```

**Goldens:** `golden-l0/core.pass.003-if-let-do`, `golden-l0/core.pass.008-let-nesting`,
`golden-l0/core.pass.016-let-destructure`

### §3.6b `vlet` — lexical mutable bindings

```lisp
(vlet ((x e1) (y e2) ...) body...)
→
block:
  var x = e1
  var y = e2
  body_block
```

Identical to `let` but emits `var` instead of `let`. Bindings are **mutable** — may
be modified with `set!` in the body.

```lisp
(vlet ((acc 0))
  (set! acc (+ acc 1))
  (set! acc (+ acc 1))
  acc)
→
block:
  var acc = 0
  acc = (acc + 1)
  acc = (acc + 1)
  acc
```

#### §3.6b.1 Tuple destructuring in `vlet`

Same `[a b]` vector pattern syntax; emits `var (a, b) = expr`:

```lisp
(vlet (([x y] my-pair))
  (set! x 10)
  x)
→
block:
  var (x, y) = myPair
  x = 10
  x
```

Mixed bindings (some plain, some destructuring) in a single `vlet` are valid:

```lisp
(vlet (([a b] pair)
       (c 0))
  (set! c (+ a b))
  c)
→
block:
  var (a, b) = pair
  var c = 0
  c = (a + b)
  c
```

**Goldens:** `golden-l0/core.pass.015-vlet`

### §3.7 `if` — conditional

```lisp
(if c t e)
→
if c:
  t_expr
else:
  e_expr
```

- `c` must be Nim-bool. NL does not auto-coerce; use explicit comparisons for
  `option`/`ref`/`ptr`/`seq`/`table` types.
- Without `else`: `(if c t)` — omit else branch; result type is `void` or inferred.

**Goldens:** `golden-l0/core.pass.003-if-let-do`

### §3.8 `do` — sequencing

```lisp
(do e1 e2 ...)   →   e1; e2; ...
```

In statement context, emitter may omit semicolons and use newlines.

**Goldens:** `golden-l0/core.pass.003-if-let-do`

### §3.9 `try` — exception handling

```lisp
(try body
  (catch (E1 E2) [e] handler-body)
  ...
  (finally fbody))
→
try:
  body
except E1, E2 as e:
  handler_body
finally:
  fbody
```

- Multiple `catch` clauses allowed; each catches a union of exception types
- `finally` is optional but always runs
- `e` binding in `catch` is optional
- Normative lowering uses Nim `finally`; avoid separate inline-finally bodies

**Goldens:**
- `golden-l0/errors.pass.001-try-finally`
- `golden-l0/errors.pass.002-try-catch-simple`
- `golden-l0/errors.pass.003-trycatch`
- `golden-l0/errors.pass.004-try-multicatch`
- `golden-l0/errors.pass.005-try-catch-finally`
- `golden-l0/errors.pass.006-try-finally-only`
- `golden-l0/errors.pass.007-try-catch`

### §3.10 `import` — module import

```lisp
;; Single module
(import foo/bar)          →   import foo/bar

;; Multiple modules
(import foo bar baz)      →   import foo, bar, baz

;; Alias
(import foo/bar :as b)    →   import foo/bar as b

;; Selective
(import foo [s1 s2])      →   from foo import s1, s2
(import foo :select (s1)) →   from foo import s1

;; Bundled stdlib
(import std/[strformat math])  →  import std/[strformat, math]
```

**Goldens:**
- `golden-l0/modules.pass.001-import-export`
- `golden-l0/modules.pass.005-selective`
- `golden-l0/modules.pass.007-alias`
- `golden-l0/modules.pass.008-nested`
- `golden-l0/modules.pass.009-mixed`

### §3.11 `export` — public API

```lisp
(export s1 s2 ...)   →   export s1, s2, ...
```

Export is a public-API contract, not only a call-policy hint. Exported top-level `def` and `var` bindings receive Nim `*`; exported `defn`s receive `*` as well, and in dev mode use the full indirect/rebinding pattern.

**Goldens:** `golden-l0/modules.pass.001-import-export`, `golden-l0/modules.pass.010-reexport`

### §3.12 `call` — explicit call

```lisp
(call f a b ...)   →   f(a, b, ...)
(member-call obj method a b ...) → obj.method(a, b, ...)
```

Usually omitted — `(f a b)` is the normal call form. `call` explicitly treats its
first argument as the callee expression. This is required when a proc value is held
in a local whose name collides with NL syntax, for example `(call fn form env)` where
`fn` is a variable rather than the anonymous-function form. `call` accepts a callee
with zero or more call arguments. Because the callee is already a value, explicit
`call` remains a direct invocation even when ordinary named calls in the module use
dev/image dispatch.

`member-call` is the structural receiver/member equivalent. The member must be an NL
symbol and is passed through normal identifier mapping; it is not target-language
text. This lets APIs with names that collide with NL forms remain plain NL, e.g.
`(member-call option get fallback)` → `option.get(fallback)`.

**Golden:** `golden-l0/core.pass.031-explicit-calls`

### §3.13 Operators

```lisp
(+ a b ...)    →   a + b + ...
(- a b)        →   a - b
(* a b ...)    →   a * b * ...
(/ a b)        →   a / b
(mod a b)      →   a mod b
(= a b)        →   a == b
(!= a b)       →   a != b
(< a b)        →   a < b
(> a b)        →   a > b
(<= a b)       →   a <= b
(>= a b)       →   a >= b
(and a b)      →   a and b
(or a b)       →   a or b
(not a)        →   not a
```

Emitter respects Nim precedence; parenthesizes only when required.

### §3.14 `for` — iteration loop

```lisp
(for VAR ITER body...)
```

- `VAR` is a pattern: bare symbol → `var in iter`, or a destructuring pair `(a b)` → `(a, b) in iter`.
- `ITER` is any Nim-iterable expression (seq, range, table, etc.).
- `body` is one or more expressions; the last expression's value is discarded (for loops are statements).

```lisp
(for x xs (push! out x))
;; → for x in xs:
;;     out.add(x)

(for (k v) tbl (println k v))
;; → for k, v in tbl:
;;     println(k, v)
```

Ranges:
```lisp
(for i (range 0 10) ...)   ;; → for i in 0..9:
(for i (..< 0 10) ...)     ;; → for i in 0..<10:
```

**Goldens:** `golden-l0/control.pass.001-while` (contains for); `golden-l0/core.pass.012-rest-params`

### §3.15 `while` — conditional loop

```lisp
(while COND body...)
→
while cond:
  body_block
```

- `COND` must be a Nim bool expression.
- `body` is one or more expressions.

```lisp
(var i 0)
(while (< i 10)
  (set! i (+ i 1)))
;; → var i = 0
;;   while (i < 10):
;;     i = (i + 1)
```

**Goldens:** `golden-l0/control.pass.001-while`

### §3.16 `cond` — multi-branch conditional

```lisp
(cond
  (test1 expr1)
  (test2 expr2)
  ...
  (true  default-expr))
```

`cond` is a L0 emitter built-in, not a macro. Each clause is `(test expr)`.
The last clause with test `true` (or `t`) emits as `else:`.

Emission:
```nim
if test1:
  expr1
elif test2:
  expr2
else:
  default_expr
```

Rules:
- All tests must be bool expressions.
- `true` as test → emits `elif true:` (pass-through) or `else:` if it is the last clause.
- Use `t` or `true` for the default catch-all.
- No fallthrough — Nim semantics, not C `switch`.

**Goldens:** `golden-l0/control.pass.002-cond`

### §3.17 `case` — value dispatch

```lisp
(case expr
  (val1 body1)
  (val2 body2)
  (else default-body))
```

`case` is a L0 emitter built-in. It dispatches on the value of `expr`.

Emission — lowers to an `if/elif` chain in a `block:`:
```nim
block:
  let caseVal = expr
  if caseVal == val1:
    body1
  elif caseVal == val2:
    body2
  else:
    default_body
```

Rules:
- `else` clause is optional but recommended for exhaustiveness.
- Values may be any equality-comparable Nim expression.
- `(else body)` → `else:` branch.

**Note:** NimLisp `case` lowers to `if/elif` rather than Nim's `case` statement.
This avoids type and exhaustiveness constraints from Nim's `case` while keeping
the semantics correct for all types.

**Goldens:** `golden-l0/control.pass.005-case`

---

## §4 Parameter Conventions

Parameters in `defn`/`fn` follow one structured DSL. The compiler directly
understands positional, `&optional`, `&key`, `&rest`/`&open`/`&`, and `&var`
syntax; these markers are parameter-list syntax, not runtime values and not
independent parameters.

Both seed and self-host parse that syntax once into the same semantic model:

```text
parameter syntax
      │
      ▼
ParamEntry { spec, mode, restFlavor }
      ├──► declaration/default rendering
      ├──► public-shim call argument names
      └──► concrete-signature / indirection eligibility
```

Downstream lowering must consume `ParamEntry` rather than rescan marker tokens.
In particular, `&optional`/`&key` markers do **not** make an otherwise fully
typed signature untyped.

### §4.1 Positional parameters

```lisp
;; Untyped (emits ': auto')
(defn f (x y) ...)

;; Typed
(defn f ((x :int) (y :string)) ...)
```

Emission:
```nim
proc f(x: auto, y: auto): auto = ...
proc f(x: int, y: string): auto = ...
```

**Goldens:** `golden-l0/core.pass.003-if-let-do`, `golden-l0/core.pass.007-nth`

### §4.2 `&optional` parameters

After required parameters, `&optional` introduces parameters that may be omitted
by the caller:

```lisp
(defn open-socket ((host :string)
                   (&optional (port :int 80)
                              (timeout-ms 2000)))
  ...)
```

Rules:
- Each optional entry: bare symbol `name` or typed tuple `(name :Type default)`.
- Defaults evaluated left-to-right at call time; only when caller omits argument.
- Missing optional without default evaluates to `nil`.
- Positional: caller supplies them in order.

Call examples:
```lisp
(open-socket "api.local")               ;; port=80, timeout-ms=2000
(open-socket "api.local" 9000)          ;; timeout-ms=2000 still
(open-socket "api.local" 9000 1000)     ;; explicit overrides
```

Emission — lower to Nim default parameters:
```nim
proc openSocket(host: string; port: int = 80; timeoutMs: int = 2000): auto = ...
```

**Goldens:** `golden-l0/core.pass.009-default-args`

If every actual parameter and the return type are concrete, a public optional
procedure remains eligible for the normal typed Cell/shim indirection policy.
Defaults are preserved in the implementation, proc-cell type, public shim, and
setter type; hot-swapping the implementation must therefore preserve omitted
default arguments.

### §4.3 `&key` parameters (keyword arguments)

After positional/optional params, `&key` introduces named optional parameters:

```lisp
(defn connect ((host :string)
               &key (port :int 5432)
                    (ssl :bool false))
  ...)
```

Rules:
- Keyword params are implicitly optional; default required if omitted by caller.
- Callers pass `:kw value` pairs in any order after positional arguments.
- Unknown keywords: compile-time error.
- Duplicate keywords: compile-time error.
- Missing keyword without default: compile-time error.

Call examples:
```lisp
(connect "db.local")                        ;; port=5432, ssl=false
(connect "db.local" :ssl true)              ;; keyword only
(connect "db.local" :port 9000 :ssl true)  ;; order-free
```

Emission — keywords become Nim named arguments:
```nim
;; definition
proc connect(host: string; port: int = 5432; ssl: bool = false): auto = ...

;; call sites
connect("db.local")
connect("db.local", ssl = true)
connect("db.local", port = 9000, ssl = true)
```

**Identifier mapping at call sites:** `:timeout-ms` → `timeoutMs` via `%emit-ident`
(same kebab→camel rule as for symbols).

**Goldens:** `golden-l0/core.pass.006-keyword-params`

As with `&optional`, fully typed `&key` signatures are concrete signatures for
indirection purposes. The shim forwards only real parameter names; marker syntax
never appears in the generated call.

### §4.4 `&rest` parameters

Captures remaining arguments as a homogeneous sequence:

```lisp
(defn str ((&rest args)) :ret :string
  (var out "")
  (for arg args (set! out (concat out arg)))
  out)
```

Rules:
- Rest syntax captures the remainder as a homogeneous target sequence/view.
- Must be last parameter (after `&optional`/`&key` if present).
- Typed form: `&rest name :T` → `varargs[T]` or `openArray[T]`.
- The current compiler requires an explicit element type for rest parameters;
  an untyped rest entry is rejected instead of emitting `varargs[auto]`.

Emission:
```nim
;; typed
proc sum(x: int; xs: varargs[int]): int = ...
```

NL surface syntax for `&rest`:
```lisp
;; Inline inside param list  
(defn sum ((xs &var :int)) :ret :int ...)   →  proc sum(xs: varargs[int]): int
(defn cat ((xs &rest :string)) :ret :string ...)  →  proc cat(xs: openArray[string]): string
```

- `&var` marker → `varargs[T]` (can be called with individual args: `sum(1, 2, 3)`)
- `&rest` / `&` / `&open` marker → `openArray[T]` (pass a seq)

**Goldens:** `golden-l0/core.pass.012-rest-params`

### §4.5 Call-site keyword syntax

In NL calls, keyword arguments use `:kw value` pairs. Positionals first, then pairs:

```lisp
(connect "db.local" :port 9000 :ssl true)
(render vnode :height 720 :width 1280)   ;; order-free
(log :warn "oops" :ctx env-table)
```

Macros validate:
- Keywords must match a `&key` parameter name (after `%emit-ident` normalization).
- No unknown keywords.
- No duplicate keywords per call site.
- Mixed positional+keyword calls: positionals fill slots left-to-right; keywords by name.

**Goldens:** `golden-l0/core.pass.013-key-call-order`, `golden-l0/core.pass.014-mixed-params`

### §4.6 Lowering summary

| NL form              | Nim emission        | Notes                             |
|----------------------|---------------------|-----------------------------------|
| `(x)`                | `x: auto`           | Untyped positional                |
| `((x :T))`           | `x: T`              | Typed positional                  |
| `&optional (x :T d)` | `x: T = d`          | Default parameter (positional)    |
| `&key (x :T d)`      | `x: T = d`          | Named default (call as `x = val`) |
| `(xs &var :T)`       | `xs: varargs[T]`    | Rest; call with individual args   |
| `(xs &rest :T)`      | `xs: openArray[T]`  | Rest; call with a seq/array       |
| `(xs :varargs[:T])`  | `xs: varargs[T]`    | Alternative: raw type annotation  |

### §4.7 Parameter-model invariants

- Marker forms are consumed exactly once by the canonical parameter parser.
- Declaration rendering and shim-call rendering operate on the same ordered
  `ParamEntry` sequence.
- Concrete-signature classification examines actual parameter types only, never
  marker tokens.
- `&var` is distinct from `&rest`/`&open`/`&`: it emits `varargs[T]`; the open
  rest flavors emit `openArray[T]`.
- Typed defaulted parameters are valid in proc-cell types. Therefore a fully
  typed exported optional/key procedure can be rebound through its generated
  setter while keeping default and named-call behavior.

**Executable differential:** `typed-optional-key-indirection` in
`tests/semantic_differential.py` replaces an implementation through its setter
and checks omitted defaults, explicit positional defaults, and a named `&key`
call on both seed and self-host output.

---

## §5 Typing

### §5.1 Default — auto-typing

When no annotation is given:
- Params: emit `: auto` (Nim ≥ 2.0 infers at instantiation)
- Return: emit `: auto`
- Locals: let Nim infer

### §5.2 Explicit annotations

```lisp
;; Annotated param
((x :int) (y :string))

;; Annotated return
(defn inc ((x :int)) :ret :int (+ x 1))

;; Void return
(defn log (msg) :ret :void (println msg))
```

Return annotation forms:
- `:ret :Type` — preferred
- `:int`, `:string`, `:bool`, `:void` — primitive types
- `:auto` — explicit auto
- `:seq[:int]` — seq of int
- `:table[:string :int]` — Table[string, int]
- `:ref[:T]` — ref T (interop only)

### §5.3 Container type syntax

| NL type           | Nim type              |
|-------------------|-----------------------|
| `:seq[:T]`        | `seq[T]`              |
| `:table[:K :V]`   | `Table[K, V]`         |
| `:ref[:T]`        | `ref T`               |
| `:option[:T]`     | `Option[T]`           |
| `:seq[:seq[:int]]`| `seq[seq[int]]`       |

### §5.4 `nil` rules

- `nil` literal maps to Nim `nil` only when static type expects a
  `ref`/`ptr`/`seq`/`table`/`option`.
- In boolean positions, **explicit comparisons required**:
  ```lisp
  (if (!= x nil) ...)    ;; correct
  (if x ...)             ;; WRONG: NL does not inject truthiness
  ```
- `(= x nil)` is only valid when `x` has a nilable type; otherwise a type error.

### §5.5 Numeric promotion

Deferred to Nim; mixed `int`/`float` follows Nim promotion rules. NL does not
inject implicit coercions.

### §5.6 Type annotations in context

```lisp
;; Let binding — type inferred
(let ((x 42)) ...)         ;; x: int (Nim infers)

;; Explicit let binding type (via nim-raw if needed)
(let ((x (nim-raw "42'f32"))) ...)
```

NL does not have a `(the :T expr)` form; use `nim-raw` for explicit casts.

### §5.7 Type definition forms (stdlib layer)

Higher-level type-definition forms are provided by `nilmsp-stdlib/types`, not by the
core emitter. They require `(import nilmsp-stdlib/types)`.

| NL form | Purpose | Nim equivalent |
|---------|---------|----------------|
| `(deftype Name :BaseType)` | Distinct alias | `type Name = distinct BaseType` |
| `(newtype Name :BaseType)` | Strong typedef | `type Name = distinct BaseType` + converters |
| `(defstruct Name (f1 :T1) ...)` | Record type | `type Name = object; f1*: T1; ...` |
| `(defstruct Name (f1 :T1 def) ...)` | Record with defaults | `object` + `make-Name` constructor |
| `(defenum Name V1 V2 ...)` | Enumeration | `type Name = enum V1, V2, ...` |
| `(defenum-with-values Name (V1 (f :T)) ...)` | Tagged union | `type Name = object` variant |
| `(defvariant Name ((T)) (V1 (v T)) ...)` | Generic tagged union | Generic object variant |
| `(defclass Name (super ...) ...)` | Descriptor-backed portable class | Nominal `ref object of NlRoot` plus logical C3 metadata and dynamic slots |

`defclass` supports zero or more direct superclasses, typed slots, `:initarg`,
`:initform`, `:reader`, `:writer`, `:accessor`, and a flat `:metaclass Name` class
option. Generated Nim types are nominal wrappers only. Logical inheritance,
effective slots, layout versions, and class identity live in
`NlClassDescriptor`; multiple inheritance uses C3 linearization. Accessors retain
static result/input types while reading and writing the instance's descriptor-backed
slot table.

It generates `make-Name`, and `make-instance` lowers to that typed constructor.
Construction rejects unknown initargs and missing required initargs. Read-only
introspection includes `class-of`, `instance-of?`, `find-class`, singular/plural
direct superclasses, C3 precedence, direct/effective slots, slot metadata, layout
version, and metaclass name.

Open generic functions live in `nilmsp-stdlib/generics`:

```lisp
(defgeneric label ((obj NlRoot)) :string)

(defmethod label :before ((obj Animal)) :void
  (echo "before"))

(defmethod label ((obj Animal)) :string "animal")
(defmethod label ((obj Dog)) :string
  (& "dog>" (call-next-method)))

(defmethod label :after ((obj Animal)) :void
  (echo "after"))

(defmethod label :around ((obj Dog)) :string
  (& "[" (call-next-method) "]"))
```

The standard method combination runs `:around` methods most-specific first,
`:before` methods most-specific first, the primary chain most-specific first, and
`:after` methods least-specific first. `call-next-method` and `next-method-p` are
available only in `:around` and primary methods.

Primitive or object-identity equality specializers use an explicit parameter type:

```lisp
(defgeneric classify ((value :int)) :string)
(defmethod classify ((value T :int)) :string "other")
(defmethod classify ((value (eql 0) :int)) :string "zero")
```

`eql` is more specific than a class or universal specializer. Object `eql` compares
stable instance identity. Generic wrappers remain statically typed; method
registration remains open across modules. Dispatch considers every argument,
orders applicable methods lexicographically by left-to-right C3 distance, caches
runtime value tuples, and invalidates cache entries with method and class epochs.

Custom combinations are registered before the generic and receive an immutable
applicable-method snapshot:

```lisp
(defmethod-combination collect-all context
  ;; Iterate (combination-methods context), invoke with
  ;; (invoke-combination-method context method), return an NlValue.
  ...)

(defgeneric collect ((obj NlRoot)) :string
  :method-combination collect-all)
```

Metaclasses are constrained runtime descriptors with validation, class-created,
class-redefined, and instance-migrated callbacks. `redefine-nl-class` mutates an
existing descriptor under the class lock, recomputes descendant C3/effective-slot
layouts, increments affected layout versions and the class epoch, and emits an
immutable `NlClassChangeSummary`. Existing instances migrate lazily on their next
slot access: retained slots survive by name, added slots receive initforms, and
removed slots are discarded. `update-instance-for-redefined-class!` forces the
same migration. Global mutation hooks can subscribe through
`register-nl-class-mutation-hook`.

Native threaded class and generic registries use process-lifetime shared roots.
Generic dispatch uses a re-entrant registry lock, thread-local dispatch stacks,
immutable active/retired method descriptors, and method/class epoch caches.
Applicability, specificity, cache identity, and the class epoch are computed under
one coherent re-entrant class snapshot, so concurrent superclass/C3 redefinition
cannot create a mixed old/new method chain. The verified Nim ARC stress contract
runs eight dispatch workers alongside method replacement and class redefinition.
JavaScript uses process-local single-thread registries. Concurrent worker-side
registration under ORC is outside the supported contract because ORC's cycle
collector does not safely reclaim the process-lifetime cross-thread graph.

This remains a constrained portable MOP, not full ANSI CLOS: class-allocated slots,
`change-class`, arbitrary slot storage protocols, user-defined metaclass inheritance,
and full ANSI method-congruency/error protocols are not provided.

These are **macro-expanded** at compile time using the NL macro system; they do not
receive special treatment in the core emitter. The `.nim.expected` for files importing
`nilmsp-stdlib/types` will contain whatever Nim the stdlib macros produce.

**Goldens:** `golden-l0/types.pass.001-table-typed` through `types.pass.010-*`

---

## §6 Macros

### §6.1 Host language

Macros are written in **Common Lisp** (seed, L0). They run at compile time and
produce NL syntax trees.

### §6.2 Phases

```
read  →  macroexpand (hygienic gensym)  →  emit Nim
```

Single-phase expansion: macros do not see the output of other macros unless nested.
No runtime Nim evaluation during compilation.

### §6.3 Hygiene

- `(gs 'prefix)` / `(gensym "prefix")` — produces a unique symbol, e.g. `prefix_g42`
- Generated symbols do not capture or shadow user bindings by construction.
- `(quote ...)` / quasiquote are safe to splice into macro output.

### §6.4 Definition

```lisp
(defmacro when (c &rest body)
  `(if ,c (do ,@body) nil))

(defmacro unless (c &rest body)
  `(if (not ,c) (do ,@body) nil))
```

`&rest body` in `defmacro` captures the tail as a list of forms.

**Goldens:** `golden-l0/macro.pass.001-defmacro`

### §6.5 Standard NL macros (NL layer, not L0)

These are stdlib macros that lower to L0 core forms.

**Note:** `cond`, `case`, `for`, and `while` are L0 emitter built-ins (§3.14–§3.17),
NOT macros. They are listed here only for historical reference.

| Macro      | Defined in       | Expands to                                     |
|------------|------------------|------------------------------------------------|
| `when`     | `macros_basic`   | `(if c (do body...) nil)` — emits via `_when` |
| `unless`   | `macros_basic`   | `(if (not c) (do body...))`                    |
| `match`    | `macros_basic`   | pattern-matching lowering                      |
| `when-let` | `macros_basic`   | bind + `when`                                  |
| `defconst` | `macros_basic`   | `(def ...)` with `:const` attribute            |
| `->>`      | `macros_basic`   | threading macro (pipe-last)                    |
| `with`     | `macros_basic`   | resource-acquisition RAII pattern              |

**`when`/`unless` emission note:** Because `when` is a Nim reserved word, the emitter
renames it to `_when`. A Nim template `template _when*(c: bool; body: typed)` is
injected to preserve semantics. Code that uses `when`/`unless` must include the
stdlib or define `_when`.

**Goldens:**
- `golden-l0/control.pass.001-while`
- `golden-l0/control.pass.002-cond`
- `golden-l0/control.pass.003-match`
- `golden-l0/control.pass.004-when-unless`
- `golden-l0/control.pass.005-case`

### §6.6 Limitations

- Compile-time expansion only; no runtime Nim evaluation.
- Optional raw Nim macro/template injection via `(nim-macro ...)` guarded by pragma.
- No full ANSI CLOS or unrestricted MOP. The stdlib provides the constrained descriptor-driven CLOS/MOP contract described in §5.7.

---

## §7 Pragmas

### §7.1 File pragmas

Applied at the top of a `.nl` file; affect the entire module's emission mode and
compiler configuration.

```lisp
(file-pragma :mode :prod)    ;; L_compiled default (see §9)
(file-pragma :mode :dev)     ;; L_image default (see §9)
```

Extended form:
```lisp
(file-pragma :mm :arc|:orc|:refc
             :checks :on|:off
             :warnings_as_errors t|nil
             :define [:sym ...])
```

Emission:
- `:mode` → controls dev/prod call pattern (§9.2)
- `:mm` → passed as `--mm` to Nim compiler
- `:define [:sym]` → `when defined(sym): ...` guards where applicable
- Other flags → prefer CLI flags; allow top-of-file Nim guards

**Goldens:** `golden-l0/doc.pass.002-file-pragma`

### §7.2 Proc pragmas (`:attrs`)

Applied to `defn`/`fn` via `:attrs (pragma ...)` option:

```lisp
(defn fast ((x :int)) :ret :int :attrs (:inline :no-side-effect)
  x)
```

| NL pragma         | Nim emission                   | Notes                         |
|-------------------|--------------------------------|-------------------------------|
| `:inline`         | `{.inline.}`                   | Inline hint                   |
| `:no-side-effect` | `{.noSideEffect.}`             | Nim host-side-effect contract; not a future `:pure` alias |
| `:discardable`    | `{.discardable.}`              | Return value may be dropped   |
| `:raises (E1 E2)` | `{.raises: [E1, E2].}`         | Exception contract            |
| `:effects (e...)` | `{.tags: [Effect...].}`         | Declared computational effects |
| `:forbids (e...)` | `{.forbids: [Effect...].}`      | Effects forbidden transitively |
| `:deprecated msg` | `{.deprecated: "msg".}`        | Deprecation notice            |
| `:experimental`   | `{.experimental.}`             | Experimental feature gate     |
| `:async`          | `{.async.}`                    | Async proc (imports asyncdispatch) |
| `:thread`         | `{.thread.}`                   | Thread entry point            |

#### §7.2.1 Effect contracts (`:effects` / `:forbids`)

NimLisp v0 effect contracts describe what a callable may do without wrapping its
return value in an `IO`-like type. The direct v0 surface applies to top-level
`defn`/`defproc`; effect contracts for anonymous `fn` values are not specified yet.
The preferred surface is directly on `defn`:

```lisp
(defn read-config ((path :string)) :ret :string
  :effects (fs-read)
  :raises (IOError)
  (read-text path))

(defn offline-build ((source Source)) :ret Artifact
  :forbids (network process clock random)
  (build-locally source))
```

The same compound contract forms are accepted inside `:attrs` when a generated or
meta-programmed definition needs that representation:

```lisp
(defn inspect-cache () :ret :int
  :attrs ((:effects (fs-read clock)) (:forbids (network)))
  ...)
```

The initial vocabulary is deliberately flat and closed:

```text
fs-read  fs-write  network  process  clock  random  compiler-env  unsafe
```

These names lower to collision-resistant exported marker types from the shared
`host/effects` module (`NilmspFsReadEffect`, `NilmspFsWriteEffect`,
`NilmspNetworkEffect`, `NilmspProcessEffect`, `NilmspClockEffect`,
`NilmspRandomEffect`, `NilmspCompilerEnvEffect`, `NilmspUnsafeEffect`). Each is a
subtype of Nim's `RootEffect`. Unknown effect names are compile errors. A shared
module is required: defining structurally similar marker objects independently in
two generated modules would not give Nim one stable effect identity across the
call graph. The release installer therefore ships it as
`share/nilmsp/host/effects.nim`.

Authoritative runtime adapters translate Nim implementation effects to these
language-level contracts at the boundary. They use a narrowly-scoped
`cast(tags: [...])` around the host operation so, for example, Nim's
`ReadIOEffect`/`ReadDirEffect` do not leak through a public `fs-read` contract.
The cast is an implementation boundary, not a general user escape hatch: public
NL functions still carry ordinary `:effects` contracts, including through dev-mode
proc cells.

The initial authoritative source coverage is deliberately narrower than the
vocabulary:

- `fs-read` / `fs-write`: `nilmsp-stdlib/path_fileio` filesystem observation and mutation.
- `network`: `nilmsp-stdlib/networking` socket and HTTP primitives.
- `process`: ambient OS/process state and subprocesses: `nilmsp-stdlib/os_shell` (execution, environment, cwd), `envfile` (process-environment reads/writes/enumeration), `path_fileio` (`absolute-path`, `expand-user`), and `os_ext` (home/temp/hostname/CPU/platform/XDG observations).
- `clock`, `random`, `compiler-env`, and `unsafe` remain reserved contract names until a precise public authoritative boundary is specified and tested.
- stdin/stdout/stderr are not yet represented by a NimLisp v0 effect category.

This distinction is normative: a name being accepted by the contract grammar does
not by itself make every operation in that conceptual category observable to the
checker. The v0 runtime guarantee applies to operations whose generated signatures
or reviewed host adapters carry truthful tags. `nim-raw`, arbitrary direct target
interop, compile-time macro/VM mutation, unmapped stdio, and native threading or
synchronization are outside that guarantee. Effect contracts are therefore compiler
contracts over the classified call graph, **not a security sandbox**.

`:effects` is an **allowed-effect upper bound**, not merely documentation. If a
function declares `:effects (fs-read)` and reaches a `network`-tagged operation,
Nim rejects the function with an unlisted-effect diagnostic. `:forbids` expresses
the complementary negative form: a forbidden effect is rejected even when it
arrives transitively through otherwise unannotated intermediate functions.

An explicit empty contract is meaningful:

```lisp
(defn normalize ((x Ast)) :ret Ast
  :effects ()
  ...)
```

emits `tags: []`. It is therefore distinct from omitting `:effects`, which leaves
Nim free to infer effects. `DefnSpec` records declaration presence separately
from the effect list so the empty contract cannot disappear during parsing.

`:raises` remains a separate exception contract. v0 does not introduce `:pure`:
Nim's `noSideEffect` remains available, but NimLisp does not equate it with a
stronger language-level promise of referential transparency.

For an indirect/hot-swappable function the callable contract is part of the proc
type, not merely decoration on the original implementation. A declaration such
as:

```lisp
(defn read-ish () :ret :int :indirect
  :effects (fs-read)
  :raises ()
  1)
```

must preserve `tags: [NilmspFsReadEffect]` and `raises: []` on its forward declaration,
implementation, proc-valued cell, inline shim, and setter parameter. Otherwise a
replacement implementation could silently become more effectful than callers were
promised.

Transitive enforcement in v0 is intentionally delegated to Nim. For example, if
`network-leaf` has `tags: [NilmspNetworkEffect]`, an unannotated `middle` calls it,
and an `offline` function with `forbids: [NilmspNetworkEffect]` calls `middle`, Nim
rejects `offline` with an illegal-effect diagnostic.

Separate compilation must preserve that same contract. Exported
`:effects`/`:forbids`/`:raises` declarations are part of the generated Nim callable
ABI; a consuming NL module is checked from those exported procedure signatures.
`CompileEnv`/`ProcSigInfo` remains a separate source-level result-shape mechanism and
does not pretend to be a second effect metadata channel.

Higher-order propagation has one specified v0 mechanism: a definition with an
**explicit proc-typed parameter** emits Nim `effectsOf` on the enclosing declaration
and, where applicable, its call shim. This prevents a callback from hiding its
reachable tags from an enclosing budget or prohibition. It is not general effect
polymorphism. Named proc-type aliases are not yet recognized by this emitter-local
classification, and Nim 2.2 does not accept the same `effectsOf` declaration on the
currently tested explicit proc-return shape; both remain explicit gaps rather than
weakened guarantees.

Nim remains the semantic authority for violations. Stage 2 now adds conservative
source diagnostics when three pieces of evidence exist: a real NL sourcemap, the
generated constrained proc header, and a known `Nilmsp*Effect` marker in Nim's
diagnostic. The enrichment may report the owning NL boundary, declared
budget/constraint, offending public effect, and Nim-reported immediate call edge. It
must not invent a deeper call path or translate unknown target tags into public
effect names; `--nim-only` errors without NL provenance remain unenriched.

**Gate:** `compiler-effect-contracts` verifies seed/self-host parity, explicit-empty
contracts, indirect proc-type preservation, unknown-name rejection, separate-module
ABI preservation (including `:raises`), explicit proc-parameter callback propagation,
conservative diagnostics, real Nim transitive enforcement, and authoritative
`fs-read`/`fs-write`/`network`/`process` stdlib propagation.

#### §7.2.2 `:indirect` pragma

Opt a `defn` into the hot-swap indirection pattern (dev mode only):

```lisp
(defn add ((a :int) (b :int)) :ret :int
  :attrs (:indirect)
  (+ a b))
```

Emission (dev mode, `-d:NL_DEV_INDIRECT=true`):
```nim
proc add_impl(a: int, b: int): int = a + b
var add_cell*: proc(a: int, b: int): int {.nimcall.} = add_impl
proc add*(a: int, b: int): int {.inline.} = add_cell(a, b)
proc set_add_impl*(p: proc(a: int, b: int): int {.nimcall.}) = add_cell = p
```

Emission (prod mode or `-d:NL_DEV_INDIRECT=false`):
```nim
proc add*(a: int, b: int): int = a + b
```

**Goldens:**
- `golden-l0/core.pass.002-defn-indirect`
- `golden-l0/modules.pass.003-indirect-fn-pragma`

#### §7.2.3 `:register` pragma

Register a function in the Env for `fcall` by-name dispatch:

```lisp
(defn greet ((who :string)) :ret :void
  :attrs (:register "core/greet")
  (println (fmt "Hello, {who}!")))
```

Emits a `nlInit*(env: var Env)` registration block alongside the proc.

### §7.3 Var/let pragmas

| NL pragma       | Nim emission         | Notes                          |
|-----------------|----------------------|--------------------------------|
| `(defconst ...)` | `const name = expr` | Compile-time constant          |
| `:volatile`     | `{.volatile.}`       | Prevent optimization           |

**Goldens:**
- `golden-l0/host.pass.004-volatile`
- `golden-l0/host.pass.006-compile-time`

### §7.4 Platform gates

```lisp
;; Nim backend gate
(platform :js
  (do ...js-only...)
  (do ...c-only...))
→
when defined(js):
  ...js-only...
else:
  ...c-only...

;; Arbitrary define gate
(when-flag :sym
  (do ...sym-defined...)
  (do ...else...))
→
when defined(sym):
  ...
else:
  ...
```

**Goldens:** `golden-l0/host.pass.003-platform-gates`

### §7.5 Raw Nim pass-through

```lisp
(nim-raw "nim code fragment")
(nim-raw "nim code fragment" anchor1 anchor2 ...)
```

- The first argument must be a string literal.
- The string is emitted unchanged as Nim text.
- Extra arguments are capture anchors only: they document NL values that the Nim text references.
- Anchors do not create bindings, interpolate text, evaluate, or emit code.
- Escape hatch; discouraged in portable code.
- Use only where regular emission cannot express the required Nim.

**Goldens:** `golden-l0/core.pass.020-raw-anchors`

### §7.6 Deprecated pragma usage

```lisp
(defn old-api ((x :int)) :ret :int
  :attrs (:deprecated "use new-api instead")
  x)
→
proc oldApi*(x: int): int {.deprecated: "use new-api instead".} = x
```

**Goldens:** `golden-l0/host.pass.005-deprecated`

---

## §8 Emission Rules

### §8.1 Identifier mapping

| Rule                      | Example                            |
|---------------------------|------------------------------------|
| kebab → camelCase         | `my-func` → `myFunc`               |
| trailing `?` stripped     | `empty?` → `empty`                 |
| PascalCase types kept     | `MyType` stays `MyType`            |
| Nim reserved words        | `type` → `type_`                   |
| Import/export ordering    | First-seen order, de-duplicated    |

### §8.2 Type annotation policy

- Return type: always emit; default `: auto` when unspecified.
- Void procedures: emit `: void`.
- Params: emit `: auto` for unannotated (Nim ≥ 2.0).
- `:ret :void` → `: void` (not `: auto`); removes potential trailing `nil` issue.

### §8.3 Statement formatting

- Peel at most one layer of redundant parens in statement context; never change semantics.
- Respect Nim precedence; parenthesize only when required.
- `(+ a b)` in statement context → `(a + b)` (parenthesized infix; Nim ignores outer parens).

### §8.4 Trailing newline

Always terminate emitted modules with a final newline via shared `nl` constant.

### §8.5 `nim-raw` policy

Use `(nim-raw ...)` only where regular emission cannot express Nim; keep core portable.

Use `(nim-ident "ExactName")` when only exact target identifier spelling is
required. It accepts exactly `[A-Za-z_][A-Za-z0-9_]*` and therefore cannot inject
an expression or statement. Prefer `deref` and `thread-var` for their respective
structural operations, and `construct`, `new-ref`, `default-of`, or `addr-of` for
typed host values and lvalues. When the value needed by a target API is a type
identity rather than an arbitrary target identifier, use `(type-ident TYPE-SPEC)`:
it is checked through the language type grammar and participates in dependency
analysis, unlike the spelling-only `nim-ident` escape.

For `nim-raw`, the first argument is literal Nim text. Additional arguments are capture
anchors only; they must not affect emitted text and must not be treated as interpolation
inputs.

### §8.6 Import deduplication

Import/export statements are emitted deterministically; first-seen order with
deduplication. Repeated `(import std/strformat)` across transitively compiled modules
emits only once.

### §8.7 Doc-comment emission

A string literal as the first element of a `defn`/`fn` body is emitted as Nim `##` doc:

```lisp
(defn add ((a :int) (b :int)) :ret :int
  "Adds two integers."
  (+ a b))
→
## Adds two integers.
proc add*(a: int, b: int): int = a + b
```

**Goldens:** `golden-l0/doc.pass.001-doc-top`, `golden-l0/doc.pass.003-doc-system`

---

## §9 Runtime Semantics: Layers & Bridges

This chapter defines the "two Lisps" separation model, keeping performance costs and
dynamic semantics discoverable and greppable.

### §9.1 Three layers

#### §9.1.1 L_compiled (`:prod`)

- Runtime is "just Nim": direct procedure calls, direct variables, normal Nim types.
- No runtime indirection required for ordinary code.
- Fastest execution; best inlining and optimization.
- No implicit hot-reload or runtime redefinition.

**Golden:** `layers/001_prod_direct_call` — verifies direct calls, forbids `fcall`/`cellGet`.

#### §9.1.2 L_image (`:dev`)

- Runtime indirection exists (Env + Cell + fcall).
- Supports hot reload and interactive development.
- Calls: `fcall(env, "pkg/name", args...)`.
- Vars: `Cell[T]` indirection (redefinable across modules).

**Golden:** `layers/002_dev_default_fcall` — verifies indirect pattern in dev mode.

#### §9.1.3 L_vm (opt-in)

- Node-walking eval/apply interpreter (optional at runtime).
- NOT required for bootstrap.
- Must match L0 semantics when evaluating L0 forms.
- Maximum dynamism; maximum overhead.

**Golden:** `layers/005_vm_is_explicit` — verifies VM symbols absent unless `vm/*` used.

### §9.2 Module mode

A module declares its default layer via file pragma:

```lisp
(file-pragma :mode :prod)   ;; L_compiled defaults — plain calls are direct Nim
(file-pragma :mode :dev)    ;; L_image defaults — plain calls use fcall indirection
```

**Implementation note (40C3).** The development path can spell dynamic calls
as `apply(env, …)` and emit a typed proc cell, shim and setter. A host must
provide the environment. The production path for an ordinary typed `defn`
uses a direct call. Regenerate the module after changing its mode. Nim's
`-d:release` separately selects backend optimizations.

**Rule:** plain forms are interpreted according to the module's mode.
Boundary crossings require explicit bridge forms (§9.3–§9.5).

### §9.3 `compiled_to_image` bridges (`dyn/*`)

Purpose: call into reloadable/plugin code from compiled modules.

```lisp
(dyn/call "pkg/name" arg1 arg2 ...)   →   fcall(env, "pkg/name", arg1, arg2)
(dyn/get  "pkg/var")                  →   resolve Cell[T] + read
(dyn/set! "pkg/var" value)            →   resolve Cell[T] + write
```

Implications:
- Opts into runtime name resolution and indirection (overhead + dynamic semantics).
- Becomes a stable seam for plugins and hot-reload.
- Greppable: `grep 'dyn/'` to locate dynamic pocket usage.

**Golden:** `layers/003_bridges_from_prod` — dyn/call in `:prod` module pulls fcall machinery.

### §9.4 `image_to_compiled` bridges (`static/*`)

Purpose: make direct fast-path calls from image (`:dev`) modules.

```lisp
(static/call NimSym arg1 arg2 ...)         ;; direct Nim call even in :dev module
(static/import nim/module [:as a] [:only (x y)])  ;; declares Nim import dependency
```

Implications:
- Bypasses redefinition semantics at that call site.
- Performance and determinism lever.
- Greppable: `grep 'static/'` to find fast-path escape hatches.

**Golden:** `layers/004_static_escape_in_dev` — `static/call` emits direct call in `:dev` module.

### §9.5 `image_to_vm` bridges (`vm/*`)

Purpose: interpret/eval dynamic code.

```lisp
(vm/eval form_or_string)        ;; evaluate in VM interpreter environment
(vm/apply fnObjOrSym argsSeq)  ;; apply via VM rules
```

Implications:
- Highest dynamism; highest overhead.
- Must never be silently introduced by the compiler for ordinary calls.
- Greppable: `grep 'vm/'` to locate interpreter use.

**Golden:** `layers/005_vm_is_explicit` — `vmEval`/`vmApply` forbidden unless `vm/*` used.

### §9.6 Env/fcall dispatch (by-name dynamic)

**Design:** A global `Env` maps fully-qualified names (`"pkg/name"`) to function cells.
Callers invoke via `fcall(env, "pkg/name", args...)`. Redefinitions update entries; all
future calls see the new target.

```lisp
;; Register
(defn nlInit ((env :Env)) :ret :void
  (env/define-fn env "core/println" println-impl))

;; Call by name
(fcall env "core/println" "Hello")
```

Strengths:
- Works across module boundaries and plugins (dynlib load + register).
- REPL: redefine a function, update env, done.
- String-driven dynamic invocation (scripts, config).

Tradeoffs:
- Per-call hash-table lookup + indirect call.
- Requires consistent `Value` boxing/unboxing at boundary.

**Goldens:**
- `golden-l0/runtime.pass.001-fcall`
- `golden-l0/runtime.pass.002-bridge-forms`
- `golden-l0/runtime.pass.003-layer-calls`
- `golden-l0/runtime.pass.004-prod-bridges`

### §9.7 `makeIndirect` (per-proc hot-swap)

**Design:** Wrap each function in a tiny indirection cell — a `var` holding a proc
pointer. The public entry calls the current pointer; a setter allows swapping.

```nim
template makeIndirect*(name, params, rett, pragmas; body) =
  when NL_DEV_INDIRECT:
    proc `nameImpl` params: rett = body
    var `nameCell`*: type(`nameImpl`) = nameImpl
    proc name params: rett {.inline.} = nameCell(...)
    proc `setNameImpl`*(p: type(nameImpl)) = nameCell = p
  else:
    proc name params: rett = body
```

NL surface:
```lisp
(defn add ((a :int) (b :int)) :ret :int
  :attrs (:indirect)
  (+ a b))
```

Strengths:
- Very cheap hot-swap (one pointer jump at call site).
- Preserves type safety; no name lookups.
- Inlining works in prod builds (compile out with `-d:NL_DEV_INDIRECT=false`).

Tradeoffs:
- Not string-addressable.
- Per-symbol setter exported.

**Goldens:** `golden-l0/core.pass.002-defn-indirect`, `golden-l0/modules.pass.002-direct-indirect`

### §9.8 Strict rules

- **Rule A:** No implicit boundary crossings — the compiler must not silently route a
  call through `fcall` or `vm/eval` due to inference.
- **Rule B:** Plain calls are mode-defined — `:prod` plain calls are compiled calls;
  `:dev` plain calls are image calls.
- **Rule C:** Bridge forms are stable and minimal — the bridge surface stays tiny to
  remain understandable, greppable, and lint-able.

### §9.9 Recommended codebase structure

```
src/app/       :prod modules  — business logic, hot loops, data transformations
src/image/     :dev modules   — repl utilities, dev helpers, dynamic extension points
src/plugins/   :dev modules   — intentionally dynamic plugin entry points
src/repl/      :dev + vm/*    — interactive evaluation and scripting
```

---

## §10 Module System

### §10.1 File-to-module mapping

One `.nl` file → one `.nim` file; module name = file basename.
Hierarchical: `foo/bar/baz.nl` → module name `foo.bar.baz` → import path `foo/bar/baz`.

### §10.2 Import resolution

- Compile-time module resolution with caching.
- Deterministic ordering (first-seen order, de-duplicated).
- Circular import detection: error at compile time.
- Module loaded and compiled on first import; cached thereafter.

### §10.3 Export forms

```lisp
(export f g h)        ;; explicit export
```

In Nim emission: exported symbols receive `*` suffix. In dev mode, exported `defn`s
additionally receive the full indirect pattern.

### §10.4 Selective import

```lisp
(import foo [bar baz])           →   from foo import bar, baz
(import foo :select (bar baz))   →   from foo import bar, baz
```

### §10.5 Module re-export

```lisp
;; In util.nl, re-export symbols from deps
(import strings)
(export strings.concat strings.split)
```

**Goldens:** `golden-l0/modules.pass.010-reexport`

### §10.6 Module bundling

Optional inline compilation bundles all transitively imported modules into a single
`.nim` output. Name conflict management uses full module path prefix.

**Goldens:** `golden-l0/modules.pass.006-whole`

### §10.7 Macro export/import

Macros are first-class exports. Importing a module that exports macros makes those
macros available at compile time in the importing module. Hot-reload of macros is
supported in REPL/image mode.

---

## §11 Primitives

### §11.1 Arithmetic

```lisp
(+ a b ...)    ;; addition
(- a b)        ;; subtraction
(* a b ...)    ;; multiplication
(/ a b)        ;; division (Nim semantics: int div or float /)
(mod a b)      ;; modulo
(inc x)        ;; inc(x) in place
(dec x)        ;; dec(x) in place
```

### §11.2 Comparison

```lisp
(= a b)    ;; ==
(!= a b)   ;; !=
(< a b)    ;; <
(> a b)    ;; >
(<= a b)   ;; <=
(>= a b)   ;; >=
```

### §11.3 Boolean (short-circuit)

```lisp
(and a b)   ;; a and b  (operands must be bool)
(or  a b)   ;; a or b   (operands must be bool)
(not a)     ;; not a
```

Emitted via Nim `and`/`or` which already short-circuit.

### §11.4 Sequences

```lisp
(len s)        →   len(s)
(push! s x)    →   s.add(x)
(pop! s)       →   discard s.pop()
(nth s i)      →   s[i]
(first s)      →   s[0]
(rest s)       →   s[1..^1]
(empty? s)     →   s.len == 0
(deref r)      →   r[]
```

**Goldens:** `golden-l0/core.pass.007-nth`

### §11.5 Tables

```lisp
(get t k)        →   t[k]
(put! t k v)     →   t[k] = v
(has-key? t k)   →   t.hasKey(k)
(del! t k)       →   t.del(k)
```

### §11.6 Strings

```lisp
(str a b ...)       →   $(a) & $(b) & ...    ;; each arg wrapped with $() for type safety
(str a)             →   a                    ;; single arg: pass through unchanged
(len s)             →   len(s)
(concat a b)        →   a & b
(substr s i j)      →   s[i..j]
(fmt "… {~(nl-expr)} …")   →   fmt"… {<nim-expr>} …"
```

`(str ...)` rules:
- 0 args → empty string `""`
- 1 arg → that expr unchanged (no `$()` wrapper)
- 2+ args → `$(e1) & $(e2) & ...`; the `$()` operator converts any value to string

This makes `str` work for all Nim types without requiring a custom runtime `str` proc.
For plain string literals, `$("hello")` returns `"hello"` (identity).

The `fmt` form: `{~( nl-expr )}` is the NL placeholder — the inner expr is emitted
as Nim and spliced into the format string. The parens around the NL expr are required;
bare `{~sym}` without parens is not processed.

**Goldens:** `golden-l0/core.pass.006-keyword-params` (greet uses str for string building)

### §11.7 Stringify and output

#### §11.7.1 `$` — stringify

```lisp
($ expr)   →   $(expr)
```

Converts any value to its string representation (Nim `$` operator). Works for all
built-in and user-defined types that implement `$`. Idiomatic in NL wherever string
conversion is needed.

```lisp
($ 42)          →   $(42)         ;; → "42"
($ true)        →   $(true)       ;; → "true"
($ my-seq)      →   $(mySeq)      ;; → "[1, 2, 3]"
```

#### §11.7.2 `echo` — stdout line

```lisp
(echo expr ...)   →   echo(expr, ...)
```

Passes args directly to Nim's `echo`. Each argument is converted to string by `echo`'s
varargs mechanism (calls `$` implicitly). For guaranteed NL string building, use `str`
and then `echo` the result.

```lisp
(echo "hello")                  →   echo("hello")
(echo "x = " x)                 →   echo("x = ", x)
(echo (str "total: " ($ total))) →   echo($(total) & $("total: "))
```

**Note:** `echo` is a regular function call; the compiler does not special-case it.

#### §11.7.3 `doAssert` — runtime assertion

```lisp
(doAssert expr)         →   doAssert(expr)
(doAssert expr "msg")   →   doAssert(expr, "msg")
```

Calls Nim's `doAssert` (runtime check even in release builds; use `assert` for
debug-only). Typically used in goldens and test files to verify expected behavior.

```lisp
(doAssert (= (add 1 2) 3))
→   doAssert((add(1, 2) == 3))
```

**Note:** `doAssert` is a regular call; no special compiler treatment.

### §11.8 Numeric conversion

```lisp
(int x)     →   int(x)
(float x)   →   float(x)
(int64 x)   →   int64(x)
```

These call Nim's built-in conversion functions. The emitter emits them as normal
function calls; no special casing.

---

## §12 Interop

### §12.1 Nim imports

```lisp
(import std/strformat)      →   import std/strformat
(import std/[os strutils])  →   import std/[os, strutils]
```

### §12.2 C FFI

```lisp
;; Declaration
(c-import :name "puts" :ret :int :args ((:ptr :char)))
→
proc puts(p: cstring): cint {.importc.}

;; Call
(c-call puts "hi")   →   puts("hi")
```

**Goldens:** `golden-l0/interop.pass.001-cffi`

### §12.3 JavaScript backend constraints

- No threads
- Differences in IO and exceptions  
- Avoid low-level syscalls
- Gate platform-specific features with `(platform :js ...)`

---

## §13 Exceptions

### §13.1 `raise`

```lisp
(raise e)   →   raise e
```

Typically raises a Nim exception object.

### §13.2 `try`/`catch`/`finally`

See §3.9 for the canonical form and goldens.

### §13.3 Error types

```lisp
;; Using Nim built-in types
(raise (new-exception IOError "file not found"))
→
raise newException(IOError, "file not found")

;; Catching specific types
(try
  (do-risky-thing)
  (catch (IOError OSError) e
    (println ($ e.msg))))
```

Default catch-all: `CatchableError`.

---

## §14 Host Spine

Bootstrap/runtime modules comprising a minimal hand-written Nim boundary and
deterministic Nim snapshots generated from canonical host NL sources.

### §14.1 `env` module

- Role: Package registry; name resolution; import/export tables; version/hash tracking.
- Required for: bootstrap, image, dev-calls.
- Key API: `defineFn`, `lookupFn`, `fcall`.

### §14.2 `cell` module

- Role: `Cell[T]` with get/set; top-level var indirection; supports redefinition.
- Required for: image, REPL.
- API: `cell(:T, val)`, `cellGet(c)`, `cellSet(c, v)`.

**Golden:** `golden-l0/core.pass.001-cell-expr`

### §14.3 `fcall` module

- Role: Dynamic call indirection: `fcall(env, "pkg/name", args...)`.
- Required for: dev-calls, image, REPL.
- Canonical source: `src-nl/host/dyncall.nl`; checked-in Nim is a verified bootstrap snapshot.

### §14.4 Macro VM modules

The compile-time macro evaluator is decomposed into canonical NL modules with checked-in Nim snapshots:

| Module | Role |
|---|---|
| `macro_types` | Macro value, binding, scope, parameter, and callable declarations. |
| `macro_values` | Value constructors, conversions, truthiness, and equality. |
| `macro_scope` | Lexical definition, lookup, and mutation. |
| `macro_params` | User-macro parameter parsing and binding. |
| `macro_builtins_core` | Pure/low-dependency builtin closures, expressed with typed `fn` and `put!`. |
| `macro_builtins_host` | Host-facing builtin closures and localized host-data adapters. |
| `macro_builtins` | Registry initialization, aliases, lookup, and dispatch. |
| `macro_eval` | Recursive evaluator and user-macro installation façade. |

The `.nl` sources are authoritative. Exact seed output and canonical self-host output
are checked by `bootstrap/scripts/check-generated-host-snapshots.sh`; generated modules
must also compile and pass runtime behavior tests. Value construction, scopes,
parameters, builtin closures, table assignment, thread-local registry storage, ref
access, JSON conversion, metadata handling, alias construction, and ordinary evaluator
control flow are native NL. Typed public declarations, module exports, recursive
forwards/aliases, anonymous procedures, and typed catches removed the final structural
boundaries. All eight generated macro-VM source modules contain zero `nim-raw`,
and the core `src-nl/macros.nl` layer is now raw-free as well. Compile-environment
flag mutation is represented by the typed internal `%set-compile-flag!` macro-VM
operation rather than by evaluator-recognized target-language strings.

### §14.5 `ident` module

- Role: `%emit-ident` helpers (kebab→camel, `?` stripping, keyword escaping).
- Required for: bootstrap.

### §14.6 `image_host` module

- Role: Optional; dynlib loader (`loadPlugin`), image freeze/thaw helpers; relinks via Env.
- Required for: image, REPL.

### §14.7 `util` module

- Role: `fmt` aliasing, newline constant, small helpers.
- Required for: bootstrap.

### §14.8 Build modes

| Mode | Flags | Behavior |
|------|-------|----------|
| dev  | `-d:NL_DEV_INDIRECT=true` | Env+Cell+fcall active; hot-reload/REPL |
| prod | `-d:NL_DEV_INDIRECT=false` | Direct calls/vars; dynamic spine compiled out |

---

## §15 Source Maps

### §15.1 Format

One JSON document, emitted alongside `.nim` output. The historical extension is
`.nimlspmap.jsonl`; consumers must parse the file as a JSON object, not as an
independent-record JSONL stream.

### §15.2 Record structure

```json
{
  "version": 2,
  "module": {
    "file": "/abs/foo.nl",
    "doc": "module documentation",
    "id": "foo.logical",
    "path": "/source/path/foo.nl"
  },
  "mappings": [
    {
      "nim_line": 42,
      "nim_col": 1,
      "src_file": "foo.nl",
      "src_line": 7,
      "src_col": 3,
      "uid": 123
    }
  ],
  "nodes": {},
  "meta": {}
}
```

Logical module id, physical module path, and module documentation are distinct
metadata fields. `(module NAME)` sets the logical id; it never doubles as a doc
field and never emits executable target code.

### §15.3 Mapping semantics

- Ordinary generated blocks anchor **every generated Nim line to the same owner
  source node** unless a child node supplies more precise provenance. The
  compiler must not synthesize `src_line + generated_line_offset`.
- `nim-raw` is the exception: its literal payload has source extent, so raw
  payload mappings advance source line/column together with the payload text.
- Source-map collection is compilation-session-local. The compiler binds the
  current `CompileEnv` session before reset/anchor/write operations.

### §15.4 Path

Emitted in the same directory as the `.nim` output, with `.nimlspmap.jsonl` extension.

---

## §16 CLI

### §16.1 Command

```
nilmspc
```

### §16.2 Options

The list below describes the draft interface. Check `nilmspc --help` for
the actual driver surface. For the 40C3 preview, use `--in` and `--out`
to emit Nim, select dispatch with §9.2, and invoke `nim c` or `nim js`
on the result. Do not rely on the proposed backend or dev-call switches.

```
--in file.nl          Input NL file
--out file.nim        Output Nim file
--reader cl|stage-b   Reader selection (CL seed vs Stage-B when ready)
--backend c|js        Target backend
--mm arc|orc|refc     Memory management model
--define SYM[,SYM...] Preprocessor defines
--emit-sourcemap yes|no  Emit .nimlspmap.jsonl alongside output
--dev-calls on|off    Dynamic vs direct call emission
--opt-direct-calls on|off  Toggle direct-call fast path
```

### §16.3 Environment overrides

```
NILMSP_DEV_CALLS=true|false    Override --dev-calls
NILMSP_OPT_DIRECT_CALLS=true|false  Override --opt-direct-calls
```

---

## §17 Testing Requirements

### §17.1 Golden test structure

Two test directories:

| Directory | Purpose | Runner |
|-----------|---------|--------|
| `tests/goldens/layers/` | Layer-separation semantics | `golden_runner.py --root <dir>` |
| `tests/golden-l0/` | Core forms, macros, runtime | `golden_runner.py --pattern "golden-l0/*.nl"` |

Each golden consists of:
- `<name>.nl` — NL source input
- `<name>.nim.expected` — exact Nim output snapshot (required)
- `<name>.assert.yml` (optional) — pattern assertions and execution options
- `<name>.stdout.expected` (optional) — expected stdout when `run: true`

The `golden_runner.py` handles both directories and all three file types.

### §17.2 Assert YAML format

```yaml
name: "human-readable description"
dev_calls: "on|off"        # --dev-calls flag for this test
run: true                  # compile emitted Nim and execute; check stdout
require:
  - "regex pattern"        # must appear in NL→Nim output
forbid:
  - "regex pattern"        # must NOT appear in NL→Nim output
```

**Execution tier** (`run: true`):

When `run: true` is set, the runner:
1. Emits `.nim` from `.nl` source
2. Compiles the `.nim` with `nim c`
3. Runs the binary
4. If `.stdout.expected` exists, asserts stdout matches (trimmed)
5. Asserts exit code is 0

Use `run: true` for any golden that contains `doAssert` or `echo` and verifies
runtime behavior rather than just emission shape.

**Example:**
```yaml
name: "keyword params with typed defaults"
run: true
require:
  - "y: int = 10"
forbid:
  - "y: 10"
```

Paired `.stdout.expected`:
```
ok
```

### §17.3 Coverage requirements

- Each new core form → at least one golden
- Each new macro → at least one golden
- Each error surface → `.nl` + `.err.expected` with substring checks
- New runtime layer behavior → `layers/` golden with assert.yml
- Fixed-point: Stage-1 and Stage-2 emitted compiler `.nim` must match under the
  bootstrap's deliberately narrow canonical comparison.
- Seed/self-host semantic differential: representative user programs must lower
  to the same Nim **token stream** after ignoring only inter-token formatting and
  Nim's style-insensitive identifier spelling. Literal contents, operators,
  punctuation, and source-location payloads remain significant.
- Corpus target parity: every current `golden-l0` program must lower to the same
  Nim token stream under that same narrow lexical canonicalization.
- Requirement analysis: dependency discovery must complete before lowering;
  lowering may not introduce a new target import. Seed and Stage-2 must pass the
  same positive/negative requirement corpus.
- Parameter model: seed and self-host must parse marker/default/rest syntax into
  one canonical parameter representation used for declarations, shim arguments,
  and concrete-signature/indirection decisions.
- Lowering context: seed and self-host must use the same explicit
  Expression/Statement/Effect/BlockValue/TailValue/TailAuto/TailVoid semantics
  and source-level form disposition. Target-string heuristics are forbidden.
- Callable results: seed and self-host must prescan declared procedure return
  semantics as KnownValue/KnownVoid/Unknown from the canonical `DefnSpec` before
  body lowering and propagate exported NL-module signatures consistently.
- Definition model: every current-unit `defn`/`defproc` must be parsed once into
  `DefnSpec`; metadata, forward planning, and final emission consume that retained
  model rather than maintaining independent definition parsers.
- Module/provenance regression: the self-hosted compiler must serialize logical
  module id, physical path, docs, and generated-line anchors correctly.

### §17.4 Fixed-point requirement

```
stage1 = compile(compiler_sources, seed_compiler)
stage2 = compile(compiler_sources, stage1)
assert stage1_output == stage2_output   # modulo normalization
```

Stage-2 = Stage-3 is recommended but not required for merging.

### §17.5 Compiler equivalence gates

`make compiler-equivalence` is the composite compiler-equivalence gate and runs,
in order:

1. `bootstrap-verify` — **self-host fixed point**. This proves the compiler can
   reproduce its own code generation; it is not replaced by a differential test.
2. `semantic-diff` — **independent seed ↔ self-host semantic parity** on targeted
   language programs, including executable Nim cases and source provenance.
3. `golden-contract` — **maintained corpus integrity and executable contracts**.
   Source/snapshot/assertion sets, regex metadata, runtime/stdout classification,
   the canonical §18 index, semantic expected-output equality, and executable
   `run: true` cases must all agree.
4. `compiler-target-parity` — **whole current golden corpus target parity**.
   Seed and Stage-2 must produce the same Nim token stream for every `golden-l0`
   source under the same narrow token canonicalization as `semantic-diff`.
5. `compiler-requirements` — **analysis-before-lowering dependency contract**.
   This covers structured type requirements, nested `fmt` expressions, explicit
   import de-duplication, and negative phase boundaries such as quote/raw data.
6. `compiler-parameter-model` — **canonical parameter-semantics architecture**.
   Marker/default/rest syntax must feed one parsed model for declaration
   rendering, shim argument extraction, and concrete/cell eligibility.
7. `compiler-lowering-context` — **explicit context/tail architecture**. Seed
   and self-host must expose the shared context/disposition model and may not
   regress to generated-Nim statement detection or independent tail whitelists.
8. `compiler-reader-invariance` — **reader/host namespace independence**.
   User and audited host macros, quasiquote/unquote, and reader-produced syntax
   must behave identically when temporary CL symbols come from unrelated packages.
9. `compiler-defn-spec` — **canonical function model and declaration planning**.
   Seed and self-host must retain one parsed definition model, use the same
   signature renderer for early/local forwards, preserve explicit `forward-proc`,
   and keep quote/raw payloads out of call-order analysis.
10. `compiler-declaration-order` — **structured target declaration dependencies**.
   Seed and Stage-2 must execute forward return/parameter type dependencies,
   transitive and type-only ordering, and structured proc-type dependencies with
   equivalent target tokens; genuine structured cycles must be diagnosed.
11. `compiler-callable-results` — **callable signature/result semantics**.
   Exported imported NL procedures must preserve KnownValue/KnownVoid behavior
   under both compilers and generated programs must execute successfully.
12. `compiler-provenance` — **module/sourcemap end-to-end invariants** on the
   freshly built Stage-2 compiler.
13. `selfhost-golden-runtime` — **generated-program validity**. Every
   metadata-declared `run: true` golden is compiled and executed with Stage-2;
   emission-only fixtures are classified by the same metadata rather than a
   private runner skip list.

These claims are complementary. Passing semantic differential does not imply
global compiler equivalence, even when the entire **current** golden corpus also
has target-token parity. Passing fixed point does not prove that a bug shared by
both stages is correct language semantics. Likewise, executable goldens prove
target validity for their covered programs, not correctness for all possible NL
programs.

---

## §18 Goldens Index

This section is the **current, release-gated coverage index**. Earlier section-local
`Goldens:` annotations may describe historical corpus names and are useful as design
archaeology, but they are not evidence that such a file still exists. A release claim
must use this section or one of the focused gates in §18.3.

The maintained `golden-l0` corpus currently contains **33 sources**. Each source has a
`.nim.expected` snapshot and `.assert.yml` contract; **29 are executable** (`run: true`)
and **4 are explicitly emission-only**. `test_golden_contract.py` checks those artifact
sets and metadata before execution, and `golden_runner.py --semantic-exact` checks
semantic target equality, regex invariants, Nim compilation, execution, and stdout.

### §18.1 Current maintained goldens

| Spec surface | Maintained evidence |
|---|---|
| §2.1–§2.3 reader strings / quote | `golden-l0/reader.pass.001-escapes`, `golden-l0/reader.pass.002-quote` |
| §2.3.1 host-package independence | `compiler-reader-invariance` (focused seed gate) |
| §2.4.4 explicit heterogeneous records | `golden-l0/core.pass.032-dynamic-record` plus `test_dynamic_record_values.py` for `%braces` separation and fail-closed diagnostics |
| §3.1–§3.3 `def` / `var` / `set!` | `golden-l0/core.pass.005-def-set` |
| §3.4 procedures / cells | `golden-l0/core.pass.001-cell-expr` plus `compiler-callable-results` |
| §3.5 `fn` and primitive conversions | `golden-l0/core.pass.029-fn-primitives-fmt` |
| §3.6–§3.8 `let` / `let*` / `vlet` / `if` / `do` | `golden-l0/core.pass.003-if-let-do`, `core.pass.015-vlet`, `core.pass.016-let-destructure`, `core.pass.017-let-star-tail` |
| §3.9 `try` / `finally` | `golden-l0/errors.pass.001-try-finally` |
| §3.10–§3.11 basic import/export | `golden-l0/modules.pass.001-import-export` plus `compiler-provenance` |
| §3.12–§3.13 calls/operators | `golden-l0/core.pass.003-if-let-do`, `core.pass.018-amp-concat`, `core.pass.031-explicit-calls` |
| §3.14–§3.17 `for` / `while` / `cond` / `case` | `golden-l0/core.pass.028-control-flow` |
| §3.2b structured type identity | `golden-l0/core.pass.030-type-ident` |
| §4 optional/key/rest/mixed parameters | `golden-l0/core.pass.006-keyword-params`, `core.pass.009-default-args`, `core.pass.012-rest-params`, `core.pass.013-key-call-order`, `core.pass.014-mixed-params` |
| §6 user `defmacro` + quasiquote | `golden-l0/macros.pass.001-defmacro` plus `compiler-reader-invariance` |
| §7.2 proc attrs / §7.4 platform gates | `golden-l0/host.pass.001-pragmas-platform` |
| §7.5 `nim-raw` anchors | `golden-l0/core.pass.020-raw-anchors` |
| §8.3 `fmt` | `golden-l0/core.pass.029-fn-primitives-fmt` |
| §8 sequence/table/string helpers | `golden-l0/core.pass.019-brackets-alias`, `core.pass.021-seq-constructors`, `core.pass.022-table-access`, `core.pass.023-string-helpers`, `core.pass.024-typed-fn-put`, `core.pass.025-deref-thread-var` |
| §12.2 C FFI | `golden-l0/interop.pass.001-cffi` |
| §14 host boundary declarations | `golden-l0/core.pass.026-structured-host-forms`, `core.pass.027-public-boundary-declarations` |

The remaining active corpus members are deliberately small regression fixtures around
these same surfaces. The filesystem, not a hand-maintained numerical range, is the
source of truth for corpus size.

### §18.2 What a golden proves

A maintained golden has three independent contracts:

1. **Target contract** — `.nim.expected` compared using the same narrow semantic-token
   normalization as seed/self-host differential tests. Nim identifier style equivalence
   and irrelevant formatting are ignored; literals, operators, punctuation and program
   structure are not.
2. **Structural contract** — `.assert.yml` `require`/`forbid` regexes state important
   positive and negative invariants which should survive harmless snapshot formatting
   changes.
3. **Runtime contract** — when `run: true`, generated Nim must compile and execute and
   stdout must equal `.stdout.expected`.

Emission-only cases must say `run: false` in metadata. No runner may maintain a private
hard-coded skip list; `run` metadata is the single source of truth.

### §18.3 Focused release gates beyond goldens

Some semantics are inherently multi-file, architectural, or diagnostic and are better
proved by focused gates than by a single emitted snapshot:

| Gate | Evidence |
|---|---|
| `semantic-diff` | focused seed ↔ Stage-2 semantic parity and executable corner cases |
| `compiler-target-parity` | semantic target parity for every maintained golden source |
| `compiler-reader-invariance` | CL package-independent reader/macro boundary, quasiquote and host macro lookup |
| `compiler-parameter-model` | one parsed parameter model feeds declaration/shim/concrete-signature semantics |
| `compiler-lowering-context` | explicit expression/effect/block/tail contexts; no target-text semantic guessing |
| `compiler-defn-spec` | one canonical parsed function model |
| `compiler-declaration-order` | forward/type dependency planning and cycle diagnostics |
| `compiler-callable-results` | known-value/known-void callable metadata including imports |
| `compiler-effect-contracts` | seed/self-host `:effects`/`:forbids` parity, explicit-empty and indirect contracts, fail-closed names, separate-compilation effect/raise ABI, explicit proc-parameter `effectsOf`, conservative source diagnostics, Nim transitive enforcement, and authoritative fs-read/fs-write/network/process propagation |
| `compiler-provenance` | module compilation and sourcemap/provenance behavior |
| `selfhost-golden-runtime` | every metadata-declared executable golden compiles and runs under Stage-2 |
| `syntax-tools-test` / `tooling` | formatter, linter, LSP and syntax-tool behavior |
| `compiler-ui-test` | terminal diagnostic presentation including ANSI/plain modes |
| `stdlib-tier0` | executable curated core-library surface |
| `../nil-toolkit integration-test` | installed `nil` command/tool orchestration surface |

### §18.4 Known coverage gaps

The current corpus is substantially stronger than the former 23-file set, but it is
**not full specification coverage**. In particular, release work should continue to add
executable or focused evidence for:

- catch/multi-catch/standalone `raise` variants beyond the current `try/finally` golden;
- extended `file-pragma` flags and dedicated `:deprecated`, `:volatile`, `:register`,
  `defconst`, `:async`, and `:thread` annotation cases;
- selective/aliased/re-export module syntax as standalone user-facing fixtures (module
  architecture itself is covered by provenance/declaration focused gates);
- `match`, runtime `fcall`, mixed `dyn/*` + `static/*` bridge programs, and opted-in VM
  execution as maintained executable fixtures;
- character literal and additional numeric-reader edge cases;
- doc-comment/metadata rendering as a maintained golden rather than only tooling tests;
- concurrency/indirect-setter safety, which requires a stress test rather than a golden.
- effect-contract coverage beyond v0: anonymous `fn`, named proc-type aliases,
  explicit proc-return higher-order forwarding, general effect variables/rows,
  authoritative `clock`/`random`/`compiler-env`/`unsafe` boundaries, stdio and
  threading/synchronization taxonomy, and an explicit policy for raw/direct target
  interop. These are not implied by the current `compiler-effect-contracts` gate.

A missing golden is not automatically a missing test: §18.3 may carry stronger evidence.
Conversely, a fixed point or seed/self-host parity result does **not** prove a behavior is
correct merely because both compilers share the same bug.

### §18.5 Running the maintained contract

```sh
make golden-contract
make compiler-target-parity
make selfhost-golden-runtime
```

For one case:

```sh
python3 tests/runner/golden_runner.py --compiler bin/nilmspc \
  --pattern "golden-l0/core.pass.028-control-flow.nl" --root . --semantic-exact
```
