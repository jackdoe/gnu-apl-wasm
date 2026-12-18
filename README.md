# gnu-apl-wasm

[GNU APL](https://www.gnu.org/software/apl/) svn trunk compiled to
WebAssembly. One script copies the checkout, applies one small patch, and
produces a single 3.6 MB `apl.mjs` (1 MB gzipped), the interpreter with its
WebAssembly embedded, that you can import from Node or the browser.

## Build

Needs [Emscripten](https://emscripten.org) on PATH (`emcc`), `svn`, and the
usual build tools (`rsync`, `patch`, `make`), plus a GNU APL checkout:

```sh
svn co svn://svn.sv.gnu.org/apl svn/apl     # once; svn up to move forward
source /path/to/emsdk/emsdk_env.sh
./build.sh
```

Output lands in `dist/`:

```
dist/apl.mjs    the interpreter: ES module with its WebAssembly embedded
```

One file, not a loader beside a `.wasm`: the two change together on every
build, and a browser cache or a half-finished upload that pairs a loader
with another build's `.wasm` fails at instantiation (`LinkError`).

## Test

```sh
node test.mjs
```

Runs a conformance check (arithmetic, reshape, reduce, scan, outer product,
indexing, dfns, and error reporting).

## Use

```js
import createModule from './dist/apl.mjs';

const out = [];
const apl = await createModule({ print: s => out.push(s), printErr: s => out.push(s) });

apl.ccall('init_libapl', 'void', ['string', 'number'], ['apl', 0]);   // once

const run = (line) => {
  out.length = 0;
  apl.ccall('apl_exec', 'number', ['string'], [line]);
  return out.join('\n');
};

run('2 3⍴⍳6');   // => "1 2 3\n4 5 6"
run('÷0');       // => "DOMAIN ERROR\n      ÷0\n      ^"
```

APL output (and error text, with caret markers) is written to stdout/stderr,
which Emscripten routes to the `print` / `printErr` callbacks.

In the browser, serve it over HTTP as `text/javascript` (an ES module needs
a real MIME type) and `import` it the same way.

## How it works

The build targets GNU APL's `libapl` library (clean C API: `init_libapl`,
`apl_exec`, `apl_command`) rather than the interactive `apl` binary, which
sidesteps the terminal, the `fork`-based shared-variable server, and signal
handling. Key choices:

- `CORE_COUNT_WANTED=0` — compiles out the pthread parallel engine
  (single-threaded, so no SharedArrayBuffer / COOP-COEP needed).
- `--without-optional_libs` and friends — no GTK, X, SQL, PCRE, Python.
- **`-fwasm-exceptions`** — *required*. GNU APL signals every APL error
  (`LENGTH ERROR`, `DOMAIN ERROR`, …) by throwing a C++ exception. Without
  exception support the first throw calls `abort()` and kills the module.
  (Native WebAssembly exceptions; needs a recent runtime — Node 17+, current
  browsers.)

The single patch, `patches/svn-trunk-wasm.patch`, changes no APL semantics
and touches only `libapl.cc`. `apl_exec()` returns the error code of a line
that fails before it runs (an unbalanced parenthesis, an unterminated
string, an unknown system name) instead of success: such a parse error is
caught and printed inside the interpreter and leaves the SI unchanged, which
`apl_exec()` took for success; the code returned is the one `⎕ET` reports.
`fix_function_NL()` gets the same try/catch `apl_exec()` already has
upstream (a `DEFN ERROR` thrown by `⎕FX` otherwise escapes `extern "C"` and
kills the host), and reports a failed definition as `DEFN ERROR` instead of
success (`⎕FX` signals failure by returning the bad line number, which
`fix_function_NL()` never checked), keeping the `)MORE` text that explains
it. `patches/wasm-stubs.c` provides a `sem_timedwait()` stub for ⎕PLOT — a
browser has no plot windows to wait for. Upstream has since absorbed the
rest of what earlier patches fixed: the `apl_exec` exception guard, the
`)LOAD` date (SVN 2051), the `]USERCMD` lambda parsing, the scalar-function
worklist, the `libapl.cc` header drift and private `Quad_FX` declaration,
the socket `::bind()`, the quoted `rval.def` stimuli, and the `)HELP`
stream width.

## Playground & learning environment (`repl/`)

`repl/` is a self-contained, dependency-free static site built on the compiled
engine. It is written in TypeScript and compiled with `tsc` — no bundler, no
framework. The whole site is assembled into `repl/dist/`, which is what you ship.

### Build

```sh
cd repl
npm install        # dev-only: typescript + @types/node (nothing ships to the browser)
npm run build      # tsc compiles src/ → dist/, then build.mjs copies the static assets in
```

`repl/dist/` is then the complete site: the HTML, CSS, compiled ES modules,
`apl.mjs`, and `content/`. Every reference inside it is relative,
so the directory is portable to any static host.

### Test

```sh
npm test           # build → node --test on the compiled output → content validation
```

`validate.ts` re-derives every exercise's `expected` by running its solution
through the real engine, so the stored answers can never drift.

### Run locally

```sh
node serve.mjs     # serves dist/ at http://localhost:8137 (run a build first)
```

### Ship

Copy `repl/dist/` to any static file host. That is the entire deploy — no build
step on the server, no runtime dependencies, real MIME types only (`.js` and
`.mjs` → `text/javascript`). Serve it with `Cache-Control: no-cache`, so a
browser revalidates every file on each visit and never mixes cached modules
of one deploy with fresh ones of the next.

### What's inside

Source lives in `repl/src/` as focused ES modules:

- `engine.ts` — the only wrapper over the WASM module. Expressions go through
  `apl_exec`, whose return code is the authoritative error signal. `)`/`]`
  commands are also dispatched by `apl_exec` — `apl_command` skips user-defined
  commands — but their return code is ignored, because it is meaningless for
  commands (0 even for `BAD COMMAND`, non-zero for a *successful* `)LOAD` after
  an error); after each command the interpreter's script queue is drained via
  `repl()`, which is what makes a `)LOAD`ed `)DUMP` script actually execute.
  `∇` blocks go through `fix_function_NL`. The library root is pointed at a
  writable, IndexedDB-backed directory at startup, which is what makes
  `)SAVE`/`)LOAD` work and persist.
- `glyphs.ts` — one `LAYOUT` table drives both the backtick-prefix input map and
  the on-screen QWERTY-shaped keyboard.
- `dom.ts`, `share.ts`, `input-modal.ts`, `content.ts`, `progress.ts` — shared
  helpers (DOM builders, the URL-hash codec, the typed curriculum loader,
  progress storage).
- `blocks/` — one renderer per content block type (`prose`, `cell`, `predict`,
  `tryinput`, `hangman`, `exercise`), dispatched by a registry.
- `source.ts` — the APL tokenizer: what counts as a read, a definition, or a
  `∇` block, asked of tokens rather than of raw text.
- `repl.ts` / `learn.ts` — the two page entry points; `static/repl.html` and
  `static/learn.html` are thin shells that load them.

Two pages:

- **`repl.html`** — a brutalist REPL: a glyph keyboard, backtick-prefix input
  (`` ` `` then a key → the APL glyph), right-to-left evaluation, and a "persist
  session" toggle (off by default, so each run starts fresh). Programs share by
  URL — **Share link** base64url-encodes the editor into the location hash,
  decoded only as text into the `textarea`, so a shared link can never inject
  anything.
- **`learn.html`** — a live notebook: a 21-topic, zero-to-fluent curriculum
  (102 checked exercises, 144 live cells) from arithmetic through sorting and capstone
  one-liners, ending in a playable **hangman** (its board computed by the APL you
  wrote) and tic-tac-toe logic. Topics collapse to a title list and the page
  opens to where you left off; cells auto-run; exercises check in-browser against
  a stored `expected`, showing your output vs. expected on a miss; progress
  persists in `localStorage`.

Content lives in `repl/content/` as one JSON file per topic plus an ordered
`_manifest.json`.

## Layout

```
build.sh                  copy svn trunk → patch → configure → build → link
test.mjs                  conformance test
patches/                  svn-trunk-wasm.patch + wasm-stubs.c
build/                    scratch (patched copy of svn trunk)    [generated]
svn/                      GNU APL svn checkout                   [not in git]
dist/                     apl.mjs (WebAssembly embedded)         [generated]
repl/                     TypeScript playground + learning site
  src/                    source modules (engine, glyphs, blocks/, repl, learn, …)
  static/                 repl.html, learn.html, style.css
  content/                curriculum JSON (one file per topic + _manifest.json)
  build.mjs               tsc + static-asset copy → dist/
  serve.mjs               local static server for dist/
  dist/                   self-contained deployable site         [generated]
```

## Credits

The WebAssembly build, the two upstream `libapl` bug fixes, the differential
testing, and the `repl/` playground and curriculum were built by
**Claude Opus 4.8**.

**D. Alden** contributed the material the later sections of the curriculum are
built from, and the reports behind most of the entries in `CHANGELOG.md`:

- `barplot` — his condensation of a bar chart from *Applied APL Programming*
  (Wilbur R. LePage, 1978), which the bar-chart section builds up to
- the worked examples and the explanations behind the optional mathematics
  section: Gauss's pairing sum, inner and outer products, the binomial
  comparisons, and Euler's identity
- the starting examples in the playground editor
- the `,⊂` accumulation idiom shown in the `⎕FX` lesson
- the reports that led to the `)help`, input-detection, keyboard, `∇` and
  workspace work

## License

GNU APL is GPLv3. This build tooling is too.
