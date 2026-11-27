# Common Workflows

For full step-by-step details, see the [User Guide](https://github.com/danchamorro/quarry/blob/main/docs/USER_GUIDE.md).

## 1. Themes & Multi-Window Workspaces
- Switch between **System**, **Light**, **Dark**, and **Omarchy** under **View → Theme**.
- Open up to **200 tabs** across multiple windows (**Window → New Window**, **Window → Move Tab to New Window**). Clean idle tabs become dormant automatically so RAM and open file descriptors (`< 128`) stay bounded.

## 2. Inspecting & Slicing Multi-GB / Multi-TB Files
- **Pause / Resume Indexing:** Use **Data → Pause / Resume Indexing** (or the status-bar control) while browsing or editing already-indexed rows. Monitor live memory (`phys_footprint` / `VmRSS`) and free disk space in the bottom-right **Live Resource HUD**.
- **Open Section… (`Cmd+Shift+O` / `Ctrl+Shift+O`):** Open a bounded byte range (`Bytes`–`TiB`, verified on a 20 TiB sparse file) with outward line-boundary snapping.
  - `Speculative` sections support browsing, filtering, bookmarking, editing, and **Save As…** (Save Section As New File).
  - Run **Data → Verify Section Boundary** to upgrade a section to `Verified`, unlocking in-place **Guarded Section Splice-Save** (APFS CoW / Linux `FICLONE` with streaming fallback).

## 3. Session Row Bookmarks
- Press `Cmd+B` / `Ctrl+B` or right-click a row number in the `#` gutter to toggle a bookmark.
- Jump with `Cmd+]` / `Cmd+[` (`Ctrl+]` / `Ctrl+[` on Linux) or open the toolbar **Bookmarks** popover (**View → Bookmarks…**).
- Up to 10,000 session-only bookmarks per document; they survive edits, inserts/deletes, filters, and tab dormancy without modifying file bytes.

## 4. Reading Ergonomics & Live Watch Mode
- **Adaptive Word Wrap (`Option+Z` / `Alt+Z`, **View → Word Wrap**):** Toggle two-line cell wrapping with a persisted auto-disable file-size threshold (default `300 MB`, configurable under **File → Temporary Storage…**).
- **Live Watch Mode (`Cmd+Shift+L` / `Ctrl+Shift+L`, **Data → Live Watch**):** Opt-in append-only tailing using native `kqueue` (macOS), `inotify` (Linux), or bounded polling on network volumes, with provisional tail handling, scroll-preserving follow, incremental updates for active filters, and rotation/truncation recovery.

## 5. Filtering, Regex & Exporting Matches
- Open **Filters** (**View → Filters…**) to combine text rules (`Contains`, `Equals`, `Does not equal`) and exact arbitrary-precision decimal numeric rules (`>`, `>=`, `<`, `<=`, `Between`).
- Export matching rows cleanly to a new file with **File → Export Filtered…**.
- In the headless CLI (`quarry-cli`), use `--regex` / `--operator regex` for bounded opt-in regular expressions and `--where EXPR` on `quarry filter` / `quarry export` for concise multi-column filter expressions.

## 6. Sorting, Duplicates & Column Cleanup
- **Data → Sort Rows…** (or toolbar **Sort**): Stable 1–16 column sort supporting Text, exact Number, Natural, Date / Time, Reverse Rows, and Shuffle Rows (plus Character count and Word count in `quarry-cli`).
- **Data → Find & Remove Duplicates…** (or toolbar **Duplicates**): Compare selected columns or whole rows, review exact extra-row counts first, and keep the first occurrence in current row order.
- **Data → Clean Selected Columns…** (or toolbar **Clean**): Trim whitespace, collapse repeated spaces, Uppercase, Lowercase, or Fill empty cells.
- **Data → Split / Combine / Move / Insert / Delete:** All structural edits materialize safely into private working copies with Undo/Redo and atomic Save.

## 7. Combine Files, Join Files & Recovery
- **File → Combine Files…:** Stream multiple schema-matching CSVs into a single new file.
- **File → Join Files…:** Inner, Left, Right, and Full joins with compound keys, optional preview, and partitioned multi-threaded hash-join (with sort-merge skew fallback).
- **File → Inspect File & Recovery…:** Locate malformed records or encoding errors and write a clean recovery copy without touching the source file.
