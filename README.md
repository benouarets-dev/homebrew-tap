# benouarets-dev Homebrew tap

Homebrew formulae of [opngw](https://opngw.com).

```sh
brew install benouarets-dev/tap/opngw
```

or `brew tap benouarets-dev/tap` once, then `brew install opngw`. Update with `brew upgrade opngw`.

| Formula | What | Source |
|---|---|---|
| `opngw` | The opngw command line tool; also links `docker-credential-opngw` (the docker CLI's credential helper for opngw registries) | [opngw-cli](https://github.com/benouarets-dev/opngw-cli) |

`Formula/opngw.rb` is written by the release workflow of opngw-cli (`.github/workflows/release.yml`,
from `packaging/homebrew/opngw.rb` there) for every final release; do not edit it here. Until the
first release it holds the template with its placeholders.

## License

[AGPL-3.0-only](LICENSE), like opngw.
