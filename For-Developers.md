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