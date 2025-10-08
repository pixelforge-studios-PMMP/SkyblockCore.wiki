# IslandManager

## Overview

The `IslandManager` class is a comprehensive manager for handling all island-related operations in the Skyblock plugin for PocketMine-MP. It provides static methods to create, manage, and interact with player islands, including player teleportation, partner management, banning/kicking, visiting, and settings configuration.

This class is designed to be accessible from other plugins, allowing developers to integrate Skyblock island functionality into their own plugins seamlessly.

## Key Features

- **Island Creation**: Generate new islands from predefined templates (BasicIsland, Beach, Desert, etc.)
- **Island Deletion**: Safely remove islands with automatic cleanup of worlds and data
- **Player Management**: Ban, kick, and manage island visitors and partners
- **Teleportation**: Teleport players to their own islands or partner islands
- **Visit System**: Control island visitability and handle visit requests
- **Partner System**: Add/remove partners with configurable permissions (interact, place, break, etc.)
- **Settings Management**: Configure island behavior and partner permissions
- **World Management**: Automatic loading/unloading of island worlds

## Usage from Other Plugins

To use `IslandManager` from another plugin, you need to:

1. **Add Dependency**: In your `plugin.yml`, add the Skyblock plugin as a dependency:
   ```
   depend: [SkyblockCore]
   ```

2. **Import the Class**: Use the namespace in your PHP files:
   ```php
   use Biswajit\Core\Managers\IslandManager;
   use Biswajit\Core\Player; // Note: Use the custom Player class from Skyblock
   ```

3. **Call Static Methods**: All methods are static, so you can call them directly.

### Important Notes for External Usage

- **Player Instances**: Methods expect `Biswajit\Core\Player` instances, not standard PocketMine `Player`. You may need to cast or ensure compatibility.
- **Data Persistence**: Island data is handled via `IslandData` sessions automatically.
- **World Management**: Worlds are loaded/unloaded as needed; no manual intervention required.
- **Messages**: Success/error messages are sent using the Skyblock API system.
- **Asynchronous Operations**: Some methods use callbacks for database operations.

## Method Examples

### Teleportation

```php
// Teleport a player to their own island
IslandManager::teleportToIsland($player);

// Teleport to a partner's island
IslandManager::teleportPartnerIsland($player, "PartnerName");

// Visit another player's island (if visit is enabled)
IslandManager::islandVisit($player, "TargetPlayerName");
```

### Island Creation and Management

```php
// Create a new island for a player
IslandManager::islandCreate($player, "BasicIsland"); // Available types: BasicIsland, Beach, Desert, Fantasty, Javanese, Musroom, NetherIsland, Resort, Villa

// Delete a player's island
IslandManager::islandRemove($player);

// Set island spawn location (must be on own island)
IslandManager::setIslandSpawnLocation($player);
```

### Player Management

```php
// Ban a player from the island
IslandManager::islandBanPlayer($player, "PlayerToBan");

// Unban a player
IslandManager::islandUnBanPlayer($player, "PlayerToUnban");

// Kick a player from the island
IslandManager::islandKickPlayer($player, "PlayerToKick");
```

### Partner Management

```php
// Send a partner request
IslandManager::partnerRequest($player, "PotentialPartner");

// Confirm a partner request
IslandManager::partnerRequestConfirm($player, "RequesterName");

// Remove a partner
IslandManager::partnerRemove($player, "PartnerToRemove");

// Change partner settings (permissions)
IslandManager::changePartnerSettings($player, true, true, false, false, true); // interact, place, break, picking-up, de-active-teleport
```

### Visit Settings

```php
// Toggle island visit status (open/closed)
IslandManager::changeIslandVisit($player);
```

## Available Island Types

The plugin comes with several predefined island templates:

- `BasicIsland` - A simple starter island
- `Beach` - Tropical beach-themed island
- `Desert` - Desert-themed island
- `Fantasty` - Fantasy-themed island
- `Javanese` - Javanese-style island
- `Musroom` - Mushroom-themed island
- `NetherIsland` - Nether-inspired island
- `Resort` - Resort-style island
- `Villa` - Villa-themed island

## Error Handling

All methods include built-in error handling and send appropriate messages to players. Common scenarios:

- Player not found/online
- Island doesn't exist
- Permission denied
- Invalid operations (e.g., kicking yourself)

## Integration Tips

- **Event Listeners**: Hook into PocketMine events and use IslandManager methods for custom island interactions.
- **Custom Commands**: Create commands that utilize IslandManager for advanced island management.
- **API Extensions**: Build upon IslandManager to create more complex island-related features.
- **Database Access**: For advanced integrations, consider accessing IslandData directly, but prefer using IslandManager methods when possible.

## Version Information

- **Package**: `Biswajit\Core\Managers`
- **Author**: Biswajit
- **Version**: 1.0.0
- **Compatibility**: PocketMine-MP API 5.x (adjust based on your version)

This documentation provides a complete guide for integrating with the IslandManager. For more advanced usage or source code details, refer to the actual class implementation in `src/Biswajit/Core/Managers/IslandManager.php`.

