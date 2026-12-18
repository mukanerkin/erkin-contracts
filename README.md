# erkin-contracts — Erkin's official packages

The official optional contracts, profiles and library of the [Erkin](https://github.com/mukanerkin/erkin-bootstrap) language
and its library written in Erkin.

Erkin's core stays clean: it holds only what every kind of project needs. The basic loop and
type features (`while`, `for`, `types`, `match`, `enum`) are core features of uncle since step 4.5: embedded in
the binary and always on, with no entry in `config.erkin`. Everything else lives in this repository
and none of it is imposed: a project uses a package only by listing it in `config.erkin`
(a contract) or by writing `use` (the library).

## Contents

| Path | What |
|---|---|
| `contracts/region.erkin` | `region { … }` — stack-like memory: everything allocated inside is released at the end of the block or at any `return` |
| `contracts/alloc.erkin` | the manual memory model: `mem_alloc(n)` / `mem_free(p)` outside regions |
| `contracts/dbc.erkin` | `pre`, `post` (with `result`), `assert`, `invariant` — run-time checked design by contract; a violation names the function, file, line and condition and exits 134 |
| `lib/mem.erkin` | the allocators behind both: region stack, size-class free lists, `mem_grow` |
| `lib/memmodel.erkin` | `MemModel { alloc, grow, free }` — a record of function pointers; `mem_use_model(m)` makes the containers allocate through it; ready records `mem_region_model()` / `mem_manual_model()` |
| `profiles/web.erkin` | `profile = web`: `region` ([docs](profiles/web.md)) |
| `profiles/aerospace.erkin` | `profile = aerospace`: `dbc` + no heap allowed ([docs](profiles/aerospace.md)) |
| `lib/buf.erkin` | `buf_*` — a growable text/byte buffer |
| `lib/list.erkin` | `list_*` — a growable list of 8-byte items; an out-of-bounds index halts by name |
| `lib/map.erkin` | `map_*` — a dictionary with text or number keys, insertion order, SipHash-1-3 with a random key |
| `lib/text.erkin` | strings, memory, number ↔ text |
| `lib/io.erkin` | writing, reading lines, files |
| `lib/args.erkin` | named and positional arguments |
| `lib/rand.erkin` | seed and PRNG (xorshift64*) |
| `lib/time.erkin` | clocks |
| `lib/math.erkin` | `f64` maths in pure Erkin (fdlibm): `sqrt floor ceil trunc fmod sin cos tan atan atan2 exp log tanh pow_int`, `PI`; at most 1 ulp, same bits on both targets |
| `lib/fmt_f64.erkin` | exact fixed-point text of an `f64`: `f64_to_fixed` (= `printf("%.*f")`), `+` flag and width helpers |
| `lib/mt19937.erkin` | CPython's `random.seed(n)` / `random()` / `uniform(a, b)` (Mersenne Twister) |
| `lib/decimal.erkin` | exact money: `Dec` = `i64` count of 1/10 000, half-away-from-zero rounding, no floats |

Detailed library documentation: [`lib/README.md`](lib/README.md).

New official contracts and libraries (HTTP, PostgreSQL, model contracts…) will land here too.

## Installation

The files of `lib/` are the Erkin standard library and **are embedded in the `uncle` binary**: `use math` works with
no installation. Cloning this repository is needed only for the contracts (`dbc`, `region`, `alloc`), the profiles,
or to override a library of the binary.

uncle looks for contracts in `$ERKIN_HOME/contracts/<name>.erkin` and for the library in
`$ERKIN_HOME/lib/<path>.erkin` (before the embedded copy); without `ERKIN_HOME` it uses `~/.erkin`. This repository has that
layout, so a clone is enough:

```bash
git clone https://github.com/mukanerkin/erkin-contracts.git ~/.erkin
```

To clone somewhere else, set `ERKIN_HOME` to the clone's path:

```bash
git clone https://github.com/mukanerkin/erkin-contracts.git /path/erkin-contracts
export ERKIN_HOME=/path/erkin-contracts
```

To update, run `git pull` in the clone.

Contract search order: the project's `src/contracts/`, then `$ERKIN_HOME/contracts`, then uncle's
install directory (`$UNCLE_CONTRACTS_DIR`). Library search order: the project's `src/`, then
`$ERKIN_HOME/lib`, then `$UNCLE_LIB_DIR`, then the copy embedded in uncle. The first match wins, so a project can shadow a package
here with its own copy.

## Memory, containers and profiles

The containers take their memory from `lib/mem`, so a project needs a memory model: the simplest is
`profile = web` (it brings `region`), or list `region` and/or `alloc` in `contracts`:

```
layer = sys
profile = web
```

```
use mem, buf, list, map

fn handle() -> u64 {
    region {
        let headers = map_new()
        map_set(headers, "Host", "example.org")
    }                      // everything allocated inside is released here
    return 0
}
```

Without a memory model the first allocation halts the program (exit 134) with a message naming `mem_alloc`.
Profile pages: [`profiles/web.md`](profiles/web.md), [`profiles/aerospace.md`](profiles/aerospace.md).
Heap book ports that use this: `tests/books/{c_vector,py_word_counter,rust_log_analysis}` in erkin-bootstrap.

## Compatible uncle version

erkin-bootstrap `9e0a451` (2026-12-13) and later for the library. The memory models, containers
and profiles need the uncle of Stage 2 (profiles, `provides`, `libs`, `meta.before_returns`): the commit
"Stage 2 complete" and later. `dbc` and `lib/memmodel` (function pointers, `meta.line`,
`meta.source_text`, `aerospace` with `dbc`) need the uncle of Stage 3 (commit "Stage 3 complete" and later). Book ports that use
them: `tests/books/{ada_state_machine,ada_binary_search,ada_interlocking,rust_plugin}` in erkin-bootstrap. The float and money libraries (`math`, `fmt_f64`, `mt19937`, `decimal`) need the uncle of Stage 4 (commit "Stage 4 complete: decimals" and later); their book ports are `tests/books/{c_guidance,py_micrograd,go_inventory_decimal}` in erkin-lang. The files in this repository started as
byte-for-byte copies of `contracts/` and `lib/` at that commit
(only the title and the test line of `lib/README.md` were adjusted to the new location); since then
they have been translated to English, which changed comments, private names and diagnostic texts.

Since step 4.5 `enum`, `match`, `types`, `while` and `for` are core features of uncle (embedded in the binary,
always on): this package no longer ships `match` and `enum`, and a project lists none of the five in
`config.erkin` (listing one is the diagnostic E0082).

## Usage: `config.erkin`

The library is written at the `@sys` layer; a project that uses it needs only the layer:

```
layer = sys
```
