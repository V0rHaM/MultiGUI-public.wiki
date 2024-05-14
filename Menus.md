## Menu files
Menus are YAML files located in the folder /plugins/MultiGUI/menu/.

> [!CAUTION]
> The file name is used for checking permissions: **use lowercase file names without spaces**.

A simple way to **create a new menu** is to copy an existing one, rename the file and edit its content. A text editor that highlights syntax is recommended (like Sublime Text or Notepad++).

Each menu configuration consists of two sections, settings and icons.

## Menu settings
Settings are located at the start of the menu inside the configuration section `menu-settings`.
Example with all the existing options:

```yml
menu-settings:
    name: '&3Example menu'
    rows: 3

    commands-open:
      - menu
    #auto-refresh: 5.0 (not available)
    open-actions:
      - 'tell: &eYou opened the example menu.'

    open-with-item:
        material: compass
        left-click: false
        right-click: true
```

## Options explanation

> [!NOTE]
> You can **remove** any option not marked as "Required" to **disable** it.

| Option | Value type | Description |
| --- | --- | --- |
| `name` (**Required**) | _string_ | Name that will show up when opening the menu, as a custom inventory title. Cannot be longer than 32 characters (including colors). |
| `rows` (**Required**) | _integer_ | Number of rows in the menu. Value must be between 1 and 6 (a double chest). If higher, clients will not render the menu correctly. |
| `commands` | _list_ | Players can open the menu by executing on of these commands.
| `auto-refresh` | _decimal_ | How frequently placeholders in the menu must be refreshed, in seconds. <br><br>**Note**: the `{money}` placeholder is automatically updated after every transaction related to MultiGUI, regardless of auto refresh. |
| `open-actions` | list | Actions executed after the menu is opened. Supports all the [click actions](actions) normally used in icons. |
| `open-with-item:` <br>&nbsp; `material`<br>&nbsp; `left-click`<br>&nbsp; `right-click` | _string_ _boolean_ _boolean_  | Allows a specific item to open the menu when left or right clicked in the hand. A specific data value can be required by separating its value with a colon (for example `wool:1`).You can also specify which mouse buttons opens the menu when holding the item (at least one of the two must be enabled).|

## Menu icons
Icons are listed after the menu settings, each one is a top-level configuration section.
Example of a single icon:

```yml
spawn-teleport:
    MATERIAL: bed
    POSITION-X: 1
    POSITION-Y: 1
    NAME: '&aReturn to spawn'
    ACTIONS:
      - 'spawn'
```

The top-level configuration key is the **internal name** (`spawn-teleport` in the example) used for identifying the icon.

> [!CAUTION]
> The internal name **must be unique** in the YAML file, otherwise icons with the same name are not loaded.
> Don't use symbols in the internal name as it needs to be a valid YAML configuration key.

Icons have a list of [attributes](attributes), to change the appearance and the behaviour.