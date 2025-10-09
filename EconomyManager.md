# EconomyManager

## Overview

The `EconomyManager` class handles basic player money operations in the SkyblockCore plugin. It provides static methods to get, set, add, and subtract player money balances.

## Key Features

- Retrieve player money balance.
- Set player money to a specific amount.
- Add money to player balance.
- Subtract money from player balance.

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
- Money is stored as float values.
- No built-in validation for negative balances; ensure logic prevents overdrafts if needed.

## Method Examples

```php
// Get player money
$balance = EconomyManager::getMoney($player);

// Set money
EconomyManager::setMoney($player, 500.0);

// Add money
EconomyManager::addMoney($player, 100.0);

// Subtract money
EconomyManager::subtractMoney($player, 50.0);
```

## Version Information

- Package: `Biswajit\Core\Managers`
- Author: Biswajit
- Version: 1.0.0
