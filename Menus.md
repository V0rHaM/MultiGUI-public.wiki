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
> You can remove any option not marked as "Required" to disable it.

| Option | Value type | Description |
| :---: | --- | --- |
| `name` (**Required**) | _string_ | Name that will show up when opening the menu, as a custom inventory title. Cannot be longer than 32 characters (including colors). |