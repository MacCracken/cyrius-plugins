# Cyrius examples, by kind

Real Cyrius code in the AGNOS ecosystem, grouped by the kind of program. Paths are relative to the
directory the repos are checked out in (commonly `~/Repos/`); on GitHub each is
`MacCracken/<repo>`. **Read an exemplar before inventing a shape.**

⚠ **Mind the pin.** Each repo's `cyrius.cyml` names the Cyrius version it targets. The cyrius repo
itself and the folded stdlibs track the newest release; most other repos pin an older one, so a
construct you meet there can be superseded (or a newer one missing). For current idiom prefer, in
order: `cyrius/lib/` and what `cyrius init` writes, then the folded stdlibs, then everything else.

## The most current idiom

| Where | What to read it for |
|---|---|
| `cyrius/lib/*.cyr` | the stdlib — module layout, doc comments on every public fn, `Result` / allocator conventions |
| `cyrius/programs/cyrius-init-templates/` | what `cyrius init` writes, and the shape of a program today: manifest, `main`, test, bench and fuzz skeletons |
| `cyrius/programs/` | real tools (`cyrfmt.cyr`, `cyrlint.cyr`, `cyrdoc.cyr`, `cyrius-lsp.cyr`: a JSON-RPC server). The small ones (`cat.cyr`, `echo.cyr`, `calc.cyr`, `fib.cyr`, `brainfuck.cyr`) are for the language, not for the shape: top-level code that ends in a raw `syscall(60, 0)` |
| `cyrius/tests/tcyr/<bucket>/` | the `.tcyr` corpus in topical buckets: how to assert, skip (`assert_skip`) and structure a suite |

## Libraries (a `[lib]` / `dist/` bundle consumers vendor)

| Repo | Shape worth copying |
|---|---|
| `sigil` | crypto: constant-time code, `[lib.<profile>]` per-primitive bundles, `fuzz/*.fcyr`, `tests/bcyr` benches |
| `bayan` | data formats (JSON / TOML / CYML / CSV / YAML, bigint): `Result`-returning parsers, `_a` allocator-taking variants |
| `sankoch` | compression: streaming decoders, bounded memory, a large `tests/tcyr` corpus |
| `patra` | storage + SQL: a B-tree, fuzzed (`fuzz_btree.fcyr`) |
| `sakshi` | tracing / structured logging; a small, readable library |
| `sandhi` | HTTP and services: a client for HTTP/1.1 and HTTP/2 with a connection pool, a server for HTTP/1.1, JSON-RPC, a policy for TLS |
| `niyama` | regex engines |
| `ganita`, `hisab`, `pramana` | numeric: linear algebra, numerical methods, statistics (f64 code) |

## Command-line tools

| Repo | Notes |
|---|---|
| `kriya` | coreutils-style: one binary, subcommands under `src/cmd/` |
| `dig`, `yo`, `whirl` | network tools: DNS, ICMP ping, HTTP(S) fetch — `src/cli.cyr` + protocol modules |
| `darshini`, `iam`, `bannermanor`, `anuenue`, `owl` | small terminal programs (listing, sysinfo, banners, colour filters, a viewer) |
| `cmdit` | argument parsing (getopt-long) as a library |

## Servers and services

| Repo | Notes |
|---|---|
| `bote` | an MCP service: JSON-RPC 2.0 over six transports, auth (JWT, PKCE) |
| `cyrius-yeomans-descent` | a telnet MUD server: connection handling, game state |
| `daimon`, `hoosh`, `majra` | orchestration, an inference gateway, a pub/sub queue |

## Operating system, boot and low level

| Repo | Notes |
|---|---|
| `agnos` | the kernel — `kernel;` mode, `kernel/agnos.cyr`; see the guide's *Kernel Mode* |
| `gnoboot` | a UEFI bootloader (PE / UEFI Application emit) |
| `kybernet`, `argonaut` | PID 1 / init and service management |
| `mirshi`, `klug`, `agnodrm` | syscall-ABI translation, the kernel log reader, device / DRM access |

## Graphics, GPU, audio, games

| Repo | Notes |
|---|---|
| `mabda`, `soorat`, `ranga` | GPU foundation, a rendering engine, image processing |
| `dhvani`, `naad`, `svara`, `garjan` | audio engine, synthesis primitives, vocal and environmental synthesis |
| `cyrius-doom`, `encom-hits`, `cyrius-polyomino` | games on a direct framebuffer, no libc |

## Editors, terminals, agents

| Repo | Notes |
|---|---|
| `cyim` (+ `cyim-lsp`) | a modal text editor; an LSP client that spawns `cyrius-lsp` |
| `puka` | a terminal emulator (VT parser, cell grid) |
| `thoth` | an agentic coding TUI |
| `agnosai`, `agnostic` | AI orchestration (crews, tasks, tools) and a QA platform over it |

## Science engines (large, test-heavy libraries)

`bijli` (electromagnetism), `kimiya` (chemistry), `rasayan` (biochemistry), `pravash` (fluids),
`ushma` (thermodynamics), `tanmatra` (atomic physics), `impetus` (physics engine), `mastishk`
(neuroscience), `jantu` / `bhava` / `bodh` (behaviour, emotion, cognition).

## Machine learning

`attn11` (a GPT-style transformer, trained), `tarka` (reasoning / RL), `tentib` (ternary
integer-native ML), `rosnet` (dense tensor / BLAS substrate), `akshara` (BPE tokenizer).

## Test, bench and fuzz file shapes

- `.tcyr`: a test program. `cyrius test` runs every one under `tests/`, and reads its exit status and its summary line.
- `.bcyr`: a benchmark. `cyrius bench` looks in `benches/` and `tests/`; see `cyrius/benches/` and `sigil/tests/bcyr/`.
- `.fcyr`: a fuzz harness. `cyrius fuzz` looks in `fuzz/` and `tests/`, and reads the exit status alone; see
  `cyrius/fuzz/`, `sigil/fuzz/`, `sankoch/fuzz/`, `patra/fuzz/`.
- `.smcyr`: a smoke program in `tests/smcyr/` (`cyrius smoke`).
- `.scyr`: a soak harness in `tests/scyr/`. `cyrius soak [N]` runs the project's tests N times (100 without a
  number), then each harness once. Through cyrius 6.8.7 it works in the cyrius checkout alone: repeat `cyrius test` in a loop.
