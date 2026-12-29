<!-- publish: 2026-12-29 -->
# NilMSP at 40C3 · When does a Lisp call stop looking up the function?

I wanted to change a function while the program was running. A little later I wanted the very same program to forget that I had ever entertained the idea.

So here is a thing to try at the Lisp assembly. Find out how many times this program calls `step`, how many times it looks up the current implementation, and whether either of those numbers survives the C compiler.

```lisp
(file-pragma :mode :prod)
(defmacro twice (x)
  `(+ ,x ,x))
(defn step ((x :int)) :ret :int
  (+ x 1))
(echo (twice (step 19)))
```

It prints **40**. Two more congresses and we can make it print 42.

NilMSP is a Lisp that writes Nim. The reader and macro expander see lists and symbols. The next compiler sees ordinary typed procedures. Here is the interesting part of the actual intermediate file.

```nim
proc step(x: int): int =
  return (x + 1)
echo((step(19) + step(19)))
```

There are two calls in the source Nim sees. There are zero lookups of a replaceable implementation. A sufficiently enthusiastic optimizer could turn the whole arithmetic exercise into a constant. I haven't counted machine instructions.

The macro is slightly horrible on purpose. The comma puts the **form** it received into the expansion, twice. Give it a form that reads a byte and you have just read two bytes. If you mean to use one result twice, bind it once.

```lisp
(let ((n (step 19)))
  (echo (twice n)))
```

## Where to put the screwdriver

Change the first line to `(file-pragma :mode :dev)` and ask for the Nim again. Among the things you now get are these lines.

```nim
var step_cell*: proc(x: int): int {.nimcall.} = step_impl
## call shim for step
proc step*(x: int): int {.inline.} =
  step_cell(x)
proc set_step_impl*(p: proc(x: int): int {.nimcall.}) =
  step_cell = p
```

Old callers of the shim can follow the new pointer. Its type still has to fit. There is also a second, more expensive decision in this example. The expanded call sites use `apply(env, step, …)`. The host supplies that environment. A typed procedure pointer and a call through an image environment are two different mechanisms. Counting one extra jump per call would miss half the story.

Here is the switch I actually used. With a built compiler in `release/nilmspc`, save the first program as `forty.nl`. Keep the development variant in `fortydev.nl` for comparison.

```sh
bin/nilmspc -i fortydev.nl -o fortydev.nim
bin/nilmspc -i forty.nl -o forty.nim
diff -u fortydev.nim forty.nim
```

Read that diff. When shipping, set the module back to `:prod`, regenerate its Nim and check the calls you care about. Then choose a backend.

```sh
nim c -d:release -r forty.nim
nim js -d:release forty.nim
node forty.js
```

Both runs printed 40 here. The first goes through Nim's C backend and a C toolchain to a native executable. The second runs JavaScript. For a browser, the project also has a DOM example that I ran in headless Chromium. A DOM, a Unix process and a Node process give you different facilities.

The order matters. `-d:release` is a Nim build choice. It can't tell NilMSP to undo a late binding decision it has already emitted. For the development variant I checked the emitted code. It needs the image host to run.

## What survives closing the lid?

From the same directory I can ask the toolkit a small question twice.

```sh
../nil-toolkit/bin/nilm tooling
../nil-toolkit/bin/nilm repl --eval '(+ 2 3)'
../nil-toolkit/bin/nilm repl --backend js --eval '(+ 2 3)'
```

I got 5 and 5. The installed command is called `nil`. The tree also has a formatter, a linter, a stdio language server, nREPL and Emacs integration. The terminal REPL compiles forms. Successful arithmetic tells us very little about restoring yesterday's session.

Image Core has a much better test. Freeze a module with some data, a function and a macro. Thaw it, freeze it again and compare the serialized bytes. Now leave out a required link and watch the restore fail. Feed it malformed input and check that the *old* environment is still there. All three checks passed. The image carries selected data and source information. Native pointers, open files and a running stack stay behind. There is no promise that closing the terminal saves a running Lisp world.

## The compiler tries to reproduce itself

The Common Lisp seed translates the compiler's own NilMSP sources. Nim builds that first compiler. Give it the same sources and build a second one. Now do it again, this time using the second compiler.

On 29 December I got all **17 selected Nim modules byte-identical across three stages** at commit `1134d28`. I built the third executable and ran a macro test through C and Node. There are still native providers and a Nim toolchain in the picture. I call that hybrid self-hosting.

And then the compiler that had just reproduced itself failed to compile its own example.

The type was called `Score`. An ordinary call emitted `score`. Nim cared about the first letter. The corrected example says exactly which sort of name it wants.

```lisp
(call (type-ident Score) (identity (pipe 3 (inc1) (double))))
```

With the working-tree examples the same Stage 3 compiler passed the C and Node comparison. Reproducing a compiler also reproduces its mistakes. This is why the **0.2.1 preview** has a manual and no release tarball.

## The tempting headline about Rust

Onionmine generates candidate addresses for Tor onion services. Here is the timed loop from the NilMSP implementation, then still called NimLisp.

```lisp
(defn benchmark ((iterations :int)) :ret :void
  (var i 0)
  (var last-address "")
  (let ((started (epochTime)))
    (while (< i iterations)
      (set! last-address (nlNextOnionAddress))
      (set! i (+ i 1)))
    (let ((elapsed (max (- (epochTime) started) 0.000000001)))
      (echo "implementation,iterations,elapsed_s,rate_per_second,last_address")
      (echo (str "nimlisp," iterations "," elapsed ","
                 (/ (float iterations) elapsed) "," last-address)))))
```

The important line is the one where almost nothing seems to happen. `nlNextOnionAddress` crosses into native code. In the archived run on 29 August 2026 the following two implementations each generated 50,000 complete candidate addresses per sample, five samples apiece, pinned to CPU 0.

| Implementation | Median addresses/s | Range |
| --- | ---: | ---: |
| Rust | 33,258.75 | 30,865–33,438 |
| NilMSP → Nim → C | 69,535.42 | 51,764–70,602 |

**2.09×** for this particular build. I would love to take credit for the parentheses. The native side used libsodium and OpenSSL. The Rust side used ed25519-dalek, OsRng and the sha3 crate. Libraries, randomness and glue all changed together. We can't assign the difference to any one of them.

The harness first checks one deterministic test address, warms both binaries and alternates the timed runs. The loop generates addresses. It doesn't time prefix searches, multiple workers or a Tor service. These are historical figures from the recorded summary. The raw samples weren't committed. The comparison I'd like to see next would give both programs the same provider and measure the boundary separately.

## At the assembly

If you have a favourite Lisp that lets you replace a function, I'd like to see the smallest example where an old caller keeps the old definition. Bring the code. We can put the two expansions next to each other.

[NilMSP at 40C3](https://nilmsp.fkr.dev/) · [Read the 40C3 manual (PDF)](https://fkr.dev/assets/writing/nilmsp-40c3.pdf) · [Design handbook](https://github.com/fkr-0/fkr.dev/blob/main/docs/nilmsp/HANDBOOK.md) · [Draft language specification](https://github.com/fkr-0/fkr.dev/blob/main/docs/nilmsp/nimlisp-spec.md) · [Build evidence and open release checks](https://github.com/fkr-0/fkr.dev/tree/main/docs/nilmsp)
