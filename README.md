# tabular

Plain-text table rendering for [clank](https://github.com/dalurness/clank)
CLIs. Depends on [strx](https://github.com/dalurness/clank-strx) — so it
also serves as a live test of transitive dependency resolution.

```bash
clank pkg add github.com/dalurness/clank-tabular
```

```clank
use &tabular (render, kv)

main : () -> <io> () =
  print(kv([("lines", "13"), ("from", "10:00:01")]))
  print(render(["level", "count"], [["INFO", "6"], ["ERROR", "4"]]))
```

```
lines  13
from   10:00:01
level | count
------+------
INFO  | 6
ERROR | 4
```

## API

| Function | Signature | Notes |
|---|---|---|
| `render` | `([Str], [[Str]]) -> Str` | header row, separator, aligned columns |
| `kv` | `([(Str, Str)]) -> Str` | aligned key/value block |

Run the tests with `clank test src`.
"# clank-tabular" 
