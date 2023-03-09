`ItemUtility` is a class used for easily customizing ItemStacks. This class is meant to be used in cosmetic situations, and it does not support specific enchantments.

All `GuiItem`s hold an instance of ItemUtility, available through `GuiItem#getItem`. To build your own ItemUtility, there are 3 constructors you can use:

`ItemUtility(Material)` Builds an empty item with the material provided.
`ItemUtility(ItemStack)` Copy the properties of an ItemStack to an ItemUtility.
`ItemUtility(FileConfiguration, String)` Build an ItemUtility from a configuration and a path.

Structure of an ItemUtility in a configuration: (these represent default values)
```
path:
    name: 'UNKNOWN'
    material: 'AIR'
    enchanted: false
    lore: []
```