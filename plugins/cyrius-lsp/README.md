# cyrius-lsp

Cyrius language server wiring for Claude Code. Auto-attaches `cyrius-lsp` to every `.cyr`-family file, so
any Cyrius project gets diagnostics and navigation without per-repo config.

## Supported extensions

`.cyr` · `.tcyr` · `.bcyr` · `.fcyr` · `.scyr` · `.smcyr`

## Capabilities

Provided by [`cyrius-lsp`](https://github.com/MacCracken/cyrius/blob/main/programs/cyrius-lsp.cyr), which
ships with the Cyrius toolchain:

- **Diagnostics** — on open, change and save the server compiles the file on disk through the `cyrius` CLI and
  turns the compiler's `error:<file>:<line>:<col>:` / `warning:` lines into LSP diagnostics. In a project
  (a `cyrius.cyml` at or above the file) it compiles the program that includes the file, so a fragment gets the
  errors that its entry gives it. A file that only a target includes which the server cannot compile for gets one
  line of information instead, and `[lsp] skip` in `cyrius.cyml` names files that are never compiled. A file outside
  any project is checked by the server's own toolchain, never another project's pin. The rules are in cyrius's
  [`docs/guides/editor-integration.md`](https://github.com/MacCracken/cyrius/blob/main/docs/guides/editor-integration.md).
- **Hover**, **go-to-definition** (across files), **references**, **document symbols** and **semantic tokens**
  — from the server's cross-file symbol table (fns, vars, enums, structs, enum members).
- **Workspace symbols** (cyrius ≥ 6.7.22) — a case-insensitive name search over every file the open
  documents' projects index: Claude Code's `workspaceSymbol` finds a symbol without a file that uses it.
  From the same server release, semantic tokens color every word the compiler reserves (`switch`, `case`,
  `pub` / `public`, `private`, `mod`, `use`, `asm`, `object`, `async` and `await` were plain identifiers
  before).

The server ships with the Cyrius toolchain, so a capability arrives with the toolchain release that
carries it — this plugin only wires the server in. Check yours with `cyrius version`.

Claude Code pushes the diagnostics into the session after each edit of a handled file; the navigation
requests are served to the `LSP` tool.

## Installation

```sh
/plugin marketplace add MacCracken/cyrius-plugins
/plugin install cyrius-lsp@cyrius-plugins
```

The `cyrius-lsp` binary comes with the Cyrius toolchain: every Linux and macOS install has it at
`~/.cyrius/bin/cyrius-lsp`. (`cyrius lsp` and `cyriusly setup` build it from source, and work only inside a
checkout of the cyrius repository.)

### How the server is found

Claude Code starts an LSP server from its own `PATH`, which need not contain `~/.cyrius/bin` — a desktop-app
launch, or a non-interactive SSH session, often does not. So the plugin starts the server through
[`scripts/launch-cyrius-lsp.sh`](scripts/launch-cyrius-lsp.sh), which looks, in order, at:

1. `$CYRIUS_LSP` — an explicit path to a server binary;
2. `cyrius-lsp` on `PATH`;
3. `$CYRIUS_HOME/bin/cyrius-lsp`;
4. `~/.cyrius/bin/cyrius-lsp`.

It puts the server's own directory first on `PATH`. If no server is found, the launcher exits 127 with one line
on stderr naming the places it looked (shown in `/plugin` → Errors).

The server looks for `cycc` and the `cyrius` CLI by itself, in this order: `~/.cyrius/bin`, its own directory,
`./build`, `/usr/local/lib/cyrius`, `$CYRIUS_HOME`. So the diagnostics of a server from another place still come
from `~/.cyrius/bin` when that exists. In a project, `cyrius` then uses the version that `cyrius.cyml` pins.

The launcher needs `/bin/sh`: Linux and macOS. There is no server for Windows yet: `cyrius-lsp` does not compile
for it, and the Windows release has none.

### Turning it off for one project

Set `"cyrius-lsp@cyrius-plugins": false` under `enabledPlugins` in that project's `.claude/settings.json`
(or `claude plugin disable cyrius-lsp@cyrius-plugins --scope project`).

## Updating

An installed plugin keeps its cached copy until the version changes:

```sh
claude plugin marketplace update cyrius-plugins
claude plugin update cyrius-lsp@cyrius-plugins
```

then `/reload-plugins` (or a new session).

## Releases

Tags for this plugin follow the marketplace-wide convention **`cyrius-lsp--v<X.Y.Z>`** — see the
[Tag convention](../../README.md#tag-convention) and [release process](../../docs/release-process.md) at the
marketplace root. Released versions are at
[github.com/MacCracken/cyrius-plugins/releases](https://github.com/MacCracken/cyrius-plugins/releases),
filtered to `cyrius-lsp--v*` tags.

## History

- **0.3.1** — this page and the launcher's error line corrected against cyrius 6.8.8: where the server comes from,
  which compiler it runs, what it compiles for a file of a project, and that Windows has none. The server of
  cyrius 6.8.8 answers every request: one that it does not know gets the protocol's error -32601, where an editor
  waited for an answer that never came, and a request's id that is a string comes back as it was.
- **0.3.0** — documents workspace symbols and the full keyword set (both served by cyrius-lsp from
  cyrius 6.7.22).
- **0.2.0** — a launcher finds the server when `~/.cyrius/bin` is not on Claude Code's `PATH`; the capabilities and
  the compiler name (`cycc`) brought up to date.
- **0.1.0** — the initial wiring.

Before this plugin, every Cyrius repo carried its own byte-identical `.lsp.json`. See the archived
[proposal](https://github.com/MacCracken/cyrius/blob/main/docs/development/archive/consolidate-cyrius-lsp-claude-plugin.md).

## License

GPL-3.0-only — same as the rest of the Cyrius toolchain.
