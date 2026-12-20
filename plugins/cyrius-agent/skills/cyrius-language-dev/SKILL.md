---
name: cyrius-language-dev
description: Work on the Cyrius language itself — the cycc compiler, the seed → cybs → cycc bootstrap, the stdlib (lib/) and its folded libraries, the cyrius CLI (cbt/), the gates and the release flow. Use only inside the cyrius checkout (src/main.cyr beside a cyrius.cyml whose [package] name is "cyrius"); for programs written in Cyrius use writing-cyrius.
---

# Working on the Cyrius language

The cyrius repo is a self-hosting compiler: every change can break the compiler that builds the
next compiler. The repo's own documents are the authority — this skill is the orientation and the
runnable loop, never a substitute for them.

## 1. Read before touching anything

1. **`CLAUDE.md`** — the rules, in full. Its *Key Principles*, *Working Agreements* and *Release
   Gate* sections override any habit. Never edit it (report a stale line instead).
2. **`docs/development/state.md`** — the current version, what is in flight, the open decisions.
3. **`docs/development/roadmap.md`** — the active minor; **`docs/development/issues/`** — the
   backlog (one file per item, each with a `**Placement:**` line).
4. **`CHANGELOG.md`** — the record of what shipped and why; the newest entry first.
5. The **language guide** `docs/guides/cyrius-guide.md` and **vidya** (`../vidya/content/cyrius/`)
   for what the language means. What valid Cyrius *means* is the maintainer's decision: a change
   that alters what yesterday's program does, or stops it compiling, is asked in one line first.

## 2. Where things live

| Path | What |
|---|---|
| `bootstrap/` | the 29 KB seed (`asm`), `cybs.cyr` (the bootstrap compiler the seed assembles), `asm.cyr` |
| `src/main*.cyr` | `main.cyr` (x86_64 Linux) and the per-target forks (aarch64, Mach-O, Windows PE, cx) |
| `src/frontend/` | `lex/` (+ `pp/`, the preprocessor), `parse/` (decl, expr, fn, types), `ts/` (TypeScript) |
| `src/backend/` | `x86/`, `aarch64/`, `macho/`, `pe/`, `cx/`, `js/`, `common/` |
| `src/common/` | `util.cyr` (token tables, `IS_KEYWORD_TOK`), `ir.cyr`, `heap_regions.cyr`, `syscall_xlat.cyr` (generated — never hand-edit) |
| `lib/` | the stdlib, including the twelve folded libraries (`docs/ecosystem.md`) |
| `cbt/` | the `cyrius` CLI |
| `programs/` | tools (`cyrius-lsp.cyr`, `cyrfmt`, `cyrlint`, `cyrld`, …), `checks/` (the check driver), `dev/`, `folds/`, `release/` (helpers, each with a README) |
| `tests/tcyr/<bucket>/` | the `.tcyr` corpus (`crossos/` is the cross-host bucket); `tests/gates/<bucket>/` the shell gates |
| `build/` | generated; **tracked**: `cycc` (the current compiler), `cc5`, `cycc-native-aarch64` |

Every reader of the tests tree is recursive and every gate has a corpus floor: never write a flat
`tests/tcyr/*.tcyr` glob, and derive counts (`find … | wc -l`), never quote them.

## 3. The development loop — one change at a time

```sh
# after EVERY change:
echo 'var x = 42;' | ./build/cycc > /tmp/t && chmod +x /tmp/t && /tmp/t; echo $?   # 42
sh scripts/build-cycc-verify.sh --fixpoint <scratch-dir>    # cycc == cycc, byte-identical
sh scripts/seed-derive-cycc.sh                               # ANY src/ change: seed → cybs → cycc
sh scripts/check.sh <selector>                               # the gates the change touches
```

- **The self-host fixpoint does not cover the seed chain.** cybs is far more limited than cycc and
  fails *silently* on code cycc compiles; seed-derive is mandatory for every `src/` change.
- **A heap-layout change is a two-step bootstrap** (`docs/adr/005-two-step-bootstrap.md`): the old
  `build/cycc` builds the new compiler, the new compiler builds itself, and the two must match.
- **Install a rebuilt compiler only through the guarded path**: `scripts/build-cycc-verify.sh
  --install <dir>` (or `programs/dev/fixpoint.cyr --install`) refuses a failed or EMPTY stage —
  a 0-byte compiler `cmp`s equal to itself.
- **A compiler failing valid Cyrius is a codegen bug: fix the compiler.** Never write a codegen bug
  down as a language rule.
- **Cross-OS self-host is real hardware**, not a green CI mark: after a backend or stdlib change,
  the compiler must reproduce itself on macOS arm64, Intel macOS, Windows PE and aarch64 Linux
  (`scripts/cross-os-selfhost.sh <host>`; the hosts are in CLAUDE.md). qemu-user is not hardware.
- **New syscall wrapper → a companion test in `tests/tcyr/crossos/`**; a wrapper that compiles on
  five targets is not one that runs.

## 4. Before a release is tagged

`sh scripts/release-gate.sh` must be GREEN: self-host fixpoint, the ARM binary in lockstep, seed
derive, the full `check.sh` (no SKIP passes), the stub sweep, the gate mutants (every defect a gate
declares still turns its row red), cross-OS self-host on all four hosts, bench. Never tag with it red. Then `sh scripts/version-bump.sh <new>` (never hand-write `VERSION`),
the CHANGELOG entry, and the docs. The agent commits; the maintainer pushes and tags.

## 5. The folded stdlibs (lib/ files that come from their own repos)

- **Fix the source repo, never the vendored `lib/<fold>.cyr`** — a fix only in cyrius's copy is
  lost at the next re-vendor. Patch upstream, release it, regenerate its `dist/`, re-vendor
  byte-identical.
- A fold release **moves its `cyrius` pin to the latest cyrius**; one whose fix runs on the latest
  *released* cyrius is tagged now, one that needs the unreleased cyrius is tagged after it.
- Run the fold's CI isolated at the exact commit before handing over a tag line:
  `cyrius run programs/folds/sibci.cyr <fold> <commit>` — read `ok=N fail=N`, not `rc` alone.
- Say plainly, every time a fold release commit is made or moved, that it **needs a release**, with
  its sha, pin, pushed / tagged state and when it may be tagged.

## 6. Traps that have cost hours

- **Never edit the tree while `check.sh` or `release-gate.sh` runs** — they rebuild from it. Wait on
  a PID (`kill -0`), never `pgrep -f` / `pkill -f` a pattern (it matches the waiting shell).
- Run the gates with **`TMPDIR` on disk** and any tool a gate needs (clang, for one header gate) on
  `PATH` — a SKIP is not a pass.
- `cp` over a busy `build/cycc` fails with ETXTBSY: write to a temp name and `mv -f`.
- Never `git stash` in the main tree (it stashes the rebuilt `build/cycc`).
- `check.sh`'s summary can hide a `.tcyr` segfault: run a per-file exit-code loop before claiming
  green. A check that shares a defect with what it checks reads GREEN — mutation-prove a new gate.
- zsh does not word-split unquoted parameters; write gate scripts for `sh`, and test CI loops under
  `bash -eo pipefail`.

## 7. Recording work

- A **bug** is an issue file in `docs/development/issues/` with a repro and a `**Placement:**`;
  a **security id** (`CYRIUS-YYYY-NNNN`) is only for a real vulnerability — name the attacker and
  the boundary in one line, or it is a bug.
- Source comments keep the *why* and a one-line `CHANGELOG [X.Y.Z]` pointer, not history blocks.
- Never review, edit or file into consumer repos (every repo but cyrius and its folds) unless the
  task is a bug a consumer filed against cyrius.
