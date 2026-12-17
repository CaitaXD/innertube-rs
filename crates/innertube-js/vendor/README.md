# Vendored n-sig solver

`yt.solver.core.js` (v0.9.0) + `yt.solver.lib.js` (v0.8.0, fully bundled) are
vendored from **[yt-dlp/ejs](https://github.com/yt-dlp/ejs)** (release assets),
**SPDX-License-Identifier: Unlicense** (public domain). Mixed pairing: v0.9.0's
lib loads meriyah/astring via dynamic `require()` (unavailable in bare
QuickJS), so the v0.8.0 self-bundled lib is kept and `solver_setup` shims
`require` from its globals. The v0.9.0 core is the part that tracks new player
shapes (v0.8.0 core found no n candidates in Dec 2026 players).

`core` is an AST-based (meriyah + astring) solver that extracts and evaluates the
player's n-sig / signature transforms — player-agnostic, so it survives player
rotation without per-player regex maintenance. `lib` is the **fully-bundled**
variant: `var lib = { meriyah, astring }` with meriyah 6.1.4 + astring 1.9.0
inlined (no npm imports, no top-level await, no ESM exports) — so it runs
unchanged in a bare JS engine.

`innertube-js` evals `lib + core + a challenge harness` **in-process** via
`rquickjs` (quickjs-ng) and reads the solved values back (see `src/lib.rs`). To
update: re-download `yt.solver.core.js` + `yt.solver.lib.js` from a newer ejs
release. (The `bun`/`deno` lib variants resolve meriyah/astring via npm and are
*not* used here.)
