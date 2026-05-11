# statecraft-cli

Linux binary releases for the [Statecraft](https://statecraftapp.com) CLI.

This repo hosts the prebuilt Linux binary used by CI workflows. macOS users get the same CLI bundled inside the Statecraft desktop tray app.

## Install

```bash
curl -fSL \
  "https://github.com/statecraftapp/statecraft-cli/releases/latest/download/statecraft-linux-x86_64.tar.gz" \
  | tar -xzC /usr/local/bin
chmod +x /usr/local/bin/statecraft
```

## Usage

This binary is intended for non-interactive CI use — primarily `statecraft publish`, which rebuilds a registered `kind: local` design system and rotates its bundle on Statecraft.

- **CI publish guide** — https://statecraftapp.com/docs/publish-from-ci  
  Walks through the GitHub Actions snippet, `STATECRAFT_TOKEN` setup, and the install-config flags (`--install-cwd`, `--skip-install`, etc.) for monorepos.
- **Full command reference** — `statecraft --help` (and `statecraft <verb> --help`) is the source of truth for flags and verbs.
- **Token management** — mint and revoke `STATECRAFT_TOKEN` values from your workspace settings page at `/w/<workspace>/settings`. Tokens are shown once at mint time; the server only stores a SHA-256.

First-time registration of a design system (the interactive `statecraft import` flow) is not part of the CI path — run it once from a developer machine or via the macOS tray app. After that, CI publishes rotate the bundle for everyone.
