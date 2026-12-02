# Homebrew tap for Kajo

[Kajo](https://github.com/yairfalse/kajo) is a terminal workbench for macOS
and Linux: your shell first, with native instruments beside it.

```sh
brew tap yairfalse/kajo
brew trust yairfalse/kajo
brew install --cask kajo
```

Homebrew loads a cask from a tap outside its own only once you trust the tap.

The cask installs `Kajo.app` and puts `kajo`, `kajo-git` and `kajo-workflow`
on your `PATH`. It needs macOS 14 or later on Apple silicon.

Kajo is not notarized yet. The first time macOS blocks it, choose **Open
Anyway** in System Settings > Privacy & Security, or run:

```sh
xattr -dr com.apple.quarantine /Applications/Kajo.app
```

The cask is made from `packaging/homebrew/kajo.rb` in the Kajo repository.
