# Frequently Asked Questions

## Is Quarry really completely free and open source?
Yes. Quarry is dual-licensed under **MIT OR Apache-2.0**. Every feature is included in source builds and official releases free of charge—there are no paid tiers, no license keys, no paywalled features, and no Contributor License Agreement (CLA).

## Does Quarry collect telemetry or connect to the internet?
No. Quarry runs 100% locally with zero telemetry and zero network calls. Release dependency trees across four build targets, linked binaries, and live offline socket audits verify zero HTTP/TLS/network transport dependencies.

## Which platforms does Quarry support?
Quarry's GPUI desktop app and CLI run natively on **macOS (Apple Silicon)** and **Linux (including Omarchy / Hyprland native Wayland, `x86_64` and `arm64`)**. Prebuilt Developer ID signed/notarized macOS `.dmg`/`.zip` releases and Linux tarballs are published on [GitHub Releases](https://github.com/danchamorro/quarry/releases), and both platforms can also be built from source (`./scripts/macos-app.sh install` or `./scripts/linux-app.sh install`). Intel macOS builds and additional Linux packages are tracked toward `v1.0`.

## How does Quarry open 10–50 GB (or multi-terabyte) files without crashing?
Quarry never loads an entire file into RAM. It uses parallel positional `pread`/`seek_read` I/O (intentionally avoiding `mmap` on user source files so external truncation never triggers `SIGBUS`), 64-byte SIMD structural indexing, bounded checkpoint budgets, an adaptive 300 MB in-RAM fast path with automatic bounded out-of-core disk spilling, and **Open Section…** for terabyte-scale byte slices.

## What is the persistent sidecar index cache? Does it store my data?
No. Quarry's optional local sidecar index cache stores **only** structural row/byte offsets, file identity, and content hashes under owner-only permissions (`0700`/`0600`) with keyed opaque filenames—never filenames, headers, or cell values. You can clear it anytime under **File → Temporary Storage…**.

## What happened to `apps/quarry-egui`?
Quarry adopted GPUI (`apps/quarry-gpui`, [ADR 0013](https://github.com/danchamorro/quarry/blob/main/docs/adr/0013-adopt-gpui-desktop-frontend.md)) as its production desktop frontend for macOS and Linux/Omarchy. Once GPUI reached cutover verification, `apps/quarry-egui` was retired from the workspace.

## Does Quarry support `.csv.gz` or other compressed formats?
Quarry opens `.csv.gz` (gzip) files read-only by streaming a private decompressed copy into your configured temporary storage folder, then lets you save an uncompressed editable copy with **Save As…**. Zstandard (`.csv.zst`) support is planned on the v1.0 roadmap.
