# How split-tabs works

Each pane is a view of a real Yazi tab. The plugin changes how Yazi draws those tabs and where a transfer goes. Yazi still owns navigation, file selection, previews, and the copy/move tasks. The implementation is in [main.lua](../main.lua); the [keymap](../keymap.toml) maps keys to plugin actions.

## Tab identity and ownership

`activate()` saves Yazi’s UI methods and creates `dp`, the state for one split-mode session. `sync_panes()` keeps two kinds of tab reference: `left` and `right` are stable numeric IDs (`tab.id.value`), while `tabs` holds their current positions. Tab commands need positions, but positions change when tabs are inserted or closed. If the user switches to a tab outside the pair, it becomes the left pane and its neighbour becomes the right.

With only one tab, activation queues `tab_create` and a switch back to the original. `creating_from` remembers the original ID until the second tab is visible; `owned` then records the new tab’s ID. `deactivate()` resolves that ID again before closing anything. If the user has already closed that tab, its replacement is left alone. Deactivation also removes the event subscriptions, restores the saved UI methods, and drops `dp`.

## Rendering and preview

`Tab.layout` divides the available width equally. With preview enabled, it first reserves the bottom half for Yazi’s native `Preview`. `Tab.build` runs the saved builder, then replaces its children with a `Pane` around each tab’s `Current` file list, selection markers, and the divider. `Header.cwd` displays both paths and `Tabs.height` hides the tab bar. While the inactive pane redraws, `Entity.style` suppresses its cursor highlight without changing its selection.

Two details matter when changing this layout:

- **Resize:** the markers are direct children of `Tab`, so Yazi calls `reflow()` on them. The plugin supplies an empty `Marker.reflow` only when Yazi does not provide one.
- **Hidden preview:** removing the preview widget alone can leave stale preview output. An `Overlay` with ID `preview` publishes a zero-width area; its height stays nonzero because Yazi uses that height to size file-list windows. Toggling preview off also requests a new `peek` with a different skip value to clear terminal images.

The `ind-watch` subscription includes both pane directories and, for directory previews, the hovered directory. `relay-update-files` routes file updates to both displayed tabs so the destination can refresh without taking focus.

## Transfers and selection

`spl_transfer()` snapshots the source URLs and the other pane’s working directory **before** dispatching any work. For a selection, it records one pending mark per file under the source tab ID and URL. With no selection, it uses the hovered URL and records no mark. An async callback starts one native `ya.task` per named item; spawning the task is not treated as success.

Yazi reports completed copies as `duplicate` events and moves as `move` events. `transferred()` matches the source URL, operation, and destination directory. It compares directories rather than destination filenames because Yazi can rename the output on a collision. A match consumes one pending mark and sends `toggle` with `state = "off"` to the **source tab ID**, regardless of which pane now has focus. Starting another batch appends marks instead of replacing unfinished ones.

**Tracking limits:** these events identify paths, not task IDs. Identical operations on the same paths cannot be distinguished by task. An operation with no matching completion event leaves its mark pending until a match or the end of split mode. Leaving split mode stops selection tracking; it does not cancel Yazi’s file tasks.
