# Homebrew tap for Kajo

[Kajo](https://github.com/yairfalse/kajo) is a terminal workbench for macOS
and Linux: your shell first, with native instruments beside it.

```sh
brew install --cask yairfalse/kajo/kajo
```

If Homebrew refuses the untrusted tap, `brew trust --cask yairfalse/kajo/kajo`
trusts Kajo's cask alone, not the whole tap; then install again.

The cask installs `Kajo.app` and puts `kajo`, `kajo-git` and `kajo-workflow`
on your `PATH`. It needs macOS 14 or later on Apple silicon.

To upgrade an existing install, finish your shell work and quit Kajo first.
Then run:

```sh
brew upgrade --cask yairfalse/kajo/kajo
brew list --cask --versions kajo
```

If `kajo --version` differs from the Homebrew version, use `type -a kajo`
to check whether a local build comes first on your `PATH`.

Kajo is not notarized yet, so macOS blocks the app and its `kajo` commands
the first time. Clear the download flag on both:

```sh
xattr -dr com.apple.quarantine "/Applications/Kajo.app" "$(brew --prefix)/Caskroom/kajo"
```

If you install apps elsewhere with `--appdir`, use that folder instead of
`/Applications`. Or choose **Open Anyway** in System Settings > Privacy &
Security when macOS asks. Never choose **Move to Trash**: it deletes the
command.

The cask is made from `packaging/homebrew/kajo.rb` in the Kajo repository.
Before updating it, download the **published** Mac archive from the
[release page](https://github.com/yairfalse/kajo/releases), verify it against
`SHA256SUMS`, and run `packaging/cask.sh` on that download. A local build
alone does not establish that Homebrew can fetch the named archive.
