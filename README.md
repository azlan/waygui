# waygui

Shared immediate-mode widget toolkit (Cairo) used by the Wayland
apps **Waypaint**, **Waypad** and **HHD**. It provides the buttons,
text fields, combos, checkboxes, menus, dialogs and layout widgets
those programs share, with Breeze-style palettes and modal press
gating.

The three apps keep their checkouts side by side and depend on this
crate by path:

```toml
waygui = { path = "../waygui" }
```

Layout expected by the consumers:

```
~/programming/
  waypaint/
  waypad/
  hhd/
  waygui/     <- this repo
```

Licence: MIT.

## Frame-order contract for modal dialogs and overlays

Applications drive one immediate-mode frame per redraw. Per frame:

1. Preset `ui.st.modal` while a modal dialog is open, so background
   widgets ignore presses; clear it while drawing the dialog itself.
2. Call `ui.block_open_menu(...)` before widgets/panels/canvas so an
   open menu dropdown blocks presses beneath it, and
   `ui.block_open_combo()` after combo headers have run (and again
   after any dialog) so an open combo list pre-blocks, dismisses on
   outside press, and closes on Escape.
3. Draw `ui.menu_dropdown(...)` and `ui.combo_overlay()` late in the
   frame (they push Default cursor masks over the canvas).
4. `ui.dialog(...)` sets claim priority for its content; call
   `ui.dialog_end()` right after drawing dialog content to restore it.

Consumers must keep their `cairo-rs` version in lockstep with this
crate's, since `Context`/`FontFace` types must unify between the app
and the toolkit.
