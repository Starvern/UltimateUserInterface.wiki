UUI Macro Arguments

***

Interaction Macros

| Usage | Description | Arguments | Applies to | Actions On |
| ---- | ----------- |-----------|------------|------------|
| [close] | Closes the Gui | | Any | Any |
| [static] | Prevents an item from being removed / moved | | Any | Drag, Click |
| [close] | Closes the Gui | | Any | Any |
| [update] | Updates the item(s), also parses placeholders | | Any | Any |
| [command] (cmd) | Runs a command via console | cmd: The command to run | Any | Any |
| [playerCommand] (cmd) | Forces the player to run a command | cmd: The command to run | Any | Any |
| [message] (msg) | Sends a message to the player | msg: The message to send | Any | Any |
| [callEvent] (eventId) | Calls a custom event | eventId: The custom event to call | Any | Any |

Page Navigation Macros

| Usage | Description | Arguments | Applies to | Actions On |
| ---- | ----------- |-----------|------------|------------|
| [setPage] (page) | Opens the specified page of the Gui | page: The page # to go to | Any | Any |
| [nextPage] | Navigates to the next page of the Gui | | Any | Any |
| [lastPage] | Navigates to the previous page of the Gui | | Any | Any |

Gui Management Macros

| Usage | Description | Arguments | Applies to | Actions On |
| ---- | ----------- |-----------|------------|------------|
| [setItem] (id) | Copies all information from the item | id: The id of the item to copy | GuiItem | Any |
| [setProperty] (key) (value) | Sets the property | key: The key to set (start with page:: to set page properties)<br><br>value: The value to set| Any | Any |

Condition Macros

| Usage | Description | Arguments | Applies to | Actions On |
| ---- | ----------- |-----------|------------|------------|
| [checkPerm] (perm) (pass) (fail) | Checks if the player has permission, then calls an event | perm: The permission to check<br><br>pass: The event to call if the player has permission (default: checkPermPass)<br><br>fail: The event to call if the player doesn't have permission (default: checkPermFail) | Any | Any |
| [comparePlaceholderStr] (placeholder) (comparison) (value) (pass) (fail) | Compares a placeholder to a given value, then calls an event. | placeholder: The placeholder to compare (requires PlaceholderAPI)<br><br>comparison: The comparison to perform (equals, equalsIgnoreCase, startsWith, endsWith, !equals, !equalsIgnoreCase, !startsWith, !endsWith)<br><br>value: The value to compare against<br><br>pass: The event to call if the comparison passes (default: comparePlaceholderStrPass)<br><br>fail: The event to call if the comparison fails (default: comparePlaceholderStrFail) | Any | Any |
| [comparePlaceholderNum] (placeholder) (comparison) (value) (pass) (fail) | Compares a placeholder to a given value (requires both to be numbers / double / int) | placeholder: The placeholder to compare (requires PlaceholderAPI)<br><br>comparison: The mathematical comparison to perform (<, <=, >, >=, ==, !=)<br><br>pass: The event to call if the comparison passes<br><br>fail: The event to call if the comparison fails| Any | Any |

Last Page:
 - Navigates to the previous GuiPage
 - usage: [lastpage] <itemId>
 	- argument <itemId>: the id (ex: #) of the item to replace if no previous page is available. *Note: apply to open & click action type
 - applies to: GuiItem
 - actions on: any (item replacement), click (for page pagination)

Next Page:
 - Navigates to the next GuiPage
 - usage: [nextpage] <itemId>
 	- argument <itemId>: the id (ex: #) of the item to replace if no next page is available. *Note: apply to open & click action type
 - applies to: GuiItem
 - actions on: any (item replacement), click (for page pagination)

Message:
 - Sends a message to the player
 - usage: [message] <message>
 	- argument <message>: the message to send (supports color formatting)
 - applies to: any
 - actions on: any

Papi (PlaceholderAPI):
 - Parses any PlaceholderAPI placeholders within GuiItem display and action values.
 - usage: [papi]
 - applies to: GuiPage, GuiItem
 - actions on: any

Player Command:
 - Forces the player to perform a command
 - usage: [playercommand] <command>
 	- argument <command>: the command to execute
 - applies to: any
 - actions on: any

Set Item:
 - Copies all item properties to the designated item
 - usage: [playercommand] <itemId>
 	- argument <itemId>: the id of the item to set to
 - applies to: GuiItem
 - actions on: any

Static:
 - Prevents an item from being moved or removed from the Gui
 - usage: [static]
 - applies to: GuiItem, GuiPage
 - actions on: click, drag

*Special Macros:

Craft:
 - Displays all recipes the player can currently craft with their materials *auto generates pages based on supplied pattern
 - usage: [craft] <itemId> <noDataItemId>
 	- argument <itemId>: the item's id to replace with the list of items
 	- argument <noDataItemId>: the item to display if no recipes are found
 - applies to: GuiPage
 - actions on: any

Player List:
 - Displays all online players *Note: formats the item supplied to arguments with the player's details *auto generates pages based on supplied pattern
 - usage: [playerlist] <itemId> <noDataItemId>
 	- argument <itemId>: the item's id to parse with the list of players
 	- argument <noDataItemId>: the item to display if the list of players doesn't cover all items supplied
 - applies to: GuiPage
 - actions on: any
***
