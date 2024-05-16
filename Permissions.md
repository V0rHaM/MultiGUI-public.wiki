> [!NOTE]
> If you're looking for per-icon permissions, check out the [PERMISSION](attributes) attribute.

Permissions for players:

| Permission | Description |
| --- | --- |
| `chestcommands.open.<file>.yml` | Required to open a specific menu (through the configurable command, from other menus, with signs, or with admin commands).<br><br>Replace <file> with the `file` name of the menu you're giving access to.<br>The file name **must not contain spaces**! |

Permissions for administrative commands:

| Permission | Command |
| --- | --- |
| `chestcommands.command.help` | `/cc help` |
| `chestcommands.command.open` | `/cc open <file>` |
| `chestcommands.command.open.others` | `/cc open <file> [player]` **Note**: this permission also grants access to open all menus. |
| `chestcommands.command.list` | `/cc list` |
| `chestcommands.command.reload` | `/cc reload` |


Permissions for administrative features:

| Permission | Description |
| --- | --- |
| `chestcommands.sign` | Required to create menu signs. |
| `chestcommands.economy.bypass` | Bypass economy costs. |
| `chestcommands.update` | Receive update notifications on join. |