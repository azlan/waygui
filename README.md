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
