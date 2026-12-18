# `lib/` — Erkin's official library

A small library written in Erkin (Step 1, design §3). It enters no project on its own; a file
that writes `use text` uses it. Module names are file names.

**Required contracts:** every file is written at the `@sys` layer with the `types`, `while` and
`for` contracts. A project that uses the library lists them in `config.erkin`:

```
layer = sys
contracts = [types, while, for]
```

If they are missing, uncle reports E0006/E0052 with a hint.

**With `enum` and `match` (B1.5).** The library does not use `enum`/`match`; a project that uses them in its
own code lists these contracts **before** `types` (otherwise `types` takes `Name.Member` for a struct field
and reports the order with E0045):

```
contracts = [enum, match, types, while, for]
```

In B1.5 the library itself was rewritten only with character constants (`'-'`, `'0'`) and `const`; these
produce the same binary as literals, so the binaries of projects using the library did not change.

**Common rules.** Strings are NUL-terminated byte arrays (`*u8`); lengths are byte counts
(`"é"` is two bytes). Functions that write to a buffer put a NUL at the end and return the length
without the NUL; the buffer's size is the caller's job (lower bounds below). Since there are no
namespaces, names are prefixed (`str_`, `mem_`, `line_`, `arg_`, `rng_`, `buf_`, `list_`, `map_`).

## `text` — strings, memory, number ↔ text

| Function | Meaning |
|---|---|
| `str_len(s: *u8) -> u64` | number of bytes up to the NUL |
| `str_eq(a: *u8, b: *u8) -> u64` | 1 if equal, otherwise 0 |
| `str_cmp(a: *u8, b: *u8) -> i64` | unsigned byte comparison: <0, 0, >0; of a prefix pair the shorter is smaller |
| `mem_copy(dst: *u8, src: *u8, n: u64) -> u64` | copies front to back, returns `n` |
| `mem_set(dst: *u8, v: u8, n: u64) -> u64` | sets `n` bytes to `v`, returns `n` |
| `mem_eq(a: *u8, b: *u8, n: u64) -> u64` | 1 if the first `n` bytes are equal (`n = 0` → 1) |
| `u64_to_dec(v: u64, buf: *u8) -> u64` | decimal; buf ≥ 21 |
| `i64_to_dec(v: i64, buf: *u8) -> u64` | signed decimal; buf ≥ 21 |
| `u64_to_base(v: u64, base: u64, buf: *u8) -> u64` | base 2..16, lower case; buf ≥ 65; base out of range → empty string, 0 |
| `dec_to_u64(s: *u8, n: u64, out: *u64) -> u64` | first `n` bytes; 1 valid, 0 empty/non-digit/overflow (`out` untouched) |
| `dec_to_i64(s: *u8, n: u64, out: *i64) -> u64` | accepts one leading `-`; no `+` |
| `fixed_to_dec(v: i64, digits: u64, buf: *u8) -> u64` | fixed point: (45000, 2) → `450.00`, (-5, 2) → `-0.05`; buf ≥ digits + 23 |

## `io` — writing, reading lines, files (`use text`)

| Function | Meaning |
|---|---|
| `print(s: *u8) -> u64` | NUL-terminated string to stdout; number of bytes written |
| `print_n(s: *u8, n: u64) -> u64` | the first `n` bytes |
| `eprint(s: *u8) -> u64` | to stderr |
| `print_u64(v: u64) -> u64`, `print_i64(v: i64) -> u64` | decimal number |
| `print_padded(s: *u8, width: u64, right: u64) -> u64` | pads with spaces to `width`; `right = 1` aligns right; a long string is not cut |
| `newline() -> u64` | `\n` |
| `struct LineReader` | line reader (≈4 KiB, a 4096-byte buffer); fields private to the reader |
| `line_init(r: *LineReader, fd: u64) -> u64` | sets it up |
| `line_next(r: *LineReader, out: *u8, max: u64) -> i64` | line length (without `\n`, written NUL-terminated); -1 end of file; -2 line longer than `max − 1` (the first `max − 1` bytes are written, the rest of the line is skipped) |
| `file_open_read(path: *u8) -> i64` | fd or -errno |
| `file_close(fd: u64) -> u64` | 0 or -errno |

A last line without a line end is returned as a normal line; a read error counts as end of file.

## `args` — named and positional arguments (`use text`)

uncle passes the items of `args:"input:a.txt, repeat:5, b"` to argv as they are. A named argument
is `name:value`; `name` is an identifier (starts with a letter or `_`; letters, digits, `_`), the
value is everything after the first `:` (it may be empty and may contain `:`). Every other argument
is positional. Names match exactly (`inputx:1` does not satisfy `arg("input")`); if the same name
appears twice, the first one wins.

| Function | Meaning |
|---|---|
| `arg(name: *u8) -> *u8` | the value, or 0 |
| `arg_has(name: *u8) -> u64` | 1/0 |
| `arg_pos(i: u64) -> *u8` | the `i`th positional argument (from 0), or 0 |
| `arg_pos_count() -> u64` | number of positional arguments |

## `rand` — seed and PRNG

xorshift64* (`x ^= x >> 12; x ^= x << 25; x ^= x >> 27`, output `x · 0x2545F4914F6CDD1D`).
Not cryptographic.

| Function | Meaning |
|---|---|
| `struct Rng { s: u64 }` | the state |
| `rng_init(r: *Rng, seed: u64) -> u64` | for `seed = 0` a fixed non-zero seed (0x9E3779B97F4A7C15) |
| `rng_seed_os() -> u64` | 8 bytes from `getrandom`; 0 on failure |
| `rng_next(r: *Rng) -> u64` | the next value |
| `rng_below(r: *Rng, n: u64) -> u64` | [0, n), unbiased (by rejection); `n = 0` → 0 |

## `time` — clocks

| Function | Meaning |
|---|---|
| `now_ns() -> u64` | CLOCK_MONOTONIC, nanoseconds (only differences are meaningful) |
| `wall_secs() -> u64` | CLOCK_REALTIME, Unix seconds |

## Containers — `buf`, `list`, `map` (B2)

Growing data structures. They talk to memory only through the `mem` module's `mem_alloc`
(zeroed, 8-aligned) and `mem_grow` (new block + copy); they do not know which memory model
(`region` regions or manual allocation) is in use and never call `mem_free`: releasing the old
block on growth is the memory model's job. So a project that uses the containers must select a
memory model (`profile = web` or `contracts = [region]`). If the project has `src/mem.erkin`, that
one is used (the `use` lookup rule; tests supply a fake allocator this way). There are no
generics: items and values are 8 bytes (`u64`; pointers via `as u64`).

No silence: an out-of-bounds index, `list_pop` on an empty list and a `getrandom` key that cannot
be obtained write the function name to stderr and stop the program with **134** (the same on both
targets).

### `buf` — byte/text buffer (`use buf`)

| Function | Meaning |
|---|---|
| `struct Buf` | the buffer; fields private to the buffer |
| `buf_new() -> *Buf` | an empty buffer |
| `buf_append(b: *Buf, p: *u8, n: u64) -> u64` | appends the first `n` bytes of `p`; new length |
| `buf_push(b: *Buf, c: u8) -> u64` | appends one byte; new length |
| `buf_len(b: *Buf) -> u64` | number of bytes (NUL excluded) |
| `buf_text(b: *Buf) -> *u8` | NUL-terminated content; valid until the next growth |
| `buf_clear(b: *Buf) -> u64` | empties it, the capacity stays; 0 |

Grows by doubling (initial capacity 16 bytes).

### `list` — 8-byte items (`use list`)

| Function | Meaning |
|---|---|
| `struct List` | the list; fields private to the list |
| `list_new() -> *List` | an empty list |
| `list_push(l: *List, v: u64) -> u64` | appends at the end; new length |
| `list_get(l: *List, i: u64) -> u64` | the `i`th item; `i >= list_len` → `list_get: index i out of bounds (length n)`, 134 |
| `list_set(l: *List, i: u64, v: u64) -> u64` | writes the `i`th item; 0; out of bounds → `list_set: …`, 134 |
| `list_len(l: *List) -> u64` | number of items |
| `list_pop(l: *List) -> u64` | removes and returns the last item; when empty `list_pop: list is empty`, 134 |

### `map` — dictionary (`use map`)

A key is NUL-terminated text (copied) or, with `map_*_u64`, a number; the number 0 and the text
`"0"` are different keys. Iteration is in **insertion order**; overwriting does not change the
order, a key deleted and added again moves to the end. Open addressing (linear probing, deletion
with tombstones); the hash is **SipHash-1-3**, its key is taken from `getrandom` at the first
`map_new` and copied into the dictionary. This prevents collision attacks with attacker-chosen keys
(HTTP headers, form fields).

| Function | Meaning |
|---|---|
| `struct Map` | the dictionary; fields private to the dictionary |
| `map_new() -> *Map` | an empty dictionary |
| `map_set(m: *Map, k: *u8, v: u64) -> u64` | writes; 1 for a new key, 0 if it overwrote |
| `map_get(m: *Map, k: *u8) -> u64` | the value; 0 if absent |
| `map_has(m: *Map, k: *u8) -> u64` | 1 if present |
| `map_del(m: *Map, k: *u8) -> u64` | deletes; 1 if it existed |
| `map_len(m: *Map) -> u64` | number of live keys |
| `map_key_at(m: *Map, i: u64) -> *u8` | the `i`th live key in insertion order; for a number key the number itself (`as u64`); `i >= map_len` → `map_key_at: …`, 134 |
| `map_set_u64`, `map_get_u64`, `map_has_u64`, `map_del_u64` | the same, with a `u64` key |
| `siphash13(k0: u64, k1: u64, p: *u8, n: u64) -> u64` | SipHash-1-3 of the first `n` bytes |
| `map_seed_for_test(k0: u64, k1: u64) -> u64` | **for tests only**: fixes the key of later dictionaries; never called in production (it opens the dictionary to collision attacks) |

Iteration example:

```
let m: *Map = map_new()
map_set(m, "apple", 5)
map_set(m, "pear", 7)
for i in 0..map_len(m) {
    print(map_key_at(m, i))
    newline()
}
```

Tests: `crates/uncle/tests/b2_containers.rs` in the erkin-lang repository.

## Example

```
// src/hello.erkin
@sys
use io, args

fn main() -> u64 {
    let name: *u8 = arg("name")
    if name == 0 {
        eprint("usage: name:<name>\n")
        return 1
    }
    print("Hello, ")
    print(name)
    newline()
    return 0
}
```

```bash
uncle run hello with args:"name:Thomas"
```

All functions behave the same on both targets (`x86_64-linux-elf` and `vm`); the system calls they
use (`read`, `write`, `open`, `close`, `clock_gettime`, `getrandom`) are emulated in the meta-VM.
Tests: `crates/uncle/tests/b1_lib.rs` in the erkin-bootstrap repository.

## memmodel

`use memmodel` gives `MemModel { alloc: fn(u64) -> *u8, grow: fn(*u8, u64, u64) -> *u8, free: fn(*u8) -> u64 }` and
`mem_use_model(m)`. `list`, `buf` and `map` allocate through the active record (`mem_model_alloc`/`mem_model_grow`);
with none selected they call `mem_alloc`/`mem_grow` as before. `mem_region_model()` and `mem_manual_model()` return
ready records (`free` of the region one does nothing); `mem_use_model(0)` restores the default. It is a separate module
so that a program using only `mem` stays byte for byte the same.
