# Domain Model

## UML Class Diagram

![domain_model.png](https://github.com/NMSU-CS-CS371/team-project-real-black-friday-mayhem/blob/main/domain_model.png)

## Purpose and Goal

The domain model for Black Friday Mayhem maps out the conceptual structure of the game's domain, the shopping cart racing experience during Black Friday.

## Conceptual Classes

### Map
The game world that contains all entities. The map represents a retail store environment where the player navigates using a shopping cart. It serves as the container for all interactive elements.

### Player
The main character controlled by the user. The player drives a shopping cart through the store, collecting items, interacting with NPCs, and battling enemies. The player has an inventory to store collected items and a wallet for purchases.

### NPC (Non-Player Character)
Shoppers in the store that are not enemies. NPCs wander the store autonomously, following their own behavior patterns. The player can knock NPCs down by colliding at speed, but NPCs are not hostile and do not trigger mini-games.

### Enemy
Hostile characters that block the player's path and trigger mini-games when encountered. Enemies include:
- **Karen**: Demands manager, triggers button-mashing combat
- **Granny**: Slow-moving, triggers punchies mini-game after 3 hits
- **Scalper**: Triggers Palcomon trading card mini-game

### Inventory
The system that tracks items collected by the player. The inventory contains slots for items, tracks wallet balance, and records total money saved through discounts. It provides functionality to insert and remove items.

### Item
A product that the player can collect. Items have properties like name, market value, discount percentage, and actual price. Some items are "special" (obtained from defeating enemies) and cannot be stolen by other mechanics.

### Obstacle
Objects in the store that the player must navigate around. This includes shelves, display cases, and other store fixtures. Some obstacles may also be checkpoints that trigger shop entry.

## Core Relationships

### Map contains Player, NPC, Enemy
The Map is the top-level container that holds all characters and objects in the game. The player, NPCs, and enemies all exist within the map's coordinate space and can interact with each other based on their positions.

### Player has Inventory
The player maintains a direct association with an inventory system. This composition relationship means the inventory is a core part of the player - without inventory, the player cannot collect or store items.

### Player collects Item
Items can be picked up by the player through collision. When the player's cart collides with an item in the world, that item is added to the player's inventory.

### Enemy triggers Minigame
When the player collides with an enemy (under appropriate conditions), it triggers a mini-game encounter. The type of mini-game depends on which enemy was encountered. Winning the mini-game may reward the player with items or remove the enemy from the map.

### Inventory contains Items
The inventory holds zero or more items in its slots. Each slot can hold one item type along with a quantity. The inventory tracks these associations and provides methods for adding/removing items.

### Item tracks Discount
Each item has a discount percentage that determines its actual price versus market value. This discount is what creates the "savings" that the player accumulates, representing the value proposition of Black Friday shopping.

## Key Rules and Constraints

1. **Player Movement**: The player navigates the map using WASD or arrow keys, controlling a shopping cart with momentum-based physics.

2. **NPC Interaction**: NPCs can be knocked down by player collision at speed, but they recover after a few seconds. NPCs do not directly harm the player.

3. **Enemy Encounters**: Enemies only trigger mini-games under specific conditions (e.g., Karen requires player to have items). Defeating enemies yields special items.

4. **Item Collection**: Items are collected by moving through them. Items contribute to the player's wallet calculation (money saved through discounts).

5. **Shop System**: Checkpoints throughout the map trigger entry to shops where mini-games can yield additional items or rewards.

## Scope Limitations

The domain model captures the core game concepts but intentionally excludes:
- Technical implementation details (classes, code structure)
- UI systems and menus
- Audio and visual presentation
- Save/load game functionality
- Network multiplayer considerations
