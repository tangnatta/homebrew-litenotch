# Homebrew tap for LiteNotch

[LiteNotch](https://github.com/tangnatta/LiteNotch) turns the MacBook notch
into a small control centre. This repository holds only its Homebrew casks.

## Before you start (once)

Homebrew 7 and later loads casks from another person's tap only after you
trust it:

```sh
brew trust tangnatta/litenotch
```

## Pick a channel

| Channel | What you get | Cask |
|---|---|---|
| **Stable** | Tested releases | `litenotch` |
| **Beta** | New features first, may have rough edges | `litenotch@beta` |

Install one channel only: both are the same app.

## Stable

Install:

```sh
brew install --cask tangnatta/litenotch/litenotch && open -a LiteNotch
```

Update:

```sh
brew update && brew upgrade --cask litenotch && open -a LiteNotch
```

Uninstall (add `--zap` to also delete settings and history):

```sh
brew uninstall --cask litenotch
```

## Beta

Install:

```sh
brew install --cask tangnatta/litenotch/litenotch@beta && open -a LiteNotch
```

Update:

```sh
brew update && brew upgrade --cask litenotch@beta && open -a LiteNotch
```

Uninstall (add `--zap` to also delete settings and history):

```sh
brew uninstall --cask litenotch@beta
```

## Switching channels

`brew upgrade` never moves you between channels. Uninstall the one you have,
then install the other; your settings are kept.

```sh
# stable → beta
brew uninstall --cask litenotch && brew install --cask tangnatta/litenotch/litenotch@beta && open -a LiteNotch

# beta → stable
brew uninstall --cask litenotch@beta && brew install --cask tangnatta/litenotch/litenotch && open -a LiteNotch
```

## What the cask does

- Does not open LiteNotch: Homebrew can't start apps from a cask. An
  upgrade quits it, so the update commands above end with
  `open -a LiteNotch`.
- Removes macOS's "downloaded from the internet" flag, because the app isn't
  notarized by Apple yet. To check the download yourself, compare
  `shasum -a 256` of the zip with the `.sha256` file on the
  [release page](https://github.com/tangnatta/LiteNotch/releases).

## For maintainers

Each LiteNotch release updates `version` and `sha256` here automatically
(stable releases in `Casks/litenotch.rb`, `-beta` ones in
`Casks/litenotch@beta.rb`). Edit everything else by hand.

Problems: [LiteNotch issues](https://github.com/tangnatta/LiteNotch/issues).
