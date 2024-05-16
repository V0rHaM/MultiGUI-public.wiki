As seen in the [menu icons](menus) section, attributes modify the appearance and behaviour of icons.
Strictly required attributes are:

* `MATERIAL`
* `POSITION-X`
* `POSITION-Y`

## `MATERIAL`
_Type: string_

The material type of the icon. It can be `air` to make the item invisible but still clickable.

> [!WARNING]
> Names of materials in Spigot are different than vanilla Minecraft ones.

**Valid materials lists for each version** (don't use the ones prefixed with `LEGACY_`):

* [1.16](https://helpch.at/docs/1.16.1/org/bukkit/Material.html)
* [1.15](https://helpch.at/docs/1.15/org/bukkit/Material.html)
* [1.14](https://helpch.at/docs/1.14/org/bukkit/Material.html)
* [1.13](https://helpch.at/docs/1.13/org/bukkit/Material.html) (note: many names changed from 1.12)
* [1.12](https://helpch.at/docs/1.12/org/bukkit/Material.html)
* [1.11](https://helpch.at/docs/1.11/org/bukkit/Material.html)
* [1.10](https://helpch.at/docs/1.10/org/bukkit/Material.html)
* [1.9](https://helpch.at/docs/1.9/org/bukkit/Material.html)
* [1.8](https://helpch.at/docs/1.8/org/bukkit/Material.html)

Example:

```yml
MATERIAL: diamond_sword
```

## `POSITION-X` and `POSITION-Y`
_Type: integer_

These attributes are used as coordinates to set the position of the icon inside the menu.
`POSITION-X` is the column (from left to right, values between 1 to 9) and `POSITION-Y` is the row (from top to bottom, values between 1 and the number of rows of the menu).

You can easily find the coordinates with this table:

![coordinates-table](https://github.com/V0rHaM/MultiGUI-public/assets/91176180/49a0296b-e8ab-4c5d-a6f7-698e3e782d4d)


Coordinates table

Example:

```yml
POSITION-X: 5
POSITION-Y: 1
```

## `ACTIONS`
_Type: list_

A list of actions executed after the player clicks on the icon. By default, an action makes the player run a command, as if they typed in the chat. There are many types of actions, like sending a message in chat or playing a sound: read more on the page dedicated to [click actions](actions).

Example:

```yml
ACTIONS: 
  - 'spawn'
```

## `NAME`
_Type: string_

The display name is the first line that appears in the tooltip when hovering over the icon. You can use colors, [symbols](symbols) and [placeholders](placeholders).

Example:

```yml
NAME: '&6This is a colored name!'
```

## `LORE`
_Type: list_

Additional lines that appear below the name in the tooltip. You can use colors, [symbols](symbols) and [placeholders](placeholders).

Example:

```yml
LORE:
- 'Description of the item'
- 'on multiple lines'
```

## `DURABILITY`
_Type: integer_

Alias: `DURABILITY`

Sets the durability of a tool, weapon or armor. Before Minecraft 1.13 it was also known as "data value", it was used to obtain variants of the same block or item (for example, colored wool).

Example (damaged armor):

```yml
MATERIAL: diamond_helmet
DURABILITY: 150
```

Example for Minecraft 1.12 and earlier (yellow wool):

```yml
MATERIAL: wool
DURABILITY: 4
```

## `AMOUNT`
_Type: integer_

Sets the amount displayed on the icon.

Example:

```yml
AMOUNT: 12
```

## `NBT-DATA`
_Type: string_

Applies arbitrary NBT data to an icon ([more info about NBT](https://minecraft.gamepedia.com/Tutorials/Command_NBT_tags)). This attribute is a powerful tool and allows to set any vanilla NBT tag that is currently not covered by existing icon attributes.

Example (icon must be a player head):

```yml
# (Minecraft 1.16+)
NBT-DATA: '{SkullOwner:{Id:[I;-2118090499,36390780,-1625030656,16135986],Properties:{textures:[{Value:"eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvOGFlNTJhZThjOThhYzE5ZmQwNzYzN2E0NjlmZmEyNTZhYjBiM2IxMGVjZTYyNDMxODYxODhiYTM4ZGYxNTQifX19"}]}}}'

# (Minecraft 1.8 - 1.15)
NBT-DATA: '{SkullOwner:{Id:"81c080fd-022b-477c-9f24-f63732",Properties:{textures:[{Value:"eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvOGFlNTJhZThjOThhYzE5ZmQwNzYzN2E0NjlmZmEyNTZhYjBiM2IxMGVjZTYyNDMxODYxODhiYTM4ZGYxNTQifX19"}]}}}'
```

Example (you can set the enchantments through NBT instead of `ENCHANTMENTS` attribute):

```yml
NBT-DATA: '{Enchantments:[{id:"minecraft:sharpness",lvl:3}],HideFlags:62}'
```

## `ENCHANTMENTS`
_Type: list_

Adds enchantments ([list of valid enchantments](https://minecraft.gamepedia.com/Enchanting#Enchantments)) to the icon, mostly used just for the glowing effect.
Format of each element: `<enchantment>, [level]` where only `<enchantment>` is strictly required.

Example:

```yml
ENCHANTMENTS:
  - sharpness, 5
  - silk touch
  - durability, 10
```

## `COLOR`
_Type: string_

Used for coloring leather armor.
Format: `<red>, <green>, <blue>` where each color is a number between 0 and 255 ([RGB color picker](https://www.rapidtables.com/web/color/RGB_Color.html)).

Example:

```yml
COLOR: '255, 0, 0'
```

## `SKULL-OWNER`
_Type: string_

Sets the skull owner of an icon (it must be a player head). You can use the `{player}` placeholder as a value to display the head of the player viewing the menu. If you want to display a custom texture you should use `NBT-DATA` instead.

Example (icon must be a player head):

```yml
SKULL-OWNER: '{player}'
```

## `BANNER-COLOR`
_Type: string_

Sets the base color of a banner. Value must be a dye color ([list of valid dye colors](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/DyeColor.html)).

> [!NOTE]
> This attribute only works in Minecraft 1.12 and earlier, when there wasn't a separate material for each banner color.

Example (icon must be a banner):

```yml
BANNER-COLOR: 'light_blue'
```

## `BANNER-PATTERNS`
_Type: list_

Sets the patterns of a banner, in the order they are listed.
Format of each element: `<pattern>:<color>` where `<pattern>` is a pattern type ([list of valid pattern types](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/block/banner/PatternType.html)) and <color> is a dye color ([list of valid dye colors](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/DyeColor.html)).

Example (icon must be a banner):

```yml
BANNER-PATTERNS:
  - 'cross:yellow'
  - 'border:red'
```

## `PRICE`
_Type: decimal_

Money required to execute the actions of the icon. The money will be removed before running any action. Requires a valid [economy setup](setup).

Example:

```yml
PRICE: 100.0
```

## `LEVELS`
_Type: integer_

Cost in experience levels to execute the actions of the icon. The levels will be removed before running any action.

Example:

```yml
LEVELS: 5
```

## `REQUIRED-ITEMS`
_Type: list_

Sets a list of required items (as a cost) to execute the actions of the icon. The items will be removed before running any action.
Format of each element: `<material>:[durability], [amount]` where only `<material>` is stricly required.

Example for Minecraft 1.13 and newer (30 yellow wool):

```yml
REQUIRED-ITEMS:
  - 'yellow wool, 30'
```

Example for Minecraft 1.12 and earlier (30 yellow wool):

```yml
REQUIRED-ITEMS:
  - 'wool:4, 30'
```

## `CLOSE-CLICK`
_Type: boolean_

Sets if the menu should be closed after clicking on the icon. The default value is `false` (the menu closes after clicking).

Example:

```yml
KEEP-OPEN: false
```

## `PERMISSION`
_Type: string_

Sets a custom permission, required for players to be able to click on the icon and execute the actions. You can negate it with a minus `-` at the start: only players that **don't** have the permission will be able to use the icon.

Example:

```yml
PERMISSION: 'my.custom.permission'
```

Example (negated):

```yml
PERMISSION: '-my.custom.permission'
```

## `VIEW-PERMISSION`
_Type: string_

Sets a custom permission, required for players to be able to see the icon. Can be negated like `PERMISSION`.

Example:

```yml
VIEW-PERMISSION: 'my.custom.permission'
```

## `PERMISSION-MESSAGE`
_Type: string_

This attribute customizes the error message sent to a player that doesn't have the `PERMISSION` when clicking on the icon. If not set, the default message in `config.yml` will be used.

Example:

```yml
PERMISSION-MESSAGE: '&cYou must be VIP to use this.'
```