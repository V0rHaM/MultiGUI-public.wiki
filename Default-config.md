# Default config plugin
```yml
Settings:
  language: en
  prefix: '&3[MultiGUI] '
```

# Default config menu
```yml
Settings:
  name: '&3Example menu' #Required
  rows: 3    #Required
  commands-open:
    - menu
  open-actions:
    - 'tell: &eYou opened the example menu'

  Open-With-Item:
    material: compass
    left-click: false
    right-click: true

Items:
  example-item:
    NAME: '&8Example item'
    COMMANDS:
      - 'me Hello World!'
    LORE:
      - ''
      - '&1Example'
      - '&2Lore'
      - '&3Lines'
      - ''
    MATERIAL: STONE
    POSITION-X: 1
    POSITION-Y: 1


      # spawn-command:
      # MATERIAL: ender_pearl
      # POSITION-X: 1
      # POSITION-Y: 1
      # NAME: '&e/spawn'
      # LORE:
      # - 'Makes the player run the /spawn command.'
      # COMMANDS:
    # - 'spawn'


  durability-armor:
    MATERIAL: diamond_helmet
    POSITION-X: 2
    POSITION-Y: 1
    NAME: '&aDamaged armor'
    LORE:
      - 'This armor appears damaged.'
    DURABILITY: 200


  enchanted-sword:
    MATERIAL: diamond_sword
    POSITION-X: 3
    POSITION-Y: 1
    NAME: '&aEnchanted sword'
    LORE:
      - 'This sword has a glowing effects.'
    ENCHANTMENTS:
      - durability, 1


  multiple-items:
    MATERIAL: arrow
    POSITION-X: 4
    POSITION-Y: 1
    NAME: '&aSome arrows'
    LORE:
      - 'You can set the amount of items to display.'
    AMOUNT: 5


  command-from-console:
    MATERIAL: command_block
    POSITION-X: 5
    POSITION-Y: 1
    NAME: '&cRuns command from the console.'
    LORE:
      - 'It broadcasts your name with the command /say.'
    COMMANDS:
      - 'console: say Hello {player}!'


  command-as-op:
    MATERIAL: command_block
    POSITION-X: 6
    POSITION-Y: 1
    NAME: '&cRuns command as OP.'
    LORE:
      - 'Be careful with this type of commands.'
      - 'It will ignore nearly all the permission checks.'
    COMMANDS:
      - 'op: say Hello world!'


  placeholders:
    MATERIAL: water_bucket
    POSITION-X: 7
    POSITION-Y: 1
    NAME: '&6Placeholders'
    LORE:
      - 'This icon''s actions contain placeholders'
      - 'that will be replaced when the icon is clicked.'
    COMMANDS:
      - 'tell: &9Online players: &f{online}/{max_players}'
      - 'tell: &9Your name: &f{player}'
      - 'tell: &9The world you are in: &f{world}'
      - 'tell: &9Money: &f{money}'


  economy-give:
    MATERIAL: gold_ingot
    POSITION-X: 8
    POSITION-Y: 1
    NAME: '&eEconomy & Give action'
    LORE:
      - 'This action will be executed'
      - 'only if you have at least 50$.'
      - 'It gives you a gold ingot.'
      - ''
      - 'Current money: {money}'
    PRICE: 50
    COMMANDS:
      - 'tell: &aYou have paid 50$'
      - 'give: gold ingot'
    CLOSE-CLICK: false

  economy-take:
    MATERIAL: gold_ingot
    POSITION-X: 9
    POSITION-Y: 1
    NAME: '&eEconomy & Required item'
    LORE:
      - 'This icon is the opposite of the previous.'
      - 'It will take you a gold ingot and give you $50.'
      - ''
      - 'Current money: {money}'
    REQUIRED-ITEMS:
      - gold ingot
    COMMANDS:
      - 'tell: &aYou have been paid 50$'
      - 'give-money: 50'
    CLOSE-CLICK: false


  formatting-codes:
    MATERIAL: paper
    POSITION-X: 1
    POSITION-Y: 2
    NAME: '&dFormatting codes'
    LORE:
      - 'You can use all the formatting codes!'
      - 'Colors: &c#c &a#a &9#9 &e#e &f... ...'
      - 'Random (#k): &kexample'
      - 'Bold (#l): &lexample'
      - 'Strikethrough (#m): &mexample'
      - 'Underline (#n): &nexample'
      - 'Italic (#o): &oexample'


  will-not-close:
    MATERIAL: book
    POSITION-X: 2
    POSITION-Y: 2
    NAME: '&2Info'
    LORE:
      - 'The menu will not close'
      - 'when clicking on this icon.'
    CLOSE-CLICK: false


  chat-message:
    MATERIAL: torch
    POSITION-X: 3
    POSITION-Y: 2
    NAME: '&3Chat message'
    LORE:
      - 'Sends a chat message without commands.'
    COMMANDS:
      - 'tell: This is a simple message, without using commands.'


  permission:
    MATERIAL: iron_bars
    POSITION-X: 4
    POSITION-Y: 2
    NAME: '&8Permission test'
    LORE:
      - 'To use this icon you need the'
      - 'permission "chestcommands.test".'
      - 'Otherwise, a configurable error'
      - 'message will be displayed.'
    PERMISSION: chestcommands.test
    PERMISSION-MESSAGE: 'You don''t have the correct permission.'
    COMMANDS:
      - 'tell: &a✔ You have the correct permission.'


  nbt-tags:
    MATERIAL: leather_chestplate
    POSITION-X: 5
    POSITION-Y: 2
    NAME: '&aNBT tags'
    LORE:
      - 'This item was colored using custom NBT tags.'
      - 'All NBT tags valid in Minecraft can be used.'
    NBT-DATA: '{display: {color: 8910400}}'


  custom-placeholder:
    MATERIAL: compass
    POSITION-X: 6
    POSITION-Y: 2
    NAME: '{primary_color}Custom placeholders'
    LORE:
      - '{separator}'
      - '{secondary_color}This item contains custom placeholders,'
      - '{secondary_color}defined in custom-placeholders.yml.'
      - ''
      - '{custom_placeholder}'


  close-without-actions:
    MATERIAL: redstone_lamp
    POSITION-X: 9
    POSITION-Y: 3
    NAME: '&6Close the menu'
    LORE:
      - 'An icon without actions will just close'
      - 'the window when clicked.'
```
