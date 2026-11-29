# Common workflows

| Task | Where to start |
|---|---|
| Inspect part of a large file | Choose **File → Open Section…** and enter the byte range. Check the boundary status before exporting or saving edits. [Section windows](https://github.com/danchamorro/quarry/blob/main/docs/USER_GUIDE.md#open-a-section-of-a-huge-file) |
| Keep track of rows | Select a row and press **Cmd+B** on macOS or **Ctrl+B** on Linux. The Bookmarks popover lists the marked rows. [Bookmarks](https://github.com/danchamorro/quarry/blob/main/docs/USER_GUIDE.md#bookmark-rows-for-quick-navigation) |
| Read a growing file | Choose **Data → Live Watch** to follow appended records. [Live Watch](https://github.com/danchamorro/quarry/blob/main/docs/USER_GUIDE.md#watch-a-growing-file-with-live-watch-mode) |
| Export matching rows | Apply rules under **Filters**, then choose **File → Export Filtered…**. [Filter rules](https://github.com/danchamorro/quarry/blob/main/docs/USER_GUIDE.md#filter-rows) |
| Put data from several files together | **Combine Files…** appends rows with matching schemas. **Join Files…** matches rows by key. [Combine](https://github.com/danchamorro/quarry/blob/main/docs/USER_GUIDE.md#combine-files) · [Join](https://github.com/danchamorro/quarry/blob/main/docs/USER_GUIDE.md#join-files) |
| Review and remove duplicates | Choose **Data → Find & Remove Duplicates…**, pick the comparison columns, and review the count before removal. [Duplicate removal](https://github.com/danchamorro/quarry/blob/main/docs/USER_GUIDE.md#find-and-remove-duplicates) |
| Recover readable records from a damaged file | Choose **File → Inspect File & Recovery…** and review which records can be omitted from a new copy. [Recovery copies](https://github.com/danchamorro/quarry/blob/main/docs/USER_GUIDE.md#inspecting-file-issues-and-creating-recovery-copies) |

On `main`, **/** in the grid opens the Query Bar, **Cmd/Ctrl+K** opens the Command Palette, and **Edit → Copy As** copies a visible selection in several formats. These features landed after v0.2.0-beta.3. Check the notes for your installed tag. [User guide](https://github.com/danchamorro/quarry/blob/main/docs/USER_GUIDE.md) · [Releases](https://github.com/danchamorro/quarry/releases)
