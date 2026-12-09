# neoc-module-template

[![Live CI status](https://github.com/flying-dice/neoc-module-template/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/flying-dice/neoc-module-template/actions/workflows/ci.yml)

<a href="https://github.com/flying-dice/neoc-module-template/actions/workflows/ci.yml">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/flying-dice/neoc-module-template/metrics/dashboard.dark.svg">
    <img alt="Recorded CI snapshot: five jobs passed; feature coverage 100%, unit coverage 100% on both Linux architectures. Click for details." src="https://raw.githubusercontent.com/flying-dice/neoc-module-template/metrics/dashboard.light.svg" width="420">
  </picture>
</a>

Feature coverage measures Rust source lines executed through the Gherkin `.feature` files against the instrumented module; unit coverage measures the same source lines independently through Rust unit tests. Performance shows this module's measured execution times (µs), independently per Linux architecture, across the [6 Dec](https://github.com/flying-dice/neoc-module-template/actions/runs/47611934541), [8 Dec](https://github.com/flying-dice/neoc-module-template/actions/runs/48120238627) and [9 Dec](https://github.com/flying-dice/neoc-module-template/actions/runs/48200304249) main-branch runs. Benchmark scripts, workloads and configuration are identical across these runs; hosted-runner timings may vary. The dashboard is read from the repository's dedicated `metrics` branch; it currently displays a seeded snapshot until the shared metrics publisher is released. The CI badge above is live. When using this template, replace the repository name in the badge and dashboard image URLs.

The starting point for a native [NeoC](https://github.com/flying-dice/neoc) module: a Rust crate with a Luau API, built
as a shared library (`neoc-<name>.so`, `.dylib` on macOS) that `neoc` loads with `require("@<name>")`. It passes the
whole of NeoC's module CI as it stands, so a module that keeps it green starts well. On Linux amd64 and arm64 that CI runs the kit's
`doctor --strict`, a Gherkin spec run against the built library, a bench against the library people use today, both
coverage gates at 100% and the unit benches; on macOS it runs the spec.

The example it carries is `my_module`, a JSON module: `decode(text)` and `encode(value)` over the
[simd-json](https://github.com/simd-lite/simd-json) crate, benched against the cjson OpenResty ships. It is a real,
fast module rather than a stub (its finished form is
[neoc-vnd-simd-json](https://github.com/flying-dice/neoc-vnd-simd-json), the same code under its own name, with its
bench numbers); a trivial API would not give the bench gates anything honest to hold.

```luau
local json = require("@my_module")   -- an alias for the library, see "Get the library"
local doc = assert(json.decode('{"name":"ada","tags":["a","b"],"none":null}'))
assert(doc.tags[2] == "b" and doc.none == json.null)
print(json.encode({ name = "ada", tags = { "a", "b" } }))
```

## Use this template

This template is built against **NeoC v0.3.0**: a module is required through a `.luaurc` alias (`require("@<name>")`) and
granted by its library's name (`--allow <name>`, never the alias). Every module made from it, and every legacy module
brought over with it ([below](#bring-a-_legacy-repository-over)), starts on that pin and the same reusable CI and
release workflows.

1. On GitHub choose **Use this template** on this repository and create `flying-dice/neoc-vnd-<name>` (a module over an
   existing crate is `vnd`; hand-crafted basics are `std`, self-built libraries `lib`).
2. Clone it with its skills: `git clone --recurse-submodules <url>` (or `git submodule update --init` in a clone).
3. Rename and rewrite as the checklist below says, then run the checks under Develop. Keep CI green from your first commit.

## Rename it into your module

`my_module` is the placeholder name everywhere (`neoc-my-module` for the crate); the example API is JSON, `decode` and
`encode` over the simd-json crate, and it is kept in full because it shows each pattern working: the raw-stack walk,
the serde bridge, the generated declarations, the stories, the bench against cjson and the unit benches with their
floor.

**Choose the name first.** A Lua identifier (`[A-Za-z_][A-Za-z0-9_]*`). It is the require alias, the library
(`neoc-<name>.so`) and the grant, so it is never in neoc's and Lute's namespaces (`neoc`, `lute`, `std`, `batteries`, in
any case) and never has an `@` in it; `kit doctor` refuses both.

**Checklist, in a fresh clone (GNU sed; on macOS `sed -i ''`):**

1. Rename the placeholder in every file but the README, the lock file and `_legacy/` (a migrated repository), then the
   declarations file, then the lock file's entry for the crate:

   ```sh
   name=acme_json crate=neoc-acme-json
   git grep -lz -e my_module -e neoc-my-module -- . ':(exclude)Cargo.lock' ':(exclude)README.md' ':(exclude)_legacy' |
     xargs -0 sed -i "s/neoc-my-module/$crate/g; s/my_module/$name/g"
   git mv types/my_module.d.luau "types/$name.d.luau"
   cargo update --workspace        # only this crate's entry in Cargo.lock
   ```

   That renames `[package] name`, `[lib] name`, `bench/kit.toml`'s `[module] name`, `src/lib.rs`'s `module!` and
   `#[mlua_ir::module(...)]`, the stories, `tests/spec.rs`, `benches/units.rs`, `bench/bench.lua` and the licence line
   (put your own authors there).
2. Write your module over the example: the rest of this table. Keep the example's shape until each replacement works.
3. Regenerate the declarations after any API change (the unit tests refuse stale ones):
   `NEOC_REGENERATE=1 cargo test --no-default-features --lib`.
4. Rewrite this README: what the module is for, its API, its numbers, the "Get the library" section below with your
   name, and what a script can do once it holds the grant. Delete everything about the template.
5. Run every check under Develop, then push and keep CI green. Tag `v<version>` (Cargo.toml's) to release.

| file | what to write |
|---|---|
| `Cargo.toml` | `[package] name = "neoc-<name>"` and its description; `[lib] name = "<name>"`; your crate in `[dependencies]` instead of simd-json, serde and thiserror (keep `features = ["serde"]` on neoc-module only for a serde format) |
| `bench/kit.toml` | `[module] name = "<name>"`; `[[reference]]`: the library people use for this today, as OpenResty ships it (`kind = "openresty"`, what the example does), plain Lua at a pinned commit (`kind = "lua"`), or, recommended by v0.3.0, a Luau script on Lute (`kind = "lute"` with a `bench.lute.luau` beside `bench.lua`; reported NOT MEASURED on linux/arm64, where Lute's published binary is unoptimised) |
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
the finished form, and [NeoC's native-modules guide for v0.3.0](https://github.com/flying-dice/neoc/blob/v0.3.0/_docs/native-modules/neoc.md)
has the rest of the user's steps.

These steps load the library through an alias and grant it by name, as NeoC v0.3.0 does (this template builds against
it). A module is granted by its library's name, never by the alias: `--allow <name>`, not `--allow @<name>`.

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
  mkdir -p native && tar xzf "$a" -C native "neoc-<name>.$e" "types/<name>.d.luau" &&
  mv "native/neoc-<name>.$e" "native/<name>.$e" && rm "$a" "$a.sha256"
```

Nothing is unpacked unless both downloads succeed and `shasum` prints `OK`. Alias the library in your project's
`.luaurc` (`{ "aliases": { "<name>": "./native/<name>" } }`), require it as `require("@<name>")`, and grant it by its
library name, in the project's `neoc.json` (`{ "allow": ["<name>"] }`) or on the command line:
`neoc run --allow <name> main.luau`. The older bare-name lookup (`require("<name>")` with `LUA_CPATH`) still works in
v0.3.0 but is deprecated and retired after it. Don't commit `native/`. Native modules aren't supported on Windows.
[NeoC's native-modules guide for v0.3.0](https://github.com/flying-dice/neoc/blob/v0.3.0/_docs/native-modules/neoc.md)
has the rest.

**What the grant means.** A native library has the process's full power: a script that holds `<name>` can do anything
the process can. Say in your README what the module does with that, give the grant only to the apps that need it, and
trust where the file came from (the `.sha256` checks the archive against its download, not its publisher).

The archive's declarations, now at `native/types/<name>.d.luau`, declare `require("<name>")` only, so luau-lsp rejects
`require("@<name>")` with them as they are. Leave that file as it is and give luau-lsp a copy that also accepts the
alias, in place of it:

```sh
awk '{ print } $0 == "declare require: ((path: \"<name>\") -> <name>)" { printf "\t& ((path: \"@<name>\") -> <name>)\n" }' \
  native/types/<name>.d.luau > <name>.alias.d.luau
```
````

## Develop

Every check runs in the neoc module kit, the image of the NeoC version this module builds against, from the repository
root. It builds what it tests and writes reports to `bench/out/`:

```sh
kit() { docker run --rm -v "$PWD:/work" -v neoc-kit-cache:/cache ghcr.io/flying-dice/neoc-module-kit:0.3.0 "$@"; }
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

This module builds against NeoC v0.3.0, pinned in four places that the kit refuses to see differ: `neoc-module` and
`neoc-module-spec` in `Cargo.toml` (`tag = "v0.3.0"`, locked in `Cargo.lock`), `ci.yml` (`native-module-ci.yml@v0.3.0`
with `neoc: 0.3.0`), `release.yml` (`native-module-release.yml@v0.3.0` with `neoc: 0.3.0`) and the kit image (`:0.3.0`,
above). To move to a newer NeoC, change all of them together and run `cargo update -p neoc-module -p neoc-module-spec`,
then regenerate the declarations and run every check. A release builds for Linux x86-64 and arm64 and macOS arm64 and
x86-64 (the targets of the reusable release workflow, which attaches `neoc-<name>-<version>-<target>.tar.gz` and its
`.sha256` to the `v<version>` release); `release.yml` needs `contents: write` and `actions: read`, as it has.

## Bring a `_legacy` repository over

For a module repository whose code was moved into a `_legacy/` folder and nothing else (the old module kept for the
port): the old code is in git history, so start from the template's files in a branch and port from the history, not
from memory. The checkout below overlays the whole template, so it is for a `_legacy`-only repository. A root that is
already ported (as [neoc-vnd-hyper](https://github.com/flying-dice/neoc-vnd-hyper), the native HTTP migration example,
is) keeps its API, behaviour and releases: wire in only the canonical structure it lacks (workflows, `.luaurc`,
`bench/kit.toml`, the pins, the declarations) by hand, and let `kit doctor --strict` name what is missing.

1. Find the move and check that nothing changed in it. With `M` the commit that moved the crate into `_legacy/`:

   ```sh
   git log --oneline -- _legacy                 # M is the oldest commit
   git diff -M --stat M^ M                      # renames only, no content change
   git show M^:src/lib.rs | diff - _legacy/src/lib.rs   # and so for every file
   ```
2. Branch, and bring in the template's files (this overwrites a root file of the same name, such as `README.md`; the
   skills are submodules and their Claude links symlinks):

   ```sh
   git switch -c native-abi
   git remote add template https://github.com/flying-dice/neoc-module-template.git
   git fetch template
   git checkout template/main -- .
   git submodule update --init
   ```
3. Rename it as [the checklist](#rename-it-into-your-module) says, with the legacy module's name. Then port: write the
   module's API in `src/lib.rs` from `_legacy/src/lib.rs` (copy any file you carry over, such as
   `cp _legacy/src/<file>.rs src/<file>.rs`, and leave `_legacy/` untouched), its unit tests as `src/<file>_tests.rs`,
   its stories as `features/*.feature`, and its operations as `bench/bench.lua`. Once the port passes every check,
   delete `_legacy/` in a commit of its own: `git show M^:<path>` keeps every file.
4. Callers change: `require("@<name>")` through a `.luaurc` alias instead of the old built-in name, and a grant by the
   library's name (`--allow <name>`). Say so in the README.
5. Set `version` in `Cargo.toml` to one not yet released: the template's `0.1.0` is a placeholder, and a module that
   already has releases keeps them, so tag the next unused `v<version>`. Running `release.yml` by hand against `main` is
   a packaging rehearsal that builds and checks the archives; it publishes only on a tag.

## Licence

MIT or Apache-2.0, at your option, as NeoC: [LICENSE-MIT](LICENSE-MIT), [LICENSE-APACHE](LICENSE-APACHE).
