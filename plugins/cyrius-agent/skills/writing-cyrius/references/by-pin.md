# What differs by pin

`[package] cyrius` in `cyrius.cyml` decides which language a project has. The skill's rules hold on cyrius 6.8.8. This page
says what an older pin does instead, newest release first, and what to write that is right on both sides of the change.

**How to read it.** A project pinned to X reads every table of a release NEWER than X: there the middle column holds. In
the middle column **SILENT** means that the older pin compiles the line and computes something else with no message,
*refused* that it is an error, *warns* that only a warning says it. An empty right column: only the newer pin has it.
6.7.24 changed no rule.

**How far it goes.** It is a selection, of what a program meets most; *Moving a pin*, below, names the full record. The forms
on the right were run on 6.7.24 and on the releases on both sides of each change, most of them on 6.7.15 too. A pin older than
6.7.15 has more differences: read the guide at its tag, `git show <pin>:docs/guides/cyrius-guide.md` in a cyrius checkout.

**To run a program on another pin**, change the pin in `cyrius.cyml` and call the default `cyrius`. Do not put a
`versions/<v>/bin` first in `PATH`: with a v older than 6.8.8 a bare `cyrius` compiles with the default compiler all the same,
and only the warning *toolchain drift* says so, in a project that pins v. From 6.8.8 it takes the compiler beside it; in a
project that pins another version, the pinned one.

## 6.8.8

| From 6.8.8 | An older pin | Right on both |
|---|---|---|
| `f(x)?` on an `Option` goes on with the value of a `Some` and returns the `None`. | **SILENT**: the other way round, a `None` goes on and a `Some` is returned. | `var t, v = f(x); if (is_none(t) == 1) { return None(); }` |
| `?` is refused between an `Option` and a `Result`, and on an `Either`. | **SILENT**: a `None` handed out is read as an `Ok`, an `Err` as a `Some`. | Bind both values, and return a case of the function's own enum: `if (is_none(t) == 1) { return Err(7); }`. |
| `callptr(p, x)?` with a variable `p` is refused where the program has an `Option` or an `Either`. | It crashes when the function gives a pair, and works on a box. | `var t, v = callptr(p, x);`; for a box `var r = callptr(p, x); var v = r?;`. |
| A `"literal"`, or a value declared `: cstring`, stored in a `Str` is refused. | **SILENT**: the length is garbage. Only `s = p;` *warns*. | `str_from("abc")`, `str_from(p)` |
| `h = hz;` with a handle of another struct, or a `Str`, is refused. | **SILENT**: reads the other struct's bytes. | `fn as_s(p): *S { return p; }`, then `var h: *S = as_s(hz);` |
| `o = if (c) { &o2 } else { &o3 };` copies the struct that is chosen. | **SILENT**: an address goes into `o`'s first field. | `if (c) { o = o2; } else { o = o3; }` |
| `println(s.n)`, `println(x + 1)` with a declared `x`, a range's `i` and a `const` print the number. | **SILENT**: they crash. | `println_int(s.n)` |
| A text in a field declared `i64` prints as a number. | It prints as the text. | Declare the field `cstring`. |
| In a closure `x - s` with a captured `Str` that a call made is refused. | **SILENT**: computes with an address. | `x - s.len` |
| A struct over 8 bytes that is passed by value inside an `#inline` call's arguments arrives whole. | **SILENT**, on 6.8.0 to 6.8.7, x86_64, beside another `#inline` call: a word of it can be wrong in `pick(y, sum(t, next(x)))`. | `var s = sum(t, next(x));` first, then `pick(y, s)`. |
| `k = 0;` as the last thing done with a key takes it out of memory. | **SILENT**, x86_64: the word can stay in dead stack. | `defer { k = 0; }` at the top level of the body, or a `secret var` buffer for the key. |
| `cyrius build --release`, `CYRIUS_RELEASE=1`, `release = true` under `[build]` and a line `#release` make an optimized build. | The option is *refused*, the key *warns* and does nothing, the variable and the line are not read. | The key in the manifest. |
| A line `#release` alone is refused anywhere but at the head of the entry file, and `CYRIUS_RELEASE` with another value than 0 or 1. | The line is a comment, the variable is not read. | `# release`; another name for a variable of yours. |
| `CYRIUS_IR` set to anything but 0 stops every compile. | `CYRIUS_IR=3` saves under 1 % of the instructions, the other values save nothing. | Take it out. |
| `cyrius check --with-deps <file>`, for a file with no `include` of its own, compiles the entry that includes it, else the file by itself, and says which. | **SILENT**: it compiles `src/main.cyr` and says `ok`, also when that does not take the file in. | `--with-deps --no-redirect`, always the file itself: a global of another module is undefined there. |
| `cyrius soak [N]` runs the project's tests N times. | It fails outside the cyrius checkout. | `cyrius test` in a loop. |
| `f64_exp`, `f64_ln`, `f64_sin` and their kin compile for cx (`--target=cx`), with the module `math`. | *Refused* for cx. | |
| On agnos a name is looked up (run against a fake kernel, no agnos was booted). | -1 for every name but `localhost` and those of `/etc/hosts`. | An address in place of the name. |
| `tls_get_last_error(ctx)` says why a TLS connection failed. | *Refused*: undefined. | |

## 6.8.7

| From 6.8.7 | An older pin | Right on both |
|---|---|---|
| A function that reaches its `}` without a `return` gives 0. | **SILENT**: it gives whatever the register held, often the last call's value. | `return inner(x);` on every path. |
| A test's `main` that ends in `var r = assert_summary(); }` exits 0 whatever failed. | It exits 1, by the same accident. | `return assert_summary();` |
| `o = &p;` with two structs of one type copies `p`. | **SILENT**: the address goes into `o`'s first field, and the others stay. | `o = p;` for the copy, `o.a = &p;` for the address. |
| `var x: P = &z;`, `o = &z;` with `z` of another struct are refused. | **SILENT**: reads the other struct's bytes. | `fn as_p(p): *P { return p; }`, then `var x: *P = as_p(&z);` |
| `idv<i64>(t)`, and `pick(1, t)` with `fn pick<T>(a: T, b: T)`, are refused for a struct `t` over 8 bytes. | **SILENT**: passes the first word. | `idv<i64>(t.a)`, `pick(1, t.a)` |
| `sum(&az, 4)` with an array of structs gives `fn sum<T>(p: *T, n)` the struct as its `T`. | **SILENT**: `T` is an i64, and `p + 1` steps one word. | `sum<Q>(&az, 4)`, or `sum<i64>(&az, 4)` for words. |
| A `defer` in a branch or a loop runs when it was reached. | **SILENT**, on 6.7.23 to 6.8.6, in a function that also calls an `#inline` function: it can run unreached, or be lost, and a `secret var` there is not wiped. | The `defer` at the top level of the body, with a flag that the branch sets: `defer { if (hit) { .. } }`. |
| `sys_renameat2` with `RENAME_NOREPLACE`, and `sys_umask`. | *Refused*: undefined. | |

## 6.8.6

| From 6.8.6 | An older pin | Right on both |
|---|---|---|
| `case 6, 7:` is one body for two values. | *Refused*: expected ':'. | A body for each: `case 6: return 1; case 7: return 1;`. |
| `case 6: case 7:` warns that the 6 does nothing, and is an error under `cyrius build --strict`. | **SILENT**: the 6 does nothing. | The same, or `case 6: { }` for nothing on purpose. |
| A `*P` takes no pointer to another struct, in a declaration, an assignment, a field and a `return`. | **SILENT**: reads the other struct's bytes. | `fn as_num(p): *Num { return p; }`; for a field `&x + offsetof(S, f)`, with an `offsetof` since 6.7.21. |
| `cyrius build`, `run`, `test`, `bench`, `fuzz` and `check` leave out what nothing names. | All of it stays in, unless `cyrius build --dce` or `CYRIUS_DCE=1` is given. | An array, `var t: i64[3] = {10, 20, 30};`, not a walk over three globals `t0`, `t1`, `t2`: `sum(&t0, 3)` is 60 before and something else after. |
| `cyrius build --no-dce`; `--agnos --fae` (agnos's own program format). | *Refused*: unknown option. | `CYRIUS_DCE=0` in front of the command keeps the dead code on both. |
| `sys_sigtimedwait`. | *Refused*: undefined. | |

## 6.8.5

| From 6.8.5 | An older pin | Right on both |
|---|---|---|
| A slice takes its length from its source: `var s: [u8] = &b;`, `u = s;`. `s = 0;` empties it. | **SILENT**: the declaration makes an address the length, so no index is stopped; `u = s;` keeps `u`'s length; `s = 0;` clears the pointer alone. | `var s: [u8] = 0; slice_set(&s, &b, n);`, `slice_set(&u, slice_ptr(&s), slice_len(&s));`, `slice_set(&s, 0, 0);` |
| A bare `var buf[64]`, a pointer, a call and a `Str` as a slice's source are refused. | **SILENT**, as above. Right where the next line sets `s.len`. | `slice_set(&s, &buf, 64);`, `slice_set(&s, str_data(st), str_len(st));` |
| In a closure the bare name of a captured struct over 8 bytes or a slice is refused where a word is wanted. | **SILENT**: `x - s` computes with an address. A `Str` from a call does so through 6.8.7. | `x - s.x`, `first(&s)`, `str_len(s)` |
| `f64_parse_n(s, n)` reads all `n` bytes: a guessed `n` can crash at the end of the memory. | It stops at the number's end. | `f64_parse(s)` for a text with a NUL, else the true length. |
| `cyrius fuzz --poison` stops at memory used after `alloc_reset()`, and at a write into a freed block. | Both pass. A write past a block is seen on every pin. | |

## 6.8.4

| From 6.8.4 | An older pin | Right on both |
|---|---|---|
| A second `var` of a name in a top-level block (an `if`, a loop, a `{ }`) is `duplicate variable`. | **SILENT**: a new variable from there on. | Another name, an assignment `t, b = g();`, or a `{ }` of its own. |
| A struct over 8 bytes is refused for a parameter typed as an enum, `cstring`, `Vec`, `Result` or `Option`, and in `var x: i64 = P { .. };`. | **SILENT**: its first word. | `h(s.a)`, or `p: *P` and `&s`. |
| A parameter list names each parameter once, `_` too. | **SILENT**: the last one is read. | `fn f(_a, _b)`, `\|_a, _b\|` |
| A global may stand above the struct that its type names. | *Refused*: declared after its use. | The struct first. |
| `return Ok(x);` in an `async fn` is refused. | **SILENT**: the payload is lost. | A pointer to a record that holds the tag and the value. |
| 46 private names of `lib/` are gone, `_wrap_add_i64` among them. | They are there. | The public form, `a +% b`. |

## 6.8.3

| From 6.8.3 | An older pin | Right on both |
|---|---|---|
| `str_to_int_ok(s, &out)`, `str_to_hex_ok(s, &out)`. | *Refused*: undefined. `str_to_int` gives 12 for "1a2" on every pin. | Look at each byte before `str_to_int`. |
| `println`, `print`, `fmt_*` give 0 or a negative errno. | 0, whatever became of the text. | `println(..); return 0;` in a `main`, unless a lost output should fail it. |
| `http_get` gives status 200 for a whole response alone, and -1 for one cut short or over 64 KiB. | **SILENT**: 200, with a part of the body. | sandhi for a response that can be large. |
| A clock that cannot be read is 0. `thread_local_set` with a slot outside 0 to 127 ends the program, exit 70. | The time is whatever the stack held. A slot past 127 works by accident or crashes. | Take a slot from `thread_local_alloc` alone, and test it for -1. |

## 6.8.2

| From 6.8.2 | An older pin | Right on both |
|---|---|---|
| In a function a destructure may not declare a name of its scope again: `var t, a = f(); var t, b = g();`, a second `_`, a parameter. | **SILENT**: a new variable from there on. | `var t2, b = g();`, or `t, b = g();` when both exist. |
| `cyrius build --riscv64`, and `run`, `test`, `bench`, `fuzz` with it. | *Refused*: unknown option. | |
| The parameter `n: i64` of a generic `fn g<T>(x: T, n: i64)` refuses a struct over 8 bytes: `g(1, s)`. | **SILENT**: its first word. | `g(1, s.a)` |
| An enum constant and a `const` of one name: the last definition is the value everywhere. | *Warns*, and an expression reads the enum's. | Two names, or `E.NAME` for the enum's. |
| A string literal in a macro's argument is one piece: `SHOW("x,y")`. | *Refused*: takes 1 argument, given 2. | |

## 6.8.1

| From 6.8.1 | An older pin | Right on both |
|---|---|---|
| In `var x: S = f(x);` the inner `x` is the one around the line, for a struct over 8 bytes too. With none around it, it is undefined. | **SILENT**: `f` is given the new `x`, which nothing has written. | Another name, `var y: S = f(x);`. In a loop declare `x` before it and write `x = f(x);`. |
| A generic that uses its `T` as a struct (`p.x`) is checked where it is written. | **SILENT**: a wrong body builds until something calls it. | A test that calls each generic. |

## 6.8.0

| From 6.8.0 | An older pin | Right on both |
|---|---|---|
| `callptr(&f, ..)` and `fncallN(&f, ..)` check and convert the arguments as `f(..)` does. | **SILENT**: `callptr(&half, 1.5)` into an `f32` passes 0, and a missing argument goes unnoticed. | `half(1.5)`, or `callptr(&half, f32_from(1.5))`. Through a variable nothing is converted on any pin. |
| `*q` of a handle (`var q: S = alloc(sizeof(S));`) is the record: `var l: S = *q;` copies it. | **SILENT**: takes the first word for an address, a crash or a wrong value. | `var l: S = S { 0, 0 }; l = q;` |
| A field declared `f64`, `f32` or narrow gives a generic's `x: T` that type. | **SILENT**: `ad(v.x, v.x)` adds the bits of two floats. | `ad<f64>(v.x, v.x)` |
| A function that returns a struct may `return` a global or a field. | *Refused*: identifier is not a local. | A local copy first: `r = GL; return r;`. |
| `#inline` works on a function with struct parameters or a struct result. | *Warns*, and calls it. | |

## 6.7.23

| From 6.7.23 | An older pin | Right on both |
|---|---|---|
| A float literal beside an `f32` is an `f32`. | `x * 2.0` is 0 and *warns*; `x == 1.5` and `x < 2.0` are wrong and **SILENT**. | `x * f32_from(2.0)`, `x == f32_from(1.5)` |
| An integer literal as a float builtin's argument, `f32_from(1)`, `f64_sqrt(4)`, warns. | **SILENT**. The result is wrong on both. | `f32_from(1.0)` |
| Operators on structs group from the left: `a / b / c` is `(a / b) / c`. | **SILENT**: `a / (b / c)`. | Write the parentheses. |
| `for x in s` over a slice or a `Str` is refused (over a fixed array since 6.7.22). | **SILENT**: wrong values or a crash. | `for i in 0..n { .. }` and a load. |
| A line that begins `#derive(` with a word that is no derive stops the build. | **SILENT**: the line is skipped. | Spell the derive right, and begin no comment so. |
| `mod NAME;` prefixes globals and constants too, not functions alone. | Other files read the plain `cnt`, and `NAME_cnt` is undefined. | Declare the global with its long name above the `mod` line, `var us_cnt = 1; mod us;`. |
| `enum E: union { Dot(P); Nil(); }` holds its data inline. | *Refused*: expected stack. | |

## Not there on an older pin

Each is refused there, by name or as a syntax error. The guide marks the rest of them, `(6.7.8)` behind a heading.

| Since | What |
|---|---|
| 6.7.22 | array fields, `struct S { a: i64[3]; }`. A `mod NAME;` that ends with its own file: before, it prefixes the including file's functions too, and `main` is undefined |
| 6.7.21 | `offsetof(S, f)` |
| 6.7.19 | string literals joined with `+`. ⚠ An older pin adds the two addresses, **SILENT** |
| 6.7.17 | a struct over 8 bytes is refused for an integer parameter. ⚠ An older pin passes its first word, **SILENT** |
| 6.7.12 | `cyrius check --no-redirect`: build the program instead |
| 6.7.8 | `dyn Trait`, `p[i]` on a `*T`, `--bounds` |
| 6.7.7 | default and named arguments, tuple types, `a, b = f();` into names that exist |
| 6.7.6 | `println` of a `Str` and of a name declared an integer. ⚠ An older pin takes every value for a C string, **SILENT**: `str_println(s)`, `println_int(x)` |
| 6.7.5 | `loop { }`, `do { } while (..);` |
| 6.7.4 · 6.7.3 · 6.7.2 · 6.7.0 | the if-expression · `bool` and `true` · `const fn` · traits, and `: *T` as a return type |

## Moving a pin

The authority is `docs/development/ecosystem-migration.md` in the cyrius repo: its section *Moving a pin*, then the section
of each release between the two pins. They list what stops compiling and what computes something else, with the way out.

1. Read those sections first, and repair what is **SILENT** on the way: most repairs are right on both pins.
2. Change `cyrius = "X.Y.Z"` in `cyrius.cyml`, and in every nested manifest that you build.
3. Run `cyrius deps`. It fills `lib/` and `cyrius.lock` again. In a project that vendors the whole library it stops and names
   the command to run instead, `cyrius lib sync --full`. Never mix the `lib/` files of two versions.
4. A library regenerates its bundles: `cyrius distlib --all`.
5. Run `cyrius build`, `cyrius test` and `cyrius lint` (the test files too), then the project's CI the way CI runs it. Commit
   `lib/` and `cyrius.lock` as the project does; `cyrius deps --locked` says whether they fit the pin.
