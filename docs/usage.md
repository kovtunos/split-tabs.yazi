# Using split-tabs

## Copy files between two folders

1. In Yazi, open the folder you want to copy **from** and press `\` to show both panes.
2. Press `Tab`, navigate to the destination folder, then press `Tab` again to return to the source. Check the two paths at the top of the screen.
3. Mark the files with `Space`. For a single file, you can leave the selection empty and put the cursor on it instead.
4. Press `F5`. To **move** the files instead of keeping the originals, use `F6`.

The active pane is always the source, whether it is on the left or the right. If anything is selected, the selection takes precedence over the file under the cursor. `F6` skips files already in the destination folder without renaming or deselecting them. Outside split mode, `Tab` opens Yazi’s file information popup.

## After a transfer

Each successfully transferred file loses its selection in the source pane. If part of a batch fails, inspect the error in Yazi’s task manager, fix the cause, and retry the files that are still marked. **Check the marks before retrying:** if none remain, `F5` or `F6` acts on the file under the cursor instead.

## Preview a file

Place the cursor on the file and press `F3`. The preview opens below the two panes without switching folders. Press `Esc` or `F3` to close it without clearing your selection. With the preview closed, `Esc` works as usual.

**Upgrading from v1.0.0:** Update the plugin first, then add the `<Esc>` binding from the [README](../README.md#installation) to your keymap. There is no need to change the `F3` binding.

## Configure the shortcuts

The shortcuts are set in Yazi’s `keymap.toml`, not by the package installer. The usual locations are `~/.config/yazi/keymap.toml` on Linux and macOS and `%AppData%\yazi\config\keymap.toml` on Windows. If you set `YAZI_CONFIG_HOME`, use the file in that directory instead.

If you do not have a keymap yet, use the [supplied keymap.toml](../keymap.toml) as your file. Otherwise, add its entries to your existing `mgr.prepend_keymap` list. Keep the rest of your keymap. To choose another shortcut, change the entry’s `on` value and leave `run` unchanged. Restart Yazi after editing.

## Start with both panes open

By default, you open split mode with `\`. To enable it on startup, add this line to `init.lua` in your Yazi configuration directory:

```lua
ya.emit("plugin", { "split-tabs", "spl_activate" })
```

## Uninstall

```sh
ya pkg delete kovtunos/split-tabs
```

Remove the `plugin split-tabs` bindings from your keymap and the startup line from `init.lua` if you added it.
