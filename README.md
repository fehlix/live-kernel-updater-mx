# live-kernel-updater - staging builds

This branch holds signed test builds only (its own history, never merged).

- `debs/` the current build (signed upload set: .dsc, .tar.xz, .deb, .buildinfo, .changes)
- `archive/` previous builds

Source code: branch `main` (and the PR branches) of this repository.

Check and install:

```
gpg --verify live-kernel-updater_*_all.changes
dscverify live-kernel-updater_*.dsc
sudo apt install ./live-kernel-updater_*_all.deb
```
