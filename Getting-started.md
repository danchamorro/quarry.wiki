# Getting started

1. Pick a release tag and download the archive for your operating system and CPU together with its checksum file. [GitHub Releases](https://github.com/danchamorro/quarry/releases)
2. On Apple Silicon macOS, verify the DMG or ZIP and move **Quarry** into **Applications**. On Linux, verify the x86_64 or arm64 tarball, extract it, and run its `./install.sh`. [Installation instructions](https://github.com/danchamorro/quarry/blob/main/README.md#download--install) · [Linux & Omarchy guide](https://github.com/danchamorro/quarry/blob/main/docs/LINUX_AND_OMARCHY.md)
3. Choose **File → Open…** and select a small CSV. If the columns look wrong, open **Format**, correct the delimiter or header setting, and choose **Reopen**.
4. Double-click a cell, change the value, and choose **Apply edit**. Use **File → Save As…** with a new name. Reopen that copy to check the result.

The Linux archive also installs the `quarry` CLI. To build the desktop application or CLI from a checkout, follow the [source build instructions](https://github.com/danchamorro/quarry/blob/main/README.md#build-from-source).
