# Advanced
If you are looking for a more complicated interface which may change on the fly, take a look at the following code snippet:

```
Gui gui = GuiManager.getGui("example_menu");
gui.createInstances("#");

int i = 0;
for (GuiItem item : gui.getAllInstances("#"))
{

  i++;
  item.getItem().setDisplayName(String.valueOf(i)).setMaterial((i > 10) ? Material.AIR : Material.BEACON);
}
```

The `Gui#createInstance` method will split all of the characters found in the pattern into their own items, rather than being uniform.
You can then loop over all of the item instances and alter them as you please.