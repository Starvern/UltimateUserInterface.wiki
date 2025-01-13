[![](https://jitpack.io/v/IIStarZ4/UltimateUserInterface.svg)](https://jitpack.io/#IIStarZ4/UltimateUserInterface)

UUI handles all Guis by itself, meaning you can focus on creating logic without the clutter of GUI-management.

For `build.gradle`
```
repositores {
  maven {
    url = 'https://jitpack.io'
  }
}

dependencies {
  compileOnly 'com.github.Starvern:UltimateUserInterface:{VERSION_HERE}'
}
```

For `pom.xml`

```
<repositories>
    <repository>
        <id>jitpack.io</id>
        <url>https://jitpack.io</url>
    </repository>
</repositories>
<dependencies>
    <dependency>
	<groupId>com.github.Starvern</groupId>
	<artifactId>UltimateUserInterface</artifactId>
        <version>Tag</version>
    </dependency>
</dependencies>
```

To get an instance of the API, you can use Bukkit services.

```
RegisteredServiceProvider<UUI> provider = Bukkit.getServicesManager().getRegistration(UUI.class);
if (provider != null)
    UUI api = provider.getProvider();
```

The API provides an interface for getting and altering items through the usage of `Macro`s.

To create a `Macro`, simply create a new class extending `Macro` and override the `Macro#run` method. You must also call `Macro#register` for it to be recognized within the plugin.

For an example, let us examine the `StaticMacro`

```
public class StaticMacro extends Macro
{
    public StaticMacro(UUI api, Plugin plugin)
    {
        super(api, plugin, "static");
    }

    @Override
    public void run(GuiEvent event, GuiAction<? extends GuiBased> action)
    {
        if (event instanceof GuiClickEvent clickEvent)
            clickEvent.setCancelled(true);
        if (event instanceof GuiDragEvent dragEvent)
            dragEvent.setCancelled(true);
    }
}
```

```
// Elsewhere, such as UUI.java
UUI api;
UUIPlugin plugin;
new StaticMacro(api, plugin).register();
```

This code snippet will simply cancel any click or drag events, preventing anyone from altering the `GuiPage` or `GuiItem` to which it is applied. If you wish to have 'immovable' air items, simply apply this macro to them to prevent items from being placed / distributed to them.

All characters specified in the pattern will correlate to an item in a GUI. If an item is not specified in the config, it defaults to AIR; however, you as the developer can still access the item.

`GuiItem#getItem` will grab the `GuiItem`'s `ItemStack` instance. This is a class that provides an easy way for you to change the properties of the item meta.

GuiPages also come with navigation functions, such as `GuiPage#isLast`. These help you as the developer complete a common task more easily: generating items in multiple pages. *Note: the plugin comes with built-in page navigation macros.

You can also use `Gui#ensureSize` to generate pages for your specific item. This approach allows admin's to customize the appearance of the GUI, and for you to generate pages according to their design.
