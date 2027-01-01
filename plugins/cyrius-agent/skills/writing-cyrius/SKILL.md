---
name: writing-cyrius
description: Write, build, test and debug programs in the Cyrius language — any repo with a cyrius.cyml or .cyr / .tcyr / .bcyr / .fcyr sources. Use for application and library work in a Cyrius project; for changing the Cyrius compiler, bootstrap or stdlib inside the cyrius repo itself, use cyrius-language-dev instead.
---

# Writing Cyrius

Cyrius is a sovereign, self-hosting systems language: an i64 core, no libc, no try / catch. `cycc` compiles it, and the
`cyrius` CLI drives the work. This skill is how to work in a Cyrius project without guessing. It says what holds on
**cyrius 6.8.8**.

## 1. Orient first (before writing a line)

1. **The project's `CLAUDE.md`**: its rules win over this skill.
2. **`cyrius.cyml`**, the manifest. `[package] cyrius = "X.Y.Z"` is **the language you are writing for**: inside the project
   every `cyrius` command runs that version, and `cyrius version` prints it. For another version change the pin, not
   `PATH`. The rest: `[build]` entry and output, `[deps] stdlib` (the modules put in front of every program), `[test]`,
   `[lib.<profile>]` (a library's bundles).
3. **The pin is older than 6.8.8: read [references/by-pin.md](references/by-pin.md) before you write.** Rules below are
   newer than that pin, and an older compiler often computes something else without a message.
4. **The truth about the language** is the guide, `docs/guides/cyrius-guide.md` in a cyrius checkout (`../cyrius` is common)
   or on GitHub (MacCracken/cyrius). It is long: `grep -nE '^##+ '` lists its sections, read the one on your construct
   (*Where a struct lives*, *Operators on structs*, *Slices*, *Sum Types*, *Generic Functions*, *Closures* ..). A version in
   parentheses is the release that brought a feature. For an older pin: `git show <pin>:<path>`.
5. **The stdlib is source you can read**: the project's `lib/`, or `~/.cyrius/versions/<pin>/lib/`. Read the module before
   you call it: signatures, ownership and error conventions are in its comments. Gotchas met in real work: vidya's
   `content/cyrius/field_notes/language/*.cyml`, where a checkout is present.

[references/examples.md](references/examples.md) lists Cyrius programs by kind: read a near one before inventing a shape.

## 2. The commands

| Do | Command |
|---|---|
| Build the project | `cyrius build` (the manifest's entry and output; resolves `[deps]` first) |
| Build one file | `cyrius build <src> <out>`: **always name the output** |
| Optimized build | `cyrius build --release`, or `release = true` under `[build]` · the tests so: `CYRIUS_RELEASE=1 cyrius test` |
| Compile + run | `cyrius run <src.cyr> [args]` |
| Check one file | `cyrius check --with-deps <file>` in a project (§ 4.1 says what it compiles) · `cyrius check <file>` outside one |
| Tests | `cyrius test` (every `.tcyr`, recursive) · `cyrius test <file\|dir>` |
| Benchmarks / fuzz | `cyrius bench` · `cyrius fuzz [--poison] [file\|dir]` |
| Format / lint / vet | `cyrius fmt --check <files>` (`cyrius fmt <file>` rewrites) · `cyrius lint <files>` · `cyrius vet <entry>` |
| Whole-project sweep | `cyrius audit` (fmt, lint, docs, tests, bench) |
| Dependencies | `cyrius deps` (fills `lib/` and `cyrius.lock`) · `cyrius deps --locked` (CI: compares, writes nothing) |
| Library bundle | `cyrius distlib [--all]` → `dist/` · `cyrius distlib --check` |
| Another target | `cyrius build` with `--aarch64`, `--riscv64`, `--win` (PE32+) or `--agnos`, then `<src> <out>` · `run`, `test`, `bench`, `fuzz` with the first two (qemu-user) or `--win` (wine) |
| New project | `cyrius init [--lib] <name>` |

**Never `cat file | cycc`** to build a project: `cyrius build` resolves the deps, puts the manifest's modules in front, sets
the flags and makes `include` resolve beside the entry file.

**An optimized build** (x86_64 Linux, Intel macOS, agnos) does what the plain one does, faster: eleven small programs take
<<FIG: 0.79>> of the cycles that they took with 6.8.7. Every other target takes the option and builds as without it. Test the
build that you ship: with the key in the manifest `run`, `test`, `bench` and `fuzz` build so too; they take no `--release`
themselves. Statements at top level are not optimized, nor is a function that holds a `defer`, a `secret var`, a closure or
an `asm` block: put a hot loop into a function of its own. A line that is `#release` and nothing else is the same switch at
the head of the entry file, and refused elsewhere: as a comment write `# release`. The guide: *An optimized build*.

## 3. Rules that bite (each costs a wrong program or a failed build)

### Numbers and memory
- **`var x[N]` in a fn is N BYTES** (rounded up to 8), not N slots: for slots write `var a: i64[N]`. A bare top-level array
  is N × 8. An overrun changes the neighbour in silence.
- **`>>` is LOGICAL, `>>>` is ARITHMETIC**, the reverse of JS and Java: `-8 >>> 1` is -4.
- **Declare every float `: f64` or `: f32`.** An untyped `var c = 1.5;` holds the bits alone, and `+ - * /` go by the LEFT
  operand: `c * 2.0`, `n * x` and `0 - x` are integer arithmetic. Write `2.0 * x`, `-x`, and `f64_from(n)` for a run-time
  integer. `var x: f64 = 1;` and `f(3)` keep the integer's bits, about 0: write `1.0`, and `0.001` for `1e-3`. Most of this
  only warns: **read a float warning as a wrong result**.
- **`alloc()` is a bump heap**: no block is freed alone, and `alloc_reset()` ends every pointer that came from it, those
  inside a `Str`, a `Vec` or a map too. `fl_alloc` / `fl_free` give one block back, an arena all of its own at once.

### Functions and control flow
- **Every path that gives a value needs its `return`.** A function that reaches its `}` gives 0, and nothing says so:
  `fn wrap(x) { inner(x); }` is 0 whatever `inner` gives. (`a * b;` there is refused: `expected '=', got '*'`.)
- **A `Result` or an `Option` is two values**: `var t, v = f();`, then `match t { Ok => { .. v .. } Err => { .. v .. } }` or
  `if (is_err_result(t) == 1)`. A function that returns a variant returns one on every path: `return v;` there only warns,
  and the caller reads `v` as the tag. The payload is one word: a struct is refused, a float comes out as `var d: f64 = v;`.
- **`?` takes a `Result` or an `Option` apart**: `var v = f()?;` goes on with the payload of `Ok` or `Some`, and returns the
  `Err` or the `None`. The function around it gives the same enum: between an `Option` and a `Result` it is refused, and so
  it is on an `Either`. Of an enum of yours the first variant, tag 0, goes on. For a call through a variable bind both
  values: `var t, v = callptr(p, x);`.
- **An `enum` of yours with data**: `enum E: union { V(P); W(); }` is a value to store, copy and match with `V(x) =>`.
  `enum E: stack` is two values as a `Result` is, with arms `V =>`. A plain `enum E { V(a, b); W(); }` is a box on the heap:
  `match load64(b) { V => { .. load64(b + 8) .. } .. }`, and `match b` takes no arm, in silence.
- **Several values** come with `return (a, b);` and are received with `var x, y = f();`. **A scope declares a name once**: a
  second `var t, b = g();`, or a second `_`, is `duplicate variable`. Write `t2`, or `t, b = g();` into names that exist.
- **In `var x = f(x);` the inner `x` is the one AROUND the line**: declare what a loop carries before the loop.
- **A `case` never falls through**: `case 6, 7:` is one body for both; in `case 6: case 7:` a 6 does nothing (it warns).
- **`for x in v` walks a range (`0..n`) or a vec.** An array, a slice and a `Str` are refused; a C string is read as a vec.
- **Call a closure or a function pointer with `callptr(f, x)`**: `f(x)` with a variable `f` is an undefined function. In a
  closure a captured struct is `s.x` or `&s`, never the bare `s`.

### Structs, slices and strings
- **A struct literal is only the whole initializer of a `var`**, never a `return` value, an argument, an assigned value or
  an element of another literal: `var r = P { 1, 2 }; return r;`.
- **`var c = p;`, `o = p;` and a parameter `x: P` copy a struct value `p`.** `var h: P = &p;` (a handle) and
  `var q: *P = &p;` are second names for it. To change the caller's struct take an `x: *P` and pass `&p`.
- **A struct on the heap is a handle**: `var e: P = alloc(sizeof(P));`, and `var e: P = vec_get(v, i);` for one that comes
  back. `var e: *P = alloc(..)` is right too, but warns, *assigning non-pointer to typed pointer*. For `w[i]` on the heap:
  `fn words(n): *i64 { return alloc(n * 8); }`, then `var w: *i64 = words(9);`.
- **A struct over 8 bytes is not a number**: name the field, `s.a`. An untyped parameter and `1 + s` still take its first
  word in silence, and so does `vec_push(v, s)`: push a handle, and give a struct parameter its type. `a + b` on structs
  calls your `fn P_add(a: P, b: P): P` (`_sub`, `_mul`, `_div`).
- **A `*P` takes a pointer to a `P` alone, and so does a handle of a `P`**; a `Str` counts as another struct. To read one
  struct's memory as another on purpose, go through a function whose parameter has no type:
  `fn as_num(p): *Num { return p; }`. The address of a field is `&s + offsetof(S, f)`.
- **A slice lives in a function** and takes its length from its source: after `var b: u8[16]; var s: [u8] = &b;` it is 16. A
  bare array, a pointer and a `Str` have none to give: `var s: [u8] = 0; slice_set(&s, p, n);`. `s[i]` is always checked
  (exit 134). It is no parameter, result, field or global: pass `&s`, and read `slice_ptr(s)` and `slice_len(s)` there.
- **A `"literal"` is a C string, and becomes a `Str` only as the argument of a parameter declared `: Str`.** Elsewhere write
  `str_from("abc")`, a literal is refused there. So is a value declared `: cstring`: write `str_from(p)`, as an argument too,
  where a bare `p` is garbage and nothing warns.
- **`==` on strings compares addresses, and `+` adds them** (it joins two literals alone): `streq(a, b)` for C strings,
  `str_eq(a, b)` and `str_cat(a, b)` for `Str`.
- **A number is printed with `println_int(x)`.** `println` is for a C string or a `Str`, and prints a number where the
  compiler knows that it is an integer: a name, a field or a call declared so, `x + 1` with such an `x`, a range's `i`, a
  `const`. A name without a type (`var n = 5;`) and an element of an `i64[N]` crash, and nothing warns. A text in a field
  declared `i64` prints as its address: declare the field `cstring`.
- **`str_to_int` never fails** ("1a2" is 12): for text from outside use `str_to_int_ok(s, &out)`, 1 for a whole number.

### Programs, libraries and targets
- **The program shape**: `fn main() { ..; return 0; }`, then `var r = main();` and `sys_exit_group(r);`. `main` is also
  called by itself, so without that last line it runs twice. `syscall(60, r)` ends only the calling thread. End `main` in
  `return 0;`, not in `return println(..);`, which is a negative errno when the output is lost. The command line is in the
  module `args`: `args_init();`, then `argc()` and `argv(n)`. Stderr is `eprint(s, strlen(s))`.
- **Tests** (`.tcyr`): `main` ends in `return assert_summary();`, and the file in
  `var r = main(); if (r > 0) { r = 1; } sys_exit_group(r);`. Where `main` ends in `var r = assert_summary(); }` the program
  exits 0 whatever failed: `cyrius test` still fails it by its summary, `cyrius fuzz` and a script do not. Assert real
  values (`assert_eq(got, want, "what")`), and name a test by its topic, never "pass2" or "v3".
- **In a project the source writes no `include` for the modules of `[deps] stdlib`**: add there the one that you need. Those
  of `[test] stdlib` reach `cyrius test` alone, not `build` or `check` of a `.tcyr`. Your own files:
  `include "src/util.cyr"`, from the project's root. A file outside a project includes each `lib/<module>.cyr` that it uses.
- **Names**: a bare `private` makes its file private by default, `public` re-exposes. What a file declares below `mod net;`
  is `net_<name>` to the others. A function of yours with a library function's name replaces it for the library's own calls,
  with a warning, and is refused where the declared types differ. A `_name` of `lib/` is private and can go in any release.
- **Reserved words are a class**: the statement keywords (`stack`, `object`, `shared`, `secret` ..), the builtins (`load8`,
  `union`, `f64_sqrt` ..), `sizeof`, `mulh64`, `fncall0` … `fncall8`. The compiler names the one you hit: rename it.
- **`lib/` is filled by `cyrius deps`**, never symlinked, never edited by hand: a bug in it is fixed upstream.
- **What nothing names is left out of the program.** Never walk from one global into the next: declare an array. A global
  that only a loader or a tool reads needs a use in code that runs, or `[build] dce = false`.
- **No bare system call numbers**: use the wrappers and `SYS_*` names of `lib/syscalls.cyr`, and for files the portable `x*`
  set of `lib/io.cyr` (`xopen`, `xstat`, `xunlink`, ..). A number is x86_64 Linux's and can be another call elsewhere.
- **An `asm` block gives back the registers that a called function keeps**, on x86_64 `rbx`, `rbp`, `rsp` and `r12` to `r15`:
  the callers' locals are there. `cpuid` changes `rbx`.
- **Targets are real**: say what was run where. qemu and wine are not the hardware. An `#ifdef CYRIUS_ARCH_X86` /
  `CYRIUS_ARCH_AARCH64` ladder compiles to nothing on riscv64: give it a `CYRIUS_ARCH_RISCV64` arm. The module `math` is
  needed for `f64_sin` and `f64_cos` on every target, and for `f64_exp`, `f64_ln`, `f64_log2`, `f64_exp2` and `f64_atan` on
  aarch64, riscv64 and cx (bytecode, `--target=cx`).
- **Valid Cyrius that is refused or miscompiled is a compiler bug**: stop, make a minimal repro and tell the user. Where an
  optimized build gives another answer than the plain one, say so; the guide's *Switches for finding a compiler bug* narrow it
  down.

## 4. The debug loop

1. **Check, and fix the first error first**: `error:<file>:<line>:<col>: ..`, where `<source>` is the file you compile.
   `check --with-deps` compiles a file that has an `include` of its own by itself. Any other goes through the entry that
   includes it, or by itself when the entry does not, and the first line says which. By itself, a global of another module is
   *undefined variable* though nothing is wrong: check the entry instead. `--no-redirect` always takes the file itself.
2. **With the cyrius-lsp plugin**, the LSP tool answers `goToDefinition`, `findReferences`, `hover`, `documentSymbol` and
   `workspaceSymbol` on `.cyr`-family files: prefer it to grepping for a definition.
3. **A wrong value at run time**: read the warnings of the build again, shrink to a minimal `.cyr`, `cyrius run` it, and
   compare with the guide's section for the construct. `--bounds` (on `build`, `run`, `test`) also checks subscripts of
   typed arrays. `cyrius fuzz --poison` stops at a write past a block or into a freed one, and at memory used after
   `alloc_reset()`; end the harness in `return assert_summary();`. `--poison=ab` finds a read past a block.
4. **Before claiming done**: `cyrius build`, `cyrius test`, `cyrius fmt --check` and `cyrius lint` (the `.tcyr` files too),
   all clean. Lint exits 0 with warnings, and it does not replace the build. Report what each printed.
