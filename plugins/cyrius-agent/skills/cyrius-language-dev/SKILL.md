---
name: cyrius-language-dev
description: Work on the Cyrius language itself — the cycc compiler, the seed → cybs → cycc bootstrap, the stdlib (lib/) and its folded libraries, the cyrius CLI (cbt/), the gates and the release flow. Use only inside the cyrius checkout (src/main.cyr beside a cyrius.cyml whose [package] name is "cyrius"); for programs written in Cyrius use writing-cyrius.
---

# Working on the Cyrius language

The cyrius repo is a self-hosting compiler: every change can break the compiler that builds the next compiler. The repo's own
documents are the authority. This skill is the orientation and the runnable loop, never a substitute for them: where the two
differ the repo is right. Checked against cyrius 6.8.8.

## 1. Read before touching anything

1. **`CLAUDE.md`**: the rules, in full. Its *Key Principles*, *Working Agreements* and *Release Gate* sections override any
   habit. Never edit it: report a stale line instead.
2. **`docs/development/state.md`**: the current version, what is in flight, the open decisions, who may push what.
3. **`docs/development/roadmap.md`**: the active minor. **`docs/development/issues/`**: the backlog, one file an item.
4. **`CHANGELOG.md`**: what shipped and why, newest entry first.
5. The **guide** `docs/guides/cyrius-guide.md` and **vidya** (`../vidya/content/cyrius/`) for what the language means. What
   valid Cyrius *means* is the maintainer's decision: a change that alters what yesterday's program does, or stops it
   compiling, is asked in one line first, however small it is.

## 2. Where things live

`CLAUDE.md` § *Project Structure* has the full map. To start with:

| Path | What |
|---|---|
| `bootstrap/` | the seed, `cybs.cyr` (the bootstrap compiler that the seed assembles), `asm.cyr` |
| `src/main*.cyr` | one driver for each target; `main.cyr` is x86_64 Linux. A change to what they share goes into all of them |
| `src/frontend/` | `lex/` (with `pp/`, the preprocessor), `parse/`, `ts/` (TypeScript) |
| `src/backend/<target>/` | a folder for each target or output format; `common/` is what the forks share |
| `src/common/` | the token tables (`util.cyr`), the heap layout (`heap_regions.cyr`), and the `syscall_xlat*.cyr` tables, which `programs/gen_syscall_xlat.cyr` writes: never edit those by hand |
| `lib/` | the stdlib, with the folded libraries (`docs/ecosystem.md` lists them) |
| `cbt/` | the `cyrius` CLI |
| `programs/` | the tools, `checks/` (the check driver), and the helpers in `dev/`, `folds/`, `release/`, each with a README |
| `tests/tcyr/<bucket>/`, `tests/gates/<bucket>/` | the `.tcyr` corpus, and the shell gates |

## 3. The development loop: one change at a time

After every edit of `src/`, in this order (`<scratch>` is a directory that exists, outside the tree):

```sh
cyrius run programs/dev/fixpoint.cyr --fixpoint <scratch>   # builds c1, c2, c3; c2 == c3; installs nothing
echo 'var x = 42;' | <scratch>/c2 > <scratch>/t && chmod +x <scratch>/t && <scratch>/t; echo $?   # 42, by the NEW compiler
cyrius run programs/dev/fixpoint.cyr --install <scratch>    # replaces build/cycc, by a rename
sh scripts/seed-derive-cycc.sh                              # seed → cybs → cycc gives the same bytes
sh scripts/check.sh <selector>                              # the gates that the change touches; --list names them
```

- **The order matters.** `seed-derive-cycc.sh` compares with `build/cycc`, so before the install it fails for every edit that
  changes the compiler's bytes, and `./build/cycc` is the old compiler until then.
- **c1 may differ from c2.** The old compiler builds c1 and the new one builds c2, so a change of codegen or of the heap
  layout shows there (`docs/adr/005-two-step-bootstrap.md`). c2 and c3 have to be the same bytes. Plain
  `sh scripts/build-cycc-verify.sh` says *fixpoint diverged* in that state: run it after the install.
- **Install with `fixpoint.cyr --install` and nothing else.** It refuses a stage that failed or is empty: a 0-byte compiler
  is equal to itself.
- **The fixpoint does not cover the seed chain.** cybs knows far less than cycc and fails *silently* on code that cycc
  compiles, so every `src/` change runs seed-derive. It names a compile that failed, with what the compiler said.
- **cycc is an optimized build of itself**: `src/main.cyr` has the line `#release`. A gate that counts something in the
  compiler's own code builds it with `CYRIUS_RELEASE=0`, or it counts another thing and stays green. To find the function that
  an optimized build gets wrong, set `CYRIUS_FZ_CAP=N` (only the first N functions are optimized) and halve N.
- **`build/cycc` is tracked, and a `src/` commit leaves it out**: the release's own commit carries the compiler built from the
  whole tree. So in between, a fresh checkout has an older compiler than its `src/`: build and install one before a gate.
  `build/cycc-native-aarch64` is tracked too. `check.sh` does not look at it; step 1b of the release gate does, and prints the
  commands that rebuild it.
- **In the checkout the installed `cyrius` compiles with `./build/cycc`**, so `cyrius run` and `cyrius test` show a compiler
  change once it is installed there. The CLI itself is still the installed one: to try an edit of `cbt/`, build it,
  `./build/cycc < cbt/cyrius.cyr > <scratch>/cyrius`, and run that file.
- **Before a host does**, these helpers check a change of codegen. Run each with `cyrius run programs/dev/<name>`:
  - `xb.cyr <file.cyr>` runs one program on x86_64, aarch64, riscv64, cx and PE and prints the five exit codes;
  - `oracle.cyr <first seed> <last seed>` makes programs together with what they must print (`--modes x86.r` is the optimized
    build alone);
  - `edges.cyr <first> <last>` asks what crosses the edge of a function, and compares a plain and an optimized build;
  - `wiped_keys.cyr <first> <last>` looks for what is left of a wiped key.
- **Cross-OS self-host is real hardware.** After a backend or stdlib change run `sh scripts/cross-os-selfhost.sh <host>` for
  each host that `CLAUDE.md` names. It runs the whole corpus there too, and exits 3 for a host that it cannot reach. qemu is
  not hardware, and a green CI is no proof.
- **A new syscall wrapper has a test in `tests/tcyr/crossos/`**, which every host runs. One that agnos alone has gets a row in
  `tests/gates/platform/agnos_peer_fake_kernel.sh`.
- **Removing a public name of `lib/` is the maintainer's decision**, also when nothing calls it. `cyrius api-surface` shows
  what a change adds and takes away; it wants `build/cyrius_api_surface`, built from `programs/cyrius_api_surface.cyr`.
- **Look for the twins before you call it done.** The commonest defect here is a repair that reached one of several: one
  driver, one of three readers, one of two paths.

## 4. Before a release is tagged

- **`sh scripts/release-gate.sh` is GREEN**: every step, every host reachable, no SKIP. `CLAUDE.md` § *Release Gate* and the
  script's header say what the steps are. `--quick` is for iteration and is not release-ready.
- **Then `sh scripts/version-bump.sh <new>`**, never a hand-written `VERSION`: the script moves the other version lines only
  when `VERSION` changes under it.
- **The CHANGELOG entry and the docs** come with it. The agent commits; the maintainer pushes and tags cyrius.
- **A minor closes by the checklist** in `docs/development/cycle-discipline.md`: one light pass an item, no audit campaign.

## 5. The folded stdlibs (lib/ files that come from their own repos)

- **Fix the source repo, never the vendored `lib/<fold>.cyr`**: the next vendoring overwrites it. Patch upstream, release it,
  regenerate its `dist/`, vendor it again byte for byte.
- **A fold release moves its `cyrius` pin to the latest cyrius.** One that runs on the latest *released* cyrius is tagged now.
  One that needs an unreleased cyrius is neither pushed nor tagged before that cyrius is out, and that is the first line of
  the report.
- **Its CI runs isolated at the exact commit** before a tag: `cyrius run programs/folds/sibci.cyr <fold> <commit>`. Read
  `ok=N fail=N`, not the exit code alone.
- **Who may push and tag a fold** is in `docs/development/state.md`, row *Fold patches*. Say of each fold commit that it needs
  a release, with its sha, its pin, and whether it is pushed and tagged.

## 6. Traps that have cost hours

- **Never edit the tree while `check.sh` or `release-gate.sh` runs**: they rebuild from it. Wait on a PID (`kill -0`), never
  on `pgrep -f` with a pattern, which matches the waiting shell.
- **A test program runs with your rights**, and under wine it sees the whole file system as a drive: one such run deleted
  files of a home folder. Run the corpus, the folds' tests, wine and qemu in a mount namespace (`unshare`, `bwrap`) where the
  home folder is read-only but for one scratch directory.
- **A SKIP is not a pass.** `docs/development/dev-tools-linux.md` § *What the gates need* lists the tools (qemu, wine, clang).
  `check.sh` exits 0 over a SKIP, the release gate does not. Keep `TMPDIR` on disk.
- **`check.sh`'s summary does not name a failed `.tcyr`.** `cyrius test <file|dir>` names each one, with its exit code or its
  signal.
- **A check that shares a defect with what it checks reads GREEN.** Prove a new gate with a mutant:
  `programs/dev/mutate.cyr`, and a `# mutant:` line in the gate.
- `cp` over a busy `build/cycc` fails with ETXTBSY: write beside it and `mv -f`. Never `git stash` in the main tree: it takes
  the rebuilt `build/cycc` with it.
- Gate scripts are `sh`. A loop that CI runs is tested under `bash -eo pipefail`, where `var=$(failing_cmd)` ends the script.

## 7. Recording work

- **What is repaired when found and what is filed**: `CLAUDE.md` § *Execution integrity* decides. A repair is its own commit
  with its own regression row. An issue is one file in `docs/development/issues/`, with a repro and a `**Placement:**` line.
- **A security id (`CYRIUS-YYYY-NNNN`) is for a real vulnerability alone**: name the attacker and the boundary in one line, or
  it is a bug (`CLAUDE.md` § *Security Audit Process*).
- **Never open, search, edit or file into another repository.** Every repo but cyrius and its folds is a consumer, agnos too.
  A bug that a consumer filed against cyrius is in `docs/development/issues/`, and is fixed in cyrius from that repro. The
  consumer takes the fix when it moves its pin.
