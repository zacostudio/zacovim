# zacovim

zacovim (`zvim`) is a Neovim-compatible terminal text editor. Only prebuilt packages are published here; see [Releases](https://github.com/zacostudio/zacovim/releases).

## Install

### macOS (Apple silicon)

```bash
brew tap zacostudio/zacovim
brew install zacovim
```

### Rocky Linux 9 and 10 (x86_64, aarch64)

Download the rpm for your CPU from the [latest release](https://github.com/zacostudio/zacovim/releases/latest), then:

```bash
sudo dnf install ./zvim-*.rpm
```

### Debian 12, 13 and Ubuntu 22.04, 24.04 (amd64, arm64)

Download the deb for your CPU from the [latest release](https://github.com/zacostudio/zacovim/releases/latest), then:

```bash
sudo apt install ./zvim_*.deb
```

### Windows (64-bit)

Download `zvim-<version>-x86_64-windows-setup.exe` from the [latest release](https://github.com/zacostudio/zacovim/releases/latest) and run it. It installs for the current user and adds `zvim` to `PATH`. The program is not code-signed, so Windows may ask before it runs.

### Checking a download

Each release has a `SHA256SUMS` file:

```bash
sha256sum -c SHA256SUMS --ignore-missing
```

## Licences

zvim includes runtime files from Neovim. Their licences are in `LICENSE-neovim.txt` and `LICENSE-runtime.txt`, and inside every package.
