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
