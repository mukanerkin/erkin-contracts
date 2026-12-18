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

## `math`, `fmt_f64`, `mt19937` — floating point (B4)

Three libraries for the `f64` type of the `types` contract (core: float literals, `fadd fsub fmul fdiv fsqrt flt fle
feq itof ftoi`). Each is its own file, so a program that does not `use` it is byte for byte the same binary. Same
contracts as above (`types, while, for`); all of them give the same bits on `x86_64-linux-elf` and `vm`. Tests:
`crates/uncle/tests/b4_libs.rs` in the erkin-lang repository (expected values from CPython and glibc, each with the
command that produced it).

### `math` — pure Erkin, no libm, no x87

The fdlibm algorithms (Sun, 1993) written with the `f64` type. Accuracy is measured against glibc on thousands of
points per function (random, near multiples of pi/2, subnormals, the whole exp range); "within 1 ulp" is asserted in
the tests.

| Function | Meaning | Accuracy |
|---|---|---|
| `PI` | 3.141592653589793 | exact (the double nearest pi) |
| `sqrt(x: f64) -> f64` | `fsqrt`; negative gives NaN | correctly rounded |
| `f64_abs(x)` | absolute value, sign bit cleared (works on NaN) | exact |
| `floor(x)` `ceil(x)` `trunc(x)` | to an integer; `-0.0` kept for `trunc(-0.5)` `ceil(-0.5)`; inf, NaN, ≥ 2^52 unchanged | exact |
| `fmod(x, y)` | C `fmod`: remainder with the sign of `x`; `fmod(x, 0)`, `fmod(inf, y)` NaN; `fmod(x, inf) = x` | exact |
| `sin(x)` `cos(x)` `tan(x)` | radians; NaN for \|x\| ≥ 2^20·pi/2 (≈ 1.65e6), inf and NaN | < 1 ulp (0 or 1 ulp from glibc in the sweeps) |
| `atan(x)` `atan2(y, x)` | all four quadrants, signed zeros and infinities as in C | < 1 ulp |
| `exp(x)` | `exp(710) = inf`, `exp(-746) = 0`, subnormal results correctly scaled | < 1 ulp |
| `log(x)` | `log(0) = -inf`, `log(x < 0)` NaN, subnormals | < 1 ulp |
| `tanh(x)` | ±1 for \|x\| ≥ 22; through an internal `expm1`, so no cancellation near 0 | < 1 ulp (bit-equal to glibc in the sweep) |
| `pow_int(x: f64, n: i64)` | xⁿ by repeated squaring; `n < 0` is `1 / x^|n|` (so `2^-1074` is 0: the power overflows first); `n = 0` is 1 | exact when every product is exact (`pow_int(x, 2) == x * x`); else about log2 \|n\| ulp |
| `f64_to_bits(x: f64) -> u64`, `f64_from_bits(w: u64) -> f64` | the IEEE bits of a double and back | exact |

Argument reduction for `sin cos tan` is Cody-Waite in three parts of pi/2 (good to 151 bits), exact up to
\|x\| < 2^20·pi/2; beyond that a Payne-Hanek reduction would be needed and the answer is NaN rather than a
wrong number. Names have no namespace: a project that `use`s `math` cannot define `sin`, `log`, `floor`... itself.

### `fmt_f64` — fixed-point text, exact (`use fmt_f64`)

| Function | Meaning |
|---|---|
| `f64_to_fixed(x: f64, digits: u64, buf: *u8) -> u64` | like C `printf("%.*f", digits, x)` and Python `format(x, ".Nf")`; buf ≥ digits + 330 |
| `f64_to_fixed_plus(x, digits, buf) -> u64` | the `+` flag, `%+.*f`: `+0.500`, `-0.500`, `+inf`, `+nan` |
| `f64_pad_left(buf: *u8, n: u64, width: u64) -> u64` | right-aligns the n bytes of text in `buf` to `width` with spaces, in place; a longer text is left alone; returns the new length; buf ≥ max(n, width) + 1 |
| `f64_fmt(x, digits, width, plus, buf) -> u64` | `%[+]W.Nf`: `plus = 1` for the flag, `width = 0` for none |

The result is NUL-terminated and the return value is its length without the NUL. The conversion is **exact**: the
binary value is expanded to decimal digits in a base-10⁹ big number and rounded to `digits` places with ties to
even on the exact digits, so `0.125` with 2 places is `0.12` and `2.675` is `2.67`. Also exactly as C and Python:
`-0.00` for a negative number that rounds to zero, `inf`, `-inf`, no decimal point when `digits = 0`, 1e21 and
1.7976931348623157e308 written in full. `nan` is printed without a sign (Python's behaviour; glibc would print `-nan`
for a NaN whose sign bit is set, such as `0.0 / 0.0` on x86). No `f64` arithmetic is involved.

### `mt19937` — CPython's random numbers (`use mt19937`)

| Function | Meaning |
|---|---|
| `struct Mt` | the generator (a 624-word state and an index; about 2.5 KiB) |
| `mt_seed_u32(m: *Mt, seed: u32) -> u64` | `random.seed(seed)` for 0 ≤ seed < 2³²: `init_by_array` with the one-word key `[seed]` (CPython does this for every int, 0 included); returns 0 |
| `mt_random(m: *Mt) -> f64` | `random.random()`: two 32-bit outputs, `(a >> 5) * 2^26 + (b >> 6)` over 2^53 |
| `mt_uniform(m: *Mt, a: f64, b: f64) -> f64` | `random.uniform(a, b)` = `a + (b - a) * random()` |
| `mt_next32(m: *Mt) -> u64` | the raw 32-bit output (`getrandbits(32)`) |

`random.seed(42); random.random()` gives 0.6394267984578837 here too, and so do the next values, across the refill of
the state at the 625th output. `lib/rand` (xorshift) is unchanged.

## `decimal` — exact money (`use io, text`; B4)

A `Dec` is an `i64` counting 1/10 000 of a unit (four decimal places): 12.5 is `125000`, the range is
−922337203685477.5808 … 922337203685477.5807. No `f64` is involved. Rounding is **half away from zero** (0.5 → 1,
−0.5 → −1, 1.005 at 2 places → 1.01) and happens once, on the exact result. Until user-defined operators exist (step 5)
money is written with calls: `dec_add(a, b)` instead of `a + b`. Scope: today four places and an `i64` range; a chosen scale (8 for satoshi, 18 for wei…) and a wider range (up to `u256`) come with generics in step 5, so the same `decimal` also serves blockchain work, with today's form as the default.

| Function | Meaning |
|---|---|
| `dec_parse(s: *u8, n: u64, out: *i64) -> u64` | reads the first `n` bytes as `[-]digits[.digits]` (at most 4 decimals); 0 and `out[0]` set, or an error code and `out` untouched: **1** no digits (empty, `-`), **2** malformed (`1,5`, `.5`, `1.`, `+5`, spaces, `1e3`, a second point), **3** more than 4 decimals (`1.23456`), **4** out of range |
| `dec_to_str(d: i64, places: u64, buf: *u8) -> u64` | text with `places` (0..4) decimals, rounded half away from zero: `-12.50`, `0.3000`, `7` (no point at 0). A value that rounds to zero has no sign (`0.00`, never `-0.00`). Length without the NUL; buf ≥ 24 |
| `dec_add(a, b)`, `dec_sub(a, b)` `-> i64` | exact; overflow stops the program |
| `dec_mul(a, b) -> i64` | `a * b / 10000`: 128-bit product, rounded once |
| `dec_div(a, b) -> i64` | `a * 10000 / b`: exact quotient, rounded once; `b = 0` stops the program |
| `dec_cmp(a, b) -> i64` | −1, 0 or 1 |
| `dec_round(d: i64, places: u64) -> i64` | `d` rounded to `places` (0..4) decimals; still a `Dec` (12.3456 at 2 places is 12.3500); overflow if rounding up leaves the range |

Stopping means `decimal error: <op> overflow` (`add sub mul div round`) or `decimal error: div division by zero` on
stderr and exit 134, on both targets. A `places` above 4 is a program bug and stops the same way
(`decimal error: round places out of range`, `decimal error: to_str places out of range`). `dec_parse` only returns a
code, because its input comes from outside. Example: `dec_to_str(dec_mul(price, rate), 2, &buf)` for `2.50 × 0.18`
prints `0.45`. Tests: `crates/uncle/tests/b4_decimal.rs` (expected values from Python's `decimal`, `ROUND_HALF_UP`).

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
