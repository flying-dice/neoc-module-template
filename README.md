# neoc-module-template

The starting point for a native [NeoC](https://github.com/flying-dice/neoc) module: a Rust crate with a Luau API, built
as a shared library (`neoc-<name>.so`, `.dylib` on macOS) that `neoc` loads with `require("<name>")`. It passes the
whole of NeoC's module CI as it stands, so a module that keeps it green starts well: the kit's `doctor --strict`, a
Gherkin spec run against the built library, a bench against the library people use today, both coverage gates at 100%
and the unit benches, on Linux amd64 and arm64 and (the spec) on macOS.

The example it carries is `my_module`, a JSON module: `decode(text)` and `encode(value)` over the
[simd-json](https://github.com/simd-lite/simd-json) crate, benched against the cjson OpenResty ships. It is a real,
fast module rather than a stub (its finished form is
[neoc-vnd-simd-json](https://github.com/flying-dice/neoc-vnd-simd-json), the same code under its own name, with its
bench numbers); a trivial API would not give the bench gates anything honest to hold.

```luau
local json = require("my_module")
local doc = assert(json.decode('{"name":"ada","tags":["a","b"],"none":null}'))
assert(doc.tags[2] == "b" and doc.none == json.null)
print(json.encode({ name = "ada", tags = { "a", "b" } }))
```

## Use this template

1. On GitHub choose **Use this template** on this repository and create `flying-dice/neoc-vnd-<name>` (a module over an
   existing crate is `vnd`; hand-crafted basics are `std`, self-built libraries `lib`).
2. Clone it with its skills: `git clone --recurse-submodules <url>` (or `git submodule update --init` in a clone).
3. Rename and rewrite as the table below says, then run the checks under Develop. Keep CI green from your first commit.

## Rename it into your module

Replace what is the example's. `my_module` is the placeholder name everywhere (`neoc-my-module` for the crate); the
example API is JSON, `decode` and `encode` over the simd-json crate, and it is kept in full because it shows each
pattern working: the raw-stack walk, the serde bridge, the generated declarations, the stories, the bench against
cjson and the unit benches with their floor.

| file | what to write |
|---|---|
| `Cargo.toml` | `[package] name = "neoc-<name>"` and its description; `[lib] name = "<name>"`; your crate in `[dependencies]` instead of simd-json, serde and thiserror (keep `features = ["serde"]` on neoc-module only for a serde format) |
| `bench/kit.toml` | `[module] name = "<name>"`; `[[reference]]`: the library people use for this today, as OpenResty ships it (`kind = "openresty"`) or plain Lua at a pinned commit (`kind = "lua"`) |
| `src/lib.rs` | your API, `#[mlua_ir::module("<name>")] mod api { ... }`, then `neoc_module::module!(<name>, api);`; a ```` ```luau ```` example on every function |
| `src/<file>.rs`, `src/<file>_tests.rs` | the work, on the raw Lua stack where values are many, and its unit tests (`decode.rs` is the pattern) |
| `types/<name>.d.luau` | delete `my_module.d.luau`, then `NEOC_REGENERATE=1 cargo test --no-default-features --lib` |
| `features/*.feature` | your user stories; keep the set's shape: what goes in and comes out, round trips, failures, untrusted input, sizes |
| `tests/spec.rs` | the steps your stories need; the World, the generic steps and the require, types and performance features come with neoc-module-spec |
| `bench/workloads.lua` | your inputs, defined once: `bench.lua` times them against the reference, `benches/units.rs` counts their instructions and the size stories use them |
| `bench/bench.lua`, `benches/units.rs` | your operations, the same calls on both sides; your units, plus a floor that isolates the wrapped crate |
| `README.md` | what the module is for, its API, its numbers, and the ["Get the library"](#get-the-library-for-your-readme) section below with your name |

Keep everything else as it is: `.cargo/config.toml`, `.github/workflows/`, `.gitignore`, the two skill submodules and
their `.claude` links, the licences, the gates in `bench/kit.toml`, the NeoC pins, and rustfmt's and clippy's default style. They are the same in every module, and
what modules share comes from NeoC at one version: `neoc-module` (mlua, mlua-ir, `module!`, the serde bridge, the test
helpers), `neoc-module-spec` (the spec), the kit image and the reusable workflows. `kit doctor --strict`, the first job
of CI, refuses a repository that copies any of it or leaves out a template file, naming the rule and the fix (the
[DRY rules](https://github.com/flying-dice/neoc/blob/develop/tooling/module-kit/README.md#dry-rules)). If your module
needs something every module would want, add it to NeoC instead.

A module is performance aware from its first commit: the bench gates every operation at 1.5x the reference's time and
warns over 1.1x, the unit benches give instruction counts to compare against a baseline, and both coverage gates hold
at 100% of `src/` lines. A change is done when all of that passes in CI.



## Get the library (for your README)

Nothing fetches a native module for its users: Lute's `lute pkg install` gets your source, not your library. Your
README tells them how to get it by hand. Copy this section into it, with `<name>` replaced by your library's name
(`[lib] name`) and `<owner>/<repo>` and the version replaced by yours. Each `v<version>` tag publishes these archives
through `release.yml`. [neoc-vnd-simd-json](https://github.com/flying-dice/neoc-vnd-simd-json#get-the-library) has
the finished form, and [NeoC's packages guide](https://github.com/flying-dice/neoc/blob/main/_docs/packages/neoc.md) has the
rest of the user's steps.

These steps load the library through an alias, which needs NeoC v0.3.0 or later. This template still builds against
v0.2.0, which loads libraries by bare name from `package.cpath` ([NeoC version](#neoc-version)), so move your module to
v0.3.0 before you publish these steps.

````markdown
## Get the library

Each release has one archive per machine, with a `.sha256` next to it. Download it once per machine, into a `native/`
folder in your project:

| machine | `t` | `e` |
|---|---|---|
| Linux x86-64 | `x86_64-unknown-linux-gnu` | `so` |
| Linux arm64 | `aarch64-unknown-linux-gnu` | `so` |
| macOS arm64 | `aarch64-apple-darwin` | `dylib` |
| macOS x86-64 | `x86_64-apple-darwin` | `dylib` |

```sh
v=<version> t=x86_64-unknown-linux-gnu e=so   # your machine's row
a=neoc-<name>-$v-$t.tar.gz
u=https://github.com/<owner>/<repo>/releases/download/v$v
curl -fsSLO "$u/$a" && curl -fsSLO "$u/$a.sha256" && shasum -a 256 -c "$a.sha256" &&
  mkdir -p native && tar xzf "$a" -C native "neoc-<name>.$e" &&
  mv "native/neoc-<name>.$e" "native/<name>.$e" && rm "$a" "$a.sha256"
```

Nothing is unpacked unless both downloads succeed and `shasum` prints `OK`. With neoc v0.3.0 or later, alias it in your project's `.luaurc`
(`{ "aliases": { "<name>": "./native/<name>" } }`), require it as `require("@<name>")`, and grant it by its file name:
`neoc run --allow <name> main.luau`. Don't commit `native/`. Native modules aren't supported on Windows.
````

## Develop

Every check runs in the neoc module kit, the image of the NeoC version this module builds against, from the repository
root. It builds what it tests and writes reports to `bench/out/`:

```sh
kit() { docker run --rm -v "$PWD:/work" -v neoc-kit-cache:/cache ghcr.io/flying-dice/neoc-module-kit:0.2.0 "$@"; }
kit doctor --strict             # the pins and the DRY rules, as CI checks them; builds nothing
kit spec                        # bench against cjson, then every feature against the built library
kit spec --coverage --no-bench  # feature coverage: 100% of src/ lines, through the features alone
kit coverage-units              # unit coverage: 100% of src/ lines, through the unit tests alone
kit lint                        # rustfmt's default style and clippy -D warnings
kit units -- --save-baseline=before                      # instructions per call; then -- --baseline=before
kit profile decode_large --side neoc --save-baseline before   # per-function cost in neoc; then --baseline before
```

`NEOC_REGENERATE=1 cargo test --no-default-features --lib` rewrites the declarations after an API change, and
`cargo fmt` formats in the style `lint` checks. CI runs the same checks on Linux amd64 and arm64, and the spec on macOS
for a NeoC release.

Two agent skills come with the repository (`git clone --recurse-submodules`, or `git submodule update --init` in a
clone), linked for Claude Code from `.claude/skills/`: [neoc-module-dev](.agents/skills/neoc-module-dev/SKILL.md), how to
change a module (the story first, baselines before, numbers after), and
[fd-build](.agents/skills/fd-build/SKILL.md), how to build, starting with the Gherkin in `features/` written from the user stories.

## NeoC version

This module builds against NeoC v0.2.0: `neoc-module` and `neoc-module-spec` are pinned with `tag = "v0.2.0"`, CI calls
`native-module-ci.yml@v0.2.0` with `neoc: 0.2.0`, `release.yml` names the same release and the kit is `:0.2.0`. To move
to a newer NeoC, change all of them together (the kit refuses a mix), then tag `v<version>` to release.

## Licence

MIT or Apache-2.0, at your option, as NeoC: [LICENSE-MIT](LICENSE-MIT), [LICENSE-APACHE](LICENSE-APACHE).
