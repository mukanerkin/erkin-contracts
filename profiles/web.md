# Profile `web`

## What it is for

Programs that run for a while and handle requests: servers, tools, anything where memory comes and goes
in waves. `profile = web` gives such a project a sensible default in one line.

## What it brings

- The `region` memory model: `region { … }` takes every `mem_alloc` inside it from one arena and
  releases all of it at the end of the block (or at any `return` inside it). One region per request is
  the intended shape.
- The `types`, `while` and `for` contracts.
- The library: `use mem` (the allocator itself), and `use buf`, `use list`, `use map` for the containers,
  which take their memory from the active region.

## What it forbids

Nothing. (Allocating outside a region halts with exit code 134 and a named message, unless you add the
`alloc` contract.)

## Example

`src/config.erkin`:

```erkin
layer = sys
profile = web
```

`src/app.erkin`:

```erkin
@sys
use io, text, buf, mem

fn handle(name: *u8) -> u64 {
    region {
        let b: *Buf = buf_new()
        buf_append(b, "hello, ", 7)
        buf_append(b, name, str_len(name))
        print(buf_text(b))
        return 0
    }
    return 1
}
```
