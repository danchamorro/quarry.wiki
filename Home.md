# Quarry

**Quarry** is a free, open-source (`MIT OR Apache-2.0`), GPU-accelerated desktop and CLI editor for multi-gigabyte CSV, TSV, and delimited text files on **macOS** and **Linux / Omarchy**.

Quarry opens, searches, filters, cleans, sorts, deduplicates, joins, splices, and edits files that are tens of gigabytes—or terabytes via bounded section windows—without loading the entire file into memory. It runs 100% locally with **zero telemetry and zero network calls**.

## What makes Quarry different

- **Native Rust + GPUI desktop app (`apps/quarry-gpui`):** Hardware-accelerated grid rendering on macOS and native Wayland/Hyprland on Linux & Omarchy (`xwayland: false`), with Light, WCAG AA Dark, System, and live **Omarchy** theme sync.
- **Parallel SIMD engine + persistent sidecar cache:** Parallel positional `pread`/`seek_read` I/O (never `mmap` on user source files), 64-byte NEON/AVX2 structural indexing (`25–29 GiB/s` warm cache on Apple M3 Max), and an optional owner-only persistent sidecar index cache that stores only offsets and hashes.
- **Scale & large-file control:** Up to **200 open tabs** across multiple windows in a single process (`< 128` open FDs via automatic dormancy), Pause/Resume Indexing, Live Resource HUD (`phys_footprint` / `VmRSS` and free disk), **Open Section…** (`Bytes`–`TiB`, verified on a 20 TiB sparse file), **Verify Section Boundary**, **Guarded Section Splice-Save**, **Session Row Bookmarks**, adaptive two-line **Word Wrap**, and opt-in append-only **Live Watch Mode**.
- **Bounded out-of-core transforms & querying:** Adaptive 300 MB in-RAM fast path with automatic bounded disk spilling, 1–16 column stable Sort (including Natural and Date/time), selected-column or whole-row Duplicates, Clean Selected Columns, Split/Combine/Move/Insert/Delete, Combine Files, 4-mode partitioned Hash-Join, `.csv.gz` support, opt-in bounded regex & `--where` CLI filter expressions, and Inspect File & Recovery.

## Wiki Pages

- [[Getting-started|Getting Started (macOS, Linux & Omarchy)]]
- [[Common-workflows|Common Workflows]]
- [[FAQ|Frequently Asked Questions]]
- [[Roadmap-and-contributing|Roadmap & Contributing]]

## Key Repository Docs

- [README & Screenshots](https://github.com/danchamorro/quarry/blob/main/README.md)
- [User Guide](https://github.com/danchamorro/quarry/blob/main/docs/USER_GUIDE.md)
- [Linux & Omarchy Guide](https://github.com/danchamorro/quarry/blob/main/docs/LINUX_AND_OMARCHY.md)
- [macOS Packaging Guide](https://github.com/danchamorro/quarry/blob/main/docs/MACOS_PACKAGING.md)
- [Architecture](https://github.com/danchamorro/quarry/blob/main/docs/ARCHITECTURE.md)
- [Roadmap](https://github.com/danchamorro/quarry/blob/main/docs/ROADMAP.md) & [v1.0 Claim Ledger](https://github.com/danchamorro/quarry/blob/main/docs/V1_CLAIM_LEDGER.md)
