# Getting started

nous is a Cyrius library (consumed by **ark**) that resolves package
dependencies across system (apt/dpkg), marketplace, and Flutter sources. It also
builds a small smoke binary.

## Prerequisites

- **Cyrius 6.7.24** (pinned in `cyrius.cyml`; the toolchain is the single source
  of truth). Install from the [cyrius releases](https://github.com/MacCracken/cyrius/releases).
- `lib/` (the stdlib) is **not** committed — `cyrius deps` (and `build`/`test`)
  vendor it from the version-pinned snapshot (`~/.cyrius/versions/<pin>/lib/`)
  and record each file's sha256 in `cyrius.lock`. Don't commit `lib/`.
- `cyrius deps` also fetches nous's one git dependency, bayan's
  `dist/bayan-toml.cyr` and `dist/bayan-json.cyr` profiles (tag pinned in
  `[deps.bayan]`, commit in `cyrius.lock`).
  It needs network access the first time.
- After changing the pin, run `cyrius deps` on its own. On 6.7.9, running
  `cyrius lib sync` first broke the lock. Since 6.7.13 it refuses safely, but
  `deps` alone is still the procedure (CHANGELOG 1.5.0, 1.5.1).

## Build & run the smoke binary

```sh
mkdir -p build
CYRIUS_DCE=1 cyrius build src/main.cyr build/nous
./build/nous            # prints the version banner + "all smoke checks passed"
```

## Test, fuzz, benchmark

```sh
cyrius test tests/nous.tcyr     # 935 assertions, expect "0 failed" (921 without a zugot tree at ../zugot)
cyrius fuzz --poison=ab tests/  # 6 fuzz harnesses, as CI runs them
./scripts/bench-history.sh local   # benchmarks (appends to bench-history.csv)
```

## Cleanliness (mirror of CI)

Run in this order — a clean local pass green-lights CI:

```sh
for f in src/*.cyr tests/*.tcyr tests/*.bcyr tests/*.fcyr; do cyrius fmt "$f" --check; done  # 0 = formatted
for f in src/*.cyr tests/*.tcyr tests/*.bcyr tests/*.fcyr; do cyrius lint "$f"; done          # no "warn " lines
cyrius vet src/main.cyr
cyrius deny src/main.cyr        # project policy (0 violations)
for f in src/*.cyr; do cyrius doc --check "$f"; done              # 0 undocumented per module
```

## The `dist/nous.cyr` bundle

`dist/nous.cyr` is nous's consumer-facing single-file artifact — a concatenation
of the `[lib] modules` produced by `cyrius distlib`. Regenerate it after any
`src/` change (CI fails if it drifts):

```sh
cyrius distlib                  # rewrites dist/nous.cyr
git diff --exit-code dist/nous.cyr   # must be in sync
```

## Consuming nous (for ark and other downstreams)

Pull the bundle as a single dependency module (preferred), supplying the stdlib
surface and bayan's TOML and JSON functions yourself (the bundle embeds neither;
[`docs/api.md`](../api.md) says how):

```toml
# in the consumer's cyrius.cyml
[deps.nous]
git = "https://github.com/MacCracken/nous.git"
tag = "1.7.6"
modules = ["dist/nous.cyr"]
```

Then `include` it, and use the public API (see [`docs/api.md`](../api.md)):
`resolver_new`, `resolver_resolve`, `resolver_resolve_all`, `resolver_search`,
`dep_graph_detect_cycle`, `dep_graph_topo_sort`, … Fallible calls return
`Result` as two values: `var t, v = f();`, then `is_err_result(t)`, with `v` the
answer or the error.
