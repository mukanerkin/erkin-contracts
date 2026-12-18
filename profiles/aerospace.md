# Profile `aerospace`

## What it is for

Programs that must never allocate at run time: flight and control software, firmware, anything whose
memory use has to be known when it is built. `profile = aerospace` makes "no heap" a build-time rule.

## What it brings

- The `dbc` contract: design by contract (`pre`, `post`, `assert`, `invariant`). Static typing and the loops are
  core features of uncle (always on); `dbc` runs before `types` on purpose: it rewrites the function before
  `types` checks it.

## What it forbids

The capability `heap`. A contract that `provides [heap]` (`region`, `alloc`, anything of yours that
allocates) is rejected with E0074, naming the profile, the contract and the capability, even when it
arrives through another contract's `uses` or `extends`. Memory comes from `static` buffers and
locals only.

## Keys a profile file may use

`profile <name> { … }` takes any of these, each at most once; `target`, `layer` and `memory` are defaults that
`config.erkin` (and `with`) override.

| Key | Meaning |
|---|---|
| `contracts [a, b]` | contracts the project gets, before its own `contracts` list |
| `forbid [heap]` | capabilities no contract in the project may provide; nothing can override this (E0074) |
| `target <name>` | default target: `x86_64-linux-elf` or `vm` |
| `layer <name>` | default layer: `metal`, `sys`, `app`, `script` |
| `memory <name>` | memory model: `region` or `alloc` (the same as listing that contract) |
| `rules []` | rule sets; only the empty list is accepted for now (E0088) |

This profile is embedded in `uncle`: it works with no profile file anywhere, and a `src/profiles/aerospace.erkin` in your
project shadows it.

## Example

`src/config.erkin`:

```erkin
layer = sys
profile = aerospace
```

Adding `contracts = [region]` to that config fails to build:

```text
error[E0074]: … `aerospace` … `region` … `heap` …
```
