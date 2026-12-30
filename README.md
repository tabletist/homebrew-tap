# Tabletist Homebrew tap

Build [Tabletist](https://tabletist.com/) from source on macOS or Linux with Homebrew’s Rust.

```bash
brew install tabletist/tap/tabletist
```

This installs the `tabletist` executable. Run `brew upgrade tabletist` to update it.

For the signed macOS app, install Homebrew’s official cask.

```bash
brew install --cask tabletist
```

A copy installed with this tap’s former cask moves to Homebrew’s cask on its
next `brew update` (`tap_migrations.json`).

## Maintaining the formula

The [release workflow](https://github.com/tabletist/tabletist/blob/main/.github/workflows/release.yml)
renders `Formula/tabletist.rb` on each stable release. Edit the
[formula template](https://github.com/tabletist/tabletist/blob/main/packaging/homebrew/tabletist-formula.rb.in)
in the Tabletist repository. The next release replaces edits made here.
