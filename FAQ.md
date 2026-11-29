# Frequently asked questions

## Which package do I need?

Use the macOS arm64 archive for an Apple Silicon Mac. On Linux, use the x86_64 tarball for an x86-64 system or the arm64 tarball for an aarch64 system. Each tag lists the packages actually published for that version. [Downloads](https://github.com/danchamorro/quarry/releases)

## Does Quarry send my data anywhere?

Quarry processes files locally and collects no telemetry. Its optional structural index cache stores offsets, file identity, and hashes so an unchanged file can reopen faster. You can clear the cache under **File → Temporary Storage…**. [Storage and cache settings](https://github.com/danchamorro/quarry/blob/main/docs/USER_GUIDE.md#temporary-storage-index-cache-and-free-space)

## How do I work with a file larger than RAM?

Opening a file reads a bounded first viewport and indexes the rest in the background. For a narrow byte range, use **Open Section…**. For a full-file transform such as sorting, choose a scratch volume with enough free space. The [benchmark reports](https://github.com/danchamorro/quarry/tree/main/docs/benchmarks) list measured workloads and their memory and disk use.

## Can I edit a gzip-compressed CSV?

Open the gzip file to preview it. For full-file operations, decompress into temporary storage when prompted. Choose **Save As…** to create an uncompressed editable copy. [Compressed files](https://github.com/danchamorro/quarry/blob/main/docs/USER_GUIDE.md#open-compressed-files)

## What license does Quarry use?

Quarry is free and dual-licensed under MIT or Apache-2.0. Contributions use the same terms. [Licenses and third-party notices](https://github.com/danchamorro/quarry/blob/main/README.md#license)
