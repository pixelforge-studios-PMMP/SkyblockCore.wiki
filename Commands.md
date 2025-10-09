# Commands

## Overview

The SkyblockCore plugin includes various commands for players and staff to interact with the economy, bank, islands, and other features. Commands are divided into player commands and staff commands.

## Player Commands

### BankCommand (/bank)

Opens the bank menu for players to manage their bank accounts, loans, and transactions.

- **Usage**: `/bank`
- **Permission**: `player.bank.cmd`
- **Description**: Sends a form (BankMenu) to the player for bank operations.

### IslandCommand (/island)

Manages player islands, including creation, settings, and partner management.

- **Usage**: `/island [subcommand]`
- **Permission**: `player.island.cmd`
- **Subcommands**: create, home, settings, etc.

### Other Player Commands

- `/hub`: Teleport to hub.
- `/join`: Join the server.
- `/topbank`: View top bank balances.
- `/topmoney`: View top money balances.
- `/visit <player>`: Visit another player's island.
- `/weather`: Change weather settings.

## Staff Commands

### EconomyCommand (/eco)

Staff command to manage player economies.

- **Usage**: `/eco <subcommand> [args]`
- **Permission**: `staff.economy.cmd`
- **Subcommands**:
  - `balance [player]`: Check balance (self or other).
  - `give <player> <amount>`: Give money to player.
  - `take <player> <amount>`: Take money from player.
  - `set <player> <amount>`: Set player's money.
  - `help`: Show help.

### MultiWorld (/mw)

Manage worlds (staff only).

## Usage from Other Plugins

Commands are registered automatically. To add custom commands, extend the Command class and register in your plugin.

## Important Notes

- Commands use PocketMine's command system.
- Permissions are defined in plugin.yml.
- Messages are localized via API::getMessage().

## Examples

```php
// Bank command usage
$player->sendForm(new BankMenu($player));

// Economy command subcommand
$this->handleGive($sender, $args);
```

## Version Information

- Package: `Biswajit\Core\Commands`
- Author: Biswajit
- Version: 1.0.0
