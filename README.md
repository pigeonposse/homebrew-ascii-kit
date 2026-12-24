# homebrew-ascii-kit

Homebrew tap for [ASCII Kit](https://github.com/pigeonposse/ascii-kit) — a modern toolkit and CLI for working with ASCII.

## Installation

```bash
brew tap pigeonposse/ascii-kit
brew install ascii-kit
```

Or in a single command:

```bash
brew install pigeonposse/ascii-kit/ascii-kit
```

Supported platforms:

- macOS arm64 (`ascii-kit-macos-arm64.zip`)
- macOS x64 (`ascii-kit-macos-x64.zip`)
- Linux arm64 (`ascii-kit-linux-arm64.zip`)
- Linux x64 (`ascii-kit-linux-x64.zip`)

The formula installs a standalone binary, so Node.js is not required.

## Usage

```bash
ascii-kit --help
ascii-kit qr "https://ascii-kit.pigeonposse.com" --small
ascii-kit tree ./src --pattern ascii --color
```

## Updating

```bash
brew update
brew upgrade ascii-kit
```

## How it works

`Formula/ascii-kit.rb` is generated automatically when a new binary release is
published in [pigeonposse/ascii-kit](https://github.com/pigeonposse/ascii-kit).
The **Update formula** workflow can also be triggered manually with a specific
version:

```bash
gh workflow run update-formula.yml -f version=0.0.6
```

The update workflow prefers the `ascii-kit-checksums.txt` asset published with
the release and falls back to downloading the archives and computing their
`sha256` if that file is not present.

## License

GPL-3.0
