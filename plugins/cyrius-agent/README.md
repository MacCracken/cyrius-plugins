# cyrius-agent

Agent skills for the [Cyrius](https://github.com/MacCracken/cyrius) language. Claude Code loads
each skill when its description matches the work at hand.

| Skill | When it applies |
|---|---|
| [`writing-cyrius`](skills/writing-cyrius/SKILL.md) | Writing, building, testing and debugging programs **in** Cyrius — any repo with a `cyrius.cyml` or `.cyr`-family sources. Orientation (the manifest's pin is the language you write for), the CLI, the rules that bite, the debug loop, [what differs by pin](skills/writing-cyrius/references/by-pin.md) (what an older cyrius does instead, and what is right on both), and an [index of example repos by kind](skills/writing-cyrius/references/examples.md). |
| [`cyrius-language-dev`](skills/cyrius-language-dev/SKILL.md) | Working **on** the language — the compiler, the seed → cybs → cycc bootstrap, the stdlib and its folded libraries, the CLI, the gates and the release flow. Inside the cyrius checkout only; it routes to the repo's own `CLAUDE.md`, which stays the authority. |
| [`cyrius-hardening`](skills/cyrius-hardening/SKILL.md) | The **P(-1)** project-hardening pass: cleanliness, the test sweep, a benchmark baseline, an audit, fixes and refactors, post-audit benchmarks, the docs — following the project's own `CLAUDE.md` variant of P(-1) where it has one. |

Pair it with [`cyrius-lsp`](../cyrius-lsp) so the LSP tool can navigate Cyrius code.

## Installation

```sh
/plugin marketplace add MacCracken/cyrius-plugins
/plugin install cyrius-agent@cyrius-plugins
```

The skills read the Cyrius toolchain on the machine (`cyrius`, `~/.cyrius/versions/<pin>/lib/`) and, when present,
a cyrius checkout (the language guide) and vidya (the field notes); nothing else is installed.

## Releases

Tags follow the marketplace's [tag convention](../../README.md#tag-convention):
`cyrius-agent--v<X.Y.Z>`.

## History

- **0.2.0** — the skills are checked against cyrius 6.8.8. `writing-cyrius` says what holds there, and the history went into a
  new page, `references/by-pin.md`: what an older pin does instead, release by release, and what to write that is right on
  both. New rules: `return` on every path, which enums `?` takes, one declaration a scope, the three kinds of `enum`,
  literals and `Str`, what `println` takes, float variables, slices, struct pointers, structs on the heap, the modules of a
  test, `cyrius check` in a project. `cyrius-language-dev` has the loop that works since cyrius 6.7.17
  (`programs/dev/fixpoint.cyr`, the install before seed-derive) and the riscv64 host. `cyrius-hardening` leaves the vendored
  `lib/` and the generated `dist/` out, and lints the tests.
  What cyrius 6.8.8 changed is in them: `?` on an `Option`, a literal or a `cstring` that is refused for a `Str`, a handle
  that takes its own struct alone, the numbers that `println` knows, the optimized build (`cyrius build --release`), what
  `cyrius check --with-deps` compiles, `cyrius soak` in any project, `k = 0;` as the wipe of a key, and for work on the
  compiler the line `#release`, `CYRIUS_FZ_CAP` and the helpers `edges.cyr` and `wiped_keys.cyr`.
- **0.1.1** — `writing-cyrius` names what cyrius 6.7.23 changed and what an older pin does instead (float
  literals beside an `f32`, `for x in`, `#derive(` lines, `mod`, struct operators, inline enums);
  `cyrius-language-dev` names the release gate's mutant step.
- **0.1.0** — the three skills: `writing-cyrius`, `cyrius-language-dev`, `cyrius-hardening`.

## License

GPL-3.0-only, matching the rest of the Cyrius toolchain.
