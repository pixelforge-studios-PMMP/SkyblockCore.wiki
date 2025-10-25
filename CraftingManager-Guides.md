# CraftingManager

## Overview

The `CraftingManager` class is a static manager that handles crafting-related functionality in the Skyblock plugin. It provides utilities for creating workbench menus, managing item distribution, scanning recipe files, handling item subtraction during crafting, matching items for recipes, and encoding/decoding items for storage or transmission. The class integrates with the InvMenu library for inventory management and uses the plugin's data folder for recipe storage.

## Methods

### `WORKBENCH(): InvMenu`

Creates and returns a new workbench inventory menu.

- **Returns:** An `InvMenu` instance configured for workbench crafting.
- **Usage:** Used to open a crafting interface for players.

### `giveOrDropItem(Player $player, Item $item): void`

Attempts to add an item to the player's inventory. If the inventory is full, drops the item at the player's location.

- **Parameters:**
  - `$player` (Player): The player to receive the item.
  - `$item` (Item): The item to give or drop.
- **Behavior:** Checks if the item can be added to the inventory; if not, drops it on the ground.

### `getAllRecipes(): array`

Scans the plugin's recipes directory and returns a list of all recipe files.

- **Returns:** An array of recipe file names (strings).
- **Behavior:** Uses `scandir()` to list files in the `resources/recipes` directory, filtering for actual files.

### `subtractItemCount($inv, int $slot, $recipeItem): void`

Subtracts the count of a recipe item from the specified inventory slot.

- **Parameters:**
  - `$inv` (Inventory): The inventory from which to subtract items.
  - `$slot` (int): The slot number in the inventory.
  - `$recipeItem` (Item|string): The item to subtract (can be "null" for empty slots).
- **Behavior:** Reduces the item count in the slot by the recipe item's count, ensuring it doesn't go below 0.

### `matchItemsBasic($itemA, ?Item $itemB): bool`

Compares two items to check if they match for crafting purposes, considering name, state, and count.

- **Parameters:**
  - `$itemA` (Item|string): The first item to compare (can be "null").
  - `$itemB` (?Item): The second item to compare (nullable).
- **Returns:** `true` if items match or both are null/empty, `false` otherwise.
- **Behavior:** Handles null items and checks for exact name, state ID, and sufficient count matches.

### `safeEncode(Item $item): ?string`

Safely encodes an item to a base64 string for storage or transmission.

- **Parameters:**
  - `$item` (Item): The item to encode.
- **Returns:** A base64-encoded string representation of the item, or "null" for air/empty items.
- **Behavior:** Uses `Utils::encodeSingleItemToB64()` for encoding, returning "null" for invalid items.

### `safeDecode($decodeItem)`

Safely decodes a base64 string back to an Item object.

- **Parameters:**
  - `$decodeItem` (string): The base64-encoded item string.
- **Returns:** An `Item` object or "null" if the input is "null" or invalid.
- **Behavior:** Uses `Utils::decodeSingleItemFromB64()` for decoding, handling null inputs.

## Usage Examples

### Creating a Workbench Menu

```php
use Biswajit\Core\Managers\CraftingManager;

$workbench = CraftingManager::WORKBENCH();
// Open the menu for a player
$workbench->send($player);
```

### Giving an Item to a Player

```php
use pocketmine\item\Item;

$item = Item::get(Item::DIAMOND, 0, 1);
CraftingManager::giveOrDropItem($player, $item);
```

### Retrieving All Recipes

```php
$recipes = CraftingManager::getAllRecipes();
foreach ($recipes as $recipeFile) {
    // Process each recipe file
}
```

### Subtracting Items After Crafting

```php
// Assuming $inventory is the crafting inventory and $recipeItem is from the recipe
CraftingManager::subtractItemCount($inventory, 0, $recipeItem);
```

### Matching Items for Recipes

```php
if (CraftingManager::matchItemsBasic($requiredItem, $providedItem)) {
    // Items match, proceed with crafting
}
```

### Encoding and Decoding Items

```php
// Encode an item
$encoded = CraftingManager::safeEncode($item);

// Decode back to item
$decodedItem = CraftingManager::safeDecode($encoded);