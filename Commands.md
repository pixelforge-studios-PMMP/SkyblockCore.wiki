# Commands

## Overview

Welcome to the SkyblockCore Commands Guide! This page explains all the commands available in the plugin. Commands help you manage your island, bank, money, and more. Some commands are for players like you, and some are only for staff.

## Player Commands

These commands can be used by regular players to play the game.

### /bank
Opens your personal bank menu where you can:
- Check your bank balance
- Deposit or withdraw money
- Take out loans
- View your transaction history

**How to use**: Just type `/bank` in chat.

### /island
Manage your skyblock island. This command has many options:
- `/island create` - Create a new island (choose from different types like Beach or Desert)
- `/island home` - Go back to your island
- `/island settings` - Change island settings like weather or visit permissions
- `/island partner add <player>` - Invite someone to be your island partner
- `/island partner remove <player>` - Remove a partner
- `/island ban <player>` - Ban someone from visiting your island
- `/island unban <player>` - Unban a player
- `/island kick <player>` - Kick someone off your island right now

**How to use**: Type `/island` followed by what you want to do.

### /hub
Teleport back to the main hub area of the server.

**How to use**: `/hub`

### /join
Join the skyblock world if you're not already in it.

**How to use**: `/join`

### /topbank
See a list of players with the highest bank balances.

**How to use**: `/topbank`

### /topmoney
See a list of players with the most money in their wallet.

**How to use**: `/topmoney`

### /visit <player name>
Visit another player's island (if they allow visits).

**How to use**: `/visit Steve` (replace Steve with the player's name)

### /weather
Change the weather on your island (sunny, rainy, etc.).

**How to use**: `/weather`

### /fly <on/off>
Toggle flying mode on your island.

**How to use**: `/fly on` to enable flying, `/fly off` to disable. Requires "player.fly.cmd" permission. Cannot be used in the hub world.

**Examples**:
- `/fly on` - Enables flying
- `/fly off` - Disables flying

### /emojis
Open the emojis menu to select and use emojis in chat.

**How to use**: `/emojis` - Opens the emojis form. Requires "emoji.chat" permission.

### Trading
Trade items with other players using the trade system.

**How to access**: Right-click on another player or use the trade menu in the player menu. Trade requests expire after 60 seconds if not accepted.

**Features**:
- Send trade requests to other players
- Exchange items securely through a trade interface
- Trade requests are managed automatically and expire if not responded to

### Crafting
Craft custom items using recipes in the crafting table.

**How to access**: Interact with a crafting table on your island to open the crafting menu.

**Features**:
- Use the workbench to craft items from recipes
- Recipes are stored in the plugin's data folder
- Items are automatically given to your inventory or dropped if full
- Supports custom recipes defined by server staff

## Staff Commands

These commands are only for server staff and admins.

### /eco (Economy Management)
Staff can manage player money with this command.

- `/eco balance` - Check your own money
- `/eco balance <player>` - Check another player's money
- `/eco give <player> <amount>` - Give money to a player
- `/eco take <player> <amount>` - Take money from a player
- `/eco set <player> <amount>` - Set a player's money to a specific amount
- `/eco help` - Show help for this command

**How to use**: Only staff can use this. Example: `/eco give Steve 1000`

### /mw (MultiWorld)
Manage different worlds on the server. (Staff only)

### /set (Set Entity Spawn)
Set spawn points for different entities in the world. (Staff only)

- `/set <entity>` - Set a spawn point for the specified entity at your current location
- Available entities: zombie, creeper, skeleton, spider, pig, sheep, cow, chicken

**How to use**: Stand where you want the spawn point and type `/set zombie` (replace zombie with any available entity)

**Example**: `/set creeper` - Sets a creeper spawn point at your location

### /setrank (Set Player Rank)
Set a player's rank, optionally with a duration for temporary ranks. (Staff only)

- `/setrank <player> <rank>` - Set a permanent rank for a player
- `/setrank <player> <rank> <duration>` - Set a temporary rank for a player (e.g., 1d, 2h, 30m)

**How to use**: Only staff can use this. Requires "staff.rank.cmd" permission.

**Examples**:
- `/setrank Steve VIP` - Sets Steve's rank to VIP permanently
- `/setrank Steve Premium 1d` - Sets Steve's rank to Premium for 1 day

### /gems (Manage Player Gems)
Manage player gems currency. Gems are a special currency in the game. (Staff only)

- `/gems balance` - Check your own gems balance
- `/gems balance <player>` - Check another player's gems balance
- `/gems give <player> <amount>` - Give gems to a player
- `/gems take <player> <amount>` - Take gems from a player
- `/gems set <player> <amount>` - Set a player's gems to a specific amount
- `/gems help` - Show help for this command

**How to use**: Only staff can use this. Requires "staff.economy.cmd" permission.

**Examples**:
- `/gems balance` - Check your gems
- `/gems give Steve 100` - Give 100 gems to Steve
- `/gems take Steve 50` - Take 50 gems from Steve
- `/gems set Steve 500` - Set Steve's gems to 500

## Tips for Players

- Always check your permissions - some commands might not work if you don't have the right rank.
- Use `/island` help to see all island options.
- Be careful with loans - you have to pay them back!
- Respect other players' islands when visiting.

## For Developers

Commands are registered automatically. To add custom commands, extend the Command class and register in your plugin.

- Commands use PocketMine's command system.
- Permissions are defined in plugin.yml.
- Messages are localized via API::getMessage().

## Examples (Developer)

```php
// Bank command usage
$player->sendForm(new BankMenu($player));

// Economy command subcommand
$this->handleGive($sender, $args);
```

## Version Information

- Package: `Biswajit\Core\Commands`
- Author: Biswajit
- Version: 0.1.6