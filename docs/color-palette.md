# Color palette

The browser extension popup (`browser-extension/popup.css`) defines these colors as CSS variables on `:root`. Dark values apply when the system uses dark mode (`prefers-color-scheme: dark`). Change the values in `popup.css` first, then update this table.

| Variable  | Used for                              | Light     | Dark      |
|-----------|---------------------------------------|-----------|-----------|
| `--bg`    | Page background                       | `#ffffff` | `#1b1c1f` |
| `--surface` | Buttons, list items                 | `#f4f5f7` | `#26282c` |
| `--text`  | Main text                             | `#1c1e21` | `#e8eaed` |
| `--muted` | Secondary text, labels                | `#5f6670` | `#a0a6ae` |
| `--border`| Inputs, dividers                      | `#d9dce1` | `#3a3d42` |
| `--accent`| Primary buttons, selected tab marker  | `#1f1f1f` | `#fde70e` |
| `--accent-text` | Text on primary buttons         | `#ffffff` | `#1c1e21` |
| `--brand` | Header underline (same in both modes) | `#fde70e` | `#fde70e` |
| `--error` | Error messages, danger buttons        | `#b3261e` | `#f2b8b5` |
| `--ok`    | Success status                        | `#1e7b34` | `#8fd19e` |

Added: 2026-12-17
