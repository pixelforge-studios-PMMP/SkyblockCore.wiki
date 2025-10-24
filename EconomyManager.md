# EconomyManager

## Overview

The `EconomyManager` class handles player economy operations in the SkyblockCore plugin, including money and gems. It provides static methods to get, set, add, and subtract player balances for both currencies.

## Key Features

- Retrieve and manage player money balance.
- Retrieve and manage player gems balance.
- Set balances to specific amounts.
- Add or subtract amounts from balances.
- All operations are static and work with `Biswajit\Core\Player` instances.

## Usage from Other Plugins

To use `EconomyManager` from another plugin:

1. Add dependency in your `plugin.yml`:
   ```
   depend: [SkyblockCore]
   ```

2. Import the class:
   ```php
   use Biswajit\Core\Managers\EconomyManager;
   use Biswajit\Core\Player;
   ```

3. Call static methods directly.

## Important Notes

- Player instances must be of type `Biswajit\Core\Player`.
- Balances are stored as float values.
- No built-in validation for negative balances; ensure logic prevents overdrafts if needed.
- Gems are a secondary currency alongside money.

## Method Signatures

### Money Methods
- `getMoney(Player $player): float` - Returns the player's current money balance.
- `setMoney(Player $player, float $amount): void` - Sets the player's money to the specified amount.
- `addMoney(Player $player, float $amount): void` - Adds the specified amount to the player's money.
- `subtractMoney(Player $player, float $amount): void` - Subtracts the specified amount from the player's money.

### Gems Methods
- `getGems(Player $player): float` - Returns the player's current gems balance.
- `setGems(Player $player, float $amount): void` - Sets the player's gems to the specified amount.
- `addGems(Player $player, float $amount): void` - Adds the specified amount to the player's gems.
- `subtractGems(Player $player, float $amount): void` - Subtracts the specified amount from the player's gems.

## Method Examples

```php
// Money operations
$balance = EconomyManager::getMoney($player);
EconomyManager::setMoney($player, 500.0);
EconomyManager::addMoney($player, 100.0);
EconomyManager::subtractMoney($player, 50.0);

// Gems operations
$gems = EconomyManager::getGems($player);
EconomyManager::setGems($player, 100.0);
EconomyManager::addGems($player, 25.0);
EconomyManager::subtractGems($player, 10.0);
```

## Version Information

- Package: `Biswajit\Core\Managers`
- Author: Biswajit
- Version: 1.0.0