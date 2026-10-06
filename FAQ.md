# Frequently asked questions

## Is Quarry free?

Yes. Quarry is free and open source under MIT OR Apache-2.0. All application features are available in source builds; official packages are free. See [project direction and licensing](https://github.com/danchamorro/quarry/blob/main/README.md#free-and-open-source).

## Which platforms are supported?

The packaged beta is for Apple Silicon on macOS. Read the [tester guide](https://github.com/danchamorro/quarry/blob/main/docs/BETA_TESTER_GUIDE.md#candidate-and-compatibility) for the target OS versions and validation limits. Linux desktop support is [planned work](https://github.com/danchamorro/quarry/issues/57); passing core/CLI tests does not establish desktop support. A full terminal editor is also [planned](https://github.com/danchamorro/quarry/issues/58).

## Does opening a file modify it?

Opening and browsing do not change the source. Edits and structural transformations remain unsaved until you choose Save. Use Save As to produce a separate file. Read the [save and discard rules](https://github.com/danchamorro/quarry/blob/main/docs/USER_GUIDE.md#save-save-as-and-discard), including conflict detection and cancellation.

## How large a file can Quarry handle?

Quarry is designed to keep working memory bounded and show initial rows before indexing finishes. The repository contains [12 GB and 50 GB validation evidence](https://github.com/danchamorro/quarry/blob/main/README.md#historical-performance-at-12-gb-and-50-gb). Results depend on file shape, hardware, free disk space, and operation; they are not a guarantee for every dataset. See the [benchmark archive](https://github.com/danchamorro/quarry/blob/main/docs/benchmarks/) and [temporary-storage guide](https://github.com/danchamorro/quarry/blob/main/docs/USER_GUIDE.md#temporary-storage-and-free-space).

## Where should I report a bug or propose a feature?

Search [existing issues](https://github.com/danchamorro/quarry/issues), then use [New issue](https://github.com/danchamorro/quarry/issues/new/choose). Include the build, steps, and a small synthetic example. Issues are public: do not upload production CSVs, personal data, credentials, or private logs. Maintainer responses are best effort.

## Why does a guide mention something missing from my beta?

The repository guide follows current source; published beta archives are snapshots. Check your release's notes and version. Newer source builds include **File → About & Feedback** to copy build details; older packages may not have that panel.
