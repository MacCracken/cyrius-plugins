---
name: cyrius-hardening
description: Run the P(-1) project-hardening pass on a Cyrius project — cleanliness (fmt / lint / vet), the full test sweep, a benchmark baseline, an audit (stale code, dead paths, security surfaces), fixes and refactors, post-audit benchmarks, and the docs. Use when the user says "P(-1)", "harden" or "hardening pass", before new feature work, or at a minor / arc cut.
---

# P(-1): the project-hardening pass

P(-1) runs **before** new work: it leaves the project clean, measured and audited, so the next
feature starts from a known state. Its output is **fixes**, not a backlog.

## 0. Which P(-1)

Read the project's `CLAUDE.md` first: most Cyrius projects carry a `P(-1)` section, and **that
variant is the one to run** (two exist — the cyrius language repo's and the project template's;
the steps below cover both). Then fix the scope: the whole project, or the part the user named.
Never widen it on your own; a find outside the scope is reported in one line.

## 1. Cleanliness

```sh
cyrius fmt --check $(git ls-files '*.cyr' '*.tcyr' '*.bcyr' '*.fcyr')   # `cyrius fmt <file>` rewrites
cyrius lint $(git ls-files '*.cyr')
cyrius vet <entry.cyr>          # include-dependency audit (the manifest's [build] entry)
cyrius doc --check <files>      # a doc comment on every public fn
cyrius audit                    # the project sweep: fmt, lint, docs, tests, bench
```

All clean before going on. Fix what they report; don't silence a lint with a deferral unless
the project's rules allow it and you say so.

## 2. The test sweep

- `cyrius test` — the whole `.tcyr` corpus (recursive). Then a **per-file exit-code loop**: a
  summary line can hide a test that segfaulted or exited non-zero.
  ```sh
  for t in $(find tests -name '*.tcyr'); do cyrius test "$t" > /dev/null 2>&1 || echo "FAIL $t"; done
  ```
- `cyrius fuzz` (and `cyrius fuzz --poison` — the allocator's red zones catch overruns and
  use-after-free), `cyrius smoke` where `tests/smcyr/` exists.
- Cross targets the project claims (`cyrius build --aarch64` / `--win`): run them on the target
  or say they were not run — a build that compiles is not a build that runs.
- In the cyrius repo itself: also the self-host fixpoint, seed-derive and the heap audit
  (`sh scripts/check.sh heapmap`) — see the cyrius-language-dev skill.

## 3. Benchmark baseline

`cyrius bench` (or the project's `scripts/bench-history.sh`, which appends `bench-history.csv`) on
a **quiet box** — check `uptime` first. Keep the numbers: step 7 is measured against them. A
single run is noise; take the minimum of several.

## 4. Audit

Look, then write findings to `docs/audit/YYYY-MM-DD-audit.md` (or the project's audit path):

- **Stale and dead code**: unreachable fns (`cycc` prints `note: N unreachable fns`;
  `CYRIUS_DCE_VERBOSE=1` lists them — but a DCE-"dead" public fn may be API: check before
  removing), dead `#ifdef` arms, stale comments, orphaned files.
- **Correctness edges**: overflow (`+?` checked, `+%` wrapping), off-by-ones, error paths that
  return 0 where a failure was meant (a stub fails *closed*), ignored `Result`s.
- **Security surfaces**: input that crosses a boundary — network lengths, file and path input,
  temp files in shared directories (predictable names, no `O_EXCL` / `O_NOFOLLOW`), `sys_system`
  / exec built from data, buffer sizes, secrets left in memory. A finding is a *vulnerability*
  only when an attacker who does not control the project's own code can cross a boundary; name
  the attacker and the boundary, otherwise it is a bug.
- **Optimization openings**: hot loops, repeated allocation, quadratic scans — measured, not
  guessed.

## 5. Fix — the audit's output is fixes

Fix what you find, each fix its own commit with a test that fails without it. File an issue only
for what genuinely cannot pack into this pass, and name why (a decision that is the user's, a
change too large for the pass). "It is a different subsystem" is not a reason.

## 6. Refactor

The two or three consolidations the code has earned — duplicated branches folded into one,
helpers shared, tables that can collapse — not a rewrite. Behaviour-preserving: the tests (and in
cyrius, byte-identical self-host) prove it.

## 7. Post-audit benchmarks

Re-run step 3's benchmarks on the same quiet box and compare. Report the deltas plainly: a win
proven, a regression explained or fixed.

## 8. Document

- `CHANGELOG.md` — what the pass changed and why.
- `docs/development/roadmap.md` / `state.md` (where the project keeps them) — current figures.
- `docs/sources.md` when an algorithm with a citation was added.

## Report

End with: what each step ran and what it printed (counts, not adjectives), the fixes (commit by
commit), the benchmark deltas, anything filed and why, and anything not run (a host, a target)
named as not run.
