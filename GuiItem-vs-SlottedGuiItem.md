The `GuiItem` class refers to each item a user may specify, for example:

```
'0':
  name: 'My bedrock'
  material: BEDROCK
  actions:
    click:
      - '[static]'
```

This object does not refer to an item within the physical inventory. `SlottedGuiItem` is used for an item placed within the `GuiPage`, as it itself is a `GuiItem` with a slot. `GuiItem` acts only as a template, which is applied to each slot upon the Gui's opening.

The `GuiPage` will handle placement of the item within the inventory, it is only necessary to alter `SlottedGuiItems` (or call `GuiPage#update` in some scenarios).

If it is ever necessary, `GuiItem#slot` may be called to 'place' it within the `GuiPage`, converting it into a `SlottedGuiItem`.

Each `GuiPage` holds a list of all `GuiItems` and `SlottedGuiItems`.