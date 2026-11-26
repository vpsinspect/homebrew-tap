# homebrew-tap

Reserved namespace for official Homebrew formulas for this organization (**Phase 2+**).

Planned install path:

```bash
brew install vpsinspect/tap/vpsinspect
```

`brew` maps `org/tap/formula` to the repository `org/homebrew-tap`, file `Formula/<formula>.rb`.
This repository is the tap for the `vpsinspect` organization. The `securemyvps` organization has its own tap at
[`securemyvps/homebrew-tap`](https://github.com/securemyvps/homebrew-tap).

## Status

No formulas are published yet. When formulas land, each release of the main binary repos will update them here.

Formulas will install the `linux_amd64` / `linux_arm64` release binaries, and only where they can run
(Homebrew on macOS cannot run these Linux-only tools).

Track releases at the main project repositories:

- [`vpsinspect/vpsinspect`](https://github.com/vpsinspect/vpsinspect)
- [`securemyvps/securemyvps`](https://github.com/securemyvps/securemyvps)
