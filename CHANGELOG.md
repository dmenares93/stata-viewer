# Changelog

## 0.2.0

### Large dataset support

- Fixed datasets larger than ~1 GB hanging forever on the "Loading dataset…"
  screen. The file is now read with Node `fs` instead of
  `vscode.workspace.fs.readFile` (which marshals the whole file through the
  extension-host RPC layer and effectively hangs on big files), with no
  redundant buffer copy.
- The table body is now virtualized: only the rows in/near the scroll viewport
  are rendered as DOM, instead of materializing the entire page (e.g. 5000 rows
  × 877 columns ≈ 4.4M cells) at once. Large files now render and scroll
  smoothly.
- The raw file buffer is freed as soon as parsing finishes instead of being
  kept for the lifetime of the tab, cutting steady-state memory by roughly one
  file's worth of RAM.

### Variables panel

- Added "Select all" / "Deselect all" controls. "Select all" only shows when
  not every variable is selected; "Deselect all" only shows when at least one
  is selected.

### Column resizing

- The table now uses a fixed layout with persistent per-column widths, so
  columns with long text can be shrunk past the longest value (text is clipped
  with an ellipsis). Widths are kept across sort/filter/paging and reset when a
  new file is opened.

## 0.0.1

- Initial release of Stata Viewer.
- Added read-only `.dta` table visualization in a custom editor.
- Added sorting, filtering, pagination, and tabulation support.
