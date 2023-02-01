# For developers
UUI handles all GUIs by itself, meaning you can focus on creating logic without the clutter of GUI-management.

For `build.gradle`
```
repositores {
  maven {
    url = 'https://jitpack.io'
  }
}

dependencies {
  compileOnly 'com.github.IIStarZ4:UltimateUserInterface:pre-release'
}
```

The API provides an interface for getting and altering items, for example:

```
GuiManager.getGui("example_menu").getAllItems("#").forEach(item -> item.getItem().setMaterial(Material.AIR));
```

This code snippet will change all of the '#' items to air.

All characters specified in the pattern will correlate to an item in a GUI. If an item is not specified in the config, it defaults to AIR; however, you as the developer can still access the item.

`GuiItem#getItem` will grab the GuiItem's ItemUtility instance. This is a class that provides an easy way for you to change the properties of the item meta.

GuiPages also come with navigation functions, such as `GuiPage#isLast`. These help you as the developer complete a common task more easily: generating items in multiple pages.

You can also use `Gui#ensureSize` to generate pages for your specific item. This approach allows admin's to customize the appearance of the GUI, and for you to generate pages according to their design.
