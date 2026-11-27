# Getting Started

## Prebuilt Releases (macOS & Linux / Omarchy)

Prebuilt archives for **macOS (Apple Silicon)** and **Linux / Omarchy (`x86_64` and `arm64`)** are published on [GitHub Releases](https://github.com/danchamorro/quarry/releases) (latest: **[v0.2.0-beta.3](https://github.com/danchamorro/quarry/releases/tag/v0.2.0-beta.3)**)—no Rust toolchain required.

### macOS (Apple Silicon)

1. Download **`Quarry-v0.2.0-beta.3-macos-arm64.dmg`** (or `.zip`) from [GitHub Releases](https://github.com/danchamorro/quarry/releases/tag/v0.2.0-beta.3).
2. Open the `.dmg` and drag **Quarry** into **Applications** (official releases are Developer ID signed, Apple-notarized, and stapled).
3. Launch **Quarry** from **Applications**.

### Linux & Omarchy (`x86_64` & `arm64`)

1. Download **`Quarry-v0.2.0-beta.3-linux-x86_64.tar.gz`** or **`Quarry-v0.2.0-beta.3-linux-arm64.tar.gz`** and its matching `SHA256SUMS-linux-*.txt` from [GitHub Releases](https://github.com/danchamorro/quarry/releases/tag/v0.2.0-beta.3).
2. Verify, extract, and run `./install.sh` (installs `quarry-gpui`, `quarry` CLI, XDG `.desktop` entry, icon, and notices into `~/.local` with no `sudo` required).
3. On Omarchy, choose **View → Theme → Omarchy** to sync live with your active theme.

---

## Build from Source

Quarry pins its Rust toolchain in `rust-toolchain.toml` (currently **Rust `1.100.0`**). Install `rustup` first if you do not have it.

### macOS (from Source)

Build, package, install into `/Applications/Quarry.app`, and verify:

```bash
git clone https://github.com/danchamorro/quarry.git
cd quarry
./scripts/macos-app.sh install
./scripts/macos-app.sh verify
open /Applications/Quarry.app
```

See the [macOS Packaging Guide](https://github.com/danchamorro/quarry/blob/main/docs/MACOS_PACKAGING.md) for ad-hoc vs. Developer ID signing and `./scripts/macos-app.sh rollback`.

### Linux & Omarchy (from Source)

Install Wayland, Vulkan, XKB, and font libraries (see the [Linux & Omarchy Guide](https://github.com/danchamorro/quarry/blob/main/docs/LINUX_AND_OMARCHY.md) for Arch/Omarchy and Ubuntu/Debian `pacman`/`apt` commands), then build and install into `~/.local`:

```bash
git clone https://github.com/danchamorro/quarry.git
cd quarry
./scripts/linux-app.sh install
```

### Headless CLI (`quarry-cli`)

The prebuilt Linux bundle installs `quarry` automatically into `~/.local/bin/quarry`. To build it directly from source on macOS or Linux:

```bash
cargo build --release -p quarry-cli --locked
./target/release/quarry --help
```

---

## First Safe Edit

1. Open a file with **File → Open…** (`Cmd+O` on macOS, `Ctrl+O` on Linux).
2. Double-click any cell (or press `Enter` / `F2`), edit the value, and press `Enter`.
3. Choose **File → Save As…** to write a new copy without touching your original file.
