# bidama-hikisuu

hikisuu (引数): arguments — a command line read by one declared spec: flags typed from their defaults, positionals, commands, every fault named in one `:usage` refusal (exit 64), help rendered from the spec, and shell completion answered by the program itself

hikisuu (引数): a blue bidama: arguments — a command line read by one declared spec

## Use

In a project's Bluefile:

```
source("bidama-hikisuu", "github:pleme-io/bidama-hikisuu", "bidamas")
```

Then run `blue lock .` and load it from a `.b` file:

```
use("hikisuu", ...)
```

## Develop

```
nix flake check
BLUE_PATH=bidamas blue test bidamas/hikisuu/hikisuu.b
```

`nix flake update blue` takes a new blue.

## History

Split from pleme-io/blue's `bidamas/hikisuu` with its history.
