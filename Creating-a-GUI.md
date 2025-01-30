**Note, This tutorial is outdated as of 0.4.0**

# Creating a GUI
Creating a GUI is really simple. Create a `<name>.yml` file, where `<name>` is the id for your interface.

The file structure for the file looks like this:
```
title: "Example Menu"

pattern:
  - '#########'
  - '#0001000#'
  - '#########'

'1':
  name: '{#f00}Ban Player'
  material: BARRIER
  enchanted: true
  lore:
    - '&7Remove a player from'
    - '&7the server {#f00}permanently'

'#':
  name: ' '
  material: BLACK_STAINED_GLASS_PANE
  enchanted: false
  lore: []
```

The pattern represents how the GUI will look in-game. Each row in the pattern corresponds to a row on the GUI, and each character to a slot / item in the GUI.

Each item may have have actions, which are Macros triggered upon an event.

```
title: "Flicker"

# How often tick macros will fire.
tick: 20

page_one:
  - '000000000'
  - '000000000'
  - '000000000'
  - '000000000'
  - '000000000'

patterns:
  - 'page_one'

actions:
  click:
    - '[static]'
  drag:
    - '[static]'

'0':
  material: BEDROCK
  actions:
    tick:
      - '[setitem] 1'

'1':
  material: DIAMOND
  actions:
    tick:
      - '[setitem] 0'
```

Here is an example of a flicker interface. The items within the menu will change between BEDROCK and DIAMOND every second. The tick field at the top of the page will tell the plugin how often to call the actions related to tick. These items are also unable to be removed from the Gui due to the usage of the static macro in the Gui's actions field.

The [setitem] Macro takes in one argument: the item to set to. This will copy all properties of the item to itself, including how it appears (ItemStack), and all of its actions, clearing any previous data. As you can see, this allows the items to cycle between one another.

You may find a list of other actions here: https://github.com/Starvern/UltimateUserInterface/wiki/MacroArguments

# All Item Fields

| Key           | Description      |
| ------------- | ------------- |
| name | The display name of the item. |
| material | The material of the item. |
| hdb | The HeadDatabase head to use if material is PLAYER_HEAD (plugin required). |
| texture | The texture head to use if material is PLAYER_HEAD. |
| player | The player to parse placeholders for. |
| lore | The lore of the item. |
| amount | The amount of the item. |
| enchantments | The enchantments to put on the item. |
| flags | The flags to put on the item. |
| properties | The properties of the item. |
| actions | The actions of the item. |