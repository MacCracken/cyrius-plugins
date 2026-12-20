---
name: writing-cyrius
description: Write, build, test and debug programs in the Cyrius language — any repo with a cyrius.cyml or .cyr / .tcyr / .bcyr / .fcyr sources. Use for application and library work in a Cyrius project; for changing the Cyrius compiler, bootstrap or stdlib inside the cyrius repo itself, use cyrius-language-dev instead.
---

# Writing Cyrius

Cyrius is a sovereign, self-hosting systems language: an i64 core, no libc, no try / catch, a
29 KB seed it bootstraps from. Programs are compiled by `cycc` and driven by the `cyrius` CLI.
This skill is how to work in a Cyrius project without guessing.

## 1. Orient first (before writing a line)

1. **The project's `CLAUDE.md`** — its rules win over this skill.
2. **`cyrius.cyml`** — the manifest:
   - `[package] cyrius = "X.Y.Z"` is **the language you are writing for**. A feature newer than
     the pin does not exist in this project. Check `cyrius version`, and say so if the two differ.
   - `[build] entry` / `output`, `[deps] stdlib = [...]` (the stdlib modules auto-included for the
     build), `[test]`, `[lib.<profile>]` (a library's distributable bundles).
3. **The truth about the language** is the guide, `docs/guides/cyrius-guide.md` in a cyrius
   checkout (`../cyrius` is common) or on GitHub (MacCracken/cyrius). It is 12,000+ lines: jump to
   a section by its `## ` heading (Types, Variables, Functions, Structs, Strings, Slices, Traits,
   `dyn`, Multi-Return, Tuples, Switch, Match, Sum Types, `?` Propagation, Generic Functions,
   Closures, Async / Await, Includes, Visibility, Preprocessor, Attributes, Manifest keys, Tests,
   Build Tool & Dependencies, Allocators & Arenas, Kernel Mode, Targeting Windows / AGNOS, Gotchas).
4. **The stdlib is source you can read**: the project's own `lib/` (vendored by `cyrius deps`, at
   the pin's version) and `~/.cyrius/lib/` (the installed toolchain's). Read the module before you
   call it — signatures, ownership and error conventions are in its comments.
5. **Field notes** (gotchas met in real work): vidya's `content/cyrius/field_notes/language/*.cyml`
   when a vidya checkout is present.

Examples of every kind of Cyrius program are indexed in
[references/examples.md](references/examples.md) — read a nearby exemplar before inventing a shape.

## 2. The commands

| Do | Command |
|---|---|
| Build the project | `cyrius build` (the manifest's entry / output; resolves `[deps]` first) |
| Build one file | `cyrius build <src> <out>` — **always name the output** |
| Compile + run | `cyrius run <src.cyr> [args]` |
| Type / syntax check | `cyrius check <file>` (`--with-deps` inside a project) |
| Tests | `cyrius test` (every `.tcyr`, recursive) · `cyrius test <file\|dir>` |
| Benchmarks / fuzz | `cyrius bench` · `cyrius fuzz [--poison]` |
| Format / lint / vet | `cyrius fmt --check <files>` (`cyrius fmt <file>` rewrites) · `cyrius lint <files>` · `cyrius vet <entry>` |
| Whole-project sweep | `cyrius audit` (fmt, lint, docs, tests, bench) |
| Dependencies | `cyrius deps` (fills `lib/` + `cyrius.lock`) · `cyrius deps --verify` |
| Library bundle | `cyrius distlib [--all]` → `dist/` |
| Cross-compile | `cyrius build --aarch64` · `--win` (PE32+) · `--agnos`; `cyrius run --aarch64` runs under qemu |
| New project | `cyrius init [--lib] <name>` |

**Never `cat file | cycc`** to build a project: `cyrius build` resolves deps, prepends the manifest's
includes, sets the flags and writes the `#@incdir` marker that makes `include` resolve relative to
the entry file. A raw `cycc` pipe is for the compiler's own self-host only.

## 3. Rules that bite (each has cost real hours)

- **`var x[N]` in a fn is N BYTES** (rounded up to 8) — a buffer, not N slots. For N i64 slots
  write `var a: i64[N]`. A bare top-level array is N × 8.
- **`>>` is LOGICAL, `>>>` is ARITHMETIC** — the reverse of C / JS / Java. Sign-preserving shift
  of a negative number needs `>>>`.
- **No try / catch, by design.** Fallible calls return `Result<T, E>` / `Option`; propagate with
  `?`, branch with `match`. Read the module's error type before handling it.
- **Reserved words are a class**, not a list you remember: the statement keywords (`switch`,
  `case`, `match`, `impl`, `trait`, `dyn`, `const`, `mod`, `use`, `pub` / `public`, `private`,
  `shared`, `object`, `stack`, …), the builtins (`load8`…`store64`, `syscall`, `defer`, `secret`,
  `union`, `async`, `await`, the `f64_*` / SIMD intrinsics) and the name-recognised intrinsics
  (`sizeof`, `mulh64`, `fncall0`…`fncall8`) cannot be declared as names. `loop` and `kernel` are
  contextual. The compiler names the one you hit — rename, don't fight it.
- **Every value is an i64 at the core.** Floats are typed (`: f64`, `: f32`) and go through the
  float builtins. Write float constants as float literals (`1.0`, never `1`): where an integer
  reaches a float slot it can be taken as a bit pattern — the compiler warns or refuses in the
  places it can see (an `: f32` default, a generic's `T = f64`), and `f32_from(1)` silently
  narrows a denormal to zero. From cyrius 6.7.23 a float literal beside an `f32` is an `f32`; on an
  older pin `x * 2.0` with `x: f32` is 0, with a warning.
- **`for x in v` walks a range (`0..n`) or a vec.** From 6.7.23 anything else is refused by name; on an
  older pin a slice or a `Str` there compiles and crashes. `for x in &s` walks a slice of 8-byte
  elements; use a counted loop for the rest.
- **A line that starts `#derive(` is a derive, not a comment.** From 6.7.23 a word it does not know
  stops the build; before, the line was skipped in silence.
- **`mod NAME;` prefixes every name of its file**: functions, and from 6.7.23 globals and constants
  too. Other files write `NAME_cnt`; the file itself reads `cnt`.
- **Operators on structs group as on numbers from 6.7.23**: `a / b / c` is `(a / b) / c`. An older pin
  computes `a / (b / c)`, in silence. Code that must run on both writes the parentheses.
- **An enum can hold its data inline from 6.7.23**: `enum S: union { Dot(P); Len(i64); Nil(); }`, with
  `match s { Dot(p) => { … } }`. Build a value with the variant's call, `Nil()` included.
- **Functions take any number of arguments**; multi-value returns are `return (a, b);` received
  with `var x, y = f();`. If the compiler rejects valid Cyrius, that is a compiler bug — stop,
  make a minimal repro and tell the user; don't contort the program silently around it.
- **The program shape**: `fn main() { …; return 0; }` then `var r = main(); sys_exit_group(r);`
  (`sys_exit_group`, not `syscall(60, …)`: the bare exit ends only the calling thread).
- **Tests** are `.tcyr` files: assert real values (`assert_eq(got, want, "what")`, never
  `assert(1, …)`), end with `assert_summary()`, and clamp its count before exiting — a failure
  count of 256 exits 0 otherwise. Name tests by topic, never by sequence ("pass2", "v3").
- **Includes are explicit**: `include "lib/<module>.cyr"`; a `lib/` module includes the modules
  whose constants it uses. Visibility: a bare `private` makes a file private-by-default, `public`
  re-exposes.
- **`lib/` is populated by `cyrius deps`, never symlinked and never hand-edited.** A vendored file
  is overwritten at the next re-vendor; a stdlib bug is fixed upstream in cyrius (or its folded
  library) and re-vendored.
- **Strings**: a `"literal"` is a C string; `Str` is the length-carrying type; adjacent literals
  join with `+` at compile time (cyrius ≥ 6.7.19). Check which one an API takes.
- **Targets are real**: code that compiles for `--win` / `--aarch64` is not code that runs there.
  Say what was run where, and on which host; qemu is not hardware.

## 4. The debug loop

1. `cyrius check <file>` — diagnostics are `error:<file>:<line>:<col>: …` / `warning:…`; fix the
   first error first (later ones may cascade).
2. With the **cyrius-lsp** plugin installed, Claude Code's LSP tool answers `goToDefinition`,
   `findReferences`, `hover` and `documentSymbol` on `.cyr`-family files, and `workspaceSymbol`
   from cyrius 6.7.22 — prefer it to grepping for a definition.
3. A wrong value at run time: shrink to a minimal `.cyr`, `cyrius run` it, and compare against the
   guide's section for the construct. `cyrius build --bounds` (or `[build] bounds`) checks typed-array
   and slice subscripts; `cyrius fuzz --poison` catches use-after-free and overruns in the allocator.
4. Before claiming done: `cyrius build`, `cyrius test`, `cyrius fmt --check`, `cyrius lint` all
   clean — report what each printed, not that it "should" pass.
