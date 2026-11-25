# Getting Started

Quarry pins its Rust toolchain in `rust-toolchain.toml` (currently **Rust `1.100.0`**). Install `rustup` first if you do not have it.

## macOS (Current GPUI App from Source)

Build, package, install into `/Applications/Quarry.app`, and verify:

```bash
git clone https://github.com/danchamorro/quarry.git
cd quarry
./scripts/macos-app.sh install
./scripts/macos-app.sh verify
open /Applications/Quarry.app
```

See the [macOS Packaging Guide](https://github.com/danchamorro/quarry/blob/main/docs/MACOS_PACKAGING.md) for ad-hoc vs. Developer ID signing and `./scripts/macos-app.sh rollback`.

## Linux & Omarchy (Current GPUI App from Source)

Install Wayland, Vulkan, XKB, and font libraries (see the [Linux & Omarchy Guide](https://github.com/danchamorro/quarry/blob/main/docs/LINUX_AND_OMARCHY.md) for Arch/Omarchy and Ubuntu/Debian `pacman`/`apt` commands), then build and run:

```bash
git clone https://github.com/danchamorro/quarry.git
cd quarry
cargo build --release -p quarry-gpui --locked
./target/release/quarry-gpui /path/to/file.csv
```

On Omarchy, choose **View → Theme → Omarchy** to sync automatically with your active Omarchy theme.

## Prebuilt macOS Beta Snapshot (`v0.1.0-beta.3`)

An earlier signed and notarized Apple Silicon macOS ZIP is available on [GitHub Releases (`v0.1.0-beta.3`)](https://github.com/danchamorro/quarry/releases/tag/v0.1.0-beta.3). Note that `v0.1.0-beta.3` is an earlier macOS-only pre-GPUI (`egui`) snapshot; current `main` uses the GPU-accelerated GPUI app for both macOS and Linux/Omarchy, and updated cross-platform release packages are planned for v1.0.

## Headless CLI (`quarry-cli`)

```bash
cargo build --release -p quarry-cli --locked
./target/release/quarry --help
```

## First Safe Edit

1. Open a file with **File → Open…** (`Cmd+O` on macOS, `Ctrl+O` on Linux).
2. Double-click any cell (or press `Enter` / `F2`), edit the value, and press `Enter`.
3. Choose **File → Save As…** to write a new copy without touching your original file.
