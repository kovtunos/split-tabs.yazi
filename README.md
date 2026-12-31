# split-tabs.yazi

Open two folders side by side in [Yazi](https://yazi-rs.github.io/). Press `F5` to copy or `F6` to move selected files to the opposite pane. Files that transfer successfully are deselected; files that fail stay selected for another attempt. With nothing selected, the command acts on the file under the cursor.

![Two music folders open side by side in Yazi](media/screenshot.png)

## Installation

```sh
ya pkg add kovtunos/split-tabs
```

Append this block to Yazi’s `keymap.toml`. If you already use `prepend_keymap = [...]` under `[mgr]`, paste the entries from [the list-format keymap](keymap.toml) inside your existing list instead.

```toml
[[mgr.prepend_keymap]]
on = "\\"
run = "plugin split-tabs spl_toggle"

[[mgr.prepend_keymap]]
on = "<Tab>"
run = "plugin split-tabs spl_switch_tab"

[[mgr.prepend_keymap]]
on = "<F3>"
run = "plugin split-tabs spl_preview"

[[mgr.prepend_keymap]]
on = "<Esc>"
run = "plugin split-tabs spl_escape"

[[mgr.prepend_keymap]]
on = "<F5>"
run = ["escape --visual", "plugin split-tabs spl_copy"]

[[mgr.prepend_keymap]]
on = "<F6>"
run = ["escape --visual", "plugin split-tabs spl_move"]
```

Restart Yazi and press `\` to open the second pane.

[User guide](docs/usage.md) · Copy and move files, retry failed transfers, customize shortcuts, or start with both panes open.

## Controls

| Key | Action |
| --- | --- |
| `\` | Toggle the two-pane view |
| `Tab` | Switch panes |
| `Space` | Select or deselect a file (Yazi default) |
| `F3` | Toggle the preview below both panes |
| `Esc` | Close the preview if open; otherwise use Yazi’s normal Escape action |
| `F5` | Copy to the other pane |
| `F6` | Move to the other pane |

Split mode uses the current tab and its neighbour. If only one tab is open, it creates a second one. Turning split mode off closes only the tab it created.

[Architecture](docs/architecture.md) · Tab ownership, pane rendering, and transfer tracking.

## Credits and license

Based on [terrakok/split-tabs.yazi](https://github.com/terrakok/split-tabs.yazi) by Konstantin Tskhovrebov. [MIT license](LICENSE).
